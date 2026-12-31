# 09 TwHIN 稠密嵌入与 representation-manager/scorer

> 一句话定位：本篇讲透"稠密嵌入"流派在 X 推荐系统中的角色——TwHIN 将异构实体（用户/推文）编码成稠密向量，representation-manager 作为统一 facade 管理嵌入的检索与缓存，representation-scorer 负责计算嵌入间的相似度分数。读完你将理解稠密与稀疏嵌入的互补关系，以及"嵌入即服务"这一基础设施设计模式。

> 📌 与你已有笔记的关系：`second-brain/foryou-pipeline-architecture-lessons.md` 的思想 4（特征/嵌入服务化）已提炼了核心要点。本篇是它的**教学展开版**——从零基础讲稠密嵌入是什么，再逐层剖析 representation-manager 和 representation-scorer 的源码实现。同时与第 08 篇 SimClusters 稀疏嵌入形成对比阅读。

---

## 🎯 本篇你将学到

- 稠密嵌入是什么——与第 08 篇稀疏嵌入的对比：表达力、检索方式、可解释性、存储成本
- TwHIN（异构信息网络嵌入）的核心思想：为什么把用户和推文放进同一个向量空间
- representation-manager 的 facade 设计：如何屏蔽底层存储介质（Manhattan KV），让消费者只关心"我要哪个实体的哪种嵌入"
- 三级缓存（Off-heap 内存 -> Memcache -> Manhattan）的延迟递减策略
- representation-scorer 的打分逻辑：9 种相似度算法（余弦、点积、对数余弦、欧氏距离、Jaccard 等）如何统一成 facade
- 嵌入版本一致性为什么是基础设施层的核心价值

---

## 🧠 核心概念

### 稠密嵌入：给每个实体一个"语义指纹"

你刷 X 时，系统需要判断"这条推文和你最近点赞的那些推文像不像"。怎么量化"像不像"？一个经典办法是**把实体（用户/推文）映射到高维向量空间中的点**，用向量之间的距离衡量相似度。

**稠密嵌入**（Dense Embedding）指的就是这个向量的每个维度都有值。比如 TwHIN 把每个用户和每条推文编码成一个 200 维的浮点数向量，形如 `[0.03, -0.17, 0.42, ..., 0.08]`。这个向量就是实体的"语义指纹"——两个实体的向量越接近（余弦相似度越高），说明它们在语义上越相关。

用 Java 做类比：你熟悉的 `HashMap` 用 `hashCode()` 把对象映射到一个整数，但哈希码只判断"相等"，不判断"相似"。稠密嵌入进了一步——它把对象映射到一个连续空间，空间中的距离直接反映语义相似度，类似于 `Comparator` 的 `compareTo` 天然支持"介于两者之间"的概念。

### 稠密 vs 稀疏（本篇灵魂，与第 08 篇对比阅读）

| 维度 | 稀疏嵌入（SimClusters） | 稠密嵌入（TwHIN） |
|---|---|---|
| 向量形态 | 高维（如 145k 维），但大部分维度为 0，每个实体仅少量非零簇 | 中低维（如 200 维），每个维度都有值 |
| 表达力 | 每个维度代表一个"社区簇"，语义明确——"这个用户属于科技社区权重 0.6" | 每个维度无明确含义，但整体能捕捉细粒度语义——"这两个用户虽然不属于同一社区，但品味相似" |
| 检索方式 | 倒排索引（按簇 ID 检索，和全文检索类似） | 近似最近邻搜索（ANN），基于余弦相似度 |
| 可解释性 | 强——"因为你和用户 A 都归属于科技社区" | 弱——"因为向量相似度 0.87"（但说不清为什么） |
| 存储成本 | 低（每实体几个到几十个权重值） | 高（每实体 200 个浮点数） |
| 计算成本 | 低（稀疏矩阵乘法） | 高（稠密矩阵乘法，需要 GPU 加速） |

**重点**：两者不是替代关系，而是互补。稀疏嵌入擅长"找到同社区的人"（粗粒度召回），稠密嵌入擅长"找到品味相似但跨社区的人"（细粒度排序特征）。X 的 For You 时间线中两者同时使用——稀疏嵌入用于召回（第 08 篇），稠密嵌入作为特征输入精排模型（本篇）。

