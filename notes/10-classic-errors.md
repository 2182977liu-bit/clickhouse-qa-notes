# 10 · 经典报错：从内核往回追

> 这一篇不属于某个文档页面，而是一本「故障分析册」：把最常见的几个 ClickHouse 报错，先给标准答案，再从内核一层层往回追——这个错误是在哪一步、由哪个组件抛出来的。

## 先建立一张「错误产生链路」图

任何一条 SQL 从客户端到报错，都要穿过这几层。记住这张图，后面每个案例都对得上号：

```
客户端
  │  ① 建立连接、发 SQL 文本
  ▼
TCPHandler                       ← 会话、并发准入（202 在这里抛）
  │  ② 文本 → AST
  ▼
Parser（ParserSelectQuery…）      ← 语法错（62 在这里抛）
  │  ③ AST → QueryTree，解析标识符/表/函数
  ▼
Analyzer / Interpreter           ← 缺列、函数参数类型错（47 / 43 在这里抛）
  │  ④ 生成执行计划 → Pipeline（Processor 链）
  ▼
PipelineExecutor                 ← 内存记账（241 在这里抛）
  │  ⑤ 读数据 / 写数据
  ▼
Storage（MergeTree 家族）         ← parts 数量、只读状态（252 / 242 在这里抛）
  │  ⑥ 反序列化输入流
  ▼
Format 解析器（CSV/TSV/Values）   ← 输入格式不符（27 在这里抛）
```

**分析口诀**：先看错误码 → 定位层 → 再问「这一层为什么走到这个分支」。错误码就是层号。

---

## 案例 1 · `Code: 252. Too many parts (N). Merges are processing significantly slower than inserts`

### 报错原文

```
Code: 252. DB::Exception: Too many parts (3121) in table default.events.
Merges are processing significantly slower than inserts. (TOO_MANY_PARTS)
```

### 标准答案

不是「加机器」，而是**降低 part 的产生速度**：把零散写入改成批量写入，同时确认后台合并没被卡住（磁盘满、副本延迟、mutation 堆积）。

```sql
-- 正确做法：攒批写，每次几万到几十万行
INSERT INTO events SELECT * FROM events_buffer;   -- 由 Buffer / 上游攒批后一次灌入

-- 应急：先看哪个分区在爆
SELECT partition, count() AS parts, sum(rows) AS rows
FROM system.parts
WHERE table = 'events' AND active
GROUP BY partition
ORDER BY parts DESC LIMIT 10;
```

### 内核逐步追踪

1. **每次 INSERT 落一个 part**。写入路径是 `StorageMergeTree::write` → 按分区切成若干 block → 每个 block 写成一个新 part 目录（列文件 + 索引 + 校验和）。
2. **part 数量按分区统计**。`MergeTreeData` 里维护 `parts` 集合，判定粒度是**单个分区内的 active part 数**，不是全表。
3. **两道闸门**：超过 `parts_to_delay_insert`（默认 **1000**）→ 人为 sleep 拉慢 INSERT，给合并争取时间；超过 `parts_to_throw_insert`（默认 **3000**）→ 直接抛 252。（23.6 之前这两个默认值是 150 / 300，老文章里的数字就是那时候的。）
4. **合并跟不上**才是根因。后台 `merge` 线程池按分区挑 part 合并；合并是异步的、有带宽上限。当「新 part 产生速率 > 合并吞吐」，队列就单调上涨。
5. **为什么合并会吞吐不足**：磁盘 IO 打满、`background_pool_size` 太小、有长 mutation 占着线程、副本表在等 ZooKeeper/Keeper、磁盘剩余空间不足导致合并失败。
6. **一个隐蔽加速器**：`INSERT` 跨太多分区（例如按天分区 + 一次灌一年数据），每个分区各生成 part，等于把 part 数按分区数放大。

### 验证命令

```sql
-- 1) 每分区 part 数（定位是不是某一个分区爆了）
SELECT partition, count() FROM system.parts WHERE table='events' AND active GROUP BY partition;

-- 2) 是否有卡住的 mutation（mutations 会占合并资源）
SELECT count() FROM system.mutations WHERE is_done = 0;

-- 3) 副本是否落后（复制表场景）
SELECT table, replica_name, absolute_delay FROM system.replicas WHERE absolute_delay > 60;

-- 4) 合并线程是否在干活
SELECT * FROM system.metrics WHERE metric LIKE '%Merge%';
```

### 预防清单

