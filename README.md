# ClickHouse 问答笔记 · 一页一篇

一个持续生长的 ClickHouse 中文学习文档库：**以官方文档的「页面」为单位建篇**，同一页反复提问只补进同一篇，不重复开新文件。

- 面向：没系统学过数据库、看不懂命令的初学者
- 口径：命令逐条中文注释 + 为什么这么写 + 常见报错
- 粒度：一个页面 = 一篇；某页问到第 2、3 次时，直接把整页补齐，后面再问不用重整理

## 目录

| 编号 | 篇目（对应文档页面） | 覆盖内容 |
| --- | --- | --- |
| 01 | [使用教程（ClickHouse 教程）整页](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/01-clickhouse-tutorial.md) | 单节点设置、客户端快速提示、导入示例数据集、查询示例、集群部署，五个部分逐条注释 |
| 02 | [表引擎：MergeTree 与 ReplacingMergeTree](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/02-table-engines-mergetree.md) | 引擎是什么、MergeTree 的存储与合并机制、**分区指定 PARTITION BY 逐项拆解**、ReplacingMergeTree 的去重规则与 FINAL、两者关系与选型 |
| 03 | [ALL 子句：`SELECT sum(ALL number) FROM numbers(10)`](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/03-select-all-clause.md) | 逐字拆解 SELECT / sum / ALL / number / numbers(10)，讲清聚合函数、ALL 与 DISTINCT、`:=' 不是 SQL |
| 04 | [SQL 参考 · 主目录](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/04-sql-reference-index.md) | 445 篇文档的八大分类、根目录 6 个文件、从哪开始读的路线图 |
| 05 | [语法](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/05-sql-syntax.md) | 查询解析器、注释、关键字、标识符、字面量、查询参数、函数与别名的写法规则 |
| 06 | [事务（ACID）支持](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/06-transactions.md) | INSERT 的 ACID 边界、跨分区/分布式/Buffer/异步插入、实验性 BEGIN…COMMIT |
| 07 | [分布式 DDL（ON CLUSTER）](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/07-distributed-ddl.md) | 为什么默认只影响单节点、`ON CLUSTER` 的执行前提与顺序保证 |
| 08 | [数据湖](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/08-datalakes.md) | Iceberg / Delta Lake / Hudi 与 Glue、REST、Unity、OneLake 两条读法 |
| 09 | [输入输出格式（FORMAT）](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/09-formats.md) | TSV/CSV/JSONEachRow/Native/Parquet 等格式分类与格式相关设置 |
| 10 | [经典报错：从内核往回追](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/10-classic-errors.md) | 7 个高频报错（252/241/47/43/27/62/202）：报错原文、标准答案、内核逐步追踪、验证命令、预防清单 |
| 11 | [源码目录导览](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/11-source-tree.md) | 顶层 12 个目录、`src/` 30 个子目录、`programs/`、文件名规律、三条阅读路线、按问题查目录 |
| 12 | [MergeTree 原理解析（整页）](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/12-mergetree.md) | 创建方式、存储结构与压缩块、分区规则/分区 ID/目录命名/合并过程、一级索引与索引粒度、索引生成规则、marks 标记、索引查询过程、二级索引类型、后台合并、投影、TTL、多卷、虚拟列与列统计 |
| 13 | [Git 基本操作与多行提交信息（工具篇）](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/13-git-basics.md) | `git commit` 多行说明的 Vim 按键级流程、分支/合并/远程同步、撤销分级、stash、克隆仓库、本地与远程分支之分、新增云端分支、**提交到指定仓库指定分支的完整流程**（含新建文件必须 add、改动搬分支、跨仓库推送）、报错对照 |

## 访问说明

页面打不开时，用 raw 直链（纯文本，任何环境都能显示）：

- [01 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/01-clickhouse-tutorial.md)
- [02 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/02-table-engines-mergetree.md)
- [03 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/03-select-all-clause.md)
- [04 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/04-sql-reference-index.md)
- [05 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/05-sql-syntax.md)
- [06 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/06-transactions.md)
- [07 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/07-distributed-ddl.md)
- [08 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/08-datalakes.md)
- [09 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/09-formats.md)
- [10 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/10-classic-errors.md)
- [11 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/11-source-tree.md)
- [12 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/12-mergetree.md)
- [13 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/13-git-basics.md)

## 写作约定

```
notes/
  01-clickhouse-tutorial.md     # 编号 + 页面英文 slug，一个页面一篇
  02-....md
```

- **注释细到参数级**：每个参数都要写清「是什么、干什么、默认值、能不能省」，不要只注释整行命令。
- **同一页不拆篇**：同一页面内的多次提问，全部合并进该页对应的那一篇。
- **问到第二次就整页补齐**：不是补一个小节，而是把整页从头到尾整理进来，避免第三次、第四次再返工。
- 每篇固定结构：
  1. 这一页在讲什么（结构表 + 一句话结论）
  2. 按页面原有章节逐段拆解，代码逐条注释
  3. 全页命令速查表
  4. 易错点 / 报错对照
  5. 动手顺序
  6. 来源

## 相关项目

- [clickhouse-deep-dive](https://github.com/2182977liu-bit/clickhouse-deep-dive)：成体系的 ClickHouse 从入门到内核教程，适合系统通读
- 本项目定位是它的「逐页答疑册」：某一页的每条命令、每个报错，都在这里整页注释

## 许可

文档内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh) 授权，代码片段可自由使用，注明出处即可。