### TwHIN：异构信息网络嵌入

**TwHIN**（Twitter Heterogeneous Information Network）的核心思想是：把**不同类型的实体**（用户、推文、话题、视频等）和它们之间的**多种关系**（关注、点赞、转发、点击等）编码到**同一个**向量空间中。

传统嵌入方法通常只处理同构网络（只有用户-用户关注关系）。TwHIN 的突破在于**异构**——它把用户和推文这两类不同的实体放在同一个向量空间里，让"用户-推文"的相似度可以直接计算。这就像把"苹果"和"橘子"都映射到同一个坐标系，比较它们时不需要先翻译成同一类东西。

> ⚠️ **防编造声明**：TwHIN 的训练代码（网络结构、负采样策略、损失函数）在外部仓库 `the-algorithm-ml`，本仓库不包含。本仓库只包含"嵌入的消费方"——home-mixer 如何将 TwHIN 嵌入作为特征输入精排模型（`TwhinEmbeddingsAdapter`），以及 representation-manager 的统一检索接口。以下只讲嵌入的检索与消费，不编造训练细节。

### representation-manager：嵌入的"统一服务台"

如果把嵌入比作图书馆里的书，`representation-manager` 就是**统一服务台**——你不需要知道每本书在哪个仓库（Manhattan 的哪个分片）、有没有复印本（缓存）、版本号是什么，只需要说"我要用户 123 的 FavBasedProducer 嵌入，版本 Model20m145k2020"，服务台帮你找到并返回。

这个设计本质上和你熟悉的 Spring 依赖注入是同一套思想——**把"资源获取"和"资源使用"解耦**。就像 `@Autowired` 让你不关心 Bean 是怎么创建的，`representation-manager` 让消费者不关心嵌入存在哪个 KV 存储里。

### representation-scorer：嵌入的打分引擎

有了两个实体的嵌入向量，下一步就是**算它们有多相似**。`representation-scorer` 就是专门的打分引擎——给定两个实体（用户-推文 / 推文-推文 / 用户-用户），取它们的嵌入向量，算相似度分数，返回一个 `double` 值。

这个分数在推荐系统中的用途很广：召回阶段判断候选推文和用户近期的互动推文是否相似；排序阶段作为精排模型的输入特征；多种召回源的结果融合时作为归一化权重。

---

## 🔍 源码剖析

### representation-manager 的 Column 架构：一个 Col = 一个嵌入查询端点

`RepresentationManagerFedServer`（`representation-manager/server/.../RepresentationManagerFedServer.scala:33-39`）注册了 4 个 Column，每个 Column 对应一类实体的嵌入查询：

```scala
// representation-manager/server/.../RepresentationManagerFedServer.scala:33-39
override def columns: Seq[Class[_ <: StratoFed.Column]] =
  Seq(
    classOf[TweetSimClustersEmbeddingCol],     // 推文嵌入
    classOf[UserSimClustersEmbeddingCol],      // 用户嵌入
    classOf[TopicIdSimClustersEmbeddingCol],   // 话题嵌入
    classOf[LocaleEntityIdSimClustersEmbeddingCol] // 地域实体嵌入
  )
```

每个 Column 是一个独立端点，用 `StratoFed.Column` 框架暴露。以 `UserSimClustersEmbeddingCol`（`representation-manager/server/.../columns/user/UserSimClustersEmbeddingCol.scala:25-73`）为例：

```scala
// representation-manager/server/.../columns/user/UserSimClustersEmbeddingCol.scala:25-27,59-71
class UserSimClustersEmbeddingCol @Inject() (embeddingStore: UserSimClustersEmbeddingStore)
    extends StratoFed.Column("recommendations/representation_manager/simClustersEmbedding.User")
    with StratoFed.Fetch.Stitch {
  // ...
  override def fetch(key: Key, view: View): Stitch[Result[Value]] = {
    val embeddingId = SimClustersEmbeddingId(
      view.embeddingType,    // 哪种嵌入类型（如 FavBasedProducer）
      view.modelVersion,     // 哪个模型版本（如 Model20m145k2020）
      InternalId.UserId(key) // 哪个用户
    )
    storeStitch(embeddingId)
      .map(embedding => found(embedding))
      .handle { case stitch.NotFound => missing }
  }
}
```