- 批量写，单次不少于几千行；不要「一行一个 INSERT」。
- 分区粒度别太细：按月足够，按天要评估。
- 监控 `system.parts` 的每分区 part 数，逼近 1000 就该告警。
- 清理长 mutation；保证磁盘余量（合并需要额外空间做硬链接/重写）。

---

## 案例 2 · `Code: 241. Memory limit (for query) exceeded: would use 12.34 GiB ... maximum: 10.00 GiB`

### 报错原文

```
Code: 241. DB::Exception: Memory limit (for query) exceeded:
would use 12.34 GiB (attempt to allocate chunk of 4294967296 bytes), maximum: 10.00 GiB.
(MEMORY_LIMIT_EXCEEDED)
```

### 标准答案

先判断是**哪一步在吃内存**（聚合 / JOIN / 排序 / 读大字段），再选手段：限制单查询内存、让聚合落盘、改算法、或者拆查询。

```sql
-- 手段 A：开启聚合落盘（超过阈值就把中间态写临时文件）
SET max_bytes_before_external_group_by = 4000000000;   -- 约 4GB，达到就把聚合哈希表刷到磁盘
SET max_bytes_before_external_sort = 4000000000;       -- 排序同理

-- 手段 B：给这条查询单独的额度（会话级）
SET max_memory_usage = 20000000000;                    -- 20GB，仅当前会话

-- 手段 C：减少参与聚合的数据（先过滤、先裁剪分区）
SELECT user_id, count() FROM events WHERE dt >= today() - 7 GROUP BY user_id;
```

### 内核逐步追踪

1. **内存不是「操作系统说不够」，而是「记账本说超了」**。ClickHouse 每次分配都过 `MemoryTracker`，它是一棵树：进程级 → 用户级 → 查询级 → 算子级。
2. **谁在记账**：`ThreadGroup` 持有查询级 tracker，算子（聚合、JOIN build、排序、`arrayJoin` 展开）申请内存时先查额度，超了立刻抛 241，而不是等 OOM Killer。
3. **报错里的两个数字含义**：`would use` = 本次申请后预计总量；`attempt to allocate chunk of` = 这一次单独申请多大（常见 4GiB = 一个 hash table 扩容块）。
4. **聚合为什么最常爆**：`GROUP BY` 用哈希表存「每组中间状态」，组数（基数）越大表越大；`max_threads` 个线程各有一份局部哈希表，会成倍放大。
5. **JOIN 次之**：hash join 要把右表整体建成哈希表放内存；右表大就必爆（可换 `join_algorithm = 'partial_merge'` 或 `grace_hash`）。
6. **`max_memory_usage = 0` 仍报错**：说明撞的是**进程级**上限（`max_server_memory_usage` 或 `max_server_memory_usage_to_ram_ratio`，默认 0.9），不是查询级。
7. **报「Memory limit (total) exceeded」** 就是进程级/用户级；报 `(for query)` 才是查询级。

### 验证命令

```sql
-- 看当前查询的内存占用排行
SELECT query_id, read_rows, memory_usage, substring(query,1,80)
FROM system.processes ORDER BY memory_usage DESC LIMIT 5;

-- 看历史峰值（需开启 query_log）
SELECT query, memory_usage FROM system.query_log
WHERE event_time > now() - 3600 ORDER BY memory_usage DESC LIMIT 5;

-- 确认进程级上限
SELECT name, value FROM system.server_settings
WHERE name IN ('max_server_memory_usage','max_server_memory_usage_to_ram_ratio');
```

### 预防清单

- 高基数 `GROUP BY` 提前开 `max_bytes_before_external_group_by`（经验值：设为 `max_memory_usage` 的一半）。
- 大表 JOIN 放右边要评估；优先「小表在右」或改用 `IN` 子查询。
- 别 `SELECT *` 读宽表的大 String 字段参与聚合。
- 用 `system.processes` 做实时看门狗，别等 241 才发现。

---

## 案例 3 · `Code: 47. Missing columns: 'xxx' while processing query`

### 报错原文

```
Code: 47. DB::Exception: Missing columns: 'user_name' while processing query:
'SELECT user_name FROM events', required columns: 'user_name' 'user_name'. (UNKNOWN_IDENTIFIER)
```

### 标准答案

列名写错、或**表里根本没有这一列**（大小写敏感）。先 `DESCRIBE TABLE` 确认，再改 SQL；如果是分布式表/物化视图，还要对齐底层表的列。

```sql
DESCRIBE TABLE events;   -- 列出真实列名与类型，逐字对照
```

### 内核逐步追踪

