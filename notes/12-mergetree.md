# 12 · MergeTree 原理解析（整页）

> 对应文档页面：**表引擎 → MergeTree 家族 → MergeTree**（`engines/table-engines/mergetree-family/mergetree`）。
> 这一篇讲「它为什么快」：数据怎么落盘、索引怎么组织、查询怎么跳过数据、后台怎么合并。
> 配套阅读：引擎选型与 ReplacingMergeTree 对比见 [02 篇](02-table-engines-mergetree.md)；报错追因见 [10 篇](10-classic-errors.md)；对应源码目录见 [11 篇](11-source-tree.md)。

## 这一页在讲什么

| 页面章节 | 讲的事 | 本篇对应 |
| --- | --- | --- |
| 创建表 / 查询子句 | ENGINE、ORDER BY、PARTITION BY、PRIMARY KEY、SAMPLE BY、TTL、SETTINGS | 二 |
| 数据存储 | part、Wide / Compact、granule、marks | 三、四 |
| 查询中的主键和索引 | 稀疏索引怎么用、主键怎么选、分区裁剪 | 五、六 |
| 数据跳过索引 | minmax / set / bloom_filter / text | 八 |
| 投影 | part 级物化与投影索引 | 九 |
| 列和表的 TTL | 过期删除、迁移、重压缩、聚合 | 十 |
| 多块设备 / 外部存储 | disk、volume、storage_policy、S3 | 十一 |
| 虚拟列 / 列统计 | `_part`、`_partition_id`、MinMax/TDigest/Uniq | 十二 |

**一句话结论**：MergeTree = **只追加的列式数据块（part）+ 块内按主键排序 + 每 8192 行一个索引标记（稀疏索引）+ 后台把小块合并成大块**。它不做原地更新，靠「排序 + 跳读」拿到查询速度，靠「合并」回收空间。

---

## 一、先建立直觉：它和 MySQL 的 B+ 树反着来

| 维度 | B+ 树（InnoDB） | MergeTree |
| --- | --- | --- |
| 写入 | 找到位置，原地改页 | **只追加**一个新 part，从不改老数据 |
| 索引密度 | 每行都能定位（稠密） | 每 8192 行一个标记（**稀疏**） |
| 索引大小 | 随数据线性增长，放不进内存 | 极小，**基本常驻内存** |
| 更新/删除 | 直接改 | 写成新数据或标记，**合并时**才真正生效 |
| 空间回收 | 页内复用 | 后台合并 + 删除旧 part |
| 擅长 | 点查、事务、频繁更新 | 大批量写、大范围扫描与聚合 |

所以「MergeTree 慢在哪」通常不是慢在读，而是慢在**你让它做了它不擅长的事**：一行一插、频繁 UPDATE、拿主键当唯一约束。

---

## 二、CREATE TABLE 的每个零件

```sql
CREATE TABLE IF NOT EXISTS demo.events
(
    EventDate  Date,                     -- Date：只到天，2 字节
    CounterID  UInt32,                   -- UInt32：无符号 32 位整数
    UserID     UInt64,
    URL        String CODEC(ZSTD(3)),    -- CODEC：这一列的压缩算法，ZSTD 级别 3（1~22，越大越慢越小）
    INDEX idx_url URL TYPE bloom_filter(0.01) GRANULARITY 4,   -- 跳数索引，见第八节
    PROJECTION p_counter (SELECT CounterID, count() GROUP BY CounterID)  -- 投影，见第九节
)
ENGINE = MergeTree()                     -- 引擎名；MergeTree 本身没有参数（家族其他引擎才有）
PARTITION BY toYYYYMM(EventDate)         -- 分区键表达式；可省略，省略即单分区
ORDER BY (CounterID, EventDate, intHash32(UserID))  -- 排序键；必填。决定块内顺序 + 稀疏索引
PRIMARY KEY (CounterID, EventDate)       -- 主键；可省略。省略时 = 排序键；写了必须是排序键的前缀
SAMPLE BY intHash32(UserID)              -- 采样表达式；可省略。必须出现在主键里，且结果为无符号整数
TTL EventDate + INTERVAL 6 MONTH DELETE  -- 过期规则；可省略。默认动作就是 DELETE
SETTINGS index_granularity = 8192;       -- 表级设置；可省略，用默认值
```