**关键设计**：`Key` 只是实体 ID（`Long`），而 `View`（`SimClustersEmbeddingView`）携带了**嵌入类型**和**模型版本**。这让同一个 Column 端点可以服务多种嵌入类型——消费者通过 `View` 参数选择"要哪种嵌入"，而不是每个嵌入类型开一个端点。类比 Spring 中同一个 `@RestController` 通过 `@RequestParam` 区分不同业务场景。

### 客户端 StoreBuilder：封装缓存策略的工厂

`StoreBuilder`（`representation-manager/client/.../StoreBuilder.scala:27-208`）是客户端侧的嵌入存储工厂。它封装了三件事：

1. **通过 Strato 客户端连接到 representation-manager 的 Column 端点**（第 47-52 行）
2. **根据 `ClientConfig` 决定是否启用进程内缓存**（第 181-205 行的 `addCacheLayer` 方法）
3. **支持两种 key 格式**：直接用实体 ID（`Long`），或用 `SimClustersEmbeddingId`（含嵌入类型+版本）

```scala
// representation-manager/client/.../StoreBuilder.scala:44-55
def buildSimclustersTweetEmbeddingStore(
  embeddingColumnView: SimClustersEmbeddingView
): ReadableStore[Long, SimClustersEmbedding] = {
  val rawStore = StratoFetchableStore
    .withView[Long, SimClustersEmbeddingView, ThriftSimClustersEmbedding](
      stratoClient, SimclustersTweetColPath, embeddingColumnView)
    .mapValues(SimClustersEmbedding(_))
  addCacheLayer(rawStore, embeddingColumnView)
}
```

`addCacheLayer`（第 181-205 行）根据 `ClientConfig` 决定是否加一层 `ObservedCachedReadableStore`（进程内缓存）。如果配置了 `EnabledInMemoryCacheParams`（含 TTL、最大 key 数量、缓存名称），就用 Guava Cache 包装一层；否则直接返回带监控的 `ObservedReadableStore`。

### 三级缓存：延迟的递减策略

嵌入存储的完整缓存链是这样的：

```
消费者请求
  │
  ▼
① 进程内缓存（Off-heap Guava Cache）
  │  TTL: 10 分钟（推文）~ 12 小时（用户）
  │  命中率最高，延迟 ≈ 0
  ▼
② Memcache（Twemcache 分布式缓存）
  │  TTL: 10 分钟（推文）~ 12 小时（用户）
  │  延迟 ≈ 0.1-0.5ms
  ▼
③ Manhattan KV（持久化存储）
  │  延迟 ≈ 1-5ms
  ▼
返回嵌入向量
```

**为什么需要三级？** 每一跳 RPC 的延迟不同。第一级（进程内）几乎零延迟，但容量有限、进程重启后清空；第二级（Memcache）跨进程共享，多实例共享缓存、延迟略高；第三级（Manhattan）是持久化存储，延迟最高但永远可用。**本质是用空间换时间**——把热点嵌入推到离计算越近的地方。

源码体现：`MemCacheConfig`（`representation-manager/server/.../common/MemCacheConfig.scala:43-97`）维护了一个 `(EmbeddingType, ModelVersion) -> MemCacheParams` 的映射表，不同嵌入类型有不同的 TTL 策略——推文嵌入变化快（10 分钟），用户嵌入相对稳定（12 小时）。

### representation-scorer 的 ScoreStore：9 种算法的统一 facade

`ScoreStore`（`representation-scorer/server/.../scoreStore/ScoreStore.scala`）是打分层的核心。它内部维护了 9 种独立的相似度计算存储（`readableStores`），通过 `ScoreFacadeStore` 统一暴露：

