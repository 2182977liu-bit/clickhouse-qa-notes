# 06 · 事务（ACID）支持

> 对应文档页面：**SQL 参考 → 事务（ACID）支持**（`sql-reference/transactions.md`）。
> 这一页回答一个问题：ClickHouse 到底「事务」到什么程度？答案是——**INSERT 是原子的，跨表事务只是实验特性**。

## 这一页在讲什么

| 场景 | 是否具备事务 | 关键条件 |
| --- | --- | --- |
| 单表单分区 INSERT | ✅ 完整 ACID | 行被打包成一个数据块 |
| 单表跨分区 INSERT | ✅ 每个分区内各自事务 | 分区之间不共享原子性 |
| 分布式表 INSERT | ❌ 整体不是事务 | 每个分片的插入各自事务 |
| Buffer 表 | ❌ 完全不保证 | 缓冲表本质是异步中转 |
| `async_insert` | ⚠️ 看参数 | `wait_for_async_insert=1` 才有原子性 |
| 多表 / 显式 BEGIN…COMMIT | ⚠️ 实验特性 | 需 Keeper、Atomic 库、非复制表 |

一句话结论：**ClickHouse 的事务能力集中在「一次 INSERT 要么全进、要么全不进」，跨语句、跨表的强事务不要指望它。**

## 一、INSERT 的 ACID 从哪来

前提：客户端插入的多行被打包成**一个数据块**（一个 part）。满足这个前提时：

- **原子性 A**：返回成功 = 所有行都写进去了；返回错误 = 一行都没写。
- **一致性 C**：不违反约束就全部写入；违反就全部不写。
- **隔离性 I**：其他客户端只能看到插入前或插入后的快照，看不到中间态（内部用 MVCC + 快照隔离）。
- **持久性 D**：响应前已写入文件系统；可靠程度由两个设置决定：

```sql
SET insert_quorum = 2;        -- 至少 2 个副本确认才算成功（多副本部署时用）
SET fsync_after_insert = 1;   -- 插入后让操作系统把数据刷到物理介质（更慢更稳）
```

### 怎么保证「打包成一个块」

- 行式格式（CSV / TSV / Values / JSONEachRow…）：行数少于 `max_insert_block_size`（默认约 100 万行）；
- 并行解析开启时，数据小于 `min_chunk_bytes_for_parallel_parsing`（默认 10 MB）也会并成一块；
- 列式格式（Native / Parquet / ORC）：本身只有一个块。

所以：**一次 INSERT 写得太多、跨过阈值，就可能拆成多个块 → 原子性边界被拆散。**

## 二、跨分区、分布式表、Buffer、async_insert

```sql
-- 跨分区：每个分区各自原子，整体不是
INSERT INTO tutorial.hits_v1 SELECT * FROM staging;

-- 分布式表：每个分片各自原子，整体不是
INSERT INTO tutorial.hits_all SELECT * FROM tutorial.hits_v1;

-- Buffer 表：不保证 A/I/C/D 任何一项
-- async_insert：只有 wait_for_async_insert=1（默认）时保留原子性
SET async_insert = 1, wait_for_async_insert = 1;
```

## 三、实验性事务：BEGIN / COMMIT / ROLLBACK

默认关闭，需要同时满足四个条件：

1. 部署 ClickHouse Keeper 或 ZooKeeper（用来跟踪事务状态）；
2. 数据库引擎是 `Atomic`（默认）；
3. 表是**非复制**的 MergeTree 家族；
4. 配置打开开关：

```xml
<!-- /etc/clickhouse-server/config.d/transactions.xml -->
<clickhouse>
    <allow_experimental_transactions>1</allow_experimental_transactions>   <!-- 1 = 开启实验事务；0/false = 关闭 -->
</clickhouse>
```

验证：

```sql
BEGIN TRANSACTION;   -- 或 START TRANSACTION；成功返回 Ok.
ROLLBACK;            -- 回滚
```

报 `Code: 48 ... NOT_IMPLEMENTED 不支持事务` → 开关没生效，检查配置文件。查 Keeper 是否活着：

```bash
echo ruok | nc localhost 9181    # 正常返回 imok
```

完整示例：

```sql
CREATE TABLE mergetree_table (n Int64) ENGINE = MergeTree ORDER BY n;
-- 注意：建表这类 DDL 不参与事务，必须在事务外执行

BEGIN TRANSACTION;
INSERT INTO mergetree_table FORMAT Values (10);
SELECT * FROM mergetree_table;   -- 事务内可见，即使还没提交
ROLLBACK;                        -- 回滚后这行消失

BEGIN TRANSACTION;
INSERT INTO mergetree_table FORMAT Values (42);
COMMIT;                          -- 提交后保留
```

查看运行中的事务（要在**另一个会话**里查，事务内的会话查不到自己）：

```sql
SELECT * FROM system.transactions FORMAT Vertical;
```

## 四、边界与注意事项

- 事务中任何异常（包括函数名拼错导致的 `UNKNOWN_FUNCTION`）都会让事务无法提交；
- 不支持嵌套事务；
- 官方定位是实验特性，接口可能变；
- ACID 里的「一致性」不等于分布式一致性，后者由 `select_sequential_consistency` 等设置控制；
- 客户端没收到响应时，无法判断事务是否成功，只能靠「精确一次」语义重试。

## 全页命令速查表

| 语句 / 设置 | 作用 |
| --- | --- |
| `SET insert_quorum = N` | 至少 N 个副本确认才返回成功 |
| `SET fsync_after_insert = 1` | 插入后刷盘 |
| `SET async_insert = 1` | 开启异步插入 |
| `SET wait_for_async_insert = 1` | 异步插入仍保证原子性（默认） |
| `BEGIN TRANSACTION` / `START TRANSACTION` | 开事务（实验） |
| `COMMIT` / `ROLLBACK` | 提交 / 回滚 |
| `SELECT * FROM system.transactions` | 查看事务状态 |
| `allow_experimental_transactions=1` | 配置开关 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 插入报错但表里有部分行 | 数据被拆成多个块，原子性只覆盖单块 | 控制单次插入行数 < `max_insert_block_size` |
| `NOT_IMPLEMENTED: Transactions are not supported` | 开关没开或 Keeper 没部署 | 配 `allow_experimental_transactions`，起 Keeper |
| 事务里建表失败 | DDL 不参与事务 | 建表放事务外 |
| `system.transactions` 查不到自己 | 当前会话正在事务中 | 另开会话查询 |
| 分布式表插入「部分成功」 | 分布式表整体无事务性 | 按分片重试或改用 `insert_quorum` |

## 动手顺序

1. 单机插 100 行、再插 100 万行，对比失败时的行数差异，体会「块边界」。
2. 配 `transactions.xml` 开实验事务，跑一遍 `BEGIN → INSERT → ROLLBACK`。
3. 另开会话查 `system.transactions`，看 `state` 字段。

## 来源

- 事务（ACID）支持：<https://clickhouse.com/docs/zh/sql-reference/transactions>
- 插入相关设置：`insert_quorum`、`fsync_after_insert`、`max_insert_block_size`、`async_insert`