| 子句 | 是什么 | 必填？ | 关键约束 |
| --- | --- | --- | --- |
| `ENGINE = MergeTree()` | 引擎与参数 | ✅ | MergeTree 无参数；`ReplacingMergeTree(ver)` 才有 |
| `ORDER BY` | 排序键（列或表达式的元组） | ✅ | 不需要排序写 `ORDER BY tuple()`；开 `create_table_empty_primary_key_by_default` 会隐式加 `ORDER BY ()` |
| `PARTITION BY` | 分区规则 | ❌ | 官方建议：**多数场景不需要**；要分也按月足够；不要按客户 ID 分区 |
| `PRIMARY KEY` | 索引键 | ❌ | 必须是 `ORDER BY` 元组的**前缀**；不保证唯一 |
| `SAMPLE BY` | 采样键 | ❌ | 必须包含在主键中；结果必须是无符号整数 |
| `TTL` | 生命周期规则 | ❌ | 表达式结果必须是 Date/DateTime 系；`DELETE` 规则最多一条 |
| `SETTINGS` | 表级 MergeTree 设置 | ❌ | 只影响这张表，不影响别的表 |

---

## 三、part：一次写入到底在磁盘上生成了什么

**规则**：一次 INSERT 的数据按分区切开，每个分区的那一份写成**一个独立的 part 目录**；part 内的行按主键字典序排好；**part 一旦写完就不可变**。

### 3.1 Wide 与 Compact 两种布局

| 布局 | 文件组织 | 什么时候用 | 控制设置（默认值） |
| --- | --- | --- | --- |
| `Wide` | **每列一个** `.bin` + 一个标记文件 | 大 part：只读需要的列，IO 最省 | `min_bytes_for_wide_part = 10485760`（10 MB） |
| `Compact` | **所有列挤在一个** `data.bin` + 一个标记文件 | 小 part、高频小批量写：文件数少、开销低 | `min_rows_for_wide_part = 0` |

判定逻辑：part 的字节数或行数**小于**对应阈值 → Compact；否则 Wide；两个阈值都没配 → Wide。

### 3.2 一个 Wide part 目录里的文件

```
201901_1_9_2_11/
├── primary.idx                  # 稀疏主键索引：每个 granule 首行的主键值
├── CounterID.bin                # 该列的压缩数据
├── CounterID.cmrk2              # 该列的标记（压缩标记文件）
├── URL.bin / URL.cmrk2          # 其余列同理
├── minmax_EventDate.idx         # 分区键列的最小/最大值，用于 part 级裁剪
├── partition.dat                # 本 part 的分区值
├── count.txt                    # 本 part 行数
├── columns.txt                  # 列名与类型清单
├── checksums.txt                # 所有文件的大小与校验和（损坏检测靠它）
├── default_compression_codec.txt # 默认压缩编解码
├── serialization.json           # 各列的序列化方式（如稀疏序列化）
└── ttl.txt                      # 本 part 的 TTL 信息
```

标记文件后缀规则：未压缩 `.mrk*`、压缩 `.cmrk*`；后面的数字表示「自适应粒度 / 压缩 / 子流」的组合（常见 `.mrk2`、`.cmrk2`）。

### 3.3 part 名字怎么读

`201901_1_9_2_11` 逐段拆：

| 段 | 值 | 含义 |
| --- | --- | --- |
| 1 | `201901` | 分区名（`PARTITION BY` 表达式的结果） |
| 2 | `1` | 最小数据块编号 |
| 3 | `9` | 最大数据块编号 |
| 4 | `2` | 层级（这个 part 被合并过几层） |
| 5 | `11` | mutation 版本（发生过 ALTER UPDATE/DELETE 才有） |

### 3.4 观察命令

```sql
-- 看 part 全貌：partition 分区名，name part 名，rows 行数，marks 标记数
SELECT partition, name, rows, marks, bytes_on_disk, active
FROM system.parts
WHERE table = 'events' AND active          -- active=1 才是当前有效数据
ORDER BY partition, name;

-- 看每列占多少空间（定位「哪列最胖」）
SELECT column, column_data_compressed_bytes, column_data_uncompressed_bytes
FROM system.parts_columns
WHERE table = 'events' AND active
ORDER BY column_data_compressed_bytes DESC;
```

