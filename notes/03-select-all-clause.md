# 03 · ALL 子句：`SELECT sum(ALL number) FROM numbers(10)`

> 对应文档页面：**SQL 参考 → SELECT → ALL 子句**。
> 这一页正文只有五句话，但示例里塞了五个知识点：`SELECT`、`sum`、`ALL`、`number`、`numbers(10)`。本篇把这一句逐字拆开。

## 这一页在讲什么

| 内容 | 说明 |
| --- | --- |
| 页面结论 | `ALL` 表示「所有匹配行都返回」，等价于不写 `DISTINCT` |
| 用在聚合函数里 | `sum(ALL number)` 与 `sum(number)` 完全等价，`ALL` 对结果**没有任何影响** |
| 冲突规则 | `ALL` 和 `DISTINCT` 同时出现 → 直接抛异常 |
| 示例 | `SELECT sum(ALL number) FROM numbers(10)`，等价于 `SELECT sum(number) FROM numbers(10)` |

一句话结论：**`ALL` 是「默认值」的同义词，写它是为了明确表态「我不要去重」，本身不改变任何计算结果。**

---

## 一、先把这一句拆成 6 个零件

```sql
SELECT sum(ALL number) FROM numbers(10);   -- 对 0~9 求和，结果是 45
```

| 零件 | 是什么 | 作用 | 能不能省 |
| --- | --- | --- | --- |
| `SELECT` | 查询关键字 | 声明「我要取数据 / 算一个值」 | 不能 |
| `sum(...)` | 聚合函数（aggregate function） | 把括号里那一列的**所有值加起来**，返回一个数 | 不能，换成 `count()`、`avg()` 等也行 |
| `ALL` | 聚合函数的修饰词 | 表示「全部值都参与计算」，也就是默认行为 | **能**，省掉结果完全一样 |
| `number` | 列名 | `numbers(10)` 生成的那一列，值是 0,1,2,…,9 | 不能，这里必须给一个列或表达式 |
| `FROM` | 查询关键字 | 声明数据从哪来 | 不能 |
| `numbers(10)` | 表函数（table function） | 现场造一张 10 行、单列 `number` 的临时表，值从 0 开始 | 不能，换成真实表名也行 |

末尾的 `;` 只是语句结束符，很多客户端里可以省略。

---

## 二、逐个说清：它们分别是什么

### 2.1 `sum` 是什么

`sum` 是**聚合函数**：吃进去一列（或一个表达式），吐出来一个数。

```sql
SELECT sum(number) FROM numbers(10);
-- number 的值为 0,1,2,3,4,5,6,7,8,9
-- 相加 = 45
```

- 括号里的 `number` 叫**参数**，它不是一个固定值，而是「每一行的这一列」。
- 聚合函数的共同特征：**多行输入 → 一行输出**。`count()` 数行数、`avg()` 求平均、`max()` 取最大，都是这一类。
- 聚合函数的参数可以是表达式，例如 `sum(number * 2)`，先算再累加。

### 2.2 `ALL` 是什么

`ALL` 是聚合函数的**修饰词**（modifier），写在参数前面：`sum(ALL number)`。

- 含义：这一列的所有值都参与计算 —— 这本来就是默认行为，所以**写与不写结果一模一样**。
- 它的对立面是 `DISTINCT`：`sum(DISTINCT number)` 表示「先对值去重，再加起来」。

文档原文：`ALL` 可以用于聚合函数中，但它对查询结果实际上没有任何影响。

用一组**有重复值**的数据，差异才看得出来：

```sql
-- 造一列 x：0,1,2,0,1,2,0,1,2,0（10 行，只有 3 个不同值）
SELECT sum(x), sum(DISTINCT x) FROM (SELECT number % 3 AS x FROM numbers(10));
-- sum(x)          = 0+1+2+0+1+2+0+1+2+0 = 9
-- sum(DISTINCT x) = 0+1+2                 = 3
```

> `numbers(10)` 的值是 0~9 且互不重复，所以文档里那个例子里就算加 `DISTINCT` 也是 45，看不出区别。

### 2.3 `ALL` 还能写在 SELECT 上

同一个词出现在两个位置，含义相通但作用对象不同：

```sql
SELECT ALL number FROM numbers(3);   -- 与 SELECT number FROM numbers(3) 完全相同，返回 3 行
```