```scala
// representation-scorer/server/.../scorestore/ScoreStore.scala:133-165
val uniformScoringStore: ReadableStore[ScoreId, Score] =
  ScoreFacadeStore.buildWithMetrics(
    readableStores = Map(
      ScoringAlgorithm.PairEmbeddingCosineSimilarity -> ...,
      ScoringAlgorithm.PairEmbeddingDotProduct -> ...,
      ScoringAlgorithm.PairEmbeddingJaccardSimilarity -> ...,
      ScoringAlgorithm.PairEmbeddingEuclideanDistance -> ...,
      ScoringAlgorithm.PairEmbeddingManhattanDistance -> ...,
      ScoringAlgorithm.PairEmbeddingLogCosineSimilarity -> ...,
      ScoringAlgorithm.PairEmbeddingExpScaledCosineSimilarity -> ...,
      ScoringAlgorithm.CertoNormalizedCosineScore -> ...,
      ScoringAlgorithm.CertoNormalizedDotProductScore -> ...,
    ),
    aggregatedStores = Map(
      ScoringAlgorithm.WeightedSumTopicTweetRanking -> ...,
      ScoringAlgorithm.CortexTopicTweetLabel -> ...,
    ),
    statsReceiver = stats
  )
```

**关键设计**：`ScoreId` 这个 key 里包含了所有决策信息：
- `algorithm`：用哪种相似度算法
- `internalId`：包含两个 `SimClustersEmbeddingId`（每个含 entityId + embeddingType + modelVersion），组成一对要比较的嵌入

这意味着**一次查分请求就自描述了"用什么算法、比哪两个实体、用哪个版本的嵌入"**——消费者不需要知道底层怎么算的，只需要构造正确的 `ScoreId`。

### 两种查询模式：单次 vs 批量

`representation-scorer` 提供了两种 Column：

- **`ScoreColumn`**（`representation-scorer/server/.../columns/ScoreColumn.scala:18-48`）：单次查询，key 是 `ScoreId`，返回一个 `Score`。适合"我只想判断这个用户和这条推文像不像"。
- **`ListScoreColumn`**（`representation-scorer/server/.../columns/ListScoreColumn.scala:29-116`）：批量查询，key 是 `ListScoreId`（一个 target + 多个 candidateId），返回 `ListScoreResponse`（含有序分数列表）。适合"给这个用户从 1000 条候选推文中挑最像的"。

`ListScoreColumn.fetch` 的核心逻辑（第 74-101 行）：把 `ListScoreId` 展开成多个 `ScoreId`，调用 `scoreStore.uniformScoringStore.multiGet` 批量查分，再按候选 ID 收集结果。这比循环调用 `ScoreColumn` 少了很多次 RPC。

### 从嵌入到特征：消费方的视角

TwHIN 嵌入最终作为精排模型的输入特征。`TwhinEmbeddingsAdapter`（`home-mixer/server/.../adapters/twhin_embeddings/TwhinEmbeddingsAdapter.scala:11`，本身是个 `trait`，由多个子适配器实现）按作者/用户/推文等维度定义了多种 TwHIN 嵌入特征，包括：

- 作者维度：`TwhinAuthorFollowEmbeddingsFeature`（作者关注嵌入）
- 用户维度：`TwhinUserEngagementEmbeddingsFeature`（用户互动嵌入）、`TwhinUserFollowEmbeddingsFeature`（用户关注嵌入）、`TwhinUserPositiveEmbeddingsFeature`（用户正向嵌入）
- 推文维度：`TwhinTweetEmbeddingsFeature`（推文嵌入）、`TwhinVideoEmbeddingsFeature`（视频嵌入）

每个 Adapter 负责将嵌入的 `FloatTensor` 设置到 `RichDataRecord` 中，供后续的 Navi 精排模型使用。这说明 TwHIN 嵌入在本仓库的角色是**排序特征**而非**召回索引**——这和第 08 篇 SimClusters 的用法（ANN 召回）形成了清晰的对比。

---

## 📐 图解

### 嵌入基础设施全景：从存储到消费

