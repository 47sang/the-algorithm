# Earlybird 实时搜索引擎详解

> Earlybird 是 X（原 Twitter）基于 Apache Lucene 构建的实时推文搜索引擎，承担两大职责：用户主动搜索推文、以及为 For You 时间线提供网络内推文候选（约占时间线 50% 的内容）。

---

## 一、在推荐系统中的位置

```
For You 时间线请求
        │
        ├── In-Network 候选（约占 50%）
        │       │
        │       ▼
        │   Earlybird 搜索引擎 ← 本文档的主角
        │       │
        │       ▼
        │   轻量级排序器（Light Ranker）
        │       │
        │       ▼
        │   返回给 Home Mixer 进行后续评分
        │
        └── Out-of-Network 候选（约占 50%）
                │
                ▼
            CR-Mixer / SimClusters / UTEG
```

**核心数据：** Earlybird 索引了数十亿条推文，在毫秒级延迟下响应搜索请求。它既是搜索功能的后端，也是推荐系统的第一大候选来源。

---

## 二、技术框架解读（给 Spring Boot 开发者）

> 这个项目**不是**用 Spring Boot 写的，而是使用 Twitter 自研的一套技术栈。如果你只熟悉 Spring Boot，下面的对照表能帮你快速理解这个项目的运行方式。

### 2.1 框架对照表

| 你熟悉的 Spring Boot | 这个项目使用的 |
|---|---|
| `@SpringBootApplication` | `extends AbstractTwitterServer` |
| 嵌入式 Tomcat 监听 HTTP | **Finagle** 监听 Thrift RPC |
| `@RestController` + `@GetMapping` | 实现 Thrift 自动生成的 `ServiceIface` 接口 |
| `@Autowired` 依赖注入 | 手工通过工厂类 new 对象（`EarlybirdWireModule`） |
| `application.yml` 配置文件 | 命令行 Flag + `EarlybirdConfig` 配置 |
| Maven / Gradle 构建 | **Bazel** 构建 |
| `main()` 自动启动内嵌容器 | `main()` 手动启动 Finagle 监听器 |

### 2.2 启动流程对照

**Spring Boot 的写法：**

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**本项目的写法：**

```java
// 第一步：JVM 入口（EarlybirdMain.java）
public class EarlybirdMain {
    public static void main(String[] args) {
        new Earlybird().main(args);  // 启动 Twitter Server
    }
}

// 第二步：继承 AbstractTwitterServer（Earlybird.java）
// 相当于 Spring Boot 的 @SpringBootApplication
public class Earlybird extends AbstractTwitterServer {

    @Override
    public void preMain() {
        // 相当于 Spring Boot 的 @PostConstruct
        // 初始化配置、创建 EarlybirdServer 实例
    }

    @Override
    public void main() {
        // 相当于 Spring Boot 启动完成后的运行阶段
        // 启动 Thrift RPC 服务，开始接受请求
    }
}
```

`AbstractTwitterServer` 就相当于 Spring Boot 的 `SpringApplication`——它负责生命周期管理（启动、运行、关闭），只不过不是通过注解驱动，而是通过继承并覆写方法。

### 2.3 请求处理对照

**Spring Boot 的写法：**

```java
@RestController
public class SearchController {
    @Autowired SearchService searchService;

    @GetMapping("/search")
    public SearchResult search(@RequestParam String query) {
        return searchService.search(query);
    }
}
```

**本项目的写法：**

```java
// 实现 Thrift 自动生成的接口（相当于 @RestController）
public class EarlybirdServer implements EarlybirdService.ServiceIface {

    // 相当于 @GetMapping("/search")
    @Override
    public Future<EarlybirdResponse> search(EarlybirdRequest request) {
        return futurePoolManager.apply(() -> doSearch(request));
    }
}
```

核心区别：Spring Boot 用 HTTP + JSON 通信，本项目用 **Thrift RPC**（一种比 HTTP 更高效的二进制通信协议）。`Future` 是 Finagle 的异步返回值，概念上等同于 Spring 中的 `CompletableFuture`。

### 2.4 依赖注入对照

**Spring Boot 的写法（容器帮你管对象）：**

```java
@Service
public class SearchService {
    @Autowired
    private IndexManager indexManager;  // Spring 自动注入
}
```

