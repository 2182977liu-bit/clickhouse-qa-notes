# 02 · 表引擎：MergeTree 与 ReplacingMergeTree

> 对应文档页面：**表引擎（Table Engines）→ MergeTree 家族**中的 `MergeTree` 与 `ReplacingMergeTree`。
> 本篇按整页整理：先说清「引擎到底是什么」，再讲这两个引擎各自怎么工作、什么关系、怎么选。

## 这一页在讲什么

| 概念 | 一句话 |
| --- | --- |
| 表引擎 | 决定这张表的数据**存在哪、怎么存、怎么被合并、能怎么查**的那套底层实现 |
| MergeTree | 家族里最基础、最通用的引擎：列式存储 + 按排序键落盘 + 后台合并数据块 |
| ReplacingMergeTree | MergeTree 家族的一员：存储完全一样，只在后台合并时**按排序键去重**，同键只留最新一行 |
| 二者关系 | 不是并列的两套东西，而是「基础款」和「在基础款上加了一条去重规则」 |

一句话结论：**`ReplacingMergeTree` = `MergeTree` + 合并时按 `ORDER BY` 去重。** 它不改变数据怎么存、怎么索引、怎么分区，只改变「后台把多个数据块揉成一个的时候，遇到排序键相同的行怎么办」。

---

## 一、先感受一下：引擎到底是什么

想象你开了一家很大的快递仓库，每天有几百万个包裹进来。

你只关心两件事：**包裹怎么放**，以及**要取的时候怎么最快找到**。

- 如果按「收件人姓氏」把包裹排好、同一姓氏放同一排货架，那么查「张三的所有包裹」就极快，但查「上周所有包裹」就得翻遍全场。
- 如果按「到达日期」分天堆放，那么查某一天很快，但查某个人就得天天翻。
- 如果每个包裹都单独一个箱子、不做任何合并，取件时箱子太多，光找箱子就累死。

**表引擎就是这套「摆放规则 + 后台整理流水线」。** 你写 `CREATE TABLE` 时那句 `ENGINE = ...`，选的就是这套规则。

用 ClickHouse 自己的话说，引擎决定六件事：

1. 数据存在哪里、以什么方式存、写到哪里、从哪里读；
2. 支持哪些查询，以及查询具体怎么执行；
3. 并发访问数据的方式；
4. 是否、以及如何使用索引；
5. 能不能多线程并行执行；
6. 数据复制相关的参数。

关键感受点是：**这些差异不在 SQL 层**。你写的还是 `SELECT ... WHERE ...`，语法一模一样；换一行 `ENGINE`，磁盘上的文件结构、写入后的后台动作、查询快慢就全变了。

> 类比：SQL 是「点菜的菜单」，引擎是「后厨的灶台和备菜方式」。菜单不变，后厨换了，出菜速度、能做的菜、剩菜怎么处理全都不一样。

---

## 二、MergeTree：把数据切成「一摞按学号排好的试卷」

`MergeTree` 是 ClickHouse 最核心的引擎，官方说它是「用于高负载任务的最通用、功能最全面的引擎」。

它的工作方式可以这样感受：

### 2.1 每次写入，生成一个不可变的「数据块」

你执行一次 `INSERT`，ClickHouse 不会去改动已有的文件，而是在磁盘上新建一个 **part**（数据块），里面装着这次写入的所有行。

- 好处：写入不需要改旧文件，天然适合高吞吐追加。
- 代价：写得越勤、每次写得越少，part 就越多，磁盘上小文件一堆。

### 2.2 数据块内部，按 `ORDER BY` 排好序

建表时写的：

```sql
ORDER BY (CounterID, EventDate, intHash32(UserID))   -- 排序键：决定数据在块内按什么顺序排列
```

数据在写入时就会按这个顺序排好。排序带来两个直接好处：