```mermaid
flowchart TD
    subgraph 离线训练["离线训练（外部仓库 the-algorithm-ml）"]
        TW["TwHIN 训练<br/>异构信息网络嵌入"]
        SC["SimClusters 训练<br/>社区检测+稀疏嵌入"]
    end

    TW -->|"写入稠密向量"| MH["Manhattan KV<br/>持久化存储"]
    SC -->|"写入稀疏向量"| MH

    subgraph representation-manager["representation-manager 统一 facade"]
        MC["Memcache<br/>分布式缓存"]
        RMS["RMS Columns<br/>Tweet/User/Topic/LocaleEntity"]
        RMS -->|"查缓存"| MC
        MC -->|"miss"| MH
    end

    subgraph 消费方["嵌入消费方"]
        RS["representation-scorer<br/>相似度打分"]
        HM["home-mixer<br/>特征水合（TwhinEmbeddingsAdapter）"]
        CM["cr-mixer<br/>候选召回"]
    end

    RS -->|"查嵌入"| RMS
    HM -->|"查嵌入"| RMS
    CM -->|"查嵌入"| RMS

    RS -->|"相似度分数"| HM
    HM -->|"特征向量"| NR["Navi 精排模型"]
```

### 稠密 vs 稀疏嵌入的互补关系

```mermaid
flowchart LR
    subgraph 稀疏嵌入流程["稀疏嵌入（SimClusters）"]
        SE["SimClusters 嵌入<br/>145k 维，每实体少量非零簇"] --> ANN["ANN 近似最近邻搜索<br/>按簇 ID 检索"]
        ANN --> RC["召回候选<br/>粗粒度：同社区的人"]
    end

    subgraph 稠密嵌入流程["稠密嵌入（TwHIN）"]
        DE["TwHIN 嵌入<br/>200 维，全部有值"] --> SIM["余弦相似度计算<br/>representation-scorer"]
        SIM --> FT["排序特征<br/>细粒度：品味相似但跨社区"]
    end

    RC -->|"候选池"| FT
    FT -->|"带特征候选"| RK["精排（Navi）"]
```

---

## 🎓 设计精妙之处与可借鉴点

1. **嵌入的"统一 facade"模式**。`representation-manager` 把底层 Manhattan KV、Memcache、进程内缓存三层全部屏蔽，消费者只看到 `ReadableStore[SimClustersEmbeddingId, SimClustersEmbedding]` 这一个接口。可借鉴：任何需要统一管理多种存储后端的场景——Redis + MySQL + 本地缓存的统一访问层。

2. **ScoreId 的自描述性**。一个 `ScoreId` 包含了算法、两个实体的嵌入类型和版本——请求本身就自描述了"要算什么"。这避免了"消费者和服务端约定算法"的隐式耦合。可借鉴：API 设计时把全部决策信息编码进请求参数，而非依赖服务端默认值。

3. **Column 的 View 参数设计**。同一个 Column 端点通过 `View`（含 `embeddingType` + `modelVersion`）区分不同嵌入类型，不需要为每种嵌入开新端点。可借鉴：REST API 中用查询参数区分同一资源的不同视图，而非为每个视图开新 URL。

4. **嵌入版本一致性是基础设施层的事**。`representation-manager` 强制所有消费者声明 `modelVersion`，确保召回用的嵌入和排序用的嵌入来自同一个训练产出的嵌入空间。这正是 `second-brain` 思想 4 的核心价值——如果各服务各自管理嵌入版本，v1 和 v2 的嵌入空间不对齐，相似度计算毫无意义。

---

## ⚠️ 常见坑与注意事项

- **误以为稠密嵌入一定比稀疏嵌入好**：稠密嵌入表达力强，但不可解释、存储和计算成本更高。在候选池极大的召回阶段，稀疏嵌入的倒排索引检索效率远高于稠密嵌入的 ANN 搜索。选型要看阶段——召回用稀疏，排序用稠密。
- **忽略嵌入版本一致性**：如果召回服务用 v1 嵌入做 ANN 检索，排序服务用 v2 嵌入做特征，两个嵌入空间不对齐，排序分数会系统性地偏离真实相关性。`representation-manager` 通过强制声明 `modelVersion` 来解决这个问题。
- **缓存 TTL 设置不当**：推文嵌入变化快（新推文、新互动），TTL 设太长会导致排序基于过时嵌入；用户嵌入相对稳定，TTL 设太短会导致不必要的 Manhattan 穿透。X 的配置是推文 10 分钟、用户 12 小时。
- **把嵌入相似度直接当最终排序分数**：嵌入相似度只衡量"语义相似"，不衡量"用户会不会互动"——后者还需要考虑时效性、作者权威性、多样性等。嵌入相似度应作为精排模型的**输入特征**之一，而非最终决策依据。

