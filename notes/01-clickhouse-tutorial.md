
# 使用教程（ClickHouse 教程）· 整页逐条注释

> 本篇覆盖官方文档「使用教程」**整页**：单节点设置 → 客户端快速提示 → 导入示例数据集 → 查询示例 → 集群部署。
> 同一页后续再有提问，都补进本篇对应章节，不再另开新文件。

## 这一页在讲什么

官方这页是一条从零到集群的完整链路，五部分各自解决一件事：

| 部分 | 解决什么 | 关键产出 |
| --- | --- | --- |
| 单节点设置 | 一台机器装好并跑起来 | `clickhouse-server` + `clickhouse-client` |
| 客户端快速提示 | 客户端四种用法 | 交互 / 多行 / 批处理 / 导入 |
| 导入示例数据集 | 建库建表并灌 10GB 数据 | `tutorial` 库 + 两张 MergeTree 表 |
| 查询示例 | 两条真实分析 SQL | 分组聚合 + 条件求和 |
| 集群部署 | 从 1 台扩到 N 台 | 分布式表 + 复制表 |

一句话结论：**前四部分都在单机完成，第五部分只是把同一套逻辑放大到多台机器，并加两样东西——分布式表（分片路由）和 ReplicatedMergeTree + ZooKeeper（副本同步）。**

## 一、单节点设置

```bash
sudo apt-get install -y apt-transport-https ca-certificates dirmngr   # 让 apt 能走 https 源，并安装证书与密钥工具
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 8919F6BD2B48D754   # 导入官方仓库签名公钥
echo "deb https://packages.clickhouse.com/deb stable main" | sudo tee \
/etc/apt/sources.list.d/clickhouse.list                                # 把官方 deb 源写进独立配置文件（tee 需要 sudo 才能写 /etc）
sudo apt-get update                                                    # 刷新包索引，让新源生效
sudo apt-get install -y clickhouse-server clickhouse-client           # 安装服务端 + 客户端
```

装完有三个包，各自负责什么：

- `clickhouse-client`：交互式命令行客户端，也就是后面所有 `clickhouse-client ...` 命令的本体。
- `clickhouse-common-static`：公共库与主程序二进制，被上面两个包依赖。
- `clickhouse-server`：服务端程序 + 默认配置。

配置文件在 `/etc/clickhouse-server/`，其中 `config.xml` 的 `<path>` 决定数据落盘位置，默认 `/var/lib/clickhouse/`。
**不要直接改 `config.xml`**（升级会被覆盖），要改就在同目录下新建 `config.d/*.xml` 覆盖对应节点。

安装后不会自动启动，手动拉起（二选一）：

```bash
sudo service clickhouse-server start        # systemd 系统的写法
sudo /etc/init.d/clickhouse-server start    # 老式 SysV 系统的写法
```

日志默认在 `/var/log/clickhouse-server/`，出现 `Ready for connections` 就表示可以连了。

## 二、客户端快速提示

这四组命令是同一个客户端程序的四种用法，都不是 SQL，而是 shell 命令 + 客户端参数：

### 2.1 交互模式：进入类似 MySQL 的命令行界面

```bash
clickhouse-client                                                # 连接本机默认实例：localhost:9000，用户 default，密码为空
clickhouse-client --host=... --port=... --user=... --password=... # 连接远端或指定账号的实例，四个参数按需替换
```

- `clickhouse-client` 不带参数时，连的就是 `localhost:9000`、`default` 用户、空密码，本地装完直接能用。
- 四个参数拆开看：`--host` 服务端地址（默认 localhost）、`--port` 端口（默认 9000，**不是 8123**）、`--user` 用户名（默认 default）、`--password` 密码（默认空）。
- 连上后提示符是 `:)`，直接敲 SQL 回车就执行，例如 `SELECT version();`；输入 `exit` 或 `Ctrl+D` 退出。

### 2.2 多行查询：让回车只换行，不立刻执行

```bash
clickhouse-client -m              # -m 是 --multiline 的简写，开启多行模式
clickhouse-client --multiline     # 全称写法，效果完全一样
```

- 默认行为是**按一次回车就提交执行**；写建表语句、长 SQL 时一按回车就被截断，直接报语法错误。
- 加了 `-m` 之后，回车只是换行，客户端一直等到你输入分号 `;` 才把整段 SQL 发出去。多行 `CREATE TABLE`、多行 `INSERT ... VALUES` 基本都要加。
- 两个写法只差长短：`-m` 手打方便，`--multiline` 写进脚本更易读。

### 2.3 批处理模式：执行一条 SQL 就退出，适合脚本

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

### 2.4 从文件导入数据：把整个文件灌进一张表