**本项目的写法（没有 DI 框架，纯手工组装）：**

```java
// EarlybirdWireModule 就是一个手工写的工厂类
// 每个 provide*() 方法相当于 Spring 的 @Bean 方法
public class EarlybirdWireModule {
    public PartitionManager providePartitionManager() {
        return new PartitionManager(provideSegmentManager(), ...);
    }
    public SegmentManager provideSegmentManager() {
        return new SegmentManager(provideConfig(), ...);
    }
}

// EarlybirdServerFactory 把所有组件组装起来
// 相当于 Spring 的 ApplicationContext 启动时做的事情
public class EarlybirdServerFactory {
    public EarlybirdServer create() {
        EarlybirdWireModule module = new EarlybirdWireModule();
        return new EarlybirdServer(
            module.providePartitionManager(),
            module.provideScoringModelsManager(),
            ...
        );
    }
}
```

本质上就是把 `@Autowired` 换成了**构造函数传参**。Spring Boot 是"容器帮你 new"，这里是"你自己 new"。

### 2.5 构建系统对照

**Spring Boot 用 Maven：**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

```bash
mvn clean package
java -jar target/app.jar
```

**本项目用 Bazel：**

```python
# BUILD 文件（相当于 pom.xml）
jvm_binary(
    name = "earlybird",
    main = "com.twitter.search.earlybird.EarlybirdMain",
    deps = [
        "//src/java/com/twitter/search/earlybird:earlybird_lib",
        "//3rdparty/java/twitter-server-internal",
        "//3rdparty/java/finagle-core",
    ]
)
```

```bash
bazel build //src/java/com/twitter/search/earlybird:earlybird
```

Bazel 是 Google 开发的构建工具，比 Maven 快得多（支持增量编译、分布式构建），但学习曲线陡峭。本项目根目录没有 `WORKSPACE` 文件，因此实际上**无法直接编译**——它依赖 Twitter 内部的依赖仓库。

### 2.6 一句话总结

这个项目用的是 **Twitter Server + Finagle + Thrift + Bazel**，和 **Spring Boot + Tomcat + HTTP + Maven** 是同一层的不同技术栈。**核心逻辑（搜索引擎、评分算法、数据结构）与框架无关**——如果你只关注算法部分，完全可以跳过框架层的代码，直接看业务类（如 `LinearScoringFunction`、`EarlybirdSearcher` 等）。

---

## 三、集群架构

整个推文索引被拆分为三套集群：

| 集群 | 覆盖范围 | 用途 |
|------|----------|------|
| Realtime | 最近约 7 天的公开推文 | 实时搜索、时间线候选 |
| Protected | 最近约 7 天的受保护推文 | 私密账户推文搜索 |
| Archive（全量） | 有史以来所有推文（延迟约 2 天） | 历史搜索 |

每套集群内部再做**水平分区（Partition）**，每个分区持有一部分索引，并有副本保证高可用。

### 请求路由

```
客户端请求
    │
    ▼
SuperRoot（超级根节点，按请求类型路由）
    │
    ├──→ Realtime Root  → 扇出到所有 Realtime 分区节点
    ├──→ Protected Root → 扇出到所有 Protected 分区节点
    └──→ Archive Root   → 扇出到所有 Archive 分区节点
                                │
                                ▼
                        各分区节点并行搜索
                                │
                                ▼
                        Root 层合并结果（归并排序取 Top-K）
```

**路由依据：** 请求中的 `EarlybirdRequestType` 决定路由目标：
- `RECENCY` — 按时间排序的最新结果
- `RELEVANCE` — 按相关性评分排序
- `TOP_TWEETS` — 热门推文排序
- `FACETS` — 分面统计（如按用户、话题聚合）
- `TERM_STATS` — 词频统计

---

## 四、索引构建（写路径）

### 3.1 完整写入流程

