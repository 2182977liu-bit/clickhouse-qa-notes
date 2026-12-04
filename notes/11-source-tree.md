# 11 · 源码目录导览：ClickHouse 仓库里每个目录是干什么的

> 面向「打开仓库就懵」的人：先看顶层 12 个目录，再钻进 `src/` 的 30 个子目录，最后给三条「跟着一条 SQL 走」的阅读路线。
> 仓库：<https://github.com/ClickHouse/ClickHouse>，默认分支 `master`。文中文件数为 2026-12 时 master 的实际条目数，会随时间变。

## 先说三件容易误会的事

1. **这不是一个「小而美」的库**。`src/` 下光 `.cpp/.h` 就有上万个，`contrib/` 里还有几十个第三方库的完整源码。**不要顺着一层一层读**，一定按问题跳着读。
2. **单文件里通常只有一个类**，文件名就是类名（`MergeTreeData.cpp` ↔ `class MergeTreeData`）。所以「看懂文件名 = 看懂 80% 的代码地图」。
3. **构建产物不在仓库里**（`build/` 是本地生成的）；`contrib/` 是 git submodule，克隆要 `--recursive`，否则一堆空目录。

---

## 一、顶层 12 个目录

```
ClickHouse/
├── src/          ← 真正的 ClickHouse 源码（90% 你要看的都在这）
├── programs/     ← 各个可执行程序的「入口」，很薄，只负责启动
├── base/         ← 基础库（Poco 的 fork、glibc 兼容层、pcg 随机数…）
├── contrib/      ← 第三方依赖（boost、re2、zstd、openssl、arrow…），基本不用看
├── tests/        ← 测试：SQL 用例、集成测试、性能测试、fuzz
├── docker/       ← 官方镜像的 Dockerfile 与构建脚本
├── packages/     ← deb/rpm/tgz 打包脚本
├── docs/         ← 旧版文档源码（新文档已迁到 clickhouse-docs 仓库）
├── benchmark/    ← 基准测试工具与数据集脚本
├── ci/           ← CI 流水线定义（jobs、praktika）
├── cmake/        ← CMake 模块（找库、编译选项、sanitizer 配置）
└── utils/        ← 开发辅助脚本（check-style、keeper-data-dumper…）
```

| 目录 | 里面放什么 | 你什么时候需要它 |
| --- | --- | --- |
| `src/` | 引擎、SQL、存储、函数、协议的全部实现 | 想知道「为什么这么算/这么报错」时，**只来这里** |
| `programs/` | `main.cpp` + 每个程序一个子目录 | 想知道进程怎么起来、参数怎么解析 |
| `base/` | 被 ClickHouse 改造过的基础设施 | 几乎不用；查 `Poco::Net` 行为时可看 `base/poco` |
| `contrib/` | 第三方库（子模块） | 查「这个压缩算法/解析器是谁的实现」时看一眼，别改 |
| `tests/` | `queries/`（SQL 用例）、`integration/`（docker+pytest）、`performance/` | 想知道某个语法「官方怎么测的」、想加回归用例 |
| `docker/` | Dockerfile、entrypoint | 自己构建镜像 |
| `packages/` | 打包脚本 | 做发行包 |
| `docs/` | 历史文档（中文/英文旧版） | 找老版本行为描述 |
| `benchmark/` | 压测脚本 | 做性能对比 |
| `ci/` | CI 配置 | 一般不看 |
| `cmake/` | 构建模块 | 改编译选项、加依赖 |
| `utils/` | 脚本工具 | 代码风格检查、Keeper 数据排查 |

顶层还有几个关键文件：`CMakeLists.txt`（构建入口）、`.gitmodules`（contrib 子模块清单）、`format_sources`（源码格式化脚本）、`AGENTS.md` / `AI_POLICY.md`（给 AI 编码工具看的仓库规范，不是产品文档）。

---

## 二、`src/` 的 30 个子目录，按「读代码时的角色」分五组

先给一张全景（括号里是文件条目数）：