```bash
# 直接看目录（默认数据根路径 /var/lib/clickhouse）
ls -l /var/lib/clickhouse/data/demo/events/     # 每个子目录就是一个 part；detached/ 放摘下来的
```

---

## 四、granule 与 marks：稀疏索引的全部秘密

### 4.1 granule（粒度）= 最小读取单位

ClickHouse **不会只读一行**，它读的最小单位是一个 granule：

- `index_granularity = 8192`（行）：一个 granule 最多 8192 行；
- `index_granularity_bytes = 10485760`（10 MB）：一个 granule 的字节上限，这叫**自适应粒度**——宽表行大时，行数会自动少于 8192；
- 单行本身就超过字节上限时，granule 就等于这一行（可以超限）。

所以实际 granule 行数落在 `[1, index_granularity]` 区间内。

### 4.2 mark（标记）= 「去哪儿读」的坐标

每个 granule 的第一行，其主键值写进 `primary.idx`；同时每列的标记文件里记录这个 granule 的位置，一个 mark 存三个数：

| 字段 | 含义 |
| --- | --- |
| `offset_in_compressed_file` | 压缩文件（`.bin`）里的偏移——先跳到哪个压缩块 |
| `offset_in_decompressed_block` | 解压后块内的偏移——解压完从第几个字节开始 |
| `index_granularity_rows` | 这个 granule 有多少行（自适应粒度才有） |

### 4.3 为什么这样就能快

```
primary.idx（常驻内存，很小）
   ↓ 用 WHERE 条件二分查找，定位可能命中的 mark 区间
marks（每列一份）
   ↓ 拿到 .bin 的偏移
只解压需要的那几个压缩块，只读需要的列
```

- **索引小到能常驻内存**：1 亿行 ÷ 8192 ≈ 1.2 万个 mark，主键两三列时索引只有几百 KB。
- **代价**：稀疏索引会多读一点——读一个主键区间时，每个数据块最多多读 `index_granularity * 2` 行。这是设计取舍，不是 bug。
- **推论**：`WHERE` 命中主键**前缀**才有效。主键是 `(CounterID, EventDate)`，只给 `EventDate` 条件时索引帮不上多少忙。

### 4.4 亲手算一遍

```sql
-- marks ≈ ceil(rows / 8192)；对比 rows 与 marks 就能反推实际粒度
SELECT name, rows, marks, ceil(rows / 8192) AS expected_marks
FROM system.parts WHERE table = 'events' AND active;
```

---

## 五、ORDER BY 与 PRIMARY KEY：怎么排、怎么索引

### 5.1 三条铁律

1. **主键不唯一**。同一个主键值可以有任意多行，MergeTree 不去重、不约束。
2. **不写 `PRIMARY KEY` 时，主键 = 排序键**。绝大多数表不需要单独写主键。
3. **写了 `PRIMARY KEY`，它必须是 `ORDER BY` 元组的前缀**。例如 `ORDER BY (a,b,c)` 配 `PRIMARY KEY (a,b)` 合法，配 `(b,c)` 不合法。

### 5.2 主键里加一列，什么时候有收益

主键 `(a, b)` 再加 `c`，满足下面任一条才值得：

- 查询里经常带 `c` 的条件；
- 存在「`(a,b)` 相同、长度是好几个 granule」的长数据段——加 `c` 能跳过一大段；
- 想提升压缩率：数据按主键排序，相邻值越相似，压缩越好。

反过来，主键太长会**拖慢插入、增加内存**，但对 SELECT 本身没有额外损耗。

### 5.3 什么时候故意让主键 ≠ 排序键

`SummingMergeTree` / `AggregatingMergeTree` 里，排序键要包含所有维度（决定「哪些行算同一组」），会很长且经常变。这时：

- `PRIMARY KEY` 只留少数几列 → 索引小、范围扫描快；
- 其余维度留在 `ORDER BY` 里 → 合并聚合仍然正确。

好处是**改排序键很轻**：新增列同时加进表和排序键时，旧数据不用重写（旧键是新键的前缀，新列旧数据为空，逻辑上仍有序）。

### 5.4 表达式也能进主键