```
用户发推 / 转推 / 点赞 / 回复
        │
        ▼
Ingester 摄取管道（src/java/com/twitter/search/ingester/）
  · 从 Kafka 消费原始推文事件
  · 提取字段：文本内容、用户ID、标签、链接、语言、媒体等
  · 文本分词和归一化处理
  · 写入中间 Kafka Topic
        │
        ▼
Earlybird Kafka Consumer（BalancingKafkaConsumer）
  · 按推文ID 哈希分配到对应分区
        │
        ▼
PartitionWriter.indexTVE()
  · 判断事件类型：INSERT（新推文）还是 UPDATE（更新）
  · INSERT → TweetCreateHandler.handleTweetCreate()
  · UPDATE → TweetUpdateHandler.handleTweetUpdate()
        │
        ▼
TweetCreateHandler
  · 判断当前段是否已满
  · 已满 → 创建新段，触发旧段的后台优化
  · 未满 → 写入当前段
        │
        ▼
SegmentWriter
  · 将 ThriftIndexingEvent 转换为 Lucene Document
  · 通过 DocumentFactory 填充各字段
  · 写入 EarlybirdSegment（内存中的倒排索引）
        │
        ▼
Feature Update Service（特征更新服务）
  · 实时更新参与度计数（转发、点赞、回复数）
  · 不重建索引，直接更新列式存储字段
```

**源码位置：**
- [PartitionWriter.java](src/java/com/twitter/search/earlybird/partition/PartitionWriter.java) — 第 80 行：`indexTVE()` 方法，根据事件类型分发到创建或更新处理器
- [TweetCreateHandler.java](src/java/com/twitter/search/earlybird/partition/TweetCreateHandler.java) — 段的生命周期管理、新推文路由
- [SegmentWriter.java](src/java/com/twitter/search/earlybird/partition/SegmentWriter.java) — 将推文转换为 Lucene Document 并写入段

### 3.2 段（Segment）的生命周期

段是索引组织的基本单位。每个段包含一段连续推文ID 范围内的所有推文。

```
创建阶段：TweetCreateHandler.createNewSegment()
    │ 创建一个空的 OptimizingSegmentWriter
    │
活跃写入阶段：新推文持续写入当前段
    │
    ▼ （段已满，或推文ID 超出当前段范围）
    │
优化阶段：OptimizingSegmentWriter.startOptimization()
    │ 后台线程异步执行
    │ 倒排列表压缩（PackedInts 编码）
    │ 文档ID 重排序（提升缓存命中率）
    │ 词表优化（最小完美哈希 / FST）
    │ 优化期间读写不阻塞：新写入进未优化区，读操作同时读取两个区
    │
    ▼
持久化阶段：SegmentHdfsFlusher
    │ 将优化后的段快照写入 HDFS
    │
加载阶段：EarlybirdIndexLoader
    · 节点重启时从磁盘 / HDFS 加载已有段
```

**核心设计亮点：读写不阻塞。** 正在写入的段同时可以响应搜索请求。优化过程在后台线程执行，通过 `OptimizingSegmentWriter` 将读写路径隔离——新数据写入未优化区，查询同时扫描已优化区和未优化区，最终对外透明。

---

## 五、核心数据结构

### 4.1 倒排索引（Inverted Index）

倒排索引是搜索引擎的基石——将"词 → 包含该词的文档列表"的映射关系存储起来。

```
词项（Term）     倒排列表（Posting List）
───────────     ──────────────────────
"推荐"       →  [文档3, 文档17, 文档42, ...]
"算法"       →  [文档1, 文档3, 文档25, ...]
"机器学习"    →  [文档8, 文档17, 文档33, ...]
```

Earlybird 使用两种倒排索引实现：

**实时倒排索引（InvertedRealtimeIndex）**

用于正在写入的活跃段。设计目标是高速写入：
- `TermHashTable` — 自定义哈希表，使用 murmurhash3 定位词项
- `ByteBlockPool` — 字节块池，存储词项文本
- `IntBlockPool` — 整数块池，存储倒排列表（文档ID 序列）

**优化倒排索引（OptimizedMemoryIndex）**

用于已优化完成的只读段。设计目标是查询性能和内存紧凑：
- `MPHTermDictionary` — 最小完美哈希（Minimal Perfect Hash），零冲突的词表查找
- `FSTTermDictionary` — 有限状态转换器（FST），适合前缀匹配场景
- `PackedInts` — 压缩的倒排列表指针，减少内存占用
- `MultiPostingLists` — 针对不同词频的多种倒排列表编码