```bash
clickhouse-client --query='INSERT INTO table VALUES' < data.txt              # 把 data.txt 内容当作 VALUES 后面的数据，一行一条记录
clickhouse-client --query='INSERT INTO table FORMAT TabSeparated' < data.tsv # 显式声明输入格式是「制表符分隔」，从 data.tsv 读入
```

- `<` 是 shell 的**输入重定向**：把文件内容接到这个程序的标准输入。客户端收到 `INSERT` 后继续从标准输入读数据，直到读完。
- 第一句依赖 `VALUES` 语法的隐式格式：文件里一行一条记录，字段之间用逗号分隔。
- 第二句用 `FORMAT TabSeparated` 明确声明「每行一条、字段用 `\t` 分隔」，这是 ClickHouse 导入导出最常用的 TSV 格式，比逗号安全（字符串里出现逗号不会串列）。
- 这是**大批量导入的正确姿势**：一条 INSERT 带上几万行；别循环一条条 `INSERT`，每插一次生成一个小 part，MergeTree 后台合并会被拖垮。

## 三、导入示例数据集

用 Yandex.Metrica 的匿名点击日志做样例：解压后约 10GB，灌进两张表，然后跑真实分析查询。
下面按「下载 → 建库 → 建表 → 导入 → 查参数 → 合并 → 验证」七步走。

### 第一步：下载并解压示例数据（解压后约 10GB）

```bash
curl https://datasets.clickhouse.com/hits/tsv/hits_v1.tsv.xz | unxz --threads=`nproc` > hits_v1.tsv
curl https://datasets.clickhouse.com/visits/tsv/visits_v1.tsv.xz | unxz --threads=`nproc` > visits_v1.tsv
```

逐段注释（两条命令结构完全一样）：

- `curl <url>`：从数据集地址下载，默认把内容输出到标准输出，**不落盘**。
- `|`：管道，把 curl 的输出直接交给下一个命令，省掉一次「先写压缩包再读」的磁盘往返。
- `unxz`：解压 `.xz` 格式（`xz -d` 的等价命令）。
- `--threads=\`nproc\``：用满 CPU 核数并行解压。反引号是 shell 的「命令替换」，先执行 `nproc`（打印核数），再把结果填进参数。
- `> hits_v1.tsv`：输出重定向，把解压后的文本写进当前目录的 `hits_v1.tsv`。

注意点：

- 10GB 是**解压后**的大小，压缩包只有 1GB 出头，先确认磁盘剩余空间。
- 反引号语法只在 Bash/Zsh 成立，Windows 的 cmd/PowerShell 里要换写法。
- 文件名必须是 `hits_v1.tsv` / `visits_v1.tsv`，因为后面导入命令用的就是这个名字。

### 第二步：建库

```bash
clickhouse-client --query "CREATE DATABASE IF NOT EXISTS tutorial"   # 非交互执行一条 DDL，建完立即退出
```

- `--query`：批处理模式，执行完这一句就退出，不进 `:)` 交互界面。
- `CREATE DATABASE IF NOT EXISTS tutorial`：幂等建库——库已存在时不报错、不覆盖，脚本可以重复执行。
- 建库只是登记元数据，几乎瞬间完成；真正的数据目录在 `/var/lib/clickhouse/` 下按库名分。

### 第三步：建两张表（重点在 ENGINE 后面那四行）

#### 表一：hits_v1（明细点击，MergeTree）