---

## 🏋️ 刻意练习：缺陷预演

> 说明：以下练习请**先自己想 2 分钟**再展开参考思路。文档是地图，不是肌肉——"想"这个动作只能你自己做。

### 练习 1｜如果不用 representation-manager facade，各服务直接读 Manhattan

- 🔴 **反模式预演**：你决定简化架构，让 cr-mixer（召回）和 home-mixer（排序）各自直接连 Manhattan 读嵌入。三个月后，嵌入团队升级了模型版本（从 v2020 到 v2025），需要做灰度切换。请描述：你需要改哪些服务的代码？如果灰度期间两个服务用的版本不一致，会发生什么故障？用户会看到什么？
- 🟡 **陷阱预判**：即使你通过配置中心同步了版本号，两个服务的部署时间差（比如 5 分钟）也会导致短期内版本不一致。在这个窗口期，排序模型收到的嵌入特征和召回阶段用的嵌入不在同一空间，排序分数会系统性地失效——用户可能看到大量"看似相关实则不相关"的推文。
- 💡 **参考思路**：facade 的核心价值不是"省代码"，而是**版本一致性的强制执行点**。所有消费者通过同一个 facade 获取嵌入，模型版本切换只需改 facade 一处配置，且可以做到原子切换（先双写、再切读）。

### 练习 2｜如果只用一级缓存（进程内），不用 Memcache

- 🔴 **反模式预演**：你的服务有 100 个实例，每个实例各自维护进程内缓存。一个热门用户的嵌入被所有实例请求，但因为每个实例的缓存独立，Manhattan 需要承受 100 次同样的查询。请估算：如果 Manhattan 的 QPS 容量是 10 万，这 100 次查询占总容量的比例？如果类似的热门实体有 1000 个呢？
- 💡 **参考思路**：100 实例 × 1000 热门实体 × 每实体每小时被查询 100 次 = 每小时 1000 万次查询，全部穿透到 Manhattan。Memcache 作为共享缓存层，把 100 个实例的查询合并成 1 次（命中后 99 次从 Memcache 取），大幅降低下游压力。**多级缓存的本质是"查询源头越靠近下游，越需要合并"**。

### 练习 3｜如果不用 ScoreId 自描述，而是用隐式约定

- 🔴 **反模式预演**：你设计打分 API 时，只传两个实体 ID 和一个"算法类型"枚举。模型版本和嵌入类型由服务端配置中心决定。某天，嵌入团队上线了新版本，改了配置中心的值。但召回服务用的嵌入是离线批量预计算的（v1），而打分服务读配置中心用了 v2。请描述这个 bug 的表现：分数会偏高还是偏低？为什么？你怎么排查？
- 💡 **参考思路**：分数会**无规律地偏离**——因为 v1 和 v2 的嵌入空间坐标系不同，同一个方向在 v1 中代表"科技"，在 v2 中可能代表"体育"。排查时你会看到分数分布突变，但查不到"谁改了配置"——因为配置中心改了值，没有和请求绑定。`ScoreId` 的自描述性（请求里写明版本号）把"不一致"从"静默故障"变成了"显式错误"——如果请求的版本不存在，直接报错。

---

## 🎯 决策复盘：复现作者的取舍

### 决策 1｜为什么把稠密嵌入（TwHIN）用作排序特征而非召回索引？

**场景**：TwHIN 嵌入可以计算任意两个实体的相似度，理论上也可以用于召回（ANN 搜索）。

- 方案 A：将 TwHIN 嵌入同时用于召回和排序——用 ANN 索引做召回，用相似度分数做排序特征
- 方案 B：用 SimClusters 稀疏嵌入做召回（倒排索引，效率高），TwHIN 稠密嵌入仅做排序特征

**你来权衡**：各方案的优势/代价？在什么条件下选择会反转？