- **确定性表达式**（同样输入必得同样输出）：`length()`、`toDate()`、`lower()`、`cityHash64()`、`toUUID()`。ClickHouse 会把常量先算一次，再拿结果去索引上收窄范围——所以主键存哈希值也能让原列的 `=`/`IN`/`has` 用上索引。
- **反例**：`now()`、`rand()` 不确定，不能这么用。
- **部分单调**：一个月内的日期是单调的，跨月就不是。当查询范围落在同一个月内、两个 mark 也在同月时，索引依然可用。
- `Nullable` 列能进主键，但**强烈不建议**。

---

## 六、查询路径：五级漏斗，一层层把数据筛掉

```
① 分区裁剪      PARTITION BY 表达式 + 分区 minmax → 整个分区目录跳过
② part 裁剪     minmax_<分区列>.idx、列统计 → 整个 part 跳过
③ 主键索引      primary.idx 二分 → 选出 mark 区间
④ 跳数索引      minmax/set/bloom_filter → 再筛掉一批 granule
⑤ PREWHERE      先只读过滤列，命中的行再去读其余列
```

### 6.1 官方那组例子（主键 `(CounterID, Date)`）

| WHERE 条件 | 实际读取的 mark 区间 |
| --- | --- |
| `CounterID IN ('a','h')` | `[0,3)` 和 `[6,8)` |
| `CounterID IN ('a','h') AND Date = 3` | `[1,3)` 和 `[7,8)` |
| `Date = 3` | `[1,10]`（几乎全扫——因为没命中主键前缀） |

结论很直白：**条件命中主键前缀，索引才有用**；只给非前缀列，就退化成大范围扫描。

### 6.2 分区裁剪的一个坑

按月分区时，一个 part 里可能含整月的数据，而块内是按主键排序（首列不一定是日期）。所以**只给日期条件、不带主键前缀**时，为了取某一天的数据，会读进比实际需要多得多的行。

### 6.3 怎么亲眼看到裁剪效果

```sql
-- indexes=1：打印用到的索引、被过滤掉的 part 数与 granule 数
EXPLAIN PLAN indexes = 1
SELECT count() FROM demo.events WHERE CounterID = 34 AND EventDate = '2026-01-17';

-- v25.9 起，需同时关掉这两个设置，indexes 输出才有意义（官方文档明确要求）
EXPLAIN PLAN indexes = 1
SELECT count() FROM demo.events WHERE CounterID = 34
SETTINGS use_query_condition_cache = 0, use_skip_indexes_on_data_read = 0;

-- 强制校验索引是否被用上：没用上就直接报错，而不是默默全扫
SET force_primary_key = 1;      -- 主键索引没被使用则报错
SET force_index_by_date = 1;    -- 分区键索引没被使用则报错
```

---

## 七、后台合并：MergeTree 名字里的那个 Merge

### 7.1 为什么要合并

part 越多，查询要打开的文件、要合并的 mark 区间就越多。后台线程不断把小 part 合成大 part：**读多个有序 part → 归并排序 → 写一个新 part → 原子切换 → 旧 part 标记为 inactive**。

三条边界：

- **只在同一分区内合并**，跨分区永不合并；
- **异步**，什么时候合、合哪些由选择器决定，你控制不了；
- 合并**需要额外磁盘空间**（新 part 写完才删旧的），磁盘紧张时合并会失败。

### 7.2 选择器（源码 `Storages/MergeTree/Compaction/MergeSelectors/`）

| 选择器 | 干什么 |
| --- | --- |
| `SimpleMergeSelector` | 默认启发式：挑「大小相近、数量合适」的一批 part，让 part 数呈指数下降 |
| `TTLMergeSelector` | 为了执行 TTL（删过期行、迁盘、重压缩）而触发的合并 |
| `AllMergeSelector` | 把分区内所有 part 合成一个（`OPTIMIZE ... FINAL` 走这条） |
| `TrivialMergeSelector` | 轻量场景的简单挑选 |
| `ManualMergeSelector` | 手动指定分区/part 的合并 |

### 7.3 合并相关设置（参数级）