```sql
CREATE TABLE tutorial.hits_v1
(
    `WatchID` UInt64,
    `JavaEnable` UInt8,
    `Title` String,
    `GoodEvent` Int16,
    `EventTime` DateTime,
    `EventDate` Date,
    `CounterID` UInt32,
    `ClientIP` UInt32,
    `ClientIP6` FixedString(16),
    `RegionID` UInt32,
    `UserID` UInt64,
    `CounterClass` Int8,
    `OS` UInt8,
    `UserAgent` UInt8,
    `URL` String,
    `Referer` String,
    `URLDomain` String,
    `RefererDomain` String,
    `Refresh` UInt8,
    `IsRobot` UInt8,
    `RefererCategories` Array(UInt16),
    `URLCategories` Array(UInt16),
    `URLRegions` Array(UInt32),
    `RefererRegions` Array(UInt32),
    `ResolutionWidth` UInt16,
    `ResolutionHeight` UInt16,
    `ResolutionDepth` UInt8,
    `FlashMajor` UInt8,
    `FlashMinor` UInt8,
    `FlashMinor2` String,
    `NetMajor` UInt8,
    `NetMinor` UInt8,
    `UserAgentMajor` UInt16,
    `UserAgentMinor` FixedString(2),
    `CookieEnable` UInt8,
    `JavascriptEnable` UInt8,
    `IsMobile` UInt8,
    `MobilePhone` UInt8,
    `MobilePhoneModel` String,
    `Params` String,
    `IPNetworkID` UInt32,
    `TraficSourceID` Int8,
    `SearchEngineID` UInt16,
    `SearchPhrase` String,
    `AdvEngineID` UInt8,
    `IsArtifical` UInt8,
    `WindowClientWidth` UInt16,
    `WindowClientHeight` UInt16,
    `ClientTimeZone` Int16,
    `ClientEventTime` DateTime,
    `SilverlightVersion1` UInt8,
    `SilverlightVersion2` UInt8,
    `SilverlightVersion3` UInt32,
    `SilverlightVersion4` UInt16,
    `PageCharset` String,
    `CodeVersion` UInt32,
    `IsLink` UInt8,
    `IsDownload` UInt8,
    `IsNotBounce` UInt8,
    `FUniqID` UInt64,
    `HID` UInt32,
    `IsOldCounter` UInt8,
    `IsEvent` UInt8,
    `IsParameter` UInt8,
    `DontCountHits` UInt8,
    `WithHash` UInt8,
    `HitColor` FixedString(1),
    `UTCEventTime` DateTime,
    `Age` UInt8,
    `Sex` UInt8,
    `Income` UInt8,
    `Interests` UInt16,
    `Robotness` UInt8,
    `GeneralInterests` Array(UInt16),
    `RemoteIP` UInt32,
    `RemoteIP6` FixedString(16),
    `WindowName` Int32,
    `OpenerName` Int32,
    `HistoryLength` Int16,
    `BrowserLanguage` FixedString(2),
    `BrowserCountry` FixedString(2),
    `SocialNetwork` String,
    `SocialAction` String,
    `HTTPError` UInt16,
    `SendTiming` Int32,
    `DNSTiming` Int32,
    `ConnectTiming` Int32,
    `ResponseStartTiming` Int32,
    `ResponseEndTiming` Int32,
    `FetchTiming` Int32,
    `RedirectTiming` Int32,
    `DOMInteractiveTiming` Int32,
    `DOMContentLoadedTiming` Int32,
    `DOMCompleteTiming` Int32,
    `LoadEventStartTiming` Int32,
    `LoadEventEndTiming` Int32,
    `NSToDOMContentLoadedTiming` Int32,
    `FirstPaintTiming` Int32,
    `RedirectCount` Int8,
    `SocialSourceNetworkID` UInt8,
    `SocialSourcePage` String,
    `ParamPrice` Int64,
    `ParamOrderID` String,
    `ParamCurrency` FixedString(3),
    `ParamCurrencyID` UInt16,
    `GoalsReached` Array(UInt32),
    `OpenstatServiceName` String,
    `OpenstatCampaignID` String,
    `OpenstatAdID` String,
    `OpenstatSourceID` String,
    `UTMSource` String,
    `UTMMedium` String,
    `UTMCampaign` String,
    `UTMContent` String,
    `UTMTerm` String,
    `FromTag` String,
    `HasGCLID` UInt8,
    `RefererHash` UInt64,
    `URLHash` UInt64,
    `CLID` UInt32,
    `YCLID` UInt64,
    `ShareService` String,
    `ShareURL` String,
    `ShareTitle` String,
    `ParsedParams` Nested(
        Key1 String,
        Key2 String,
        Key3 String,
        Key4 String,
        Key5 String,
        ValueDouble Float64),
    `IslandID` FixedString(16),
    `RequestNum` UInt32,
    `RequestTry` UInt8
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(EventDate)
ORDER BY (CounterID, EventDate, intHash32(UserID))
SAMPLE BY intHash32(UserID)
```

怎么读这段 DDL：

- 前半截是**列定义**，每行 `列名 类型`：
  - `UInt8 / UInt16 / UInt32 / UInt64`：无符号整数，按取值范围挑最小的，省空间；
  - `String`：变长字符串，ClickHouse 里没有 varchar 长度概念；
  - `FixedString(16)`：定长字符串，常用于 IP、MD5 这类固定长度值；
  - `Date` / `DateTime`：日期与秒级时间戳；
  - `Array(UInt16)`：数组列，一行可以存多个值（分类 ID 列表就是这么存的）；
  - `Nested(...)`：嵌套结构，物理上会被展开成多个 `Array` 列。
- 真正的「引擎部分」只有四行，也是全表性能的来源：