**源码位置：**
- [InvertedIndex.java](src/java/com/twitter/search/core/earlybird/index/inverted/InvertedIndex.java) — 倒排索引抽象基类
- [InvertedRealtimeIndex.java](src/java/com/twitter/search/core/earlybird/index/inverted/InvertedRealtimeIndex.java) — 实时索引实现
- [OptimizedMemoryIndex.java](src/java/com/twitter/search/core/earlybird/index/inverted/OptimizedMemoryIndex.java) — 优化索引实现

### 4.2 倒排列表的高级编码

倒排列表不是简单的数组，而是根据词频（Document Frequency）采用不同策略：

| 词频类型 | 编码类 | 特点 |
|----------|--------|------|
| 低频词 | `LowDFPackedIntsPacking` | 直接紧凑编码，大多数词属于此类 |
| 高频词 | `HighDFPackedIntsPacking` | 跳表（SkipList）结构，支持 O(log n) 的快速定位 |
| 通用迭代 | `EarlybirdPostingsEnum` / `EarlybirdOptimizedPostingsEnum` | 遍历倒排列表的迭代器 |

### 4.3 列式存储字段（Column-Stride Fields，CSF）

倒排索引负责"哪些文档包含哪些词"，列式字段负责"每个文档的数值属性"。在评分时需要快速读取大量文档的数值特征，列式存储比行式存储高效得多。

```
文档ID    用户声望    语言    转发数    点赞数    回复数
────────────────────────────────────────────────
  1        75       en       120       340       28
  2        43       zh        12        45        3
  3        88       en      4500     12000      890
  ...     ...      ...      ...       ...       ...
```

列式存储按列连续排列，CPU 缓存友好，评分时可以批量读取同一列的值。

**实现类：**
- `ColumnStrideIntIndex` — 整数类型列式字段
- `ColumnStrideLongIndex` — 长整数类型列式字段
- `ColumnStrideByteIndex` — 字节类型列式字段
- `DocValuesManager` — 管理一个段内所有列式字段
- `OptimizedDocValuesManager` / `UnoptimizedDocValuesManager` — 分别对应优化段和实时段

### 4.4 辅助映射结构

```
DocIDToTweetIDMapper    → 内部文档ID ↔ 推文雪花ID（Snowflake ID）
TimeMapper              → 文档ID ↔ 时间戳（用于时间范围过滤）
```

这两个映射使得 Earlybird 可以在 Lucene 的内部文档ID 空间和 Twitter 的推文ID / 时间空间之间高效转换。

---

## 六、搜索执行（读路径）

### 5.1 请求处理全流程

```
请求到达 EarlybirdServer.search()
        │
        ▼
EarlybirdServer.doSearch()
  · 记录请求接收时间
  · 检查线程池是否就绪
  · 提交到异步 Future 池
        │
        ▼
EarlybirdSearcher.search()
  │
  ├── 1. validateRequest()          — 验证请求合法性
  ├── 2. parseEarlybirdRequest()    — 解析查询字符串为查询语法树
  │       │
  │       ├── SerializedQueryParser.parse()  — 解析为 AST
  │       ├── ProtectedOperatorQueryRewriter — 改写受保护推文查询
  │       ├── NamedDisjunctionVisitor        — 替换命名列表
  │       ├── ProximityGroupRewriteVisitor   — 添加邻近度评分组
  │       ├── HighFrequencyTermPairRewriteVisitor — 高频词对改写
  │       └── EarlybirdLuceneQueryVisitor    — 转换为 Lucene Query 对象
  │
  ├── 3. postLuceneQueryProcess()   — 后处理：添加过滤器
  │       · 用户ID 过滤
  │       · 低声望用户过滤（BadUserRepFilter）
  │       · 特定推文ID 要求（RequiredStatusIDsFilter）
  │       · 反社交/空播过滤
  │
  ├── 4. initSearcher()             — 初始化单段或多段搜索器
  │
  └── 5. searchInternal()           — 按查询模式执行搜索
          │
          ├── RECENCY  → processRealtimeQuery()    — 按时间排序
          ├── RELEVANCE → processRelevanceQuery()  — 按评分排序
          ├── TOP_TWEETS → processTopTweetsQuery() — 按热度排序
          ├── FACETS   → processFacetsQuery()      — 分面统计
          └── TERM_STATS → processTermStatsQuery() — 词频统计
```