- **稀疏索引**：不需要给每一行建索引，而是每 8192 行（一个 granule）记一个「最小/最大标记」；索引小到可以常驻内存，查的时候靠它快速定位到可能命中的块。
- **范围扫描极快**：因为有序，`WHERE CounterID = 123` 能直接跳到对应区间，而不是全表扫。

### 2.3 后台自动「合并」

part 多了以后，后台线程会把几个小 part 合成一个大 part —— 这就是 **merge**（合并树这个名字的来源）。

- 合并是**异步**的，什么时候合、合哪些，你控制不了；
- 可以手动 `OPTIMIZE TABLE ... FINAL` 强制合，但那是重操作，生产别随手跑。

### 2.4 分区是目录，排序是文件内的事

`PARTITION BY toYYYYMM(EventDate)` 把数据按月切成不同目录；合并**只在同一个分区内部**发生，不会跨分区。

> MergeTree 的存储与索引机制（part 文件构成、granule/marks 稀疏索引、后台合并选择器、跳数索引、TTL、多卷存储）已在 [12 篇《MergeTree 原理解析》](12-mergetree.md) 整页展开，本篇只保留对比所需的要点。

### 2.5 MergeTree 最容易被误解的一点

它的「主键」并不是 MySQL 那种唯一约束。

- `ORDER BY` 决定数据顺序，同时充当稀疏索引；
- 相同的 `ORDER BY` 键**可以存在任意多行**，MergeTree 不管、也不去重。

所以同一用户被插入了 10 次，MergeTree 里就是 10 行，合并多少次都还是 10 行。

### 2.6 分区指定（PARTITION BY）到底是什么

先给一句定义：**分区指定 = 建表时写在 `PARTITION BY` 后面的那个表达式，它把每一行算出一个「分区名」，同名的行归到同一个目录里。**

`PARTITION BY` 不是「指定某个分区」，而是「指定分区规则」。你永远不指定「这次插入进 201901 分区」，而是让 ClickHouse 按每行的值自己算。

#### 子句长什么样

```sql
CREATE TABLE visits
(
    VisitDate Date,        -- 列名：访问日期；类型 Date，只到天
    Hour UInt8,            -- 列名：小时；UInt8 无符号 8 位整数，0~255
    ClientID UUID          -- 列名：客户端标识；UUID 类型，自动生成或外部传入
)
ENGINE = MergeTree()                 -- 引擎：MergeTree 家族才支持分区；括号里没有参数
PARTITION BY toYYYYMM(VisitDate)     -- 分区键：把 VisitDate 转成「年月」数字，如 202601
ORDER BY Hour;                       -- 排序键：part 内部按 Hour 排序，同时充当稀疏索引
```

逐段解释：

| 片段 | 是什么 | 干什么 | 能否省略 |
| --- | --- | --- | --- |
| `PARTITION BY` | 子句关键字 | 声明分区规则 | ✅ 可省，省了就是「单分区」 |
| `toYYYYMM(VisitDate)` | 分区表达式 | 每行算出一个分区值；`Date` 进、`UInt32` 出，形如 `202601` | — |
| 表达式里的列 | 必须是表里的列（或列的确定性函数） | 不能引用别的表、不能用 `now()` 这类不定值 | — |
| 分区名 | 表达式结果的字符串形式 | 就是磁盘上的目录名，`system.parts` 里 `partition` 列的值 | 自动生成 |
| `ORDER BY` | 排序键 | part 内部排序；**和分区是两件不同的事** | ❌ 必填（可写 `tuple()`） |

#### 分区名是怎么来的

- `PARTITION BY toYYYYMM(VisitDate)` → 分区名 `201901`、`201902`；
- `PARTITION BY (toMonday(StartDate), EventType)` → 元组，分区名形如 `(2026-01-05, 'click')` 这种多值组合；
- `PARTITION BY tuple()` → 只有一个分区，名为 `all`（等价于不分区）。

想知道某行落在哪个分区，可以直接查虚拟列：

