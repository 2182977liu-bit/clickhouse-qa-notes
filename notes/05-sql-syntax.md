# 05 · 语法（SQL 词法规则）

> 对应文档页面：**SQL 参考 → 语法**（`sql-reference/syntax.md`，slug `/sql-reference/syntax`）。
> 这一页不是讲某条 SQL，而是讲**所有 SQL 共用的书写规则**：怎么注释、怎么起名、怎么写值、怎么传参数。

## 这一页在讲什么

| 小节 | 解决的问题 | 典型坑 |
| --- | --- | --- |
| 查询解析 | 一条 SQL 分几段解析 | `INSERT` 的数据部分不走完整解析器 |
| 空格 / 注释 | 空白与注释怎么写 | 注释风格不止 `--` 一种 |
| 关键字 | 哪些大小写敏感 | `FROM` 当列名要加引号 |
| 标识符 | 库/表/列/别名能叫什么 | 不能数字开头、不能含 `@` |
| 字面量 | 值怎么写 | 字符串只能用单引号 |
| 查询参数 | 通用查询怎么传值 | 不是任意位置的文本替换 |
| 函数 / 运算符 | 调用与优先级 | 运算符会被改写成函数 |
| 表达式 / 别名 | 别名作用范围 | 别名覆盖列名导致报错 |

## 一、查询解析：两种解析器

- **完整 SQL 解析器**（递归下降）：解析语句结构，慢但能懂语法。
- **数据格式解析器**（快速流式）：只按格式切数据，快。

```sql
INSERT INTO t VALUES (1, 'Hello, world'), (2, 'abc'), (3, 'def')
```

- `INSERT INTO t VALUES` 这段 → 完整解析器；
- 后面的 `(1, 'Hello, world')...` → 数据格式解析器。

正因为如此，服务端在内存里只保留 `max_query_size` 字节（默认 1 MB）的请求数据，其余流式解析——这是「大批量插入」被推荐的原因。

```sql
-- 打开后会先按流式解析，失败再用完整解析器把数据当 SQL 表达式解析
SET input_format_values_interpret_expressions = 1;
```

## 二、空格与注释

空白：空格、`\t`、`\n`、`\r`、换页符都算，出现在哪都行（语句首尾也行）。

```sql
-- 行注释：-- 开头，到行尾结束（-- 后面的空格可省）
#! 行注释：同样到行尾（#! 也可省空格）
#  行注释：注意 # 后必须有一个空格
// 行注释：C 风格，// 后可省空格
/* 块注释：可跨行
   /* 还能嵌套 */ */
SELECT 1;
```

## 三、关键字：大小写看上下文

- SQL 标准关键字（`SELECT`、`FROM`、`WHERE`…）**不区分大小写**：`select`、`SeLeCt` 都行。
- 部分流行数据库的类型名（`DateTime`）也不区分。
- **其他关键字和函数名区分大小写**：`sum()` 与 `SUM()` 前者才是函数，后者会被当成标识符。
- 关键字**不是保留字**：想用 `FROM` 当列名，加双引号或反引号：`SELECT "FROM" FROM t;`。

```sql
-- 查某个类型名到底是否区分大小写
SELECT * FROM system.data_type_families WHERE name = 'DateTime';
```

## 四、标识符：库表列别名的命名规则

未加引号时必须匹配 `^[a-zA-Z_][0-9a-zA-Z_]*$`，且不能与关键字同名。

| 合法 | 非法 | 原因 |
| --- | --- | --- |
| `xyz`、`_internal`、`Id_123_` | `1x` | 数字开头 |
| — | `tom@gmail.com` | 含 `@` 和 `.` |
| — | `äußerst_schön` | 非 ASCII 字符 |

要突破规则就加引号：`"id"`、`` `id` ``。

```sql
-- 列名里带点号要小心：默认 flatten_nested=1 时可能被当成 Nested 结构的一部分
-- 建议用下划线代替点号
CREATE TABLE t (`user.id` UInt64) ENGINE = MergeTree ORDER BY tuple();
```

## 五、字面量：值怎么写

### 5.1 字符串：只能单引号

```sql
SELECT 'abc';        -- 合法
SELECT "abc";        -- 双引号是标识符，不是字符串
```

转义两种写法：重复单引号 `''`，或反斜杠 `\`：

| 转义 | 含义 | 备注 |
| --- | --- | --- |
| `\'` 或 `''` | 单引号 | 必背 |
| `\\` | 反斜杠 | 必背 |
| `\n` `\r` `\t` `\v` `\f` `\b` | 换行/回车/制表/垂直制表/换页/退格 | 常用 |
| `\0` | 空字符 | |
| `\xHH` | 十六进制字符 | 后接任意位十六进制数 |
| `\N` | 占位、不产生字符 | `SELECT 'a\Nb'` → `ab` |
| `\a` `\e` | 响铃、转义符 | 少见 |

未列出的字符前加反斜杠 → 反斜杠失去特殊含义，按字面处理。

### 5.2 数值：先整数、后浮点

解析顺序：`-` 号先摘下 → 按 64 位无符号整数解析（支持 `0b` 二进制、`0x` 十六进制）→ 失败再按浮点 → 再失败报错。

```sql
SELECT 1;          -- 解析成 UInt8（能装下的最小类型）
SELECT 256;        -- UInt16
SELECT 0xc0fe;     -- 十六进制
SELECT 0b1101;     -- 二进制
SELECT x'c0fe';    -- SQL 标准十六进制字符串
SELECT 1e100;      -- 指数写法 → 浮点
```