```sql
ENGINE = MergeTree()                              -- 核心表引擎：写入即落 part，后台自动合并
PARTITION BY toYYYYMM(EventDate)                  -- 按月分区：按 EventDate 的年月切成目录，查询带月份条件可直接跳过其他分区
ORDER BY (CounterID, EventDate, intHash32(UserID))-- 排序键，同时充当稀疏主索引：数据按这个顺序落盘，按前缀过滤极快
SAMPLE BY intHash32(UserID)                       -- 采样键：支持 SELECT ... SAMPLE 0.1 抽样，用于近似统计
```

- 没有写 `PRIMARY KEY` 时，**主键默认等于 ORDER BY**，这也是最常见的写法。
- `ORDER BY` 的列顺序有讲究：`CounterID` 在前，因为它是最高频的过滤条件；`intHash32(UserID)` 打散，避免同一用户数据过度集中。

#### 表二：visits_v1（会话，CollapsingMergeTree）

```sql
CREATE TABLE tutorial.visits_v1
(
    `CounterID` UInt32,
    `StartDate` Date,
    `Sign` Int8,
    `IsNew` UInt8,
    `VisitID` UInt64,
    `UserID` UInt64,
    `StartTime` DateTime,
    `Duration` UInt32,
    `UTCStartTime` DateTime,
    `PageViews` Int32,
    `Hits` Int32,
    `IsBounce` UInt8,
    `Referer` String,
    `StartURL` String,
    `RefererDomain` String,
    `StartURLDomain` String,
    `EndURL` String,
    `LinkURL` String,
    `IsDownload` UInt8,
    `TraficSourceID` Int8,
    `SearchEngineID` UInt16,
    `SearchPhrase` String,
    `AdvEngineID` UInt8,
    `PlaceID` Int32,
    `RefererCategories` Array(UInt16),
    `URLCategories` Array(UInt16),
    `URLRegions` Array(UInt32),
    `RefererRegions` Array(UInt32),
    `IsYandex` UInt8,
    `GoalReachesDepth` Int32,
    `GoalReachesURL` Int32,
    `GoalReachesAny` Int32,
    `SocialSourceNetworkID` UInt8,
    `SocialSourcePage` String,
    `MobilePhoneModel` String,
    `ClientEventTime` DateTime,
    `RegionID` UInt32,
    `ClientIP` UInt32,
    `ClientIP6` FixedString(16),
    `RemoteIP` UInt32,
    `RemoteIP6` FixedString(16),
    `IPNetworkID` UInt32,
    `SilverlightVersion3` UInt32,
    `CodeVersion` UInt32,
    `ResolutionWidth` UInt16,
    `ResolutionHeight` UInt16,
    `UserAgentMajor` UInt16,
    `UserAgentMinor` UInt16,
    `WindowClientWidth` UInt16,
    `WindowClientHeight` UInt16,
    `SilverlightVersion2` UInt8,
    `SilverlightVersion4` UInt16,
    `FlashVersion3` UInt16,
    `FlashVersion4` UInt16,
    `ClientTimeZone` Int16,
    `OS` UInt8,
    `UserAgent` UInt8,
    `ResolutionDepth` UInt8,
    `FlashMajor` UInt8,
    `FlashMinor` UInt8,
    `NetMajor` UInt8,
    `NetMinor` UInt8,
    `MobilePhone` UInt8,
    `SilverlightVersion1` UInt8,
    `Age` UInt8,
    `Sex` UInt8,
    `Income` UInt8,
    `JavaEnable` UInt8,
    `CookieEnable` UInt8,
    `JavascriptEnable` UInt8,
    `IsMobile` UInt8,
    `BrowserLanguage` UInt16,
    `BrowserCountry` UInt16,
    `Interests` UInt16,
    `Robotness` UInt8,
    `GeneralInterests` Array(UInt16),
    `Params` Array(String),
    `Goals` Nested(
        ID UInt32,
        Serial UInt32,
        EventTime DateTime,
        Price Int64,
        OrderID String,
        CurrencyID UInt32),
    `WatchIDs` Array(UInt64),
    `ParamSumPrice` Int64,
    `ParamCurrency` FixedString(3),
    `ParamCurrencyID` UInt16,
    `ClickLogID` UInt64,
    `ClickEventID` Int32,
    `ClickGoodEvent` Int32,
    `ClickEventTime` DateTime,
    `ClickPriorityID` Int32,
    `ClickPhraseID` Int32,
    `ClickPageID` Int32,
    `ClickPlaceID` Int32,
    `ClickTypeID` Int32,
    `ClickResourceID` Int32,
    `ClickCost` UInt32,
    `ClickClientIP` UInt32,
    `ClickDomainID` UInt32,
    `ClickURL` String,
    `ClickAttempt` UInt8,
    `ClickOrderID` UInt32,
    `ClickBannerID` UInt32,
    `ClickMarketCategoryID` UInt32,
    `ClickMarketPP` UInt32,
    `ClickMarketCategoryName` String,
    `ClickMarketPPName` String,
    `ClickAWAPSCampaignName` String,
    `ClickPageName` String,
    `ClickTargetType` UInt16,
    `ClickTargetPhraseID` UInt64,
    `ClickContextType` UInt8,
    `ClickSelectType` Int8,
    `ClickOptions` String,
    `ClickGroupBannerID` Int32,
    `OpenstatServiceName` String,
    `OpenstatCampaignID` String,
    `OpenstatAdID` String,
    `OpenstatSourceID` String,
    `UTMSource` String,
    `UTMMedium` String,
    `UTMCampaign` String,
    `UTMContent` String,
    `UTMTerm` String,
    `FromTag` String,
    `HasGCLID` UInt8,
    `FirstVisit` DateTime,
    `PredLastVisit` Date,
    `LastVisit` Date,
    `TotalVisits` UInt32,
    `TraficSource` Nested(
        ID Int8,
        SearchEngineID UInt16,
        AdvEngineID UInt8,
        PlaceID UInt16,
        SocialSourceNetworkID UInt8,
        Domain String,
        SearchPhrase String,
        SocialSourcePage String),
    `Attendance` FixedString(16),
    `CLID` UInt32,
    `YCLID` UInt64,
    `NormalizedRefererHash` UInt64,
    `SearchPhraseHash` UInt64,
    `RefererDomainHash` UInt64,
    `NormalizedStartURLHash` UInt64,
    `StartURLDomainHash` UInt64,
    `NormalizedEndURLHash` UInt64,
    `TopLevelDomain` UInt64,
    `URLScheme` UInt64,
    `OpenstatServiceNameHash` UInt64,
    `OpenstatCampaignIDHash` UInt64,
    `OpenstatAdIDHash` UInt64,
    `OpenstatSourceIDHash` UInt64,
    `UTMSourceHash` UInt64,
    `UTMMediumHash` UInt64,
    `UTMCampaignHash` UInt64,
    `UTMContentHash` UInt64,
    `UTMTermHash` UInt64,
    `FromHash` UInt64,
    `WebVisorEnabled` UInt8,
    `WebVisorActivity` UInt32,
    `ParsedParams` Nested(
        Key1 String,
        Key2 String,
        Key3 String,
        Key4 String,
        Key5 String,
        ValueDouble Float64),
    `Market` Nested(
        Type UInt8,
        GoalID UInt32,
        OrderID String,
        OrderPrice Int64,
        PP UInt32,
        DirectPlaceID UInt32,
        DirectOrderID UInt32,
        DirectBannerID UInt32,
        GoodID String,
        GoodName String,
        GoodQuantity Int32,
        GoodPrice Int64),
    `IslandID` FixedString(16)
)
ENGINE = CollapsingMergeTree(Sign)
PARTITION BY toYYYYMM(StartDate)
ORDER BY (CounterID, StartDate, intHash32(UserID), VisitID)
SAMPLE BY intHash32(UserID)
```

