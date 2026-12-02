# ClickHouse 问答笔记 · 一问一篇

一个持续生长的 ClickHouse 中文学习文档库：**每问一次，就新增一篇带逐行注释的 Markdown**，不写长篇大论，只解决具体问题。

- 面向：没系统学过数据库、看不懂命令的初学者
- 口径：命令逐条中文注释 + 为什么这么写 + 常见报错
- 更新：编号递增，README 目录同步追加

## 目录

| 编号 | 篇目 | 内容 |
| --- | --- | --- |
| 01 | [ClickHouse 客户端的快速提示](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/01-clickhouse-client-quick-tips.md) | 交互模式、多行输入、批处理、从文件导入，四组 `clickhouse-client` 命令逐行注释 |
| 02 | [导入示例数据集 → 集群部署](https://github.com/2182977liu-bit/clickhouse-qa-notes/blob/main/notes/02-sample-dataset-to-cluster.md) | 下载解压、建库建表（MergeTree / CollapsingMergeTree）、TSV 导入、OPTIMIZE、两条分析 SQL、分布式表与副本配置，全段逐条注释 |

## 访问说明

页面打不开时，用 raw 直链（纯文本，任何环境都能显示）：

- [01 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/01-clickhouse-client-quick-tips.md)
- [02 raw](https://raw.githubusercontent.com/2182977liu-bit/clickhouse-qa-notes/main/notes/02-sample-dataset-to-cluster.md)

## 目录约定

```
notes/
  01-clickhouse-client-quick-tips.md   # 编号 + 英文短横线 slug
  02-....md
```

每篇固定结构：

1. **这次的问题**：用一句人话描述卡点
2. **一句话结论**：先给答案，再看细节
3. **命令拆解**：逐条注释，写清参数默认值与作用
4. **易错点 / 报错对照**：把常见坑提前列出来
5. **动手顺序**：能照着敲的练习步骤

## 相关项目

- [clickhouse-deep-dive](https://github.com/2182977liu-bit/clickhouse-deep-dive)：成体系的 ClickHouse 从入门到内核教程，适合系统通读
- 本项目定位是它的「答疑补充册」：教程里看不懂的某段命令、某个报错，在这里单独成篇

## 许可

文档内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh) 授权，代码片段可自由使用，注明出处即可。
