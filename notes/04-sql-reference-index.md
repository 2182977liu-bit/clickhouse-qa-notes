# 04 · SQL 参考（主目录）

> 对应文档页面：**SQL 参考 → 首页**（`sql-reference/index.md`，slug `/sql-reference`）。
> 这一页是整棵 SQL 文档树的入口，本篇把它的结构与目录里六个根文件一次讲清。

## 这一页在讲什么

页面正文只有两句话：ClickHouse 支持基于 SQL 的声明式查询语言，很多地方与 ANSI SQL 一致；支持 `GROUP BY`、`ORDER BY`、`FROM` 子查询、`JOIN`、`IN`、窗口函数、标量子查询。剩下的内容全由组件 `TwoColumnList` 从 `sql-reference-links.json` 渲染成目录。

所以这篇的「命令」其实是**目录结构**，下面按目录拆。

## 一、目录结构：8 个分类 + 6 个根文件

| 分类 | 页面数 | 讲什么 | 什么时候看 |
| --- | --- | --- | --- |
| `statements/` | 123 | 语句：SELECT、INSERT、CREATE、ALTER、DROP、SHOW… | 想知道「怎么写一条 SQL」 |
| `aggregate-functions/` | 148 | 聚合函数：sum、count、avg、groupArray… | 做统计、报表 |
| `functions/` | 57 | 普通函数：字符串、日期、数学、类型转换… | 处理单个值 |
| `table-functions/` | 57 | 表函数：numbers、url、s3、file… | 临时造数据 / 读外部数据 |
| `data-types/` | 37 | 数据类型：UInt8…UInt256、String、Array、Nullable… | 建表定列类型 |
| `window-functions/` | 13 | 窗口函数：over、partition by… | 排名、滑动统计 |
| `operators/` | 4 | 运算符：算术、比较、逻辑、IN | 写表达式 |

根目录另有 6 个文件（就是「主目录下的所有文件」）：

| 文件 | 页面 | 一句话 |
| --- | --- | --- |
| `index.md` | SQL 参考 | 就是本篇，目录入口 |
| `syntax.md` | 语法 | 词法层规则：注释、标识符、字面量、参数、别名 —— 见第 05 篇 |
| `transactions.md` | 事务（ACID） | INSERT 的原子性边界、实验性 BEGIN/COMMIT —— 见第 06 篇 |
| `distributed-ddl.md` | 分布式 DDL | `ON CLUSTER` 让 DDL 在所有节点执行 —— 见第 07 篇 |
| `datalakes.md` | 数据湖 | Iceberg / Delta / Hudi 与数据目录 —— 见第 08 篇 |
| `formats.mdx` | 输入输出格式 | TSV/CSV/JSON/Parquet 等格式清单 —— 见第 09 篇 |

## 二、怎么用这个目录

按「问题类型」而不是按字母找：

- 不知道某条语句怎么写 → `statements/`（先看 `select/`，再看 `create/`）
- 想知道某个函数叫什么、参数是什么 → `functions/` 或 `aggregate-functions/`
- 建表时纠结列类型 → `data-types/`
- 想把本地文件或 S3 当表查 → `table-functions/`
- 写表达式时不确定优先级 → `operators/`

## 三、阅读顺序建议（给初学者）

```text
SQL 参考（本篇）
  → 语法（第05篇）        词法规则，一次看懂
  → 语句 / SELECT         查询怎么写
  → 数据类型              建表定列
  → 表引擎（另一页）       表怎么存
  → 聚合函数              怎么做统计
```

## 全页「命令」速查表

| 目录项 | 典型内容 | 对应篇目 |
| --- | --- | --- |
| `statements/select` | `SELECT ... FROM ... WHERE ... GROUP BY ...` | 02 / 03 |
| `statements/create` | `CREATE TABLE ... ENGINE = ...` | 01 / 02 |
| `functions/` | `toDate()`、`domain()`、`has()` | 01 / 03 |
| `aggregate-functions/` | `sum()`、`count()`、`sumIf()` | 01 / 03 |
| `table-functions/numbers` | `numbers(10)` | 03 |
| `data-types/` | `UInt64`、`String`、`Array(T)`、`Nullable(T)` | 02 |
| `syntax` | 注释、标识符、字面量、查询参数 | 05 |
| `transactions` | ACID、`BEGIN`/`COMMIT`/`ROLLBACK` | 06 |
| `distributed-ddl` | `... ON CLUSTER cluster` | 07 |
| `datalakes` | `iceberg`、`deltaLake`、`hudi` | 08 |
| `formats` | `FORMAT TSV` / `FORMAT JSONEachRow` | 09 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 找不到某函数文档 | 函数分在 `functions` 与 `aggregate-functions` 两棵树 | 先判断它是不是聚合（多行→一行） |
| 把表函数当表引擎用 | 表函数是 `FROM` 里的临时数据源，表引擎是 `ENGINE =` | 看它出现在 SQL 的哪个位置 |
| 索引页只有目录没有正文 | 这个页面本身是导航页 | 点进具体分类页面 |

## 动手顺序

1. 打开 `https://clickhouse.com/docs/zh/sql-reference`，对照本篇表格点开两个分类，感受层级。
2. 记住一句话定位法：**语句看 statements、算值看 functions、建表看 data-types 与 engines**。
3. 再读第 05 篇「语法」，回头你会发现所有页面都遵守同一套词法规则。

## 来源

- SQL 参考首页：<https://clickhouse.com/docs/zh/sql-reference>
- 目录条目：`sql-reference-links.json`（页面内由 `TwoColumnList` 渲染）
- 各分类页数统计：ClickHouse 文档仓库 `i18n/zh/.../sql-reference/` 目录（445 篇）