和上一张表的区别只有引擎与排序键：

```sql
ENGINE = CollapsingMergeTree(Sign)                             -- 折叠引擎：用 Sign 列标记「+1 新增 / -1 删除」，后台合并时成对抵消
PARTITION BY toYYYYMM(StartDate)                               -- 同样按月分区
ORDER BY (CounterID, StartDate, intHash32(UserID), VisitID)    -- 排序键多了 VisitID，用来区分同一次访问
SAMPLE BY intHash32(UserID)
```

- 这张表模拟「可更新的会话数据」：想删一条，就再插一条 `Sign = -1` 的相同记录，合并后两条一起消失。
- 所以查询这张表时**不能直接 COUNT(*)**，要写 `sum(Sign)`（后面查询示例会用到）。

### 第四步：把 TSV 灌进表

```bash
clickhouse-client --query "INSERT INTO tutorial.hits_v1 FORMAT TSV" --max_insert_block_size=100000 < hits_v1.tsv
clickhouse-client --query "INSERT INTO tutorial.visits_v1 FORMAT TSV" --max_insert_block_size=100000 < visits_v1.tsv
```

- `--query "INSERT ... FORMAT TSV"`：告诉服务端「我接下来从标准输入送 TSV 格式的数据」，注意 `FORMAT` 在这里声明的是**输入格式**。
- `--max_insert_block_size=100000`：每攒够 10 万行切一个数据块再写盘（默认 1048576）。调小可以降低单次内存峰值，代价是 part 更多。
- `< hits_v1.tsv`：输入重定向，把文件内容接到客户端标准输入。
- 关键前提：**TSV 的列顺序必须和建表时的列顺序一一对应**，少一列、错一列都会直接报类型转换错误或串列。

### 第五步：顺手学会「怎么查参数」

```sql
SELECT name, value, changed, description     -- 参数名、当前值、是否被改过、官方说明
FROM system.settings                         -- 系统表：所有可用设置项及其默认值
WHERE name LIKE '%max_insert_b%'             -- 模糊匹配，找和 max_insert_block 相关的项
FORMAT TSV                                   -- 输出格式，这里声明的是结果怎么打印
```

- `system.settings` 是内置系统表，不需要建，直接查。
- `changed = 0` 表示仍是默认值；`1` 表示被配置或会话改过。
- 以后遇到任何不认识的参数，把 `LIKE` 后面的关键字换掉即可，这是查文档最快的方式。
- 注意区分：`FORMAT` 出现在 `INSERT` 里是**输入格式**，出现在 `SELECT` 末尾是**输出格式**。

### 第六步：OPTIMIZE 强制合并

```bash
clickhouse-client --query "OPTIMIZE TABLE tutorial.hits_v1 FINAL"
clickhouse-client --query "OPTIMIZE TABLE tutorial.visits_v1 FINAL"
```

- 刚导入时，每 10 万行就是一个独立 part，磁盘上很多小文件。
- `OPTIMIZE ... FINAL`：强制把该表**所有分区**合并到底，一个分区只剩一个 part，查询更快、文件更少。
- `FINAL` 是关键：不加它只合并一部分，加了才是「合并成一个」。
- 这是 IO/CPU 密集操作，生产环境别随手跑；日常交给后台 merge 自动完成。表一直在写入时更不要跑。

### 第七步：验证导入结果

```bash
clickhouse-client --query "SELECT COUNT(*) FROM tutorial.hits_v1"     # 预期约 887 万行
clickhouse-client --query "SELECT COUNT(*) FROM tutorial.visits_v1"   # 预期约 168 万行
```

- 数字对得上，说明下载、列顺序、格式声明三件事全对。
- 数字只有零头（比如正好等于块大小 100000 的倍数），通常是文件被截断或导入中途失败。
- 不同版本的示例数据集行数可能略有差异，量级对就行。

## 四、查询示例

数据灌好之后，官方给了两条查询，分别演示「分组聚合」和「条件求和」两种典型 OLAP 写法。

### 4.1 平均停留时长最长的 10 个入口页

```sql
SELECT
    StartURL AS URL,                       -- 起个别名，输出表头更好读
    AVG(Duration) AS AvgDuration           -- 聚合函数：平均停留时长
FROM tutorial.visits_v1
WHERE StartDate BETWEEN '2014-03-23' AND '2014-03-30'   -- 用分区键过滤 → 只扫这一周的分区（分区裁剪）
GROUP BY URL                                -- 按入口页分组
ORDER BY AvgDuration DESC                   -- 按时长倒序
LIMIT 10                                    -- 取前 10
```

要点：`WHERE` 条件用的是分区键 `StartDate`，ClickHouse 直接跳过其他月份的分区，这是列式库最常见的优化手段。

### 4.2 某站点某目标行为的转化率

```sql
SELECT
    sum(Sign) AS visits,                                     -- 折叠引擎里 Sign 求和才是真实条数（-1 表示删除）
    sumIf(Sign, has(Goals.ID, 1105530)) AS goal_visits,      -- 条件求和：只累加「命中目标 1105530」的行
    (100. * goal_visits) / visits AS goal_percent            -- 别名可复用；100. 带小数点，避免整数除法丢精度
FROM tutorial.visits_v1
WHERE CounterID = 912887                                     -- 指定站点
  AND toYYYYMM(StartDate) = 201403                           -- 指定月份，同样命中分区裁剪
  AND domain(StartURL) = 'yandex.ru'                         -- domain() 从 URL 里取域名
```

要点：`sumIf(条件, 值)`、`has(数组, 元素)`、`domain()` 是 ClickHouse 特有的语法糖，写报表时非常省事。


## 五、集群部署

单机跑通后，把同一套结构复制到多台机器，核心是两件事：**分布式表负责把数据和查询分散到各分片，复制表 + ZooKeeper 负责副本之间同步**。

### 5.1 三 分片 · 一 副本：集群拓扑

```xml
<remote_servers>
    <perftest_3shards_1replicas>          <!-- 集群名：后面 Distributed(...) 第一个参数必须和它一字不差 -->
        <shard>                            <!-- 一个分片 = 一份数据 -->
            <replica>                      <!-- 分片内的一个副本；这里每个分片只有一个 -->
                <host>example-perftest01j.yandex.ru</host>   <!-- 该副本所在机器 -->
                <port>9000</port>                            <!-- 副本之间走原生 9000 端口 -->
            </replica>
        </shard>
        <shard>
            <replica>
                <host>example-perftest02j.yandex.ru</host>
                <port>9000</port>
            </replica>
        </shard>
        <shard>
            <replica>
                <host>example-perftest03j.yandex.ru</host>
                <port>9000</port>
            </replica>
        </shard>
    </perftest_3shards_1replicas>
</remote_servers>
```

- 三个 `<shard>` 就是三份不同的数据（分片），数据总和才是全量。
- 每个分片只有一个 `<replica>`，意味着没有冗余：一台挂了，那 1/3 数据就查不到。
- 这段配置**每台机器都要有且内容一致**，通常放在 `/etc/clickhouse-server/config.d/cluster.xml`，不要直接改 `config.xml`（升级会覆盖）。
- 改完不用重启，ClickHouse 会热加载配置。

### 5.2 本地表 + 分布式表

```sql
CREATE TABLE tutorial.hits_local (...) ENGINE = MergeTree() ...   -- 和 hits_v1 完全同结构，只改名字；数据真正落在这台机器上

CREATE TABLE tutorial.hits_all AS tutorial.hits_local              -- AS 复制本地表的完整结构（列 + 引擎声明前的部分）
ENGINE = Distributed(perftest_3shards_1replicas, tutorial, hits_local, rand());
```

`Distributed` 四个参数逐个解释：

| 位置 | 值 | 含义 |
| --- | --- | --- |
| 1 | `perftest_3shards_1replicas` | 用哪套集群拓扑，必须和 `remote_servers` 里的名字一致 |
| 2 | `tutorial` | 各机器上本地表所在的库名 |
| 3 | `hits_local` | 各机器上本地表的名字 |
| 4 | `rand()` | 分片键：随机均摊到三个分片；换成 `intHash32(UserID)` 可让同一用户固定落同一分片 |

关键认知：**分布式表本身不存数据**，它只是一层「路由器 + 视图」，查询时把请求发到各分片的本地表再汇总。

### 5.3 把已有数据分发到集群

```sql
INSERT INTO tutorial.hits_all SELECT * FROM tutorial.hits_v1;
```

- 写入分布式表时，客户端按分片键把每行路由到对应分片的本地表，一次性完成分发。
- 表很大时别用这招，会长时间占用写入链路；官方建议用 `clickhouse-copier` 工具离线重分片。

### 5.4 一 分片 · 三 副本：高可用拓扑

```xml
<remote_servers>
    ...
    <perftest_1shards_3replicas>      <!-- 一个分片，数据只有一份逻辑拷贝 -->
        <shard>
            <replica>                 <!-- 三个副本内容完全相同，互为备份 -->
                <host>example-perftest01j.yandex.ru</host>
                <port>9000</port>
            </replica>
            <replica>
                <host>example-perftest02j.yandex.ru</host>
                <port>9000</port>
            </replica>
            <replica>
                <host>example-perftest03j.yandex.ru</host>
                <port>9000</port>
            </replica>
        </shard>
    </perftest_1shards_3replicas>
</remote_servers>
```

- 三个副本在同一 `<shard>` 下，数据完全相同，任意一台挂掉都不影响查询。
- 生产建议每个分片 2～3 个副本，且分散在不同可用区/机架。

### 5.5 ZooKeeper：副本之间的协调者

```xml
<zookeeper>
    <node>
        <host>zoo01.yandex.ru</host>   <!-- 协调节点 1 -->
        <port>2181</port>              <!-- ZooKeeper 默认端口 -->
    </node>
    <node>
        <host>zoo02.yandex.ru</host>
        <port>2181</port>
    </node>
    <node>
        <host>zoo03.yandex.ru</host>
        <port>2181</port>
    </node>
</zookeeper>
```

- 复制表靠 ZooKeeper 记录「谁是副本、复制到哪一步」，ClickHouse 负责数据一致性。
- 建议独立部署、奇数个节点（3 或 5），不要和 ClickHouse 混布在同一台。

### 5.6 宏：告诉每台机器「我是谁」

```xml
<macros>
    <shard>01</shard>       <!-- 本机属于第几个分片 -->
    <replica>01</replica>   <!-- 本机是该分片的第几个副本 -->
</macros>
```

- 这段**每台机器都不一样**：01 号机是 `01/01`，02 号机可能是 `01/02`。
- 通常放在 `config.d/macros.xml`，复制表建表时的 `{shard}`、`{replica}` 会被自动替换。

### 5.7 建复制表