| 设置 | 默认值 | 作用 |
| --- | --- | --- |
| `merge_max_block_size` | `8192` | 合并时每次处理的行数块大小 |
| `max_bytes_to_merge_at_max_space_in_pool` | `161061273600`（约 150 GB） | 线程池空闲时，允许合并出的最大 part 体积 |
| `max_bytes_to_merge_at_min_space_in_pool` | `1048576`（1 MB） | 线程池最忙时，允许合并的最大体积（越小越保守） |
| `max_parts_to_merge_at_once` | `100` | 一次最多合多少个 part（0 = 不限；不影响 `OPTIMIZE FINAL`） |
| `number_of_free_entries_in_pool_to_lower_max_size_of_merge` | `8` | 空闲线程少于这个数时，主动降低合并体积上限，避免大合并占死线程 |
| `old_parts_lifetime` | `480`（秒） | 合并后旧 part 保留多久才真正删除（给正在跑的查询留余地） |
| `min_age_to_force_merge_seconds` | `0`（关闭） | part 超过这个年龄就强制合并，用于「必须尽快合完」的场景 |
| `parts_to_delay_insert` | `1000` | 单分区 active part 超过它 → 人为放慢 INSERT |
| `parts_to_throw_insert` | `3000` | 超过它 → 直接抛 `Too many parts`（252） |
| `max_parts_in_total` | `100000` | 全表 part 总数上限 |

### 7.4 垂直合并：宽表的优化

普通合并是「按行归并所有列」；列很多时，改成**先合主键列确定行顺序，再逐列搬运**，内存友好得多。

| 设置 | 默认值 | 含义 |
| --- | --- | --- |
| `enable_vertical_merge_algorithm` | `1` | 是否允许垂直合并 |
| `vertical_merge_algorithm_min_rows_to_activate` | `131072` | 行数达到这个量才考虑垂直合并 |
| `vertical_merge_algorithm_min_columns_to_activate` | `11` | 列数达到这个量才考虑垂直合并 |

### 7.5 手动合并

```sql
OPTIMIZE TABLE demo.events FINAL;                    -- 全表合到最彻底：重操作，生产别随手跑
OPTIMIZE TABLE demo.events PARTITION 202601 FINAL;   -- 只处理这个分区，代价可控得多
```

---

## 八、数据跳过索引（二次筛选）

主键索引管「顺序」，跳数索引管「这块里有没有我要的值」。

```sql
INDEX index_name expr TYPE type(...) [GRANULARITY granularity_value]
```

| 零件 | 含义 | 默认 / 约束 |
| --- | --- | --- |
| `index_name` | 索引名 | 自定义，`ALTER` 时要用 |
| `expr` | 被索引的表达式 | 可以是列、列运算、`mapKeys()`、`JSONAllPaths()`、元组元素 |
| `TYPE type(...)` | 索引类型与参数 | 见下表 |
| `GRANULARITY n` | **每 n 个 granule 聚成一个索引块** | 省略则为 `1`；`n=3` 且粒度 8192 → 每 24576 行一个索引块 |

| 类型 | 参数 | 存什么 | 适合 |
| --- | --- | --- | --- |
| `minmax` | 无 | 每块的最小/最大值（元组则逐元素） | 范围过滤、与写入顺序相关的列 |
| `set(max_rows)` | `max_rows`，`0` = 存全部唯一值 | 每块最多 N 个唯一值 | 低基数列的等值/IN |
| `bloom_filter([fp])` | `fp` 默认 `0.025`，取值 0~1 | 每块一个布隆过滤器 | 高基数列等值查询；fp 越小越准但索引越大 |
| `text` | 见文档 | 全文倒排 | 文本搜索 |
| `vector_similarity` | 见文档 | 向量近似索引 | 向量检索 |
| `ngrambf_v1` / `tokenbf_v1` | — | — | **已弃用**，新表别用 |

```sql
CREATE TABLE demo.idx_demo
(
    u64 UInt64,
    i32 Int32,
    s   String,
    INDEX idx1 u64              TYPE bloom_filter GRANULARITY 3,   -- 高基数等值：WHERE u64 = 10
    INDEX idx2 u64 * i32        TYPE minmax       GRANULARITY 3,   -- 表达式范围：WHERE u64*i32 >= 1234
    INDEX idx3 u64 * length(s)  TYPE set(1000)    GRANULARITY 4    -- 每块最多 1000 个唯一值
) ENGINE = MergeTree ORDER BY u64;

-- 给已有表加索引：ADD 只改元数据，必须 MATERIALIZE 才对历史数据生效
ALTER TABLE demo.idx_demo ADD INDEX idx4 s TYPE bloom_filter(0.01) GRANULARITY 4;
ALTER TABLE demo.idx_demo MATERIALIZE INDEX idx4;     -- 后台重算历史 part 的索引（重操作）
ALTER TABLE demo.idx_demo DROP INDEX idx4;            -- 删索引
```

