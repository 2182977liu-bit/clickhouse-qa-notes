# 01 · ClickHouse 客户端的快速提示

## 这次的问题

教程里「使用教程」章节有一段叫 **Clickhouse-client 的快速提示**，列了四组命令，没学过数据库的人完全看不懂它们在干什么。

## 一句话结论

这四组命令是**同一个客户端程序的四种用法**：交互式登录、多行输入、批处理执行、从文件导入数据。它们都不是 SQL，而是 shell 命令 + 客户端参数的组合。

> 前提：`clickhouse-client` 是 ClickHouse 的命令行客户端（类似 `mysql` 命令），连的是服务端 **9000 端口**（原生 TCP 协议）。浏览器或 HTTP 接口用的 **8123** 是另一个端口，两者不要混。

## 第一步：先启动服务端

```bash
sudo service clickhouse-server start     # 启动 clickhouse-server 服务（systemd 系统常用）
# 或者老式写法：sudo /etc/init.d/clickhouse-server start
```

- 日志里出现 `Ready for connections` 才表示可以连接，日志默认位于 `/var/log/clickhouse-server/`。
- 记住：服务端没启动，后面所有客户端命令都会报 `Connection refused`。

## 命令拆解

### 一、交互模式：进入类似 MySQL 的命令行界面

```bash
clickhouse-client                                                # 连接本机默认实例：localhost:9000，用户 default，密码为空
clickhouse-client --host=... --port=... --user=... --password=... # 连接远端或指定账号的实例，四个参数按需替换
```

- `clickhouse-client` 不带参数时，连的就是 `localhost:9000`、`default` 用户、空密码，本地装完直接能用。
- 四个参数拆开看：`--host` 服务端地址（默认 localhost）、`--port` 端口（默认 9000，**不是 8123**）、`--user` 用户名（默认 default）、`--password` 密码（默认空）。
- 连上后提示符是 `:)`，直接敲 SQL 回车就执行，例如 `SELECT version();`；输入 `exit` 或 `Ctrl+D` 退出。

### 二、多行查询：让回车只换行，不立刻执行

```bash
clickhouse-client -m              # -m 是 --multiline 的简写，开启多行模式
clickhouse-client --multiline     # 全称写法，效果完全一样
```

- 默认行为是**按一次回车就提交执行**；写建表语句、长 SQL 时一按回车就被截断，直接报语法错误。
- 加了 `-m` 之后，回车只是换行，客户端一直等到你输入分号 `;` 才把整段 SQL 发出去。多行 `CREATE TABLE`、多行 `INSERT ... VALUES` 基本都要加。
- 两个写法只差长短：`-m` 手打方便，`--multiline` 写进脚本更易读。

### 三、批处理模式：执行一条 SQL 就退出，适合脚本

```bash
clickhouse-client --query='SELECT 1'      # 把 SQL 当参数传入，执行完打印结果直接退出，不进交互界面
echo 'SELECT 1' | clickhouse-client       # 用管道把 SQL 文本从标准输入喂给客户端
clickhouse-client <<< 'SELECT 1'          # here-string 写法，把右边字符串当标准输入，等价于上一条
```

结果完全一样，差别在适用场景：

- `--query='SELECT 1'`：最常用，适合放进 shell 脚本、定时任务，还能和其他参数（`--format`、`--database`）组合。
- `echo 'SELECT 1' | clickhouse-client`：管道写法，适合「上一条命令的输出就是下一条的 SQL」这种动态拼接。
- `clickhouse-client <<< 'SELECT 1'`：`<<<` 是 Bash/Zsh 的 here-string 语法，写起来短，但 **sh（dash）不支持**，脚本里要注意解释器。
- 小细节：`--query` 外层建议用**单引号**，SQL 里的 `$`、反引号不会被 shell 提前展开；SQL 内部需要引号时用双引号。

### 四、从文件导入数据：把整个文件灌进一张表

```bash
clickhouse-client --query='INSERT INTO table VALUES' < data.txt              # 把 data.txt 内容当作 VALUES 后面的数据，一行一条记录
clickhouse-client --query='INSERT INTO table FORMAT TabSeparated' < data.tsv # 显式声明输入格式是「制表符分隔」，从 data.tsv 读入
```

- `<` 是 shell 的**输入重定向**：把文件内容接到这个程序的标准输入。客户端收到 `INSERT` 后继续从标准输入读数据，直到读完。
- 第一句依赖 `VALUES` 语法的隐式格式：文件里一行一条记录，字段之间用逗号分隔。
- 第二句用 `FORMAT TabSeparated` 明确声明「每行一条、字段用 `\t` 分隔」，这是 ClickHouse 导入导出最常用的 TSV 格式，比逗号安全（字符串里出现逗号不会串列）。
- 这是**大批量导入的正确姿势**：一条 INSERT 带上几万行；别循环一条条 `INSERT`，每插一次生成一个小 part，MergeTree 后台合并会被拖垮。

## 易错点 / 报错对照

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `Code: 210. Connection refused` | 服务没启动，或端口写成 8123 | 先 `sudo service clickhouse-server start`，客户端端口用 9000 |
| `Authentication failed` | `--user` / `--password` 不对 | 默认用户 `default`、空密码 |
| 长 SQL 回车后语法错误 | 没开多行模式，回车提前提交了 | 加 `-m` |
| `INSERT` 卡住不返回 | 用了重定向但文件格式和 FORMAT 不匹配 | 确认分隔符与 `FORMAT` 声明一致 |

## 动手顺序

1. 启动服务，确认日志出现 `Ready for connections`。
2. 交互式连上去，跑三条轻量的：`SELECT version();`、`SELECT 'Hello, world!';`、`SELECT 1+1;`。
3. 退出后，用批处理跑 `clickhouse-client --query='SELECT 1'`，体会「不进交互界面也能执行」。
4. 写一条多行 `CREATE TABLE`，对比加 `-m` 和不加 `-m` 的区别。

## 来源

- ClickHouse 官方中文文档《ClickHouse教程》中的「Clickhouse-client 的快速提示」：<https://clickhouse.com/docs/zh/getting-started/tutorial>