**源码位置：**
- [EarlybirdServer.java:720](src/java/com/twitter/search/earlybird/EarlybirdServer.java#L720) — `search()` RPC 入口
- [EarlybirdSearcher.java:405](src/java/com/twitter/search/earlybird/EarlybirdSearcher.java#L405) — 核心搜索编排

### 5.2 多段并行搜索

`EarlybirdMultiSegmentSearcher` 负责跨段搜索：

```
查询请求
    │
    ├──→ 段 1（EarlybirdSingleSegmentSearcher）→ 候选结果集 1
    ├──→ 段 2（EarlybirdSingleSegmentSearcher）→ 候选结果集 2
    ├──→ 段 3（EarlybirdSingleSegmentSearcher）→ 候选结果集 3
    │    ...
    └──→ 段 N（EarlybirdSingleSegmentSearcher）→ 候选结果集 N
        │
        ▼
    合并（归并排序取 Top-K）
```

**优化：** `IdTimeRanges` 允许跳过不满足时间范围条件的整个段，避免无效扫描。

---

## 七、评分系统

评分是 Earlybird 最核心的能力之一，决定了哪些推文会被展示给用户。

### 6.1 评分函数架构

所有评分函数继承自 `ScoringFunction` 抽象类：

```
ScoringFunction（抽象基类）
    │
    ├── score(internalDocID, luceneQueryScore) → 对单条命中文档评分
    ├── setNextReader(reader) → 切换到新段时更新上下文
    ├── batchScore(List<BatchHit>) → 批量评分（机器学习模型专用）
    └── explain(reader, docID, luceneScore) → 返回评分解释（调试用）
```

**源码位置：** [ScoringFunction.java](src/java/com/twitter/search/earlybird/search/relevance/scoring/ScoringFunction.java)

### 6.2 评分函数选择

`ScoringFunctionProvider` 根据请求中的 `ThriftScoringFunctionType` 选择评分函数：

```
请求到达
    │
    ▼
DefaultScoringFunctionProvider.getScoringFunction()
    │
    ├── type = LINEAR          → LinearScoringFunction（线性加权）
    ├── type = MODEL_BASED     → ModelBasedScoringFunction（ML 模型）
    │     └── 模型不可用时降级为 LinearScoringFunction
    ├── type = TENSORFLOW_BASED → TensorflowBasedScoringFunction（TensorFlow 模型）
    │     └── TF 引擎不可用时降级为 LinearScoringFunction
    └── type = TOPTWEETS       → LinearScoringFunction（POPULAR 模式）
```

**源码位置：** [ScoringFunctionProvider.java:141](src/java/com/twitter/search/earlybird/search/relevance/scoring/ScoringFunctionProvider.java#L141)

### 6.3 线性评分函数（核心）

这是最常用也是最容易理解的评分函数。它的公式是**多个特征的加权线性组合**：

```
分数 = 0.0001  （基础分数，确保非零）
     + lucene权重 × 文本匹配分
     + 声誉权重 × 用户声望
     + 文本质量权重 × 文本质量分
     + 转发权重 × log2(转发数)
     + 点赞权重 × log2(点赞数)
     + 回复权重 × log2(回复数)
     + 视频播放权重 × 视频播放数
     + 嵌入曝光权重 × 嵌入推文曝光数
     + 嵌入链接权重 × 嵌入链接数
     + 引用权重 × 引用推文数
     + 链接标志权重 × 是否含链接（0/1）
     + 回复标志权重 × 是否为回复（0/1）
     + 关注转发权重 × 是否为关注者的转发（0/1）
     + 可信转发权重 × 是否为可信来源的转发（0/1）
     + 多回复权重 × max(0, 回复数 - 阈值)
     + 查询特定分数
     + 作者特定分数
     + 离线实验特征权重 × 离线实验特征值（最多 N 个槽位）
```

**关键设计细节：**
- 转发、点赞、回复数使用 `log2` 变换，防止头部效应过大（一个 10 万转发的推文不会比 1 万转发的推文好 10 倍）
- 所有权重参数由调用方（Home Mixer 等）通过 `ThriftRankingParams` 传入，可以按场景动态调整
- `querySpecificScore` 和 `authorSpecificScore` 允许对特定查询或特定作者进行加成/惩罚

**源码位置：** [LinearScoringFunction.java](src/java/com/twitter/search/earlybird/search/relevance/scoring/LinearScoringFunction.java)

### 6.4 TensorFlow 模型评分

`TensorflowBasedScoringFunction` 使用 TensorFlow 计算图进行评分：
- 将文档特征打包为稀疏张量（Sparse Tensor）
- 通过 TF 模型前向推理
- 输出预测分数
- 支持批量推理（`batchScore`），一次处理多条候选

比线性函数更灵活，可以捕获特征之间的非线性交互关系。

### 6.5 评分可解释性

`LinearScoringFunction` 实现了 `generateExplanationForScoring()` 方法，可以为每条搜索结果的分数提供详细解释：

```
(MATCH) Linear components, sum of:
  [+] LuceneQueryScore=0.850 weight=0.300
  [+] reputation=75.000 weight=0.020
  [+] text score=0.620 weight=0.500
  [+] retweet count (log2)=3.450 weight=0.100
  [+] fav count (log2)=4.200 weight=0.150
  [+] query specific score adjustment=0.050
```

这对于调试推荐效果和理解模型行为非常有价值。

---

## 八、反作弊过滤（AntiGamingFilter）

### 7.1 设计目的

防止单个用户通过大量发推"霸占"搜索结果。规则很简单：

```
同一用户在搜索结果中最多出现 maxHitsPerUser 条（默认 3 条）
```

### 7.2 豁免机制

**声望（tweepcred）高于阈值的用户可以豁免限制。** tweepcred 是基于 PageRank 算法计算的用户声誉分数，阈值默认为 65。这意味着高影响力用户（如大V、媒体账号）的内容不会被反作弊过滤限制。

### 7.3 白名单机制

如果查询明确指定了某个用户（如 `from:elonmusk`），该用户会被加入白名单，不受 `maxHitsPerUser` 限制。这保证了用户主动搜索特定人时能看到完整结果。

**源码位置：** [AntiGamingFilter.java](src/java/com/twitter/search/earlybird/search/AntiGamingFilter.java)

---

## 九、Thrift 服务接口

### 8.1 服务定义

```thrift
service EarlybirdService {
  string getName(),
  EarlybirdStatusResponse getStatus(),
  EarlybirdResponse search(1: EarlybirdRequest request)
}
```

只有一个核心方法 `search`。

**源码位置：** [earlybird.thrift](src/thrift/com/twitter/search/earlybird/thrift/earlybird.thrift)

### 8.2 请求结构

```
EarlybirdRequest
  ├── ThriftSearchQuery          — 查询主体
  │     ├── serializedQuery      — 序列化的查询字符串
  │     ├── fromUserID           — 搜索者ID（用于个性化）
  │     ├── rankingMode          — 排序模式
  │     ├── resultType           — 结果类型
  │     ├── numResults           — 期望返回数量
  │     ├── ThriftSearchRelevanceOptions — 相关性选项
  │     │     ├── rankingParams  — 评分参数（权重、评分函数类型等）
  │     │     ├── proximityScoring — 是否启用邻近度评分
  │     │     └── perFieldBoosts — 各字段加成
  │     └── collectorParams      — 结果收集器参数
  ├── searchQuery                — 可选的备用查询
  ├── facetRequest               — 分面统计请求
  └── termStatsRequest           — 词频统计请求
```

### 8.3 响应结构

```
EarlybirdResponse
  ├── ThriftSearchResults
  │     └── List<ThriftSearchResult>
  │           ├── id              — 推文ID
  │           ├── metadata        — ThriftSearchResultMetadata
  │           │     ├── score     — 评分
  │           │     ├── language  — 语言
  │           │     └── ...
  │           └── highlights      — 搜索高亮
  ├── facetResults               — 分面统计结果
  └── termStatsResults           — 词频统计结果
```

---

## 十、轻量级排序器（Light Ranker）

Earlybird 返回的候选推文还会经过一个**轻量级排序器**进一步筛选，然后才送入 Home Mixer 的重排器（Heavy Ranker）。

```
Earlybird 返回候选 → Light Ranker 精排 → Home Mixer 重排器（Navi 神经网络）
```

Light Ranker 的训练数据生成和模型评估代码位于：
- [EarlybirdTrainingDataJob.scala](timelines/data_processing/ad_hoc/earlybird_ranking/earlybird_ranking/training_data_generation/EarlybirdTrainingDataJob.scala) — 从 Earlybird 结果生成训练数据
- [EarlybirdModelEvaluationJob.scala](timelines/data_processing/ad_hoc/earlybird_ranking/earlybird_ranking/model_evaluation/EarlybirdModelEvaluationJob.scala) — 评估排序模型效果

Light Ranker 的 Python 训练配置位于：
- [src/python/twitter/deepbird/projects/timelines/](src/python/twitter/deepbird/projects/timelines/)

---

## 十一、推荐阅读路径

### 第一步：理解全局

| 文件 | 关注点 |
|------|--------|
| [search/README.md](src/java/com/twitter/search/README.md) | 搜索系统整体概览 |
| [earlybird/README.md](src/java/com/twitter/search/earlybird/README.md) | Earlybird 架构和目录结构 |

### 第二步：理解写入

| 文件 | 关注点 |
|------|--------|
| [PartitionWriter.java](src/java/com/twitter/search/earlybird/partition/PartitionWriter.java) | Kafka 消费 → 事件分发 |
| [TweetCreateHandler.java](src/java/com/twitter/search/earlybird/partition/TweetCreateHandler.java) | 段创建、推文路由 |
| [OptimizingSegmentWriter.java](src/java/com/twitter/search/earlybird/partition/OptimizingSegmentWriter.java) | 读写不阻塞的优化机制 |

### 第三步：理解数据结构

| 文件 | 关注点 |
|------|--------|
| [InvertedRealtimeIndex.java](src/java/com/twitter/search/core/earlybird/index/inverted/InvertedRealtimeIndex.java) | 实时倒排索引 |
| [OptimizedMemoryIndex.java](src/java/com/twitter/search/core/earlybird/index/inverted/OptimizedMemoryIndex.java) | 优化后倒排索引 |

### 第四步：理解读取和评分

| 文件 | 关注点 |
|------|--------|
| [EarlybirdServer.java](src/java/com/twitter/search/earlybird/EarlybirdServer.java) | 第 720 行起，RPC 入口 |
| [EarlybirdSearcher.java](src/java/com/twitter/search/earlybird/EarlybirdSearcher.java) | 第 405 行起，查询解析和执行 |
| [LinearScoringFunction.java](src/java/com/twitter/search/earlybird/search/relevance/scoring/LinearScoringFunction.java) | 线性评分公式 |
| [ScoringFunctionProvider.java](src/java/com/twitter/search/earlybird/search/relevance/scoring/ScoringFunctionProvider.java) | 评分函数选择和降级 |
| [AntiGamingFilter.java](src/java/com/twitter/search/earlybird/search/AntiGamingFilter.java) | 反作弊过滤 |

### 第五步：理解接口

| 文件 | 关注点 |
|------|--------|
| [earlybird.thrift](src/thrift/com/twitter/search/earlybird/thrift/earlybird.thrift) | 服务接口定义、请求/响应结构 |

---

## 十二、二次开发要点

### 最有借鉴价值的设计

**（1）段的实时优化机制**
写入中的段可以同时被查询，后台线程对已满段做压缩优化，全程读写不阻塞。这个设计思路对任何需要实时索引的系统都有参考价值。

**（2）评分函数的可插拔架构**
通过 `ScoringFunctionProvider` 工厂模式，可以在运行时切换不同的评分策略（线性、ML 模型、TensorFlow），且自动降级。这种设计保证了模型上线不影响可用性。

**（3）反作弊过滤器**
`AntiGamingFilter` 的思路——限制单用户出现次数 + 声望豁免 + 查询白名单——可以直接迁移到任何内容平台。

**（4）Feature Update Service**
参与度计数（点赞、转发）通过独立的特征更新服务实时注入索引，不需要重建整个索引。这是一种高效的"热更新"机制。

### 扩展方向

| 扩展点 | 思路 |
|--------|------|
| 自定义评分函数 | 继承 `ScoringFunction`，注册到 `ScoringFunctionProvider` |
| 新的字段类型 | 在 `EarlybirdFieldConstant` 中定义新字段，通过 CSF 存储 |
| 索引优化策略 | 修改 `IndexOptimizer` 的压缩和排序策略 |
| 查询改写 | 实现新的 `Visitor`，在查询解析阶段改写查询树 |
| 集群路由策略 | 修改 `SuperRootRequestTypeRouter` 的路由逻辑 |