**什么时候白建**：目标列的值在每个索引块里都出现（比如随机分布的高基数列 + 大 GRANULARITY），过滤器永远命中，等于只增加了写入与存储成本。判断方法就是 `EXPLAIN PLAN indexes = 1` 看 `Skip` 索引过滤掉了多少 granule。

---

## 九、投影（Projection）：part 内部的另一份排序

投影类似物化视图，但**定义在 part 级别**：每个 part 里额外存一份按别的键排序/聚合的数据，查询时优化器**自动选用**，且与主数据保持一致。

```sql
ALTER TABLE demo.events ADD PROJECTION p_counter
(
    SELECT CounterID, count()      -- 投影查询：隐式从父表取数
    GROUP BY CounterID             -- 预聚合
);
ALTER TABLE demo.events MATERIALIZE PROJECTION p_counter;   -- 对历史 part 生效
```

要点：

- 带 `FINAL` 的 SELECT **不支持**投影；
- 相关设置 `force_optimize_projection`（强制必须用上投影，否则报错，便于验证）；
- 还有轻量的**投影索引**：只存行置换，不物化数据

```sql
PROJECTION region_proj INDEX region TYPE basic     -- 语法：PROJECTION <名> INDEX <表达式> TYPE <类型>
```

内部相当于 `SELECT _part_offset ORDER BY region`，用来按 `region` 过滤时快速定位行。

---

## 十、TTL：让数据自己过期、自己搬家

```sql
TTL expr
    [DELETE | RECOMPRESS codec_name | TO DISK 'xxx' | TO VOLUME 'xxx'] [, ...]
    [WHERE conditions]
    [GROUP BY key_expr [SET v1 = aggr_func(v1) [, ...]]]
```

| 规则 | 作用 | 约束 |
| --- | --- | --- |
| `DELETE` | 删过期行（**默认动作**） | 整表最多一条 DELETE 规则；可配 `WHERE` 只删部分 |
| `RECOMPRESS codec` | 用新编解码重压缩 | 需整个 part 全部过期才执行 |
| `TO DISK 'x'` / `TO VOLUME 'y'` | 迁到指定磁盘/卷 | 同上，part 级操作 |
| `GROUP BY` | 把过期行聚合成汇总行 | 分组键必须是**主键前缀**；未 `SET` 的列取任意值（相当于 `any`） |

```sql
CREATE TABLE demo.ttl_demo (d DateTime, a Int32)
ENGINE = MergeTree
PARTITION BY toYYYYMM(d)
ORDER BY d
TTL d + INTERVAL 1 WEEK  TO VOLUME 'cold',    -- 一周后搬到冷卷
    d + INTERVAL 1 MONTH DELETE,              -- 一个月后删
    d + INTERVAL 1 YEAR  RECOMPRESS CODEC(ZSTD(17));  -- 一年后重压缩（更省空间）
```

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| `merge_with_ttl_timeout` | `14400`（4 小时） | 两次「带删除 TTL 的合并」之间的最小间隔 |
| `ttl_only_drop_parts` | `0` | `0` = 逐行删；`1` = 整个 part 都过期时直接删 part（**更省 IO，按月分区 + 统一保留期时推荐**） |
| `materialize_ttl_recalculate_only` | `0` | `MATERIALIZE TTL` 时只重算 TTL 信息，不重写数据 |

```sql
ALTER TABLE demo.ttl_demo MODIFY TTL d + INTERVAL 3 MONTH DELETE;  -- 改保留期
ALTER TABLE demo.ttl_demo MATERIALIZE TTL;                         -- 让新规则对历史数据生效
```

---

## 十一、多磁盘 / 多卷 / S3：数据放哪

三个术语，别混：

| 术语 | 含义 |
| --- | --- |
| **disk** | 一块存储介质（本地目录、S3、HDFS、加密盘…） |
| **volume** | 一组 disk 的集合（同卷内可像 JBOD 一样铺开） |
| **storage_policy** | 一组 volume 的有序集合，决定「先写哪、满了往哪搬」 |

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `max_data_part_size_bytes` | 视配置 | 该卷上单个 part 的体积上限；预估合并后会超过它，就直接写到下一个卷 |
| `move_factor` | `0.1` | 当前卷可用空间比例低于它时，自动往下一卷搬数据（按 part 从大到小挑） |
| `volume_priority` | 按声明顺序 | 数字越小优先级越高，必须是 1..N 连续不跳号 |

选卷规则：按优先级找第一个同时满足「剩余空间 > 当前 part 大小」且「允许的最大 part 大小 > 当前 part 大小」的卷。

**part 是可移动的最小单位**——这就是为什么冷热分层是「按 part 搬」，不是按行搬。

---

## 十二、虚拟列与列统计

### 12.1 虚拟列（不占存储，查询时算出来）

| 虚拟列 | 含义 |
| --- | --- |
| `_part` | part 名，`WHERE _part = '202601_1_9_2'` 可精确只读一个 part |
| `_partition_id` | 分区名 |
| `_partition_value` | 分区表达式的值（元组） |
| `_part_offset` | 行在 part 内的行号（投影索引就靠它） |
| `_part_index` / `_part_starting_offset` | part 在结果中的序号 / 起始累计行号 |
| `_disk_name` | 数据所在磁盘名（排查分层存储很有用） |
| `_sample_factor` | 采样因子 |

```sql
-- 排查「某个月的数据到底在哪个 part / 哪块盘」
SELECT _part, _partition_id, _disk_name, count()
FROM demo.events GROUP BY _part, _partition_id, _disk_name;
```

### 12.2 列统计（给优化器估算用）

```sql
CREATE TABLE demo.stat_demo
(
    a UInt64 STATISTICS(minmax, tdigest, uniq),   -- 三种统计一起建
    b String
) ENGINE = MergeTree ORDER BY a;
```

| 类型 | 存什么 | 用途 |
| --- | --- | --- |
| `minmax` | 列的最小/最大值 | 估算范围过滤的选择性；**目前只有它支持 part 剪枝** |
| `tdigest` | TDigest sketch | 近似分位数（P90 等） |
| `uniq` | HyperLogLog sketch | 估算不同值个数 |

开关：`use_statistics = 1` 才用于 `PREWHERE` 优化；`use_statistics_for_part_pruning` 开启后用于跳过整个 part。

---

## 十三、复制版是怎么回事（一句话版）

`ReplicatedMergeTree('/clickhouse/tables/{shard}/events', '{replica}')`：第一个参数是 Keeper 里的表路径，第二个是本副本名。

- 写入先记 **Keeper 日志**，各副本按日志各自落 part 或从别的副本 **fetch**；
- 相同数据块按 block id **去重**，所以重试插入不会产生重复；
- 大合并可以改为「从别的副本拉已合并好的 part」，由 `prefer_fetch_merged_part_size_threshold`（默认 `10737418240`，10 GB）等设置控制。

复制的完整机制在 `replication` 页，本仓库尚未整页整理，需要时再补。

---

## 全页速查表

### 语句

| 语句 | 作用 |
| --- | --- |
| `CREATE TABLE ... ENGINE = MergeTree ORDER BY ...` | 建表；ORDER BY 必填 |
| `SELECT ... FROM system.parts WHERE active` | 看 part / 分区 / marks |
| `SELECT ... FROM system.parts_columns` | 看每列体积 |
| `EXPLAIN PLAN indexes = 1 SELECT ...` | 看索引裁剪效果 |
| `OPTIMIZE TABLE t [PARTITION p] FINAL` | 手动合并 |
| `ALTER TABLE t ADD/DROP INDEX i` + `MATERIALIZE INDEX i` | 跳数索引增删与生效 |
| `ALTER TABLE t ADD/DROP PROJECTION p` + `MATERIALIZE PROJECTION p` | 投影增删与生效 |
| `ALTER TABLE t MODIFY TTL ...` + `MATERIALIZE TTL` | 改保留期并生效 |

### 设置（默认值以官方 MergeTree 设置页为准）