- 💡 **参考思路**：**作者选 B**。召回阶段候选池极大（数亿），需要的检索效率是毫秒级的倒排索引（SimClusters 按簇 ID 检索恰好满足）；排序阶段候选池已缩小到数千，可以承受稠密向量的计算成本。**方案 A 的代价**：需要为 TwHIN 嵌入单独维护一套 ANN 索引（额外存储、额外索引刷新延迟），且 ANN 检索在高维稠密向量上的延迟远高于倒排索引。**边界**：如果候选池本身不大（比如小众垂直社区），A 方案也未尝不可——但 X 的规模决定了召回必须用最便宜的索引。

### 决策 2｜为什么把嵌入管理做成独立服务，而不是嵌入在排序服务里？

**场景**：嵌入是排序模型的特征之一。直觉上，排序服务直接读存储取嵌入就行。

- 方案 A：排序服务（home-mixer）直接读 Manhattan，自己管缓存
- 方案 B：独立 `representation-manager` 服务，统一管理嵌入的检索、缓存、版本

**你来权衡**：B 多了一跳 RPC（home-mixer -> representation-manager -> Manhattan），图什么？

- 💡 **参考思路**：**作者选 B**，换来三个东西：① **版本一致性**（多个消费者共用一个 facade，模型版本切换原子化）；② **缓存共享**（多个服务共享 Memcache 层，减少 Manhattan 穿透）；③ **关注点分离**（嵌入团队独立迭代存储格式、缓存策略、压缩算法，不牵动排序团队）。**代价**：多一跳 RPC 的延迟——但这个延迟被三级缓存（尤其是进程内缓存的高命中率）抵消了。**边界**：中小团队如果只有一两个服务消费者，独立服务化确实过度设计。但 X 有数十个服务消费嵌入，独立 facade 省下的"缓存重复 × 版本不一致排查"的成本远超一跳 RPC。

---

## 🔗 与其他模块的关系

- **对比阅读** → [08 SimClusters 社区检测与稀疏嵌入](08-SimClusters社区检测与稀疏嵌入.md)：稀疏 vs 稠密的完整对比，两者互补关系的深入展开
- **上游** → [03 候选生成本质与多路召回](03-候选生成本质与多路召回.md)：embedding 召回是其中一路，`cr-mixer` 通过 `RepresentationManagerModule` 和 `RepresentationScorerModule` 获取嵌入和计算相似度
- **下游** → [06 两级排序的工程取舍](06-两级排序的工程取舍.md)：TwHIN 嵌入作为精排模型的输入特征，`TwhinEmbeddingsAdapter` 负责将嵌入注入 `RichDataRecord`
- **基础设施** → [02 X 推荐算法全景地图](02-X推荐算法全景地图.md)：representation-manager 和 representation-scorer 在整体架构中的位置
- **叙事升华** → [11 灵魂篇：一条推文的推荐之旅](11-灵魂篇-一条推文的推荐之旅.md)
- **你已有的资产**：`second-brain/foryou-pipeline-architecture-lessons.md` 思想 4（特征/嵌入服务化）、`Earlybird实时搜索引擎详解.md`（稀疏嵌入的倒排索引检索）、`二次开发技术文档.md`（全景架构）

---

## 📚 小结

记住四句话就够了：

1. **稠密嵌入 = 语义指纹**——200 维向量，每个维度都有值，能捕捉细粒度语义，但不可解释、存储更贵。
2. **representation-manager = 嵌入的统一服务台**——屏蔽底层存储（Manhattan KV + Memcache + 进程内缓存），消费者只声明"我要哪个实体的哪种嵌入、哪个版本"。
3. **representation-scorer = 嵌入的打分引擎**——9 种相似度算法通过 `ScoreFacadeStore` 统一暴露，`ScoreId` 自描述"用什么算法、比哪两个实体、用哪个版本"。
4. **稀疏召回 + 稠密排序 = 互补**——稀疏嵌入（SimClusters）管召回的效率，稠密嵌入（TwHIN）管排序的精度。两者不是替代关系，而是漏斗中不同阶段的最优解。

下一篇我们进入图特征工程，看看如何把社交关系图的结构信息编码成排序模型可用的特征。