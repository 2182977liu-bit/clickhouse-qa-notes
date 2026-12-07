# 12 · MergeTree 原理解析（整页）

> 对应文档页面：**表引擎 → MergeTree 家族 → MergeTree**（`engines/table-engines/mergetree-family/mergetree`）。
> 这一篇按「创建方式 → 存储结构 → 数据分区 → 一级索引 → 数据标记 → 索引查询 → 二级索引 → 合并」的顺序，把 MergeTree 从建表到落盘到查询完整走一遍。
> 配套阅读：引擎选型与 ReplacingMergeTree 对比见 [02 篇](02-table-engines-mergetree.md)；报错追因见 [10 篇](10-classic-errors.md)；对应源码目录见 [11 篇](11-source-tree.md)。

## 这一页在讲什么

| 主题 | 本篇章节 |
| --- | --- |
| 创建方式（建表语法、子句、旧版写法、克隆表） | 二 |
| 存储结构（目录树、Wide/Compact、part 文件清单、压缩块） | 三 |
| 数据分区：分区规则、分区 ID 生成、目录命名、目录合并过程 | 四 |
| 一级索引 = 稀疏索引、索引粒度、索引数据生成规则 | 五 |
| 数据标记 marks（`.mrk2` 三字段、与压缩块的关系） | 六 |
| 索引的查询过程（MarkRange、五级漏斗、EXPLAIN 验证） | 七 |
| 主键与排序键怎么选 | 八 |
| 二级索引 = 数据跳过索引及其类型 | 九 |
| 后台合并（选择器、设置、垂直合并） | 十 |
| 投影 / TTL / 多卷存储 / 虚拟列与列统计 / 复制版 | 十一 ~ 十五 |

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

## 二、创建方式

### 2.1 标准建表语法（每个零件都注释）

```sql
CREATE TABLE IF NOT EXISTS demo.events
(
    EventDate  Date,                     -- Date：只到天，2 字节
    CounterID  UInt32,                   -- UInt32：无符号 32 位整数
    UserID     UInt64,
    URL        String CODEC(ZSTD(3)),    -- CODEC：这一列的压缩算法，ZSTD 级别 3（1~22，越大越慢越小）
    INDEX idx_url URL TYPE bloom_filter(0.01) GRANULARITY 4,          -- 二级索引（跳数索引），见第九节
    PROJECTION p_counter (SELECT CounterID, count() GROUP BY CounterID) -- 投影，见第十一节
)
ENGINE = MergeTree()                     -- 引擎名；MergeTree 本身没有参数（家族其他引擎才有）
PARTITION BY toYYYYMM(EventDate)         -- 分区键表达式；可省略，省略即单分区（分区 ID 为 all）
ORDER BY (CounterID, EventDate, intHash32(UserID))  -- 排序键；必填。决定块内顺序 + 稀疏索引
PRIMARY KEY (CounterID, EventDate)       -- 主键；可省略。省略时 = 排序键；写了必须是排序键的前缀
SAMPLE BY intHash32(UserID)              -- 采样表达式；可省略。必须出现在主键里，且结果为无符号整数
TTL EventDate + INTERVAL 6 MONTH DELETE  -- 过期规则；可省略。默认动作就是 DELETE
SETTINGS index_granularity = 8192;       -- 表级设置；可省略，用默认值
```

### 2.2 子句速查：必填？约束？

| 子句 | 是什么 | 必填？ | 关键约束 |
| --- | --- | --- | --- |
| `ENGINE = MergeTree()` | 引擎与参数 | ✅ | MergeTree 无参数；`ReplacingMergeTree(ver)` 才有 |
| `ORDER BY` | 排序键（列或表达式的元组） | ✅ | 不需要排序写 `ORDER BY tuple()`；开 `create_table_empty_primary_key_by_default` 会隐式加 `ORDER BY ()` |
| `PARTITION BY` | 分区规则 | ❌ | 官方建议：**多数场景不需要**；要分也按月足够；不要按客户 ID 分区 |
| `PRIMARY KEY` | 一级索引的键 | ❌ | 必须是 `ORDER BY` 元组的**前缀**；不保证唯一 |
| `SAMPLE BY` | 采样键 | ❌ | 必须包含在主键中；结果必须是无符号整数 |
| `TTL` | 生命周期规则 | ❌ | 表达式结果必须是 Date/DateTime 系；`DELETE` 规则最多一条 |
| `SETTINGS` | 表级 MergeTree 设置 | ❌ | 只影响这张表 |
| `INDEX` / `PROJECTION` | 二级索引 / 投影 | ❌ | 写在列定义区域里 |

### 2.3 旧版参数式写法（已弃用，只用于读懂老代码）

```sql
-- 官方明确标注「已弃用的建表方法」，新项目不要用
CREATE TABLE t
(
    EventDate Date,
    UserID UInt64,
    CounterID UInt32
) ENGINE = MergeTree(EventDate, intHash32(UserID), (CounterID, EventDate, intHash32(UserID)), 8192);
--                   ↑第1个     ↑第2个（可选）      ↑第3个                                    ↑第4个
```

| 位置 | 参数 | 含义 |
| --- | --- | --- |
| 1 | `date-column` | Date 类型列名，**按它自动按月分区**，分区名 `YYYYMM` |
| 2 | `sampling_expression` | 采样表达式，可省略 |
| 3 | `(primary, key)` | 主键元组 |
| 4 | `index_granularity` | 索引粒度，两个 mark 之间的行数，通常 8192 |

对照现代写法：第 1 个参数 ≈ `PARTITION BY toYYYYMM(...)`，第 3 个 ≈ `ORDER BY`/`PRIMARY KEY`，第 4 个 ≈ `SETTINGS index_granularity`。**新写法把这些拆成独立子句，所以更灵活。**

### 2.4 从已有表创建（三种）

```sql
-- ① 只复制结构（列、引擎、排序键等），不复制数据
CREATE TABLE demo.events_copy AS demo.events;

-- ② 复制结构 + 数据
CREATE TABLE demo.events_clone CLONE AS demo.events;

-- ③ 用查询结果建表并灌数（列类型由 SELECT 推导）
CREATE TABLE demo.events_2026 ENGINE = MergeTree ORDER BY (CounterID, EventDate)
AS SELECT * FROM demo.events WHERE EventDate >= '2026-01-01';
```

复制表时也可以追加 `ENGINE = engine` 覆盖引擎；集群环境记得加 `ON CLUSTER`（见 [07 篇](07-distributed-ddl.md)）。

---

## 三、存储结构

### 3.1 五层结构

```
表目录  /var/lib/clickhouse/data/demo/events/
├── 202601_1_1_0/          ← part（一次 INSERT 落一个，写完不可变）
│   ├── primary.idx        ← 一级索引（稀疏）
│   ├── CounterID.bin      ← 列数据（压缩块序列）
│   ├── CounterID.cmrk2    ← 数据标记
│   └── ...
├── 202601_2_2_0/
├── 202601_1_2_1/          ← 合并产物：把上面两个合成了一个
└── detached/              ← DETACH 下来的、或损坏的 part
```

层次关系：**表 → 分区（逻辑归组，体现在目录名前缀）→ part（物理目录）→ granule（读取单位）→ 列的压缩块**。

注意一个反直觉的点：**分区不是独立的物理目录层**，它体现在 part 目录名的前缀上；同一分区的 part 平铺在表目录下。

### 3.2 Wide 与 Compact 两种 part 布局

| 布局 | 文件组织 | 适合 | 控制设置（默认值） |
| --- | --- | --- | --- |
| `Wide` | **每列一个** `.bin` + 一个标记文件 | 大 part：只读需要的列，IO 最省 | `min_bytes_for_wide_part = 10485760`（10 MB） |
| `Compact` | **所有列挤在一个** `data.bin` + 一个标记文件 | 小 part、高频小批量写：文件数少、开销低 | `min_rows_for_wide_part = 0` |

判定逻辑：part 的字节数或行数**小于**对应阈值 → Compact；否则 Wide；两个阈值都没配 → Wide。

### 3.3 一个 Wide part 里的文件都是干什么的

| 文件 | 作用 |
| --- | --- |
| `primary.idx` | **一级索引**：每个 granule 首行的主键值 |
| `<列名>.bin` | 该列的数据，由一串**压缩块**组成 |
| `<列名>.mrk2` / `.cmrk2` | 该列的**数据标记**：granule → 压缩块内位置的坐标 |
| `minmax_<分区列>.idx` | 分区键列的最小/最大值，用于 **part 级裁剪** |
| `partition.dat` | 本 part 的分区表达式值 |
| `count.txt` | 本 part 行数 |
| `columns.txt` | 列名与类型清单 |
| `checksums.txt` | 所有文件的大小与校验和（损坏检测靠它） |
| `default_compression_codec.txt` | 默认压缩编解码 |
| `serialization.json` | 各列序列化方式（如稀疏序列化） |
| `ttl.txt` | 本 part 的 TTL 信息 |
| `skp_idx_<索引名>.idx` / `.mrk3` | 二级索引（跳数索引）的数据与标记 |

标记文件后缀规则：未压缩 `.mrk*`、压缩 `.cmrk*`；后面的数字表示「自适应粒度 / 压缩 / 子流」的组合（常见 `.mrk2`、`.cmrk2`）。

### 3.4 `.bin` 里面：压缩块的二进制布局

列文件不是一个整体压缩流，而是**一个个独立的压缩块**拼起来的。每块结构（源码 `CompressionInfo.h`）：

```
┌────────────────────┬──────────┬──────────────────┬────────────────────┬──────────────┐
│ 16 字节 CityHash128 │ 1 字节   │ 4 字节            │ 4 字节              │ 压缩载荷      │
│ 校验和（其余字节）   │ 压缩方法 │ 压缩后大小(含头9B) │ 压缩前(原始)大小     │              │
└────────────────────┴──────────┴──────────────────┴────────────────────┴──────────────┘
```

- 压缩方法字节：`0x82` = LZ4 / LZ4HC，`0x90` = ZSTD，`0x02` = 不压缩；
- 「压缩后大小」**包含 9 字节头部**（1 + 4 + 4），不含前面 16 字节校验和；
- 所有整数都是**小端**；
- 块大小由两个设置控制：

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| `min_compress_block_size` | `65536`（64 KB） | 写下一条 mark 时，若当前未压缩块已达这个大小，就把它压缩落盘 |
| `max_compress_block_size` | `1048576`（1 MB） | 未压缩块的上限，到了必须先压缩 |

**这就是为什么 marks 需要两个偏移**：先定位到哪个压缩块（块粒度），再定位到解压后的第几个字节（块内粒度）。

### 3.5 观察命令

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
ls -l /var/lib/clickhouse/data/demo/events/     # 每个子目录就是一个 part
```

---

## 四、数据分区

### 4.1 分区规则

- 分区由 **`PARTITION BY expr`** 指定，表达式可以是列、列的函数、或元组；
- **可以省略**：省略后整表只有一个分区，ID 固定为 `all`；
- 官方建议：多数场景不需要分区；需要时**按月足够**（`toYYYYMM(date_col)`）；日志类可按天，但要评估分区数量；
- **不要按客户 ID / 用户名分区**——那会产生成千上万个分区，应该把这类列放到 `ORDER BY` 的第一列；
- 分区**不会**像 `ORDER BY` 那样加速查询，它的价值是「整块跳过」和「整块运维」。

```sql
PARTITION BY tuple()                             -- 单分区，ID = all
PARTITION BY toYYYYMM(EventDate)                 -- 按月 → 202601
PARTITION BY toYYYYMMDD(EventDate)               -- 按天 → 20260117
PARTITION BY toMonday(EventDate)                 -- 按周 → 当周周一
PARTITION BY (toYYYYMM(EventDate), EventType)    -- 组合分区
PARTITION BY sipHash64(UserID) % 16              -- 哈希取模，16 个均匀分区
```

### 4.2 分区 ID 的生成规则（源码 `MergeTreePartition::getID`）

分区 ID 就是 part 目录名的第一段，规则很明确：

| 情况 | 生成的 ID | 例子 |
| --- | --- | --- |
| 没有分区键 | 固定字符串 `all` | `all_1_1_0` |
| 分区键**全部是整型**（UInt64 / Int64 / IPv4） | **人类可读**的数值字符串 | `toYYYYMM(d)` → `202601` |
| 分区键是 `Date` 类型 | 转成 `YYYYMMDD` 数字 | `PARTITION BY EventDate` → `20260117` |
| 分区键是 `DateTime` | **保留原始数值**，不转日期串（避免 ID 依赖时区） | `1767225600` |
| 多列元组且全整型 | 各列 ID 用 `-` 连接 | `202601-3` |
| 含非整型（String、Float 等） | 整个分区值做 **SipHash128**，取十六进制串 | `a1b2c3d4e5f6...` |
| Nullable 列里出现 NULL | 也走哈希分支（不算「全整型」） | 同上 |

两条实用推论：

1. 想让分区名可读、方便 `DROP PARTITION 202601`，就用**整型/日期表达式**做分区键；
2. 用字符串分区（如 `PARTITION BY EventType`）时目录名是一串哈希，得先查 `system.parts` 才知道哪个分区对应哪个值。

```sql
-- 查「分区 ID ↔ 分区值」的对应关系
SELECT DISTINCT partition, _partition_value FROM demo.events;
-- 或
SELECT partition, partition_id, min_time, max_time, rows
FROM system.parts WHERE table = 'events' AND active;
```

### 4.3 分区目录的命名规则

```
202601_1_9_2_11
└─┬──┘ │ │ │ └┬┘
  │    │ │ │  └── ⑤ Mutation 版本号（做过 ALTER UPDATE/DELETE 才有，否则这一段不出现）
  │    │ │ └───── ④ Level：合并层级，每合并一次 +1
  │    │ └─────── ③ MaxBlockNum：本 part 覆盖的最大数据块编号
  │    └───────── ② MinBlockNum：本 part 覆盖的最小数据块编号
  └────────────── ① PartitionID：分区 ID（见 4.2）
```

| 段 | 含义 | 怎么变 |
| --- | --- | --- |
| PartitionID | 分区标识 | 由分区表达式决定，不变 |
| MinBlockNum | 最小块号 | 每次 INSERT 分配一个自增块号；合并后取参与者的**最小值** |
| MaxBlockNum | 最大块号 | 合并后取参与者的**最大值** |
| Level | 合并层级 | 新写入的 part 为 `0`；合并后 = 参与者最大 level **+1** |
| Mutation | 变更版本 | `ALTER ... UPDATE/DELETE` 后带上对应版本号 |

所以看到 `202601_1_9_2` 就知道：这是 202601 分区里，由块号 1~9 的数据、经过 2 层合并得到的 part。

### 4.4 分区目录的合并过程

**触发**：新 part 写入后，后台合并线程在大约 10~15 分钟内会挑同分区的 part 合并（也可 `OPTIMIZE` 手动触发）。

**命名变化**（源码 `FutureMergedMutatedPart`：min 取最小、max 取最大、level 取最大 +1）：

```
初始（三次 INSERT，各落一个 part）：
  202601_1_1_0    202601_2_2_0    202601_3_3_0

第一轮合并前两个：
  202601_1_2_1  ← min=1, max=2, level=max(0,0)+1=1
  202601_3_3_0  ← 未参与，保持原样

第二轮把它和第三个合并：
  202601_1_3_2  ← min=1, max=3, level=max(1,0)+1=2
```

**完整过程六步**：

1. 选择器在**同一分区内**挑一批 part（跨分区永不合并）；
2. 读取这些 part，按主键做**归并排序**（Replacing/Summing 等家族引擎在这一步附加去重/聚合逻辑）；
3. 写出一个**新 part 目录**，名字按上面规则生成；
4. 原子切换：新 part 置为 `active=1`，参与合并的旧 part 置为 `active=0`（inactive）；
5. 旧 part 不立即删除，保留 `old_parts_lifetime`（默认 **480 秒**）给正在执行的查询兜底；
6. 到期后清理线程删除旧目录（文档经验值：合并后约 10 分钟内清掉）。

```sql
-- 亲眼看到「合并前 / 合并后」：active=0 的就是等待清理的旧 part
SELECT name, active, rows, level FROM system.parts WHERE table = 'events' ORDER BY name;

-- 手动触发（重操作，建议限定分区）
OPTIMIZE TABLE demo.events PARTITION 202601 FINAL;
```

**三个必须记住的边界**：

- 合并**只在同分区内**发生 → 这也是 ReplacingMergeTree 跨分区不去重的根源；
- 合并**需要额外磁盘空间**（先写新再删旧），磁盘满会导致合并失败、part 堆积；
- 合并**不保证**同主键的行一定落在同一个 part 里。

### 4.5 分区裁剪靠什么

- `partition.dat` + `minmax_<分区列>.idx`：让 ClickHouse 在**不读数据**的情况下判断整个 part 能否跳过；
- `WHERE` 里带分区键列（或其确定性函数）的比较/`IN` 条件，就能触发裁剪；
- 只给非分区键条件时，这一层完全帮不上忙。

### 4.6 分区硬约束与运维命令

| 约束 | 说明 |
| --- | --- |
| 分区总数别超过约 1000 | 文件数与句柄过多会拖垮 SELECT（官方明确警告） |
| 浮点不能直接做分区键 | 需 `allow_floating_point_partition_key = 1`，一般不建议 |
| 单次 INSERT 跨分区数有上限 | `max_partitions_per_insert_block` 默认 100 |
| 单分区 part 数阈值 | `parts_to_delay_insert=1000` 放慢写入，`parts_to_throw_insert=3000` 抛 252 |

```sql
ALTER TABLE demo.events DROP PARTITION 202601;               -- 整分区删除，秒级，不可回滚
ALTER TABLE demo.events DETACH PARTITION 202601;             -- 摘下到 detached/，可再 ATTACH
ALTER TABLE demo.events ATTACH PARTITION 202601;             -- 装回来
ALTER TABLE demo.events REPLACE PARTITION 202601 FROM stg;   -- 用另一表的同名分区整块替换
ALTER TABLE demo.events FREEZE PARTITION 202601;             -- 硬链接方式做本地备份
```

---

## 五、一级索引：稀疏索引与索引粒度

### 5.1 一级索引就是 `primary.idx`

MergeTree 的**一级索引 = 主键索引 = 稀疏索引**，物理上就是 part 里的 `primary.idx`。它和 MySQL 的稠密索引根本不同：

| | 稠密索引 | 稀疏索引（MergeTree） |
| --- | --- | --- |
| 索引条目 | 每行一条 | **每 granule 一条**（默认每 8192 行） |
| 定位精度 | 直接定位到行 | 定位到一个 granule，再在里面顺序找 |
| 体积 | 大，常需磁盘 IO | 小，**可常驻内存** |
| 前提 | 无 | **数据必须按索引键有序** |

### 5.2 索引粒度（granularity）

granule 是 ClickHouse 读取数据的**最小单位**，由两个设置共同决定：

| 设置 | 默认 | 含义 |
| --- | --- | --- |
| `index_granularity` | `8192` | 一个 granule 最多多少**行** |
| `index_granularity_bytes` | `10485760`（10 MB） | 一个 granule 的**字节上限**，即「自适应粒度」 |

- 固定粒度时代：每 8192 行一个 mark，行宽大时一个 granule 可能很大；
- 自适应粒度（现在的默认）：行数与字节数**谁先到上限就切**，所以实际行数落在 `[1, 8192]`；
- 单行本身就超过字节上限时，granule 就等于这一行（允许超限）。

### 5.3 索引数据的生成规则

写入一个 part 时：

1. 数据先按 `ORDER BY` **排序**；
2. 每凑满一个 granule，就取**这个 granule 第一行**的**主键列**值；
3. 把这些值依次追加写入 `primary.idx`；
4. 同时为**每一列**（不只是主键列）写一条 mark，记录该 granule 在列文件里的位置。

三条要点：

- **索引里只有主键列**，不是排序键全部列——当 `PRIMARY KEY` 是 `ORDER BY` 的前缀时，索引只存前缀那几列，所以索引更小；
- **取的是「首行」而不是「最大/最小值」**，因为数据已排序，首行就是该 granule 的下界；
- 索引与 marks **一一对应**：`primary.idx` 的第 N 条，对应各列 marks 的第 N 条。

### 5.4 体积估算与验证

```sql
-- marks ≈ ceil(rows / 8192)；对比就能反推实际粒度是否被字节上限压小
SELECT name, rows, marks, ceil(rows / 8192) AS expected_marks
FROM system.parts WHERE table = 'events' AND active;

-- 主键索引占了多少内存（稀疏索引小到能常驻的直接证据）
SELECT table, sum(primary_key_bytes_in_memory) AS pk_bytes, sum(marks) AS marks
FROM system.parts WHERE active GROUP BY table;
```

直觉数字：1 亿行 ÷ 8192 ≈ **1.2 万个 mark**；主键两三列时索引只有几百 KB。

---

## 六、数据存储的标记（marks）

### 6.1 一条 mark 存三个数

标记文件（`.mrk2` / `.cmrk2`）里，每条 mark 是：

| 字段 | 含义 | 为什么需要 |
| --- | --- | --- |
| `offset_in_compressed_file` | 该 granule 起始位置在 `.bin` 里的**压缩块偏移** | 先跳到正确的压缩块 |
| `offset_in_decompressed_block` | 解压后**块内字节偏移** | 一个压缩块里可能有多个 granule |
| `index_granularity_rows` | 该 granule 的**行数** | 自适应粒度下行数不固定，必须记下来 |

（固定粒度、非自适应的老格式只有前两个字段。）

### 6.2 granule、压缩块、mark 三者的关系

```
列文件 CounterID.bin：
[压缩块 A][压缩块 B][压缩块 C]...
    │
    └── 解压后： |granule 0|granule 1|granule 2|...
                   ↑mark0    ↑mark1    ↑mark2
```

- **一个压缩块通常包含多个 granule**（压缩块默认上限 1 MB，granule 默认 8192 行）；
- 所以 mark 必须同时记「块偏移 + 块内偏移」；
- `min_compress_block_size = 65536` 的作用就是：写下一条 mark 时，如果当前块已经攒够 64 KB，就先压缩落盘——**让压缩块边界尽量对齐 mark 边界**，减少「为了读一个 granule 而解压一大块」的浪费；
- 反过来，一个特别大的 granule 也可能跨多个压缩块。

### 6.3 每列都有 marks

即使某列不在主键里，它也有自己的 `.bin` + marks，且**标记数量与 `primary.idx` 完全一致**。这正是列式存储能「只读需要的列」的基础：先用主键索引选出 mark 区间，再只拿这几列的 marks 去读对应压缩块。

Compact 布局下所有列共用一个 `data.bin` 和一份 marks，mark 里额外区分列的位置。

---

## 七、索引的查询过程

### 7.1 三步走

```
① 条件 → mark 区间
   把 WHERE 里作用于主键列的条件，拿到常驻内存的 primary.idx 上做区间定位，
   得到一组 MarkRange（左闭右开的 mark 编号区间，如 [0,3)、[6,8)）

② mark 区间 → 物理位置
   对每个需要的列，用它的 marks 把 mark 编号翻译成（压缩块偏移，块内偏移，行数）

③ 物理位置 → 数据
   只解压这些压缩块，只读这些列，得到候选行；再在 granule 内做精确过滤
```

因为索引稀疏，**读回来的是「可能包含目标」的 granule**，不是精确行；官方给的量化代价是：读一个主键区间时，每个数据块最多多读 `index_granularity * 2` 行。

### 7.2 官方那组例子（主键 `(CounterID, Date)`）

| WHERE 条件 | 实际读取的 mark 区间 | 说明 |
| --- | --- | --- |
| `CounterID IN ('a','h')` | `[0,3)` 和 `[6,8)` | 命中主键首列，跳过大量区间 |
| `CounterID IN ('a','h') AND Date = 3` | `[1,3)` 和 `[7,8)` | 两列都用上，区间更窄 |
| `Date = 3` | `[1,10]` | **没命中主键前缀**，几乎全扫 |

结论：**条件命中主键前缀，一级索引才有用**。

### 7.3 完整的五级漏斗

```
① 分区裁剪      PARTITION BY + partition.dat / minmax → 跳过整个分区
② part 裁剪     minmax_<分区列>.idx、列统计 → 跳过整个 part
③ 一级索引      primary.idx → 选出 MarkRange
④ 二级索引      跳数索引 → 再筛掉一批 granule
⑤ PREWHERE      先只读过滤列，命中的行再读其余列
```

按月分区还有个坑：一个 part 里可能含整月数据，块内按主键排序（首列不一定是日期）。**只给日期条件、不带主键前缀**时，为取某一天会读进远超需要的行。

### 7.4 怎么验证索引真的用上了

```sql
-- indexes=1：打印用到的索引类型、过滤掉的 part 数与 granule 数
EXPLAIN PLAN indexes = 1
SELECT count() FROM demo.events WHERE CounterID = 34 AND EventDate = '2026-01-17';

-- v25.9 起需同时关掉这两个设置，indexes 输出才有意义（官方文档明确要求）
EXPLAIN PLAN indexes = 1
SELECT count() FROM demo.events WHERE CounterID = 34
SETTINGS use_query_condition_cache = 0, use_skip_indexes_on_data_read = 0;
```

输出的 `Indexes` 里，`Type` 可能是 `Partition Min-Max`、`Partition`、`Statistics`、`PrimaryKey`、`Skip`——正好对应上面的漏斗层级。

```sql
SET force_primary_key = 1;      -- 默认 0；设 1 后主键索引没用上就直接报错
SET force_index_by_date = 1;    -- 默认 0；设 1 后分区索引没用上就报错
```

---

## 八、主键与排序键怎么选

### 8.1 三条铁律

1. **主键不唯一**。同一个主键值可以有任意多行，MergeTree 不去重、不约束。
2. **不写 `PRIMARY KEY` 时，主键 = 排序键**。绝大多数表不需要单独写主键。
3. **写了 `PRIMARY KEY`，它必须是 `ORDER BY` 元组的前缀**。`ORDER BY (a,b,c)` 配 `PRIMARY KEY (a,b)` 合法，配 `(b,c)` 不合法。

### 8.2 主键里加一列，什么时候有收益

主键 `(a, b)` 再加 `c`，满足任一条才值得：

- 查询里经常带 `c` 的条件；
- 存在「`(a,b)` 相同、长度是好几个 granule」的长数据段——加 `c` 能跳过一大段；
- 想提升压缩率：数据按主键排序，相邻值越相似，压缩越好。

反过来，主键太长会**拖慢插入、增加内存**，但对 SELECT 本身没有额外损耗。

### 8.3 什么时候故意让主键 ≠ 排序键

`SummingMergeTree` / `AggregatingMergeTree` 里，排序键要包含所有维度（决定「哪些行算同一组」），会很长且经常变。这时：

- `PRIMARY KEY` 只留少数几列 → 索引小、范围扫描快；
- 其余维度留在 `ORDER BY` 里 → 合并聚合仍然正确。

好处是**改排序键很轻**：新增列同时加进表和排序键时，旧数据不用重写（旧键是新键的前缀，新列旧数据为空，逻辑上仍有序）。

### 8.4 表达式也能进主键

- **确定性表达式**（同样输入必得同样输出）：`length()`、`toDate()`、`lower()`、`cityHash64()`、`toUUID()`。ClickHouse 会先把常量算一次，再拿结果去索引上收窄范围——所以主键存哈希值也能让原列的 `=`/`IN`/`has` 用上索引。
- **反例**：`now()`、`rand()` 不确定，不能这么用。
- **部分单调**：一个月内的日期单调，跨月不单调。查询范围与两个 mark 都落在同月时，索引依然可用。
- `Nullable` 列能进主键，但**强烈不建议**。

---

## 九、二级索引：数据跳过索引

一级索引管「顺序」，二级索引管「这一大块里有没有我要的值」。它是**granule 级别的粗筛**，不能定位到行。

### 9.1 语法与 GRANULARITY 的真实含义

```sql
INDEX index_name expr TYPE type(...) [GRANULARITY granularity_value]
```

| 零件 | 含义 | 默认 / 约束 |
| --- | --- | --- |
| `index_name` | 索引名 | 自定义，`ALTER` 时要用 |
| `expr` | 被索引的表达式 | 列、列运算、`mapKeys()`、`JSONAllPaths()`、元组元素等 |
| `TYPE type(...)` | 索引类型与参数 | 见 9.2 |
| `GRANULARITY n` | **每 n 个 granule 聚成一个索引块** | 省略则为 `1`；`n=3` 且粒度 8192 → 每 **24576 行**一个索引块 |

注意区分两个「粒度」：`index_granularity` 是**一级索引**的 granule 行数；`GRANULARITY` 是**二级索引**把多少个 granule 打包成一块。

### 9.2 跳数索引的类型

| 类型 | 参数 | 存什么 | 适合 |
| --- | --- | --- | --- |
| `minmax` | 无 | 每块的最小/最大值（元组则逐元素） | 范围过滤、与写入顺序相关的列 |
| `set(max_rows)` | `max_rows`，`0` = 存全部唯一值 | 每块最多 N 个唯一值 | 低基数列的等值 / `IN` |
| `bloom_filter([fp])` | `fp` 默认 `0.025`，取值 0~1 | 每块一个布隆过滤器 | 高基数列等值查询；fp 越小越准、索引越大 |
| `text` | 见文档 | 全文索引 | 文本搜索 |
| `vector_similarity` | 见文档 | 向量近似索引 | 向量检索 |
| `ngrambf_v1` | — | n-gram 布隆过滤器 | **已弃用**，新表别用 |
| `tokenbf_v1` | — | 分词布隆过滤器 | **已弃用**，新表别用 |

`bloom_filter` 支持 `(U)Int*`、`Float*`、`Enum`、`Date`、`DateTime`、`String`、`FixedString`、`Array`、`LowCardinality`、`Nullable`、`UUID`、`Map`。

### 9.3 建在表达式与复合列上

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

-- Map / JSON / Tuple / Nested 也能建
INDEX map_key_index   mapKeys(map_column)     TYPE bloom_filter    -- 针对 Map 的键
INDEX map_value_index mapValues(map_column)   TYPE bloom_filter    -- 针对 Map 的值
INDEX json_paths      JSONAllPaths(json_col)  TYPE bloom_filter    -- 针对 JSON 路径集合
INDEX tuple_1         tuple_column.1          TYPE bloom_filter    -- 元组第 1 个元素
INDEX nested_1        col.nested_col1         TYPE bloom_filter    -- Nested 子列
```

### 9.4 增删与生效

```sql
ALTER TABLE demo.idx_demo ADD INDEX idx4 s TYPE bloom_filter(0.01) GRANULARITY 4;  -- 只改元数据
ALTER TABLE demo.idx_demo MATERIALIZE INDEX idx4;   -- 后台重算历史 part 的索引（重操作）
ALTER TABLE demo.idx_demo DROP INDEX idx4;          -- 删索引
```

**什么时候白建**：目标值在每个索引块里都出现（随机分布的高基数列 + 大 GRANULARITY），过滤器永远命中，只增加写入与存储成本。判断方法就是 `EXPLAIN PLAN indexes = 1` 看 `Skip` 索引过滤掉了多少 granule。

---

## 十、后台合并：MergeTree 名字里的那个 Merge

命名与目录变化见 4.4，这里讲「谁来决定合哪些、合多大」。

### 10.1 选择器（源码 `Storages/MergeTree/Compaction/MergeSelectors/`）

| 选择器 | 干什么 |
| --- | --- |
| `SimpleMergeSelector` | 默认启发式：挑「大小相近、数量合适」的一批 part，让 part 数指数下降 |
| `TTLMergeSelector` | 为执行 TTL（删过期行、迁盘、重压缩）触发合并 |
| `AllMergeSelector` | 把分区内所有 part 合成一个（`OPTIMIZE ... FINAL` 走这条） |
| `TrivialMergeSelector` | 轻量场景的简单挑选 |
| `ManualMergeSelector` | 手动指定分区/part 的合并 |

### 10.2 合并相关设置（参数级）

| 设置 | 默认值 | 作用 |
| --- | --- | --- |
| `merge_max_block_size` | `8192` | 合并时每次处理的行数块大小 |
| `max_bytes_to_merge_at_max_space_in_pool` | `161061273600`（约 150 GB） | 线程池空闲时允许合并出的最大 part 体积 |
| `max_bytes_to_merge_at_min_space_in_pool` | `1048576`（1 MB） | 线程池最忙时允许的最大体积 |
| `max_parts_to_merge_at_once` | `100` | 一次最多合多少个 part（0 = 不限；不影响 `OPTIMIZE FINAL`） |
| `number_of_free_entries_in_pool_to_lower_max_size_of_merge` | `8` | 空闲线程少于它时主动降低合并体积上限 |
| `old_parts_lifetime` | `480`（秒） | 旧 part 延迟删除时间 |
| `min_age_to_force_merge_seconds` | `0`（关闭） | part 超过这个年龄就强制合并 |
| `parts_to_delay_insert` | `1000` | 单分区 active part 超它 → 放慢 INSERT |
| `parts_to_throw_insert` | `3000` | 超它 → 抛 `Too many parts`（252） |
| `max_parts_in_total` | `100000` | 全表 part 总数上限 |

### 10.3 垂直合并：宽表的优化

普通合并按行归并所有列；列很多时改成**先合主键列确定行顺序，再逐列搬运**，内存友好得多。

| 设置 | 默认值 | 含义 |
| --- | --- | --- |
| `enable_vertical_merge_algorithm` | `1` | 是否允许垂直合并 |
| `vertical_merge_algorithm_min_rows_to_activate` | `131072` | 行数达到才考虑 |
| `vertical_merge_algorithm_min_columns_to_activate` | `11` | 列数达到才考虑 |

```sql
OPTIMIZE TABLE demo.events FINAL;                    -- 全表合到最彻底：重操作
OPTIMIZE TABLE demo.events PARTITION 202601 FINAL;   -- 只处理这个分区，代价可控
```

---

## 十一、投影（Projection）：part 内部的另一份排序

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
- `force_optimize_projection` 可强制必须用上投影，便于验证；
- 轻量的**投影索引**只存行置换，不物化数据：

```sql
PROJECTION region_proj INDEX region TYPE basic     -- PROJECTION <名> INDEX <表达式> TYPE <类型>
```

内部相当于 `SELECT _part_offset ORDER BY region`，用来按 `region` 过滤时快速定位行。

---

## 十二、TTL：让数据自己过期、自己搬家

```sql
TTL expr
    [DELETE | RECOMPRESS codec_name | TO DISK 'xxx' | TO VOLUME 'xxx'] [, ...]
    [WHERE conditions]
    [GROUP BY key_expr [SET v1 = aggr_func(v1) [, ...]]]
```

| 规则 | 作用 | 约束 |
| --- | --- | --- |
| `DELETE` | 删过期行（**默认动作**） | 整表最多一条；可配 `WHERE` 只删部分 |
| `RECOMPRESS codec` | 用新编解码重压缩 | 需整个 part 全部过期 |
| `TO DISK 'x'` / `TO VOLUME 'y'` | 迁到指定磁盘/卷 | 同上，part 级操作 |
| `GROUP BY` | 把过期行聚合成汇总行 | 分组键必须是**主键前缀**；未 `SET` 的列取任意值（相当于 `any`） |

```sql
CREATE TABLE demo.ttl_demo (d DateTime, a Int32)
ENGINE = MergeTree
PARTITION BY toYYYYMM(d)
ORDER BY d
TTL d + INTERVAL 1 WEEK  TO VOLUME 'cold',             -- 一周后搬到冷卷
    d + INTERVAL 1 MONTH DELETE,                       -- 一个月后删
    d + INTERVAL 1 YEAR  RECOMPRESS CODEC(ZSTD(17));   -- 一年后重压缩
```

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| `merge_with_ttl_timeout` | `14400`（4 小时） | 两次「带删除 TTL 的合并」之间的最小间隔 |
| `ttl_only_drop_parts` | `0` | `1` = 整 part 都过期时直接删 part（**更省 IO**，按月分区 + 统一保留期时推荐） |
| `materialize_ttl_recalculate_only` | `0` | `MATERIALIZE TTL` 时只重算 TTL 信息，不重写数据 |

```sql
ALTER TABLE demo.ttl_demo MODIFY TTL d + INTERVAL 3 MONTH DELETE;
ALTER TABLE demo.ttl_demo MATERIALIZE TTL;    -- 让新规则对历史数据生效
```

---

## 十三、多磁盘 / 多卷 / S3：数据放哪

| 术语 | 含义 |
| --- | --- |
| **disk** | 一块存储介质（本地目录、S3、HDFS、加密盘…） |
| **volume** | 一组 disk 的集合（同卷内可像 JBOD 一样铺开） |
| **storage_policy** | 一组 volume 的有序集合，决定「先写哪、满了往哪搬」 |

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `max_data_part_size_bytes` | 视配置 | 该卷上单个 part 的体积上限；预估合并后超过它就直接写下一卷 |
| `move_factor` | `0.1` | 当前卷可用空间比例低于它时自动往下一卷搬（按 part 从大到小挑） |
| `volume_priority` | 按声明顺序 | 数字越小优先级越高，必须是 1..N 连续不跳号 |

选卷规则：按优先级找第一个同时满足「剩余空间 > 当前 part 大小」且「允许的最大 part 大小 > 当前 part 大小」的卷。

**part 是可移动的最小单位**——冷热分层是「按 part 搬」，不是按行搬。

---

## 十四、虚拟列与列统计

### 14.1 虚拟列（不占存储，查询时算出来）

| 虚拟列 | 含义 |
| --- | --- |
| `_part` | part 名，`WHERE _part = '202601_1_9_2'` 可精确只读一个 part |
| `_partition_id` | 分区 ID |
| `_partition_value` | 分区表达式的值（元组） |
| `_part_offset` | 行在 part 内的行号（投影索引靠它） |
| `_part_index` / `_part_starting_offset` | part 在结果中的序号 / 起始累计行号 |
| `_disk_name` | 数据所在磁盘名（排查分层存储很有用） |
| `_sample_factor` | 采样因子 |

```sql
SELECT _part, _partition_id, _disk_name, count()
FROM demo.events GROUP BY _part, _partition_id, _disk_name;
```

### 14.2 列统计（给优化器估算用）

```sql
CREATE TABLE demo.stat_demo
(
    a UInt64 STATISTICS(minmax, tdigest, uniq),   -- 三种统计一起建
    b String
) ENGINE = MergeTree ORDER BY a;
```

| 类型 | 存什么 | 用途 |
| --- | --- | --- |
| `minmax` | 列的最小/最大值 | 估算范围过滤选择性；**目前只有它支持 part 剪枝** |
| `tdigest` | TDigest sketch | 近似分位数（P90 等） |
| `uniq` | HyperLogLog sketch | 估算不同值个数 |

开关：`use_statistics = 1` 才用于 `PREWHERE` 优化；`use_statistics_for_part_pruning` 开启后用于跳过整个 part。

---

## 十五、复制版是怎么回事（一句话版）

`ReplicatedMergeTree('/clickhouse/tables/{shard}/events', '{replica}')`：第一个参数是 Keeper 里的表路径，第二个是本副本名。

- 写入先记 **Keeper 日志**，各副本按日志各自落 part 或从别的副本 **fetch**；
- 相同数据块按 block id **去重**，所以重试插入不会产生重复；
- 大合并可改为「从别的副本拉已合并好的 part」，由 `prefer_fetch_merged_part_size_threshold`（默认 `10737418240`，10 GB）等设置控制。

复制的完整机制在 `replication` 页，本仓库尚未整页整理，需要时再补。

---

## 全页速查表

### 语句

| 语句 | 作用 |
| --- | --- |
| `CREATE TABLE ... ENGINE = MergeTree ORDER BY ...` | 建表；ORDER BY 必填 |
| `CREATE TABLE t2 AS t1` / `CLONE AS t1` | 复制结构 / 结构+数据 |
| `SELECT ... FROM system.parts WHERE active` | 看 part / 分区 / marks / level |
| `SELECT ... FROM system.parts_columns` | 看每列体积 |
| `EXPLAIN PLAN indexes = 1 SELECT ...` | 看五级漏斗的裁剪效果 |
| `OPTIMIZE TABLE t [PARTITION p] FINAL` | 手动合并 |
| `ALTER TABLE t DROP/DETACH/ATTACH/REPLACE/FREEZE PARTITION p` | 分区运维 |
| `ALTER TABLE t ADD/DROP INDEX i` + `MATERIALIZE INDEX i` | 二级索引增删与生效 |
| `ALTER TABLE t ADD/DROP PROJECTION p` + `MATERIALIZE PROJECTION p` | 投影增删与生效 |
| `ALTER TABLE t MODIFY TTL ...` + `MATERIALIZE TTL` | 改保留期并生效 |

### 设置（默认值以官方设置页为准）

| 设置 | 默认 | 一句话 |
| --- | --- | --- |
| `index_granularity` | 8192 | 一级索引粒度：一个 granule 最多多少行 |
| `index_granularity_bytes` | 10485760 | granule 字节上限（自适应粒度） |
| `min_compress_block_size` | 65536 | 写 mark 时达到它就压缩当前块 |
| `max_compress_block_size` | 1048576 | 未压缩块上限 |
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
| `force_primary_key` / `force_index_by_date` | 0 | 设 1 后索引没用上就报错 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 主键写了却不唯一 | MergeTree 主键不是唯一约束 | 要唯一用 `ReplacingMergeTree` + `FINAL`，见 02 篇 |
| `PRIMARY KEY` 与 `ORDER BY` 不匹配报错 | 主键必须是排序键前缀 | 让主键是排序键的开头几列 |
| 分区目录名是一串哈希看不懂 | 分区键含非整型，走了 SipHash128 | 改用整型/日期表达式；或查 `system.parts` 对照 |
| 只按日期过滤仍然很慢 | 日期不是主键前缀；月分区 part 内含整月 | 把高频过滤列放到 `ORDER BY` 前部 |
| `Too many parts (N)`（252） | 写入太碎 + 合并吞吐不足 | 攒批写；查 `system.parts` / `system.mutations`，详见 10 篇 |
| 合并后磁盘没马上变小 | 旧 part 还在 `old_parts_lifetime` 内 | 等 480 秒；`active=0` 的就是待清理 |
| 加了跳数索引没变快 | 每个索引块都命中，或条件没走索引表达式 | `EXPLAIN PLAN indexes = 1` 看 Skip 过滤量；调小 GRANULARITY |
| `ADD INDEX` 后历史数据没效果 | ADD 只改元数据 | 补 `MATERIALIZE INDEX` |
| TTL 改了但老数据不删 | 规则只对新合并生效 | `MATERIALIZE TTL`；或设 `ttl_only_drop_parts=1` 配合分区 |
| `OPTIMIZE FINAL` 把磁盘打满 | 合并需要额外空间写新 part | 改成按分区 `OPTIMIZE ... PARTITION p FINAL` |
| 带 `FINAL` 的查询用不上投影 | 官方限制：FINAL 不支持投影 | 去掉 FINAL 或改用预聚合表 |
| part 目录手工改完服务器不认 | 运行中不允许手改 part 集合 | 用 `DETACH/ATTACH`；复制表任何情况下都不能手改 |

## 动手顺序

1. 建 `ORDER BY (CounterID, EventDate)` 的表，插 100 万行，查 `system.parts` 的 `rows` 与 `marks`，验证 `marks ≈ rows/8192`。
2. 分三次各插一批数据，观察 `202601_1_1_0 / _2_2_0 / _3_3_0`；等合并或 `OPTIMIZE ... PARTITION ... FINAL`，看名字变成 `_1_3_2`、旧 part 变 `active=0`。
3. 分别用「命中主键前缀」和「只给日期」两种 WHERE 跑 `EXPLAIN PLAN indexes = 1`，对比被跳过的 granule 数。
4. 把 `index_granularity` 改成 1024 重建一张表，观察 marks 变多、`primary_key_bytes_in_memory` 变大。
5. 加一个 `bloom_filter` 跳数索引，`MATERIALIZE` 前后各跑一次 EXPLAIN，看 Skip 索引的过滤量。
6. 用 `PARTITION BY EventType`（String）建一张表，看分区 ID 变成哈希串，体会 4.2 的规则。

## 来源

- MergeTree 表引擎（本页原文）：<https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/mergetree>
- MergeTree 设置默认值：<https://clickhouse.com/docs/zh/operations/settings/merge-tree-settings>
- 通用设置（`min_compress_block_size`、`max_compress_block_size`、`force_primary_key`）：<https://clickhouse.com/docs/zh/operations/settings/settings>
- 自定义分区键（part 命名、合并时机、system.parts）：<https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/custom-partitioning-key>
- CREATE TABLE（`AS` / `CLONE AS`）：<https://clickhouse.com/docs/zh/sql-reference/statements/create/table>
- EXPLAIN（`indexes=1` 及 v25.9 注意事项）：<https://clickhouse.com/docs/zh/sql-reference/statements/explain>
- 源码核对（master 分支，2026-12）：`MergeTreePartition.cpp`（分区 ID 生成）、`FutureMergedMutatedPart.cpp`（合并后 min/max/level）、`MergeTreePartInfo.cpp`（part 名解析）、`CompressionInfo.h`（压缩块布局）、`MergeTreeDataPartWriterWide.cpp`（mark 三字段）、`Compaction/MergeSelectors/`（选择器）
