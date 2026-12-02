# 08 · 数据湖（Iceberg / Delta Lake / Hudi）

> 对应文档页面：**SQL 参考 → 数据湖**（`sql-reference/datalakes.md`）。
> 这页很短：两张表——「开放表格式」与「数据目录」，告诉你能读哪些湖、走哪条路。

## 这一页在讲什么

ClickHouse 可以直接把数据湖里的表当普通表查，不用先导入。支持两套东西：

- **开放表格式**：Iceberg、Delta Lake、Hudi —— 数据文件 + 元数据规范；
- **数据目录**：AWS Glue、Iceberg REST Catalog、Unity Catalog、Microsoft OneLake —— 告诉你「表在哪」。

| 格式 / 目录 | 读取方式 | 支持位置 |
| --- | --- | --- |
| Iceberg | 表函数 `iceberg` / 引擎 / `DataLakeCatalog` | S3 及兼容、HDFS、Azure、本地 |
| Delta Lake | `deltaLake` / 引擎 / 目录 | S3、Azure、本地 |
| Hudi | `hudi` | S3 及兼容 |
| AWS Glue | `iceberg` 引擎 或 `DataLakeCatalog` | AWS |
| Iceberg REST Catalog | 同上 | 通用 REST |
| Unity Catalog | `iceberg` / `deltaLake` / `DataLakeCatalog` | Databricks 生态 |
| Microsoft OneLake | `DataLakeCatalog` | Azure / Fabric |

## 两条使用路线

### 路线一：表函数（临时查，不建表）

```sql
SELECT count()
FROM iceberg('s3://bucket/path/table', 'access_key', 'secret_key');   -- 参数：路径、AK、SK（NOSIGN 表示匿名读）
```

同族还有 `icebergCluster`（分布式版本，参数里第一个是集群名）、`deltaLake`、`hudi`。

### 路线二：数据库引擎统一挂载（推荐，像本地库一样用）

```sql
CREATE DATABASE lake
ENGINE = DataLakeCatalog('http://rest-catalog-url', 'user', 'password')   -- 参数：目录地址、用户名、口令
SETTINGS catalog_type = 'rest', warehouse = 's3://bucket/warehouse';      -- catalog_type：目录类型；warehouse：存储根
```

建好之后：

```sql
SHOW TABLES FROM lake;          -- 目录里的表会像普通表一样列出来
SELECT * FROM lake.orders LIMIT 10;
```

## 参数级速查

| 参数 / 关键字 | 含义 | 备注 |
| --- | --- | --- |
| `iceberg(url, ...)` | 读 Iceberg 表 | 也可写 `NOSIGN` 走匿名 |
| `icebergCluster(cluster, url, ...)` | 分布式读 | 第一个参数是集群名 |
| `deltaLake(url, ...)` | 读 Delta 表 | 支持 S3 / Azure / 本地 |
| `hudi(url, ...)` | 读 Hudi 表 | 仅 S3 及兼容 |
| `DataLakeCatalog(url, user, password)` | 目录型数据库引擎 | 表按目录动态出现 |
| `catalog_type` | 目录类型（rest / glue / unity …） | 视目录而定 |
| `warehouse` | 数据根路径 | 常为对象存储前缀 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 表函数能查、库引擎看不到表 | 目录服务未连通或权限不足 | 先 `SHOW TABLES` 验证，再查目录日志 |
| 读 S3 报权限错 | AK/SK 或桶策略问题 | 换凭证或用 `NOSIGN` 测公开桶 |
| 查询很慢 | 每次都要拉远端文件与元数据 | 高频查询用 `DataLakeCatalog` + 元数据缓存 |

## 动手顺序

1. 用公开示例桶跑一次 `iceberg(...)`，确认能读。
2. 换 `DataLakeCatalog` 挂载，比较「表函数」与「库引擎」在用法上的差别。

## 来源

- 数据湖概览：<https://clickhouse.com/docs/zh/sql-reference/datalakes>
- 表函数：`iceberg` / `icebergCluster` / `deltaLake` / `hudi`
- 数据库引擎：`DataLakeCatalog`