位宽超过 64 位的整数必须显式转换，否则会被当浮点解析、精度丢失：

```sql
SELECT 340282366920938463463374607431768211455::UInt128;
```

下划线可读性分隔符会被忽略：`10_000_000` 就是 10000000。不支持八进制。

### 5.3 复合字面量

```sql
SELECT [1, 2, 3];              -- 数组：至少 1 个元素
SELECT (1, 'hello', 2);        -- 元组：至少 2 个元素（单个括号是优先级，不是元组）
```

严格说它们是「数组/元组创建运算符」，不是字面量。元组不能存进表（`Memory` 引擎除外）。

### 5.4 NULL 与 Heredoc

```sql
SELECT NULL;                          -- 缺失值；要存进列，列类型必须是 Nullable(T)
SELECT $tag$任意内容、'引号'都原样保留$tag$;   -- heredoc：两个 $tag$ 之间的内容原样处理
```

`NULL` 参与比较/算术，结果通常还是 `NULL`；判断用 `IS NULL` / `isNull()`。

## 六、查询参数：通用 SQL 的占位符

三种定义方式：

```bash
# 1) SQL 里 SET
SET param_name = 'value';

# 2) 命令行参数（注意两个连字符 + param_）
clickhouse-client --param_message='hello' --query="SELECT {message: String}"

# 3) HTTP 查询串
curl -s "http://localhost:8123/?param_message=hello" --data-binary "SELECT {message: String}"
```

引用语法 `{name: Type}`：`name` 是参数名，`Type` 是**要转换成的类型**。

```sql
SET param_a = 13;
SELECT {a: UInt32};          -- 13

SET param_tbl = 'uk_price_paid';
SELECT * FROM {tbl: Identifier};   -- 类型写 Identifier 才能当表名用
```

限制：它**不是**任意位置的文本替换，主要用于 `SELECT` 中替代标识符或字面量。

## 七、函数、运算符、表达式、别名

```sql
SELECT now();                 -- 函数调用：括号必须有，即使无参数
SELECT quantile(0.9)(x);      -- 参数化聚合：第一个括号是「参数」，第二个是数据列
SELECT 1 + 2 * 3;             -- 解析时改写成 plus(1, multiply(2, 3))
```

- 运算符按优先级与结合性转成函数，所以 `-`、`*` 的优先级就是函数嵌套顺序。
- 表达式 = 函数 / 标识符 / 字面量 / 运算符 / 括号 / 子查询 / 星号，可带别名。
- 常量表达式在分析阶段就能算出值（如纯字面量运算）。

别名：

```sql
SELECT column_name * 2 AS double FROM t;    -- AS 可省（列别名/表别名都行）
SELECT (1 AS n) + 2, n;                     -- 别名在整条查询内有效
```

两个坑：

1. 别名在**子查询之间不可见**：子查询里定义的别名，外层能用；反过来不行。
2. 别名会**覆盖同名列名**：

```sql
SELECT argMax(a, b), sum(b) AS b FROM t;   -- 报错：b 被替换成 sum(b)，聚合函数嵌套
SET prefer_column_name_to_alias = 1;       -- 想优先用列名就打开这个设置
```

## 全页命令速查表

| 写法 | 作用 |
| --- | --- |
| `--` / `#!` / `# ` / `//` / `/* */` | 五种注释 |
| `'...'` | 字符串字面量（只认单引号） |
| `''` 或 `\'` | 字符串内转义单引号 |
| `0x` / `0b` / `x'..'` / `b'..'` | 十六/二进制造字面量 |
| `::UInt128` | 大整数显式转换 |
| `{name: Type}` | 查询参数占位符 |
| `SET param_x = ...` | 定义查询参数 |
| `--param_x=...` | 客户端传参 |
| `param_x=...`（URL） | HTTP 传参 |
| `expr AS alias` | 别名 |
| `prefer_column_name_to_alias=1` | 列名优先于别名 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 字符串用双引号结果报错 / 变成标识符 | 双引号是标识符引用 | 字符串一律单引号 |
| `SELECT SUM(x)` 报未知函数 | 函数名大小写敏感 | 写 `sum(x)` |
| 大整数结果精度不对 | 超过 64 位被当浮点解析 | 加 `::UInt128` 等显式转换 |
| 列名 `user.id` 插入时报数组长度错 | 点号被当成 Nested 展开 | 列名改用下划线 |
| `SUM(b) AS b` 后聚合嵌套报错 | 别名覆盖了同名列 | 改别名，或开 `prefer_column_name_to_alias` |
| `{name: String}` 没被替换 | 参数没定义 / 定义方式不对 | 用 `SET param_name=...` 或 `--param_name=` |

## 动手顺序

1. 跑 `SELECT 1, 256, 0xc0fe, x'c0fe', 1e100;` 看类型推断（客户端会显示列类型）。
2. 写一条带 `/* */` 与 `--` 混合注释的查询，确认能解析。
3. 用 `SET param_a = 13; SELECT {a: UInt32};` 体验查询参数。
4. 故意写 `SELECT SUM(1);` 触发大小写错误，记住函数名敏感。

## 来源

- 语法页：<https://clickhouse.com/docs/zh/sql-reference/syntax>
- 相关设置：`input_format_values_interpret_expressions`、`max_query_size`、`prefer_column_name_to_alias`