1. **Parser 阶段不查列**。`SELECT user_name` 在语法上完全合法，AST 只是一个 `Identifier` 节点——所以语法错（62）和缺列（47）是两层。
2. **Analyzer 阶段做名字解析**。它从存储拿到表结构（列名 → 类型），把 AST 里的标识符绑定到具体列；绑定失败就把「缺失的列」收集起来抛 47。
3. **报错里 `required columns` 出现两次同一个名字**，通常意味着有两个地方都引用了它（例如 SELECT 列表 + 别名解析），不是重复列。
4. **常见来源**：拼写/大小写不一致、列被 `DROP COLUMN`、`SELECT *` 里用了旧列名、分布式表与本地表结构不一致、物化视图定义过时。
5. **为什么有时不报错而是「补 NULL」**：如果开了 `join_use_nulls` 或某些兼容设置，缺失列会被填默认值——这比报错更危险。

### 验证命令

```sql
DESCRIBE TABLE events;
SELECT * FROM system.columns WHERE table='events' AND name='user_name';   -- 空结果 = 没这列
```

### 预防清单

- 建表脚本里列名统一小写下划线。
- 改表结构走 `ON CLUSTER`，避免各节点列不一致。
- 物化视图改源表列后要同步重建视图。

---

## 案例 4 · `Code: 43. Illegal type String of argument of function sum`

### 报错原文

```
Code: 43. DB::Exception: Illegal type String of argument of function sum.
(ILLEGAL_TYPE_OF_ARGUMENT)
```

### 标准答案

聚合函数对参数类型有要求：`sum/avg` 只吃数值类型。字符串要先转成数字，且**显式处理脏数据**。

```sql
-- 正确写法 1：能转就转，转不了给 0
SELECT sum(toInt64OrZero(amount_str)) FROM orders;

-- 正确写法 2：只统计能转的行（脏数据单独看）
SELECT sum(toInt64OrNull(amount_str)) FROM orders WHERE toInt64OrNull(amount_str) IS NOT NULL;

-- 错误写法（就是报错的来源）
SELECT sum(amount_str) FROM orders;   -- amount_str 是 String
```

### 内核逐步追踪

1. **函数是「按签名注册」的**。`sum` 在 `AggregateFunctionFactory` 里按「参数类型组合」注册了若干实现（UInt8/Int64/Float64/Decimal…），每个组合一条签名。
2. **Analyzer 做重载决策**。它拿实参类型去匹配签名；`String` 不在任何 `sum` 签名里 → 匹配失败 → 抛 43，并在消息里带上「非法类型 + 函数名」。
3. **不会自动隐式转换**。ClickHouse 的隐式转换很克制：`WHERE` 里的比较会转，函数参数基本不转。这跟 MySQL 的宽松风格正相反，也是迁移时的高频坑。
4. **Nullable 的连带问题**：`sum(Nullable(Int64))` 是允许的，但结果也是 Nullable；`sum(String)` 与 `sum(Nullable(String))` 都直接拒。
5. **报错信息里只给一个类型**，说明是「第一个不匹配的参数」；多参数函数（如 `round`）要看全部实参。

### 验证命令

```sql
SELECT toTypeName(amount_str) FROM orders LIMIT 1;                  -- 确认真实类型
SELECT sum(toInt64OrZero(amount_str)) FROM orders;                  -- 验证改法
SELECT countIf(toInt64OrNull(amount_str) IS NULL) FROM orders;      -- 顺便数脏数据
```

### 预防清单

- 建表时就把数值列建成数值类型，别全存 String。
- 清洗入库时用 `toInt64OrNull` 校验，脏数据进死信表。
- 迁移 MySQL 时逐列核对类型映射：`VARCHAR → String`、`INT → Int32/Int64`、`DECIMAL → Decimal`。

---

## 案例 5 · `Code: 27. Cannot parse input: expected ',' before: '...'`

### 报错原文

```
Code: 27. DB::Exception: Cannot parse input: expected ',' before: '2026-01-01	8	abc':
(while reading the value from file). (CANNOT_PARSE_INPUT_ASSERTION_FAILED)
```

### 标准答案

输入格式和声明的不一致：最常见是**列数不符**、**分隔符不符**、**引号/转义问题**、**CRLF 混入**。先看一行原文，再对齐格式与设置。

```sql
-- 诊断：只读一行，人眼看结构
head -1 data.csv

-- 正确导入（CSV，字段顺序与表列顺序必须一致）
INSERT INTO events FORMAT CSVWithNames;

-- 若文件用竖线分隔
SET format_csv_delimiter = '|';
INSERT INTO events FORMAT CSV;
```

### 内核逐步追踪

1. **Format 解析器是流式的**：按行切 → 按分隔符切字段 → 逐字段反序列化到列类型。它不预读整文件，所以「第 1 行对了，第 5000 行错」也会在第 5000 行才抛。
2. **`expected ',' before: '...'` 的意思**：解析器正读到第 2 个字段的位置，期望遇到分隔符 `,`，实际遇到别的东西（制表符、引号、中文逗号、BOM）。
3. **列数不符**同样落在这里：声明 3 列、文件 4 个字段，解析器读完第 3 个字段后期望行尾，却遇到第 4 个字段。
4. **为什么报错里显示的是「一整行片段」**：解析器把当前缓冲的一段原文塞进异常消息，方便定位；但它不告诉你是第几行——需要配合 `input_format_*` 的严格模式和日志。
5. **CSV 的隐藏杀手**：字段内含逗号未加引号、`\r\n` 里的 `\r` 被当成字段内容（TSV 尤其明显）、UTF-8 BOM 出现在首列。

### 验证命令

```bash
head -3 data.csv | cat -A    # -A 显示制表符为 ^I、行尾为 $，能立刻看出 CRLF 与分隔符
```

```sql
-- 逐字段排查：先只读字符串列
SELECT * FROM file('data.csv', 'CSV', 'a String, b String') LIMIT 5;
```

### 预防清单

- 导入前 `DESCRIBE TABLE` 对齐列顺序。
- 统一用 `CSVWithNames` 或 `TSVWithNames`，靠表头对齐列名。
- 固定分隔符并写进作业配置，不要靠默认值。
- 用 `cat -A` 检查 CRLF / BOM。

---

## 案例 6 · `Code: 62. Syntax error: failed at position 25 ('10')`

### 报错原文

```
Code: 62. DB::Exception: Syntax error: failed at position 25 ('10')
(line 1, col 25): LIMIT 10, 20. Expected one of: ...
(SYNTAX_ERROR)
```

### 标准答案

ClickHouse 的解析器按自己的方言走，**不兼容 MySQL 的若干写法**。最典型的是 `LIMIT offset, count`。

```sql
-- 错误（MySQL 习惯）
SELECT * FROM events LIMIT 10, 20;

-- 正确（ClickHouse 写法）
SELECT * FROM events LIMIT 20 OFFSET 10;   -- 先写条数 20，再写跳过 10
```

其余常见不兼容：反引号 `` `col` ``（要用双引号 `"col"` 或裸写）、`VARCHAR(n)` / `DATETIME` / `AUTO_INCREMENT`（建表方言不同）、`GROUP BY 1`（不支持按序号分组）。

### 内核逐步追踪

1. **Parser 是手写的递归下降解析器**，按固定文法匹配 token 流；到 `LIMIT 10` 之后它只接受 `OFFSET` / `BY` / `WITH TIES` 等，看到 `,` 就判失败。
2. **报错定位是「位置 + 附近 token」**：`failed at position 25 ('10')` 指第 25 个字符处、当前 token 是 `10`——不是 `10` 本身错，而是它前面的语法结构不被接受。
3. **`Expected one of:` 后面列的是文法允许的候选**，这是最有用的一半信息，照着改就行。
4. **DDL 方言**：`CREATE TABLE` 走的是另一套 Parser（`ParserCreateQuery`），它不认 MySQL 的列修饰（`UNSIGNED`、`AUTO_INCREMENT`、`ENGINE=InnoDB`），所以迁移建表语句要重写而不是照搬。

### 验证命令

```sql
SELECT version();                      -- 确认版本，方言细节随版本变
EXPLAIN SYNTAX SELECT ...;             -- 看你的 SQL 被解析成了什么（改对之后跑）
```

### 预防清单

- 迁移清单：`LIMIT a,b → LIMIT b OFFSET a`；反引号 → 双引号；`IFNULL → ifNull`；`NOW() → now()`。
- 建表语句用 ClickHouse 自己的 `CREATE TABLE` 语法重写，别直接喂 MySQL dump。
- 拿不准就 `EXPLAIN SYNTAX` 看解析结果。

---

## 案例 7 · `Code: 202. Too many simultaneous queries. Maximum: 100`

### 报错原文

```
Code: 202. DB::Exception: Too many simultaneous queries. Maximum: 100.
(TOO_MANY_SIMULTANEOUS_QUERIES)
```

### 标准答案