```
src/
├── ① 入口与外壳      Client(75)  Server(109)  Daemon(7)  BridgeHelper(4)  Examples(5)
├── ② 语言层          Parsers(421)  Analyzer(77)  Planner(51)  Interpreters(630)
├── ③ 执行层          Processors(63)  QueryPipeline(43)
├── ④ 数据模型        Core(127)  Columns(84)  DataTypes(124)
├── ⑤ 计算            Functions(928)  AggregateFunctions(162)  WindowFunctions(12)  TableFunctions(77)
├── ⑥ 存储            Storages(252) → Storages/MergeTree(381)  Databases(69)  Disks(59)  Backups(118)  Dictionaries(122)
├── ⑦ IO 与格式       IO(321)  Formats(89)  Compression(69)
└── ⑧ 横切            Common(674)  Access(109)  Coordination(73, Keeper)  Loggers(14)  GPU
```

### ① 入口与外壳：进程怎么跑起来

| 目录 | 关键文件 | 作用 |
| --- | --- | --- |
| `src/Client/` | `ClientBase.cpp`、`Connection.cpp`、`ConnectionPool.cpp` | 客户端公共底座：连服务器、发查询、格式化输出；连接池与 failover。**客户端主类**在 `programs/client/Client.cpp` |
| `src/Server/` | `TCPHandler.cpp`、`HTTP/`、`GRPCServer.cpp` | 服务端协议层：接收 SQL、会话、并发准入（202 就是这层抛的） |
| `src/Daemon/` | `BaseDaemon.cpp` | 守护进程通用逻辑：信号、崩溃日志、堆栈符号化 |
| `src/BridgeHelper/` | 4 个文件 | ODBC/JDBC 桥的公共部分 |
| `src/Examples/` | 5 个文件 | 给「库模式」用的示例（`clickhouse-local` 内嵌执行） |

> 注意：服务端的「主类」`Server` 在 `programs/server/Server.cpp`，`src/Server/` 只是它的协议与工具组件。这是新手最容易找错的地方。

### ② 语言层：SQL 文本 → 执行计划（四层，别混）

| 目录 | 干什么 | 关键文件 | 出错时的错误码 |
| --- | --- | --- | --- |
| `src/Parsers/` | 词法 + 语法：文本 → AST | `parseQuery.cpp`、`ParserSelectQuery.cpp`、`ParserCreateQuery.cpp`、`ExpressionElementParsers.cpp`、`AST*.h` | 62 语法错 |
| `src/Analyzer/` | 语义：AST → QueryTree，解析标识符/类型/函数 | `Resolve/QueryAnalyzer.cpp`、`Resolve/IdentifierResolver.cpp`、`resolveFunction.cpp`、`TypoCorrection.cpp`、`IQueryTreeNode.h` | 47 缺列、43 类型错、60 未知表 |
| `src/Planner/` | 计划：QueryTree → QueryPlan（算子 DAG） | `Planner.cpp`、`PlannerJoins.cpp`、`PlannerAggregation.cpp`、`PlannerSorting.cpp`；算子与优化器在 `src/Processors/QueryPlan/` | 逻辑层错误（49） |
| `src/Interpreters/` | 旧版解释器 + 大量横切逻辑（630 个文件，最大杂货铺） | `InterpreterFactory.cpp`、`InterpreterSelectQuery.cpp`、`InterpreterInsertQuery.cpp`、`InterpreterCreateQuery.cpp`、`Context.cpp`、`Aggregator.cpp`、`ActionsDAG.cpp` | 各种 |

`Interpreters/` 值得单独说：**每种 SQL 语句一个 `InterpreterXxx`**（SELECT / INSERT / CREATE / DROP / ALTER / OPTIMIZE / EXPLAIN / KILL…），`InterpreterFactory` 按 AST 类型分发。想追「这条语句进来后干了什么」，就找对应的 `InterpreterXxx.cpp`。

### ③ 执行层：算子怎么跑

| 目录 | 关键文件 | 作用 |
| --- | --- | --- |
| `src/Processors/` | `IProcessor.cpp`、`ISimpleTransform.cpp`、`Transforms/`、`QueryPlan/`、`Formats/Impl/`、`Executors/Runtime/V1/PipelineExecutor.cpp` | 执行框架：每个算子是一个 Processor，有输入/输出端口，连成 pipeline；`QueryPlan/ReadFromMergeTree.cpp` 是「读表」算子；执行器在 `Executors/Runtime/V1/` |
| `src/QueryPipeline/` | `QueryPipeline.cpp`、`QueryPipelineBuilder.cpp`、`Pipe.cpp`、`RemoteQueryExecutor.cpp` | 把 Processor 连成可执行的流水线（Pipe 是「未完成的 pipeline」），负责构造、合并、并行 |