```sql
SELECT _partition_id, _partition_value, VisitDate FROM visits LIMIT 5;
-- _partition_id   ：分区名（字符串），如 201901
-- _partition_value：分区表达式的原始值（元组），如 (201901)
```

#### 磁盘上长什么样

```
/var/lib/clickhouse/data/default/visits/
├── 201901_1_9_2_11/     # 分区名_最小块_最大块_层级_mutation版本
├── 201902_4_11_2_11/
└── detached/            # 被 DETACH 或损坏的 part
```

**分区 = 一级目录；part = 目录下的子目录。** 合并只在同一个分区目录内发生，跨分区的 part 永远不会被合到一起——这就是第 3.4 节「ReplacingMergeTree 只在分区内去重」的根源。

#### 分区能帮你做什么

1. **裁剪（partition pruning）**：`WHERE VisitDate >= '2019-02-01'` 时直接跳过 `201901` 整个目录，连索引都不用读。
2. **按分区做运维**：删一个月的数据不用 `DELETE`，用 `ALTER TABLE ... DROP PARTITION 201901` 秒级完成。
3. **分区级合并**：`OPTIMIZE TABLE visits PARTITION 201902` 只整理这一个月。
4. **分区搬迁/备份**：`ALTER TABLE ... DETACH PARTITION`、`ATTACH PARTITION`、`REPLACE PARTITION` 可在表之间搬数据。
5. **TTL 按分区生效**：整分区数据都过期时，直接整目录删掉。

#### 分区不能帮你做什么（最容易被误解）

- **不会加速按排序键的查询**。官方原话：分区不像 `ORDER BY` 那样提升查询性能；`CounterID = 34` 这种条件靠的是主键稀疏索引，跟分区无关。
- **不能替代索引，也不能保证唯一**。分区只是目录划分。
- **不能跨分区去重、不能跨分区合并**。
- **不该按客户端 ID / 用户名分区**。那会把数据打散成几千上万个目录；正确做法是把 `ClientID` 放进 `ORDER BY` 的第一列。

#### 几种常见写法（按场景选）

```sql
-- 1) 不分区：数据量不大、或需要「全局唯一」（配合 ReplacingMergeTree 时尤其合适）
PARTITION BY tuple()

-- 2) 按月：绝大多数场景的默认答案
PARTITION BY toYYYYMM(EventDate)      -- 结果 202601

-- 3) 按天：可观测性 / 日志，保留期短、按天删
PARTITION BY toYYYYMMDD(EventDate)    -- 结果 20260117，注意分区数会×30

-- 4) 按周：周报类业务
PARTITION BY toMonday(EventDate)      -- 结果 2026-01-12（当周周一）

-- 5) 按业务维度组合：分区数可控时才有意义
PARTITION BY (toYYYYMM(EventDate), EventType)

-- 6) 哈希取模：为了 GROUP BY 并行（官方示例，需评估）
PARTITION BY sipHash64(UserID) % 16   -- 16 个分区，分布均匀
```

#### 三条硬约束

| 约束 | 说明 |
| --- | --- |
| 分区数量别超过约 1000 个 | 文件句柄和文件数会拖垮 `SELECT`，官方明确警告「不要用过于细粒度的分区」 |
| 浮点类型不能直接做分区键 | 需 `SET allow_floating_point_partition_key = 1`，一般不建议 |
| 单次 INSERT 涉及分区数有上限 | `max_partitions_per_insert_block` 默认 100，一次插入铺开太多分区会直接报错 |

#### 运维命令（都带参数注释）

```sql
-- 看分区与 part：partition 列是分区名，active=1 表示当前有效
SELECT partition, name, active, rows
FROM system.parts
WHERE table = 'visits' AND active = 1;

-- 强制合并某个分区（重操作，生产慎用）
OPTIMIZE TABLE visits PARTITION 201902 FINAL;   -- PARTITION 201902 指定只处理这个分区；FINAL 表示合并到最彻底

-- 删除整个分区（比 DELETE 快得多，且不可回滚）
ALTER TABLE visits DROP PARTITION 201901;

-- 把分区摘下（数据移到 detached 目录，可再 ATTACH 回来）
ALTER TABLE visits DETACH PARTITION 201901;

-- 把另一个表的分区替换进来（常用于「整月重刷」）
ALTER TABLE visits REPLACE PARTITION 201901 FROM visits_staging;
```

---

## 三、ReplacingMergeTree：给合并流程加一条「同名只留最新」的规则

现在换个场景：你要存的不是流水明细，而是**「用户当前的最新资料」**。

上游系统每次变更就推一条全量记录，同一个 `user_id` 会被反复写入：第一次叫「张三」，改完手机号再推一次，改了地址又推一次。

如果你用 `MergeTree`，查询时得自己 `ORDER BY 更新时间 DESC LIMIT 1 BY user_id`，每次都要多算一遍。

`ReplacingMergeTree` 就是为这种场景准备的：**还是 MergeTree 的存储，但在后台合并时，遇到排序键相同的多行，只保留一行。**

- 没指定版本列 `ver`：保留**最后插入**的那一行；
- 指定了 `ver`：保留**版本号最大**的那一行，版本相同则保留最后插入的。

> 类比：一本通讯录，同一个人的号码被不同笔迹改写过好几次。ReplacingMergeTree 相当于「定期誊抄」：誊抄时同一个人只留最新的那个号码，旧的划掉。

### 3.1 关键：去重发生在「合并时」，不是「写入时」

这是最需要建立直觉的地方：

```
写入 → 落成 part（此时不去重，重复行都在）
     → 后台某时刻合并（这时候才去重）
     → 合并完成，磁盘上才真的只剩一行
```

所以在合并发生之前，你 `SELECT` 出来的**仍然是重复的**。这不是 bug，是设计。

官方原话：去重仅在合并期间发生，合并时间不可预期，部分数据可能长时间保持未处理状态；因此 `ReplacingMergeTree` 适合「后台清理重复数据以节省存储」，**不能保证查询时完全没有重复**。

### 3.2 想要「现在就准」，查询时加 `FINAL`

```sql
SELECT count() FROM demo.rmt FINAL;   -- FINAL：查询阶段顺带做一次去重，结果才是「每个键一行」
```

- `FINAL` 会在查询时把同键多行压成一行，保证结果正确；
- 代价是要多做一层归并，数据量大时更慢；
- 生产上常见的折中是**写入保证有序 + 查询用 `FINAL` 或 `argMax`**。

### 3.3 两个可选参数

```sql
ENGINE = ReplacingMergeTree(ver [, is_deleted])   -- ver：版本列，留最大值；is_deleted：删除标记列
```

- `ver`：类型为 `UInt*`、`Date`、`DateTime`、`DateTime64`；不写就用「最后插入」规则。
- `is_deleted`：`UInt8`，`1` 表示这条是「删除行」，`0` 表示正常状态；**只有指定了 `ver` 才能用它**。它让「删除」也变成一次普通写入，而不是 `DELETE` 语句。

### 3.4 一个必须知道的边界：只在分区内去重

后台合并是按分区进行的，所以：

- 同一个分区里、排序键相同的行 → 合并时会去重；
- **不同分区里的相同排序键 → 永远不会被合成一行**。

如果你按月分区、而同一 `user_id` 在 1 月和 2 月各写了一次，那它是两行，`FINAL` 也只会分别在各分区内去重。要按用户保留唯一最新状态，分区键就得选得让同一实体落在同一分区（或者干脆不分区）。

---

## 四、两者的关系，一张表说清

```
MergeTree（基础款：列式 + 排序 + 稀疏索引 + 后台合并）
 └── ReplacingMergeTree（在「合并」这一步追加：同排序键只留最新）
```

| 维度 | MergeTree | ReplacingMergeTree |
| --- | --- | --- |
| 磁盘存储结构 | 列式 part + 分区 + 稀疏索引 | **完全相同** |
| 写入方式 | 追加，每次 INSERT 生成 part | **完全相同** |
| 后台合并 | 合并 part | 合并 part，**顺带按 ORDER BY 去重** |
| 同键多行 | 永久保留 | 合并后保留一行（异步，可能滞后） |
| 查询是否天然唯一 | 否 | 否，需要 `FINAL` 或在合并完成后才唯一 |
| 典型用途 | 日志、点击流、明细事实表 | 最新状态表（用户资料、订单状态、商品价格快照） |

所以回答「它俩什么关系」：**不是替代关系，是「基础引擎」与「在基础引擎上加了一条合并策略」的关系**。ReplacingMergeTree 的建表子句、分区、排序键、索引、复制（`ReplicatedReplacingMergeTree`）全都沿用 MergeTree 那一套。

---

## 五、动手 10 分钟，亲手感受差异

```sql
-- 建一个实验库，后面两张表都放这里
CREATE DATABASE IF NOT EXISTS demo;
```

```sql
-- 表 A：普通 MergeTree，同键不去重
CREATE TABLE demo.mt
(
    user_id UInt64,        -- 用户 ID，作为排序键
    name    String,        -- 用户名
    ver     UInt32         -- 版本号：越大越新
)
ENGINE = MergeTree()
ORDER BY user_id;          -- 按用户排序；相同 user_id 允许存在多行
```

```sql
-- 表 B：ReplacingMergeTree，合并时按 user_id 去重，保留 ver 最大的
CREATE TABLE demo.rmt
(
    user_id UInt64,
    name    String,
    ver     UInt32
)
ENGINE = ReplacingMergeTree(ver)   -- ver 指定版本列：合并时留版本号最大的那行
ORDER BY user_id;                  -- 唯一性由 ORDER BY 决定，不是 PRIMARY KEY
```

分别写入同一个用户的两条记录（版本 1 和版本 2）：

```sql
INSERT INTO demo.mt VALUES (1001, '张三', 1), (1001, '张三-新手机号', 2);
INSERT INTO demo.rmt VALUES (1001, '张三', 1), (1001, '张三-新手机号', 2);
```

观察差异：

```sql
SELECT * FROM demo.mt;        -- 两行都在：MergeTree 从不主动去重
SELECT * FROM demo.rmt;       -- 大概率还是两行：合并还没发生
SELECT * FROM demo.rmt FINAL; -- 一行，名字是「张三-新手机号」：查询时强制去重，留 ver 大的
```

再强制合并一次，感受「后台动作」被手动触发：

```sql
OPTIMIZE TABLE demo.rmt FINAL;   -- 触发一次合并；FINAL 表示把该分区合到底
SELECT * FROM demo.rmt;          -- 现在只剩一行了，不写 FINAL 也唯一
```

对照实验：对 `demo.mt` 做同样的 `OPTIMIZE`，两行依然都在——因为 MergeTree 的合并只整理、不去重。

---

## 六、怎么选：三条判断线

1. **只追加、不去重**（日志、埋点、订单流水）→ `MergeTree`，或按需加 `SummingMergeTree` / `AggregatingMergeTree` 做预聚合。
2. **要「每个键的最新状态」**（用户资料、订单状态、价格快照）→ `ReplacingMergeTree(ver)`，查询侧配合 `FINAL` 或 `argMax`。
3. **要「一定唯一」且不能接受延迟** → 别指望引擎自动去重，在写入前用上游幂等 / 去重表，或接受 `FINAL` 的查询成本。

---

## 全页命令速查表