- 位置一：`SELECT ALL ...` —— 表示结果行**不去重**（默认行为）。
- 位置二：`sum(ALL ...)` —— 表示聚合时**所有值都参与**（默认行为）。
- 两处都是「默认值」的显式写法；而 `SELECT ALL DISTINCT number ...` 会直接报错，因为语义冲突。

### 2.4 `numbers(10)` 是什么

表函数：不需要建表，现场生成数据。

```sql
SELECT number FROM numbers(10);   -- 输出 0,1,2,3,4,5,6,7,8,9 共 10 行
```

- 参数 `10` 是**行数**，不是上限值：生成 10 行，值从 `0` 开始到 `9` 结束。
- 单列名固定叫 `number`，类型是无符号整数。
- 常用它来测试函数、验证 SQL 逻辑，不用造真实表。

### 2.5 `:=` 不是 SQL

文档里两段代码之间写的 `:=`，是**文档的记号**，表示「左边等价于右边」，不是可执行语法。

```sql
-- 错的：直接复制会报语法错误
SELECT sum(ALL number) FROM numbers(10) := SELECT sum(number) FROM numbers(10);
```

要验证等价，分两条执行，比对结果即可（两条都返回 45）。

---

## 三、动手验证（每条都能直接跑）

```sql
SELECT sum(number) FROM numbers(10);            -- 45：0~9 求和
SELECT sum(ALL number) FROM numbers(10);        -- 45：加 ALL 不改变结果
SELECT sum(DISTINCT number) FROM numbers(10);   -- 45：值本身不重复，去重也没变化
SELECT sum(x) FROM (SELECT number % 3 AS x FROM numbers(10));            -- 9：允许重复值累加
SELECT sum(DISTINCT x) FROM (SELECT number % 3 AS x FROM numbers(10));   -- 3：先去重再加
SELECT ALL number FROM numbers(3);              -- 0,1,2：SELECT 层的 ALL，等于不写
```

---

## 全页命令速查表

| 写法 | 含义 | 结果示例 |
| --- | --- | --- |
| `sum(number)` | 把该列所有值相加 | 45 |
| `sum(ALL number)` | 同上，`ALL` 是默认行为，可省略 | 45 |
| `sum(DISTINCT number)` | 先对值去重，再加 | 值有重复时才不同 |
| `SELECT ALL ...` | 结果不去重（默认） | 与不写一致 |
| `numbers(n)` | 生成 n 行、单列 `number`，值 0~n-1 | `numbers(10)` → 0…9 |
| `:=` | 文档里的「等价于」记号 | 不是 SQL，别照抄 |

## 易错点 / 报错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 把 `:=` 抄进 SQL 报语法错误 | 它是文档记号，不是运算符 | 分成两条语句分别执行 |
| 以为 `sum(ALL number)` 会去重 | `ALL` 是「全部参与」，与 `DISTINCT` 相反 | 要去重写 `sum(DISTINCT number)` |
| `numbers(10)` 以为是 1~10 | 从 0 开始 | 要 1~10 写 `numbers(10) + 1` 或 `1 + number` |
| `sum(name)` 报类型错误 | 聚合函数对类型敏感，字符串不能求和 | 先转换，或改用 `count()`、`groupArray()` |
| `SELECT ALL DISTINCT x` 报错 | 两个修饰词语义冲突 | 二选一 |

## 动手顺序

1. 跑 `SELECT sum(number) FROM numbers(10);`，记住 45。
2. 加上 `ALL` 再跑一遍，确认结果没变——体会「ALL 只是显式声明默认行为」。
3. 用 `number % 3` 造重复值，对比 `sum(x)` 与 `sum(DISTINCT x)`，看 9 和 3 的差别。
4. 把 `numbers(10)` 换成一张真实表名，理解「表函数只是临时造数据」。

## 来源

- ALL 子句（`ALL` 等价于不写 `DISTINCT`、对聚合结果无影响）：<https://clickhouse.com/docs/zh/sql-reference/statements/select/all>
- SELECT 语法与子句总览：<https://clickhouse.com/docs/zh/sql-reference/statements/select>
- 聚合函数（多行输入 → 一行输出、NULL 处理）：<https://clickhouse.com/docs/zh/sql-reference/aggregate-functions>
- `numbers` 表函数：<https://clickhouse.com/docs/zh/sql-reference/table-functions/numbers>