一句话：**`Interpreters` 决定「做什么」，`Processors` + `QueryPipeline` 决定「怎么并行地做」**。

### ④ 数据模型：一行数据在内存里长什么样

| 目录 | 关键文件 | 作用 |
| --- | --- | --- |
| `src/Core/` | `Block.cpp`、`ColumnWithTypeAndName.cpp`、`Field.cpp`、`Settings.cpp`、`BackgroundSchedulePool.cpp` | 基础对象：Block = 一批列；Settings = 所有设置项的定义与默认值（**查默认值来这里**） |
| `src/Columns/` | `ColumnString.cpp`、`ColumnVector.cpp`、`ColumnNullable.cpp`、`IColumn.h` | 列的物理存储与操作（向量化执行的基本单位） |
| `src/DataTypes/` | `DataTypeFactory.cpp`、`DataTypeString.cpp`、`DataTypeNullable.cpp`、`IDataType.h` | 类型的语义：怎么解析、怎么序列化、怎么比较 |

记住这个配对：**类型（`IDataType`）负责「规则」，列（`IColumn`）负责「存数据」**。查 `String` 的存储细节看 `ColumnString.cpp`，查它的解析规则看 `DataTypeString.cpp`。

### ⑤ 计算：函数都在哪

| 目录 | 关键文件 | 作用 |
| --- | --- | --- |
| `src/Functions/` | `FunctionFactory.cpp`、`FunctionsXxx.cpp`、子目录 `array/`、`URL/`、`JSONPath/`、`Kusto/`、`TimeSeries/` | 标量函数（928 个文件，按类别分文件/子目录） |
| `src/AggregateFunctions/` | `AggregateFunctionFactory.cpp`、`AggregateFunctionSum.cpp`、`AggregateFunctionCount.cpp` | 聚合函数（含 `-State/-Merge` 组合器） |
| `src/WindowFunctions/` | 12 个文件 | 窗口函数（`row_number`、`rank`…） |
| `src/TableFunctions/` | `TableFunctionFactory.cpp`、`TableFunctionNumbers.cpp`、`TableFunctionFile.cpp`、`TableFunctionObjectStorage.cpp`（s3/url 共用） | 表函数（`numbers()`、`file()`、`s3()`、`remote()`…） |

**43 号错误（`Illegal type ... of function sum`）就出在 `AggregateFunctionFactory` 的重载匹配**——它拿实参类型去签名表里查，查不到就抛。

### ⑥ 存储：MergeTree 的家族都在 `Storages/`

| 目录 | 关键文件 | 作用 |
| --- | --- | --- |
| `src/Storages/` | `StorageMergeTree.cpp`、`StorageReplicatedMergeTree.cpp`、`StorageDistributed.cpp`、`StorageLog.cpp` | 每个引擎一个 `StorageXxx`，是引擎的「门面」；子目录 `Distributed/`、`Cache/`、`FileLog/`、`BigQuery/`、`ArrowFlight/` 等 |
| `src/Storages/MergeTree/` | `MergeTreeData.cpp`（核心）、`MergeTreePartition.cpp`、`MergeTreeDataPartWide.cpp`、`MergeTreeDataPartCompact.cpp`、`ReplicatedMergeTreeSink.cpp`、`MergeTreeBackgroundExecutor.cpp`、`MergeTreeSettings.cpp` | **整个仓库最该读的目录**：part、分区、合并、复制、TTL、mutation 全在这 |
| `src/Databases/` | `DatabaseAtomic.cpp`、`DatabaseOrdinary.cpp`、`DatabaseFactory.cpp` | 数据库引擎（决定 DDL 是否原子、元数据怎么存） |
| `src/Disks/` | `DiskLocal.cpp`、`DiskObjectStorage/`、`DiskFactory.cpp` | 存储介质抽象：本地盘、S3、HDFS、加密盘 |
| `src/Backups/` | 118 个文件 | BACKUP/RESTORE 的目标端（本地、S3、Azure…） |
| `src/Dictionaries/` | 122 个文件 | 外部字典（`dictGet`）的加载与缓存 |

**252 号错误（`Too many parts`）在 `MergeTreeData.cpp`**：那里维护 parts 集合、检查 `parts_to_delay_insert` / `parts_to_throw_insert`（默认值在 `MergeTreeSettings.cpp`）。

### ⑦ IO、格式、压缩

| 目录 | 关键文件 | 作用 |
| --- | --- | --- |
| `src/IO/` | `ReadBufferFromFile.cpp`、`WriteBufferFromFile.cpp`、`ReadBuffer.h`、`WriteBuffer.h` | 一切读写的抽象层；321 个文件，各种来源的 buffer（文件、S3、压缩、限速） |
| `src/Formats/` | `FormatFactory.cpp`、`FormatSettings.h`、`ColumnMapping.cpp` | 格式「注册表」与公共设置；**各格式的具体实现**在 `src/Processors/Formats/Impl/`（如 `CSVRowInputFormat.cpp`） |
| `src/Compression/` | `CompressionFactory.cpp`、`CompressionCodecLZ4.cpp`、`CompressionCodecZSTD.cpp` | 压缩编解码与 codec 链 |

### ⑧ 横切关注点

| 目录 | 关键文件 | 作用 |
| --- | --- | --- |
| `src/Common/` | `ErrorCodes.cpp`（**全部错误码都在这一张表**）、`MemoryTracker.cpp`、`ThreadPool.cpp`、`Stopwatch.cpp`、`Status.h` | 674 个文件的工具箱；内存记账（241）、线程池都在这 |
| `src/Access/` | `AccessControl.cpp`、`ContextAccess.cpp`、`Authentication.cpp` | RBAC、用户、行/列级权限、认证 |
| `src/Coordination/` | `KeeperServer.cpp`、`KeeperStorage.cpp`、`Changelog.cpp` | ClickHouse Keeper 的实现（Raft + 内存状态机） |
| `src/Loggers/` | 14 个文件 | 系统表日志（`query_log`、`part_log`）的写入 |
| `src/GPU/` | — | GPU 相关（实验性/新方向，可以跳过） |

---

## 三、`programs/`：一个二进制，靠「名字」分身

ClickHouse 编译出来只有**一个** `clickhouse` 可执行文件，靠 `argv[0]`（也就是你调用的软链名）决定跑哪个角色，分发逻辑在 `programs/main.cpp`。

| 程序 | 作用 |
| --- | --- |
| `programs/server/` | 服务端入口 `Server.cpp` + 默认 `config.xml`、`users.xml`、内置 Web 页面（`play.html`、`dashboard.html`） |
| `programs/client/` | `clickhouse-client` 入口 |
| `programs/keeper/`、`keeper-client`、`keeper-bench`、`keeper-converter`、`keeper-data-dumper`、`keeper-utils` | Keeper 服务与配套工具 |
| `programs/local/` | `clickhouse-local`：不启服务直接跑 SQL |
| `programs/benchmark/`、`compressor/`、`format/` | 压测、压缩工具、格式转换 |
| `programs/disks/`、`git-import/`、`obfuscator/`、`oom-canary/` | S3 盘操作、从 git 导入、数据脱敏、OOM 观察 |
| `programs/zookeeper-dump-tree/`、`zookeeper-remove-by-list/` | ZooKeeper 运维小工具 |

**读入口的方法**：先看 `programs/server/Server.cpp`（初始化、加载配置、启动监听），再 `src/Server/TCPHandler.cpp`（收到一条 SQL 后怎么走）。

---

## 四、`base/` 与 `contrib/`：为什么不该读

- `base/poco` —— Poco 库的 ClickHouse fork（网络、配置、日志的基础设施）。只有查「HTTP 头怎么解析的」这种问题才会进去。
- `base/glibc-compatibility`、`glibc-rseq` —— 让二进制在旧 glibc 上也能跑的兼容层。
- `base/pcg-random`、`readpassphrase`、`widechar_width` —— 小工具库。
- `contrib/` —— boost、re2、zstd、lz4、openssl、arrow、parquet、avro、protobuf、grpc、jemalloc、libarchive、sqlite、rocksdb… 全是 submodule。**只读不改**，几万文件里找东西纯浪费时间。

---

## 五、`tests/`：最容易被忽视的「活文档」

| 子目录 | 内容 | 怎么用 |
| --- | --- | --- |
| `tests/queries/stateless/` | 无状态的 SQL 用例，按功能编号（`0xxx_select`、`02xxx_functions`…） | 想知道某语法「官方怎么用、边界是什么」，直接搜这里 |
| `tests/queries/stateful/` | 需要保留状态的用例（复制、Keeper、mutation） | 查集群行为 |
| `tests/integration/` | 用 pytest + docker 起多节点集群的集成测试 | 查分布式/复制行为 |
| `tests/performance/` | 性能对比查询 | 查「这个改写为什么更快」 |
| `tests/fuzz/`、`sqlstorm/`、`sqllogic/` | 模糊测试、SQL 生成、sqllogic 兼容测试 | 一般不看 |
| `tests/clickhouse-test` | 跑 SQL 用例的脚本 | 本地验证改动 |

---

## 六、文件名规律：看名字就知道在哪一层

| 前缀/形态 | 含义 | 典型 |
| --- | --- | --- |
| `Parser*` / `AST*` | 语法层：解析器与语法树节点 | `ParserSelectQuery.cpp`、`ASTSelectQuery.h` |
| `Interpreter*` | 语句解释器：一条 SQL 的执行入口 | `InterpreterInsertQuery.cpp` |
| `IProcessor` / `*Transform` | 执行层算子 | `AggregatingTransform.cpp` |
| `IDataType` / `DataType*` | 类型语义 | `DataTypeDateTime64.cpp` |
| `IColumn` / `Column*` | 列数据容器 | `ColumnLowCardinality.cpp` |
| `IStorage` / `Storage*` | 表引擎门面 | `StorageMergeTree.cpp` |
| `IFunction` / `Function*` / `Functions*` | 标量函数 | `CastOverloadResolver.cpp`（CAST 的解析） |
| `AggregateFunction*` | 聚合函数 | `AggregateFunctionUniq.cpp` |
| `*Factory` | 注册表 + 按名字创建对象 | `FormatFactory.cpp`、`FunctionFactory.cpp` |
| `*Settings` | 配置项定义与默认值 | `MergeTreeSettings.cpp`、`Core/Settings.cpp` |
| `*Keeper*` / `Changelog*` | Keeper 内部 | `KeeperStorage.cpp` |

---

## 七、三条「跟着一条 SQL 走」的阅读路线

### 路线 A：一条 SELECT 的一生（最值得先走一遍）

```
programs/server/Server.cpp            ① 进程启动、加载配置、开监听
  └ src/Server/TCPHandler.cpp         ② 收到连接与 SQL 文本，做并发准入
    └ src/Parsers/parseQuery.cpp      ③ 文本 → AST（语法错 62）
      └ src/Analyzer/Resolve/QueryAnalyzer.cpp ④ AST → QueryTree（缺列 47、类型 43）
        └ src/Planner/Planner.cpp     ⑤ QueryTree → QueryPlan（算子 DAG，算子定义在 src/Processors/QueryPlan/）
          └ src/Processors/QueryPlan/ReadFromMergeTree.cpp  ⑥ 读表算子：分区裁剪 + 主键索引
            └ src/Storages/MergeTree/MergeTreeData.cpp      ⑦ 真正读 part、标记区间
              └ src/Formats/FormatFactory.cpp               ⑧ 结果按 FORMAT 输出
```

### 路线 B：一条 INSERT 的一生

```
src/Interpreters/InterpreterInsertQuery.cpp    ① 解析目标表、列映射
  └ src/Storages/StorageMergeTree.cpp          ② 引擎门面：检查、加锁、转发
    └ src/Storages/MergeTree/MergeTreeData.cpp ③ 按分区切 block，写新 part
      └ MergeTreeDataPartWide.cpp              ④ 列文件落盘（Wide/Compact 两种布局）
        └ MergeTreeBackgroundExecutor.cpp      ⑤ 后台合并线程池（252 的根因在这）
```

### 路线 C：一个函数 / 一个类型

- 想知道 `sum` 怎么算：`src/AggregateFunctions/AggregateFunctionFactory.cpp`（找签名）→ `AggregateFunctionSum.cpp`（实现）→ `src/Interpreters/Aggregator.cpp`（哈希表怎么聚合）→ `src/Processors/Transforms/AggregatingTransform.cpp`（流水线里怎么调）。
- 想知道 `String` 怎么存：`src/DataTypes/DataTypeString.cpp`（类型规则）→ `src/Columns/ColumnString.cpp`（存储结构）。

---

## 八、按问题查目录（速查）

| 你想知道 | 去哪 |
| --- | --- |
| 这个报错的文案/错误码哪来的 | `src/Common/ErrorCodes.cpp` + `grep -rn "报错文案" src/` |
| 这个设置默认值是多少 | `src/Core/Settings.cpp`（通用）、`src/Storages/MergeTree/MergeTreeSettings.cpp`（MergeTree 专属） |
| 这个函数的实现 | `src/Functions/` → `src/AggregateFunctions/` |
| 这个格式怎么解析 | `src/Formats/Format*` |
| 分区/part/合并/复制 | `src/Storages/MergeTree/` |
| 权限/用户/行级策略 | `src/Access/` |
| Keeper / 分布式协调 | `src/Coordination/` |
| 客户端为什么这么报错 | `src/Client/Client.cpp` |
| SQL 语法允许哪些写法 | `src/Parsers/Parser*.cpp` + `tests/queries/stateless/` |

---

## 九、把它跑起来（每条命令都注释）

```bash
# 1) 克隆：contrib 是子模块，必须递归拉，否则编译必失败
git clone --recursive https://github.com/ClickHouse/ClickHouse.git
cd ClickHouse

# 2) 生成构建目录：-S 源码目录，-B 构建目录，Release 带优化（调试可用 Debug/RelWithDebInfo）
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release

# 3) 编译总目标：ninja 并行，机器越好越快（建议 ≥32GB 内存，否则链接阶段容易 OOM）
ninja -C build clickhouse

# 4) 看看产物：单二进制 + 自动生成的软链
ls -l build/programs/clickhouse

# 5) 直接跑本地 SQL（不需要起服务）
build/programs/clickhouse local -q "SELECT number FROM numbers(5)"

# 6) 跑官方 SQL 用例（需要先起一个 server 或用 --no-server 支持的用例）
cd tests && ./clickhouse-test 01234_xxx   # 指定用例编号，只跑一个，最快
```

---

## 十、给初学者的最小阅读清单（别贪多）

1. `programs/server/Server.cpp` —— 看一个服务端进程怎么初始化（约几千行，只读 main 流程）。
2. `src/Server/TCPHandler.cpp` —— 找 `run()` / `processQuery`，看一条 SQL 怎么进来。
3. `src/Parsers/parseQuery.cpp` —— 看文本怎么变 AST。
4. `src/Interpreters/InterpreterSelectQuery.cpp` —— 看 SELECT 怎么被组织成计划。
5. `src/Processors/QueryPlan/ReadFromMergeTree.cpp` —— 看「读表」怎么做分区裁剪。
6. `src/Storages/MergeTree/MergeTreeData.cpp` —— 挑 `write` / `mergeParts` 两个函数看。
7. `src/Common/ErrorCodes.cpp` —— 当字典用，随时查码。
这七个文件看完，你对「一条查询怎么跑」的理解就超过大多数只会写 SQL 的人了。

## 来源

- 仓库与目录结构：<https://github.com/ClickHouse/ClickHouse>（master 分支实际目录，2026-12 核对）
- 错误码表：<https://github.com/ClickHouse/ClickHouse/blob/master/src/Common/ErrorCodes.cpp>
- 架构文档：<https://clickhouse.com/docs/zh/development/architecture>
- 贡献指南（构建与测试）：<https://github.com/ClickHouse/ClickHouse/blob/master/CONTRIBUTING.md>