这是**准入控制**，不是性能问题：同时在跑的查询数超过了 `max_concurrent_queries`（默认 100）。要么降并发（连接池 + 排队），要么按机器规格调高，同时给短查询留出通道。

```sql
-- 查看设置（服务端设置，改 users.xml / config.d 或 SET 会话级看效果）
SELECT name, value FROM system.server_settings WHERE name = 'max_concurrent_queries';

-- 会话级放宽（只影响当前连接，不能超过服务端上限）
SET max_concurrent_queries = 200;
```

### 内核逐步追踪

1. **每条连接一个 `TCPHandler`**，查询进入时先过「并发计数器」（`GlobalThreadPool` 之外的准入层）。
2. **计数是全局的**（可按用户再限一层 `max_concurrent_queries_for_user`）；达到上限后新查询**立刻被拒**，不排队、不执行——所以它表现为「瞬时失败」而不是「变慢」。
3. **为什么会被打满**：连接池每请求新建连接、BI 工具开几十个并发、慢查询长期占用配额（一条 10 分钟的查询等于占一个坑 10 分钟）。
4. **与 241 的区别**：202 是「进不来」，241 是「进来了但内存不够」。两者经常同时出现——并发高 → 内存叠加 → 双双报警。

### 验证命令

```sql
SELECT count() FROM system.processes;        -- 当前在跑多少
SELECT user, count() FROM system.processes GROUP BY user;   -- 谁在占坑
SELECT query_duration_ms, substring(query,1,60) FROM system.processes ORDER BY query_duration_ms DESC LIMIT 5;
```

### 预防清单

- 应用侧用连接池 + 信号量，客户端并发 ≤ 服务端上限的 70%。
- 慢查询单独走「大查询队列」，别和点查抢配额。
- 监控 `system.processes` 数量，持续 > 80% 上限就扩容或限流。

---

## 跨案例对照表：同一个症状，不同的层

| 症状 | 错误码 | 抛出的层 | 一句话根因 |
| --- | --- | --- | --- |
| 插入突然被拒，提示 parts 太多 | 252 | Storage（MergeTreeData） | 写入太碎 + 合并吞吐不足 |
| 查询被 kill，提示内存超限 | 241 | Pipeline（MemoryTracker） | 聚合/JOIN 哈希表超额度 |
| 提示缺列 | 47 | Analyzer | 标识符绑定失败（列不存在/写错） |
| 提示函数参数类型非法 | 43 | Analyzer（函数重载决策） | 类型不在函数签名里 |
| 导入到一半失败，提示 parse | 27 | Format 解析器 | 分隔符/列数/引号不符 |
| 提示 syntax error | 62 | Parser | 方言不兼容（多为 MySQL 习惯） |
| 提示并发过多 | 202 | TCPHandler 准入 | 同时执行的查询数超上限 |

## 怎么自己往下追（方法论）

1. **先读错误码和括号里的英文常量**（`TOO_MANY_PARTS` 这种），它就是层号。
2. **再看错误消息里的数字**：`N`、`would use / maximum`、`position N`、`expected ... before ...`——数字往往直接指向阈值或位置。
3. **对照系统表验证假设**：`system.parts`（存储）、`system.processes`（执行）、`system.mutations`（变更）、`system.replicas`（复制）、`system.query_log`（历史）。
4. **能在本机复现就复现**：造一张小表、插 10 行，比在生产上猜快十倍。
5. **最后才调参数**：先改行为（批量、加过滤、改算法），再考虑抬阈值；抬阈值只是把爆点往后推。

## 动手顺序

1. 用 `numbers(1000000)` 造高基数 `GROUP BY`，把 `max_memory_usage` 调到 100MB，亲手触发一次 241。
2. 写脚本每 1 秒插 1 行，观察 `system.parts` 里 part 数上涨，直到 252。
3. 故意用 `LIMIT 10, 20` 触发 62，再用 `EXPLAIN SYNTAX` 看正确写法解析成什么。

## 来源

- 错误码定义（官方源码 `src/Common/ErrorCodes.cpp`）：<https://github.com/ClickHouse/ClickHouse/blob/master/src/Common/ErrorCodes.cpp>
- MergeTree 设置（`parts_to_delay_insert=1000`、`parts_to_throw_insert=3000`）：<https://clickhouse.com/docs/zh/operations/settings/merge-tree-settings>
- MergeTree 架构（part、合并、稀疏索引）：<https://clickhouse.com/docs/zh/development/architecture>
- 各设置项说明：`max_memory_usage`、`max_bytes_before_external_group_by`、`max_concurrent_queries`