| 语句 / 子句 | 作用 | 章节 |
| --- | --- | --- |
| `ENGINE = MergeTree()` | 基础引擎：列式 + 排序 + 后台合并 | 二 |
| `ORDER BY (...)` | 排序键，同时是稀疏索引；决定「什么算同一行」 | 二 / 三 |
| `PARTITION BY toYYYYMM(date)` | 按月分区；合并只在分区内进行 | 二 / 2.6 |
| `PARTITION BY tuple()` | 不分区，只有一个 `all` 分区 | 2.6 |
| `SELECT _partition_id` | 查每行落在哪个分区 | 2.6 |
| `SELECT ... FROM system.parts` | 查分区名、part 名、是否 active | 2.6 |
| `OPTIMIZE TABLE t PARTITION p` | 只合并指定分区 | 2.6 |
| `ALTER TABLE t DROP/DETACH PARTITION p` | 整分区删除 / 摘下 | 2.6 |
| `ALTER TABLE t REPLACE PARTITION p FROM t2` | 用另一表的分区整块替换 | 2.6 |
| `OPTIMIZE TABLE t FINAL` | 手动触发合并到底 | 二 / 五 |
| `ENGINE = ReplacingMergeTree(ver)` | 合并时按排序键去重，留 ver 最大 | 三 |
| `... ReplacingMergeTree(ver, is_deleted)` | 同上，并用 `is_deleted=1` 表示删除行 | 三 |
| `SELECT ... FINAL` | 查询时去重，保证结果唯一 | 三 / 五 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `ReplacingMergeTree` 查出来还是重复 | 合并是异步的，还没发生 | 加 `FINAL`，或 `OPTIMIZE ... FINAL` 后再查 |
| 用了 `FINAL` 仍然有重复 | 相同排序键落在了不同分区 | 调整分区键让同一实体同分区，或不分区 |
| 以为 `PRIMARY KEY` 能保证唯一 | 唯一性由 `ORDER BY` 决定 | 记住：主键只是排序 + 索引 |
| 写 `ReplacingMergeTree(is_deleted)` 报参数错 | `is_deleted` 必须与 `ver` 搭配 | 写成 `(ver, is_deleted)` |
| 大量小 part 拖慢查询 | 写入太碎，每次 INSERT 太少 | 批量写，每次几万行起 |
| 建表报 `PARTITION BY` 相关类型错误 | 分区键用了浮点类型 | 设 `allow_floating_point_partition_key = 1`，或改成整数/日期表达式 |
| `Too many partitions for single INSERT block` | 一次插入铺开的分区数超过 `max_partitions_per_insert_block`（默认 100） | 降低输入数据的分区跨度，或调大该设置 |
| 按 `ClientID` 分区后查询变慢、文件巨多 | 分区粒度过细（上千个） | 改为 `ORDER BY ClientID` 打头，分区按月 |
| 以为分区能加速所有查询 | 分区只做「整块跳过」，不替代索引 | 高频过滤列放进 `ORDER BY` |

## 动手顺序

1. 建 `demo.mt` 与 `demo.rmt`，各插两条同键数据，对比 `SELECT` 结果。
2. 对 `demo.rmt` 执行 `SELECT ... FINAL`，再 `OPTIMIZE ... FINAL` 后重查，感受「合并前 / 合并后」的差别。
3. 把 `demo.rmt` 加上 `PARTITION BY toYYYYMM(...)`，让同键数据跨两个分区，验证「跨分区不去重」。
4. 建一张按天分区的表，插三天数据，`SELECT partition FROM system.parts` 观察分区名，再 `DROP PARTITION` 删掉其中一天。

## 来源

- 表引擎总览（引擎决定什么、MergeTree 家族成员）：<https://clickhouse.com/docs/zh/engines/table-engines>
- ReplacingMergeTree 参考（`ver` / `is_deleted` / 去重发生在合并期 / `FINAL`）：<https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/replacingmergetree>
- MergeTree 参考（排序键、分区、稀疏索引、后台合并）：<https://clickhouse.com/docs/zh/engines/table-engines/mergetree-family/mergetree>
