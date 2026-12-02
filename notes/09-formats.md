# 09 · 输入输出格式（FORMAT）

> 对应文档页面：**SQL 参考 → 输入和输出数据的格式**（`sql-reference/formats.mdx`）。
> 这个页面本身很短，实际正文是从 `interfaces/formats.md` 引入的格式大全。本篇按分类整理成一张可查的地图。

## 这一页在讲什么

`FORMAT` 决定两端：

- **输入**：`INSERT INTO t FORMAT TSV < data.tsv` 时，数据按什么规则切列切行；
- **输出**：`SELECT ... FORMAT JSONEachRow` 时，结果按什么规则打印。

同一个格式名，两种角色都能用；区别靠位置判断——`INSERT` 后面的是输入格式，`SELECT` 末尾的是输出格式（也可用 `INTO OUTFILE ... FORMAT`）。

## 一、常用格式分类

| 类别 | 代表格式 | 特点 | 典型场景 |
| --- | --- | --- | --- |
| 行式文本 | `TSV` / `TabSeparated`、`CSV`、`Values` | 一行一条记录，人可读 | 导入导出、调试 |
| 半结构化 | `JSON`、`JSONEachRow`、`JSONCompactEachRow` | 带字段名，最通用 | 应用对接、日志 |
| 列式二进制 | `Native`、`Parquet`、`ORC`、`Arrow` | 体积小、读取快、保留类型 | 大数据交换、备份 |
| 特殊 | `Null`（丢弃输出）、`Pretty`（对齐表格） | `Null` 只读不写；`Pretty` 只适合人工看 | 性能测试 / 终端展示 |

```sql
-- 输出：默认是 Pretty 类似的表格；显式指定格式适合程序消费
SELECT number, 'x' FROM numbers(3) FORMAT JSONEachRow;
-- {"number":0,"x":"x"}
-- {"number":1,"x":"x"}

-- 输入：文件列顺序必须与表列顺序一致
INSERT INTO tutorial.hits_v1 FORMAT TSV < hits_v1.tsv;
```

## 二、参数与设置

格式行为由「设置」控制，常用几组：

| 设置 | 作用 | 默认 |
| --- | --- | --- |
| `format_csv_delimiter` | CSV 分隔符 | `,` |
| `input_format_tsv_empty_as_default` | TSV 空字段当默认值 | 0 |
| `input_format_csv_empty_as_default` | CSV 空字段当默认值 | 1 |
| `date_time_input_format` | 日期时间的解析风格（`basic` / `best_effort`） | `basic` |
| `output_format_json_quote_64bit_integers` | JSON 输出时大整数是否加引号 | 1 |
| `input_format_with_names_use_header` | 带表头格式是否按列名匹配 | 1 |

```sql
SET format_csv_delimiter = '|';           -- 之后 CSV 用竖线分隔
SET date_time_input_format = 'best_effort'; -- 放宽日期解析，兼容更多写法
```

## 三、怎么选格式（三条经验）

1. **人和脚本之间**用 TSV / CSV：简单、可 diff、Excel 能开。
2. **程序之间**用 JSONEachRow：字段名自带，加字段不炸。
3. **量大、要快**用 Native / Parquet：列式、带类型、压缩好；`Native` 是 ClickHouse 自家最快格式。

## 全页速查表

| 写法 | 方向 | 说明 |
| --- | --- | --- |
| `FORMAT TSV` | 双向 | 制表符分隔，最常用 |
| `FORMAT CSV` | 双向 | 逗号分隔，可用 `format_csv_delimiter` 改 |
| `FORMAT Values` | 双向 | 形如 `(1,'a')`，受限制比 SELECT 表达式多 |
| `FORMAT JSONEachRow` | 双向 | 每行一个 JSON 对象 |
| `FORMAT Native` | 双向 | 列式二进制，最快 |
| `FORMAT Parquet` | 双向 | 跨引擎通用列式 |
| `FORMAT Null` | 只输出 | 丢弃结果，只测速度 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 导入列错位 | 文件列顺序 ≠ 表列顺序 | 先 `DESCRIBE TABLE` 对齐 |
| CSV 里含逗号导致串列 | 分隔符与内容冲突 | 改 `format_csv_delimiter` 或用 TSV |
| JSON 大整数变成字符串 | `output_format_json_quote_64bit_integers=1` | 需要数字就设为 0 |
| 日期解析失败 | 输入不是 `basic` 风格 | 设 `date_time_input_format='best_effort'` |

## 动手顺序

1. `SELECT number FROM numbers(3) FORMAT JSONEachRow;` 观察输出。
2. 把同一份结果分别用 `TSV`、`CSV`、`Native` 输出，比较体积。
3. 用 `FORMAT Null` 跑一次 `count()`，感受「不打印结果只跑计算」。

## 来源

- 输入输出格式：<https://clickhouse.com/docs/zh/sql-reference/formats>（正文引自 `interfaces/formats.md`）
- 格式相关设置：`format_csv_delimiter`、`date_time_input_format`、`output_format_json_quote_64bit_integers`