```sql
CREATE TABLE tutorial.hits_replica (...)
ENGINE = ReplicatedMergeTree(
    '/clickhouse_perftest/tables/{shard}/hits',   -- ZooKeeper 里的路径模板；{shard} 由 macros 替换
    '{replica}'                                    -- 本副本的唯一标识，同样来自 macros
)
...
```

- 同一个分片的**所有副本必须用同一个 ZooKeeper 路径**（因为 `{shard}` 相同），这样它们才知道彼此互为副本。
- 不同分片的路径不同，所以各自独立，不会互相复制。
- 官方原文这里写成了 `ReplcatedMergeTree`（少了个 i），**正确拼写是 `ReplicatedMergeTree`**，照抄会报「未知引擎」。

### 5.8 把本地数据搬进复制表

```sql
INSERT INTO tutorial.hits_replica SELECT * FROM tutorial.hits_local;
```

- 往任意一个副本插入即可，ZooKeeper 会把这次写入异步同步给同分片的其他副本。
- 复制是**异步**的：刚插入后立刻在另一个副本查，可能还看不到，稍等即可。

## 全页命令速查表

| 命令 | 作用 | 章节 |
| --- | --- | --- |
| `sudo service clickhouse-server start` | 启动服务端 | 一 |
| `clickhouse-client` | 进入交互式客户端 | 二 |
| `clickhouse-client -m` | 多行输入，分号才提交 | 二 |
| `clickhouse-client --query='SELECT 1'` | 批处理执行一条 SQL | 二 |
| `clickhouse-client --query "INSERT ... FORMAT TSV" < file.tsv` | 从文件导入 | 二 / 三 |
| `curl ... .xz \| unxz --threads=<核数> > file.tsv` | 下载并解压数据集 | 三 |
| `CREATE DATABASE IF NOT EXISTS tutorial` | 建库（幂等） | 三 |
| `CREATE TABLE ... ENGINE = MergeTree() PARTITION BY ... ORDER BY ...` | 建表核心子句 | 三 |
| `SELECT ... FROM system.settings WHERE name LIKE ...` | 查参数默认值 | 三 |
| `OPTIMIZE TABLE ... FINAL` | 强制合并所有 part | 三 |
| `SELECT COUNT(*) FROM ...` | 验证导入行数 | 三 |
| `sum(Sign)` / `sumIf(Sign, has(...))` | 折叠引擎下的真实计数 | 四 |
| `remote_servers` / `Distributed(...)` | 集群拓扑与分布式表 | 五 |
| `ReplicatedMergeTree(zk_path, replica)` | 复制表 | 五 |

## 易错点 / 报错对照

| `Code: 210. Connection refused` | 服务没启动，或端口写成 8123 | 先 `sudo service clickhouse-server start`，客户端端口用 9000 |
| `Authentication failed` | `--user` / `--password` 不对 | 默认用户 `default`、空密码 |
| 长 SQL 回车后语法错误 | 没开多行模式，回车提前提交了 | 加 `-m` |
| `INSERT` 卡住不返回 | 用了重定向但文件格式和 FORMAT 不匹配 | 确认分隔符与 `FORMAT` 声明一致 |
| 导入报类型转换错误、或数据串列 | TSV 列顺序与建表顺序不一致 | 对照 `DESCRIBE TABLE` 的列顺序检查文件 |
| `OPTIMIZE FINAL` 跑很久、磁盘占用飙升 | 合并是重操作，需要临时空间 | 生产环境交给后台 merge，别手动跑 |
| 分布式表查出 0 行 | 本地表没建、集群名拼错、host/9000 不通 | 先直连各分片查本地表，再核对 `remote_servers` |
| 建复制表报 `Replica already exists` | ZK 路径被别的表占用了 | 换路径，或清理 ZK 中对应节点 |
| 副本之间不同步 | `macros` 配置重复或 `zookeeper` 连不上 | 查 `system.replicas` 的 `is_readonly`、`zookeeper_exception` |

## 动手顺序

1. 启动服务，确认日志出现 `Ready for connections`，交互式连上跑 `SELECT version();`。
2. 依次走完导入七步，确认两张表行数在 887 万 / 168 万量级。
3. 跑两条查询示例，观察带分区键过滤的耗时差异。
4. 需要集群时再从第五部分开始：先只配 `remote_servers` + 分布式表（不配副本），跑通再加 ZooKeeper 和复制表。

## 来源

- 官方中文文档《ClickHouse教程》（旧版「使用教程」整页）：<https://clickhouse.com/docs/zh/getting-started/tutorial>
- 原文 Markdown（ClickHouse 仓库历史版本 `docs/zh/getting-started/tutorial.md`）：<https://github.com/ClickHouse/ClickHouse/blob/77c06447d56fbcb9483047435dc0e03d652f409e/docs/zh/getting-started/tutorial.md>