| 设置 | 默认 | 一句话 |
| --- | --- | --- |
| `index_granularity` | 8192 | 一个 granule 最多多少行 |
| `index_granularity_bytes` | 10485760 | 一个 granule 的字节上限（自适应粒度） |
| `min_bytes_for_wide_part` | 10485760 | 超过它用 Wide 布局 |
| `min_rows_for_wide_part` | 0 | 行数阈值，同上 |
| `parts_to_delay_insert` | 1000 | 单分区 part 超它 → 放慢写入 |
| `parts_to_throw_insert` | 3000 | 超它 → 报 252 |
| `max_parts_in_total` | 100000 | 全表 part 上限 |
| `old_parts_lifetime` | 480 | 旧 part 延迟删除秒数 |
| `merge_max_block_size` | 8192 | 合并块行数 |
| `max_parts_to_merge_at_once` | 100 | 单次合并 part 数上限 |
| `enable_vertical_merge_algorithm` | 1 | 允许垂直合并 |
| `merge_with_ttl_timeout` | 14400 | TTL 合并最小间隔（秒） |
| `ttl_only_drop_parts` | 0 | 1 = 整 part 过期直接删 |
| `move_factor` | 0.1 | 触发往下一卷搬数据的空间比例 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 主键写了却不唯一 | MergeTree 主键不是唯一约束 | 要唯一用 `ReplacingMergeTree` + `FINAL`，见 02 篇 |
| `PRIMARY KEY` 与 `ORDER BY` 不匹配报错 | 主键必须是排序键前缀 | 调整顺序，让主键是排序键的开头几列 |
| 只按日期过滤仍然很慢 | 日期不是主键前缀；月分区 part 内含整月 | 把高频过滤列放到 `ORDER BY` 前部 |
| `Too many parts (N)`（252） | 写入太碎 + 合并吞吐不足 | 攒批写；查 `system.parts` / `system.mutations`，详见 10 篇 |
| 加了跳数索引没变快 | 每个索引块都命中，或条件没走索引表达式 | `EXPLAIN PLAN indexes = 1` 看 Skip 过滤量；调小 GRANULARITY |
| `ADD INDEX` 后历史数据没效果 | ADD 只改元数据 | 补 `MATERIALIZE INDEX` |
| TTL 改了但老数据不删 | 规则只对新合并生效 | `MATERIALIZE TTL`；或设 `ttl_only_drop_parts=1` 配合分区 |
| `OPTIMIZE FINAL` 把磁盘打满 | 合并需要额外空间写新 part | 改成按分区 `OPTIMIZE ... PARTITION p FINAL` |
| 带 `FINAL` 的查询用不上投影 | 官方限制：FINAL 不支持投影 | 去掉 FINAL 或改用预聚合表 |
| part 目录手工改完服务器不认 | 运行中不允许手改 part 集合 | 用 `DETACH/ATTACH`；复制表任何情况下都不能手改 |

## 动手顺序

1. 建一张 `ORDER BY (CounterID, EventDate)` 的表，插 100 万行，查 `system.parts` 的 `rows` 与 `marks`，验证 `marks ≈ rows/8192`。
2. 分别用「命中主键前缀」和「只给日期」两种 WHERE 跑 `EXPLAIN PLAN indexes = 1`，对比被跳过的 granule 数。
3. 把 `index_granularity` 改成 1024 重建一张表，观察 marks 变多、索引内存变大。
4. 加一个 `bloom_filter` 跳数索引，`MATERIALIZE` 前后各跑一次 EXPLAIN，看 Skip 索引的过滤量。
5. 每秒插 1 行跑几分钟，看 part 数上涨，再 `OPTIMIZE ... PARTITION p FINAL` 观察合并后 part 数骤降、旧 part 变 inactive。

## 来源

- MergeTree 表引擎（本页原文）：<https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/mergetree>
- MergeTree 设置默认值：<https://clickhouse.com/docs/zh/operations/settings/merge-tree-settings>
- 自定义分区键：<https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/custom-partitioning-key>
- EXPLAIN（`indexes=1` 及 v25.9 的注意事项）：<https://clickhouse.com/docs/zh/sql-reference/statements/explain>
- 源码核对（master 分支，2026-12）：`src/Storages/MergeTree/`（`MergeTreeData.cpp`、`MergeTreeDataPartWide.cpp`、`MergeTreeDataPartCompact.cpp`、`MergeTreeIndexGranularityInfo.cpp`、`Compaction/MergeSelectors/`）
