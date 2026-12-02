# 07 · 分布式 DDL（ON CLUSTER 子句）

> 对应文档页面：**SQL 参考 → 分布式 DDL 查询（ON CLUSTER 子句）**（`sql-reference/distributed-ddl.md`）。
> 正文只有五段话，核心就一件事：让 DDL 一次性在集群所有节点执行。

## 这一页在讲什么

默认行为：`CREATE`、`DROP`、`ALTER`、`RENAME` **只影响当前这台服务器**。集群里另外几台不会跟着变。

加上 `ON CLUSTER`：同一条 DDL 会在集群每个主机上各执行一遍。

| 概念 | 含义 |
| --- | --- |
| DDL | 改结构的语句：`CREATE` / `DROP` / `ALTER` / `RENAME` |
| `ON CLUSTER cluster` | 把这条 DDL 广播到该集群的所有主机 |
| 前提 | 每台主机的集群定义必须一致，且都能连上 ZooKeeper |

## 命令逐字拆解

```sql
CREATE TABLE IF NOT EXISTS all_hits ON CLUSTER cluster   -- ON CLUSTER：后面跟集群名（必须是 remote_servers 里定义过的）
(
    p Date,          -- 列 p，类型 Date
    i Int32          -- 列 i，类型 Int32
)
ENGINE = Distributed(cluster, default, hits);   -- 引擎参数：集群名、本地库名、本地表名（分片键省略则默认随机）
```

拆开看：

| 片段 | 作用 | 备注 |
| --- | --- | --- |
| `IF NOT EXISTS` | 幂等：表已存在就不报错 | 分布式执行时避免部分节点先建好导致失败 |
| `ON CLUSTER cluster` | 指定集群 | 名字与 `remote_servers` 一致；写错会报「集群不存在」 |
| `ENGINE = Distributed(cluster, default, hits)` | 建分布式表 | 三个参数：集群 / 库 / 本地表；第 4 个可选参数是分片键 |

## 运行前提与行为

1. **每台主机都要有相同的集群定义**。可以手动同步配置文件，也可以用 ZooKeeper 做配置替换（同一份配置多机共享）。
2. **每台主机都要能连上 ZooKeeper**，DDL 通过它排队协调。
3. **本地版本最终会在每台主机执行，即使当时有主机不可用**——任务会排队等它恢复。
4. **单台主机内，执行顺序有保证**：同一台机器上先 `CREATE` 后 `INSERT` 不会乱序；跨主机的顺序不保证。

## 常用写法

```sql
-- 建库：所有节点都建
CREATE DATABASE IF NOT EXISTS tutorial ON CLUSTER perftest_3shards_1replicas;

-- 建本地表：所有节点建同结构本地表（数据各自保存）
CREATE TABLE IF NOT EXISTS tutorial.hits_local ON CLUSTER perftest_3shards_1replicas
(
    WatchID UInt64,
    EventDate Date
)
ENGINE = MergeTree()
ORDER BY (WatchID);

-- 改表结构：所有节点一起加列
ALTER TABLE tutorial.hits_local ON CLUSTER perftest_3shards_1replicas
    ADD COLUMN IF NOT EXISTS ClientIP UInt32;

-- 删表：所有节点一起删
DROP TABLE IF EXISTS tutorial.hits_local ON CLUSTER perftest_3shards_1replicas;

-- 改名
RENAME TABLE tutorial.hits_local TO tutorial.hits_local_v2 ON CLUSTER perftest_3shards_1replicas;
```

## 全页命令速查表

| 语句 | 作用 |
| --- | --- |
| `CREATE ... ON CLUSTER <集群>` | 全集群建库/建表 |
| `ALTER ... ON CLUSTER <集群>` | 全集群改结构 |
| `DROP ... ON CLUSTER <集群>` | 全集群删除 |
| `RENAME ... ON CLUSTER <集群>` | 全集群改名 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 报「集群 xxx 不存在」 | 集群名与 `remote_servers` 不一致，或本机没配 | 核对 `config.d` 里的集群定义，保持各机一致 |
| 部分节点建成功、部分失败 | 某台主机离线或集群定义不一致 | 修复后重新执行（语句带 `IF NOT EXISTS` 更安全） |
| DDL 卡住不返回 | ZooKeeper 不可用 | 检查 Keeper / ZK 连通性 |
| 忘了加 `ON CLUSTER` | 默认只影响当前节点 | 集群操作一律带上；单机环境才可省 |

## 动手顺序

1. 单机上不加 `ON CLUSTER` 建表，再在另一节点查，确认「看不到」。
2. 加上 `ON CLUSTER` 重建，确认各节点都能查到。
3. 故意把集群名写错，观察报错信息。

## 来源

- 分布式 DDL（ON CLUSTER）：<https://clickhouse.com/docs/zh/sql-reference/distributed-ddl>
- 集群配置：`remote_servers`（见第 01 篇第五部分）
