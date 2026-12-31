# 07 模型推理服务化：navi（Rust）与 twml（遗留 TF v1）

> 一句话定位：本篇讲透 X 推荐系统里"神经网络真正跑起来"的那一层——在线推理基础设施。读完你能理解为什么 navi 用 Rust 写、ONNX 怎么实现训推分离、twml 为什么是"遗留"框架、以及新旧推理框架并存的工程现实。

---

## 🎯 本篇你将学到

- 在线推理面临的工程挑战：每秒数万 QPS、毫秒级延迟、零 GC 停顿——为什么 Java/Scala 做不到而 Rust 能
- ONNX（开放神经网络交换格式）如何实现**训练（Python）与推理（Rust）彻底分离**的工程价值
- navi 的三大核心模块：`dr_transform`（特征转换）、`segdense`（稀疏/稠密段映射）、`thrift_bpr_adapter`（请求适配）
- twml 为什么是"遗留"框架：TensorFlow v1 的 graph/session 范式已被时代抛弃，但生产环境无法一夜之间全部替换
- 在线推理的容错工程：`DeepbirdScorer` 的超时降级、`NaviModelScorer` 的批量预测与失败统计

> 与你已有笔记的关系：`second-brain/foryou-pipeline-architecture-lessons.md` 思想 2（漏斗式计算预算分配）提到"精排独立服务化"，本篇是那个思想的**技术实现深挖**——讲精排的神经网络到底怎么跑起来、怎么保证不崩。

---

## 🧠 核心概念

### 在线推理到底在做什么

你刷一次 For You 时间线，漏斗经过召回、特征水合后，大约有**数百条候选推文**等待精排。精排（heavy ranker）需要用一个神经网络，为每条候选**预测多个维度的分数**（停留时长、点赞概率、转发概率、回复概率、负面反馈概率等），然后加权求和得到最终排序分。

**核心矛盾**：每次刷新要跑数百次神经网络推理，单次推理延迟必须控制在个位数毫秒，否则整个时间线刷新延迟就崩了。而且这个推理服务不是"偶尔用一下"——它是全站所有用户刷 For You 的公共依赖，每秒数万 QPS。

### 为什么在线推理不能用 Java/Scala 直接跑

你熟悉的 Java/Spring Boot 生态跑 Web 服务没问题，但跑神经网络推理有三个致命问题：

1. **GC 停顿**（Garbage Collection Pause）：JVM 的垃圾回收会造成不可预测的停顿（几十到几百毫秒）。对于 99 分位延迟（p99 latency）要求十几毫秒的推理服务，一次 GC 停顿就破了所有 SLA。
2. **内存布局**：神经网络的推理计算本质上是密集的矩阵运算（通用矩阵乘法，GEMM）和向量操作，需要紧密的内存布局（cache-friendly）。JVM 对象头开销大、数组有边界检查，对这类计算不够友好。
3. **原生库调用开销**：JVM 调用底层线性代数库（Intel MKL、oneDNN 等）需要通过 JNI（Java 原生接口），每次调用都有序列化/反序列化开销。

### navi 为什么选 Rust

Rust 的三个特性恰好命中推理服务的痛点：

| 痛点 | Rust 解法 |
|---|---|
| GC 停顿导致延迟抖动 | Rust **无 GC**，内存通过所有权系统在编译期确定释放时机，延迟稳定如一 |
| 并发安全（多线程处理请求） | Rust 的**所有权 + 借用检查**在编译期消灭数据竞争，不需要锁就能安全共享数据 |
| 原生性能（密集计算） | Rust 编译到原生代码，与 C/C++ 同级别性能，零开销调用 ONNX Runtime 的 C API |

**类比**：如果你用 Java 的 `CompletableFuture` 做高并发，最怕的是 GC 来一下把整个线程池卡住。Rust 的 async/await（基于 `tokio` 运行时）配合无 GC，相当于"永远不用 GC 的 JVM"——延迟分布是一条平直线，没有毛刺。

### ONNX：训推分离的桥梁

**ONNX**（Open Neural Network Exchange，开放神经网络交换格式）是一个**模型文件格式标准**。它的核心价值是：

- **训练侧**（离线）：算法工程师用 Python + PyTorch/TensorFlow 训练模型，训练完成后导出为 `.onnx` 文件
- **推理侧**（在线）：navi 用 Rust 加载 `.onnx` 文件，调用 ONNX Runtime 执行推理

**工程价值**：训练和推理的**技术栈彻底解耦**。训练团队可以自由选择框架（今天用 PyTorch，明天换 JAX），只要导出 ONNX 就行；推理服务不需要装 Python 运行时、不需要 TensorFlow 的几百 MB 依赖，一个 Rust 二进制搞定。

> 这和你熟悉的"接口与实现分离"是同一种思想，只是作用在 ML 模型上：训练框架是"实现"，ONNX 是"接口"，navi 是"调用方"。

---

## 🔍 源码剖析

### navi 的整体架构：多模型、多后端、服务端攒批

navi 是一个 Rust 写的 gRPC 预测服务，入口在 `navi/navi/src/bin/navi_onnx.rs:7`：

```rust
// navi/navi/src/bin/navi_onnx.rs:7
fn main() -> Result<()> {
    env_logger::init();
    // ...
    bootstrap::bootstrap(OnnxModel::new)
}
```

`bootstrap` 函数（`navi/navi/src/bootstrap.rs:244`）启动一个基于 `tokio` 异步运行时的 gRPC 服务器，默认监听 `0.0.0.0`，端口由命令行参数 `ARGS.port` 指定。服务端支持 TLS 加密（`navi/navi/src/bootstrap.rs:275-313`）。

navi 的核心设计是**多模型支持**：它不是一个模型一个服务，而是同一个服务进程可以加载多个模型（通过 `MODEL_SPECS` 配置），每个模型可以有不同的推理后端：

```rust
// navi/navi/src/lib.rs:14-21
pub mod batch;
pub mod bootstrap;
pub mod cli_args;
pub mod metrics;
pub mod onnx_model;    // ONNX 推理后端
pub mod predict_service;
pub mod tf_model;      // TensorFlow 推理后端
pub mod torch_model;   // PyTorch 推理后端
```

`Model` trait（`navi/navi/src/predict_service.rs:25-37`）定义了统一接口：

```rust
// navi/navi/src/predict_service.rs:25
pub trait Model: Send + Sync + Display + Debug + 'static {
    fn warmup(&self) -> Result<()>;
    fn do_predict(&self, input_tensors: Vec<Vec<TensorInput>>, total_len: u64)
        -> (Vec<TensorReturnEnum>, Vec<Vec<usize>>);
    fn model_idx(&self) -> usize;
    fn version(&self) -> i64;
}
```

### 推理数据流：特征 -> dr_transform -> 模型 -> 分数

以 ONNX 推理为例，完整数据流如下：

**第一步：请求进入**。调用方（如 `home-mixer` 的 `NaviModelScorer`）通过 gRPC 发送 `BatchPredictionRequest`（Thrift 序列化的 DataRecord 批次）。`PredictService` 的 `predict` 方法（`navi/navi/src/predict_service.rs:58-77`）将请求通过 mpsc 通道（容量 32,000）发送到队列管理器。

**第二步：服务端攒批**。`tf_queue_manager`（`navi/navi/src/predict_service.rs:211-309`）是核心调度循环。它维护每个模型的 `BatchPredictor`（`navi/navi/src/batch.rs:23-32`），每条请求到来时不立即推理，而是**攒到足够大的批次**（`max_batch_size`）或到达超时（`batch_time_out_millis`）才触发推理。这相当于把多个用户的小请求合并成一个大张量，充分利用 GPU/CPU 的并行计算能力。

**第三步：特征转换（dr_transform）**。`BatchPredictor` 攒够一批请求后，调用 `OnnxModel::do_predict`（`navi/navi/src/onnx_model.rs:210-265`）。这里的关键步骤是 `input_converter.convert(t)`——调用 `dr_transform` crate 的 `BatchPredictionRequestToTorchTensorConverter`，把 Thrift 序列化的 DataRecord 转换成模型能理解的**原始张量**（连续特征、离散特征、二元特征、用户嵌入、作者嵌入等）。

**第四步：ONNX 推理**。转换后的张量被送入 `self.session.run(inputs)`（`navi/navi/src/onnx_model.rs:238-241`），这是 ONNX Runtime 的 C API 调用。ONNX Runtime 内部会调用针对特定硬件的执行提供者（Execution Provider）——CPU 上用 oneDNN，GPU 上用 CUDA 或 TensorRT（`navi/navi/src/onnx_model.rs:81-87`）。

**第五步：结果返回**。模型输出是浮点数数组，navi 按 `output_filters` 过滤出需要的输出维度，通过 `batch_ends` 将合并的批次结果拆分回每个独立请求，返回给调用方。

### segdense：特征 ID 到张量位置的映射

`segdense` crate（`navi/segdense/src/lib.rs`）解决的是**特征如何放入模型输入张量**的问题。

模型输入是一组张量：`[连续特征向量, 二元特征向量, 离散特征向量, 用户嵌入, 用户互动嵌入, 作者嵌入]`。每个特征（如"用户最近点赞数"）通过 feature_id（64 位哈希）标识，但模型不知道哪个 feature_id 对应张量的哪个位置。

`segdense` 从 JSON 配置文件加载映射规则，构建 `FeatureMapper`（`navi/segdense/src/mapper.rs:15-18`）：

```rust
// navi/segdense/src/mapper.rs:15
pub struct FeatureMapper {
    map: HashMap<i64, FeatureInfo>,  // feature_id -> (tensor_index, index_within_tensor)
}
```

`to_feature_info` 函数（`navi/segdense/src/util.rs:108-154`）是核心映射逻辑：根据 feature_id 判断属于哪个张量（连续=0, 二元=1, 离散=2, 用户嵌入=3, 用户互动嵌入=4, 作者嵌入=5），再根据 `index` 字段定位在张量内的具体位置。

### thrift_bpr_adapter：请求格式适配

`thrift_bpr_adapter`（`navi/thrift_bpr_adapter/thrift/src/main.rs`）是一个独立工具，负责解析 Thrift 序列化的 `BatchPredictionRequest`（`navi/thrift_bpr_adapter/thrift/src/main.rs:25-26`）：

```rust
// navi/thrift_bpr_adapter/thrift/src/main.rs:25
let result: Result<BatchPredictionRequest> =
    BatchPredictionRequest::read_from_in_protocol(&mut protocol);
```

它读取 `BatchPredictionRequest`（包含 `common_features` 和 `individual_features_list`），将每个 `DataRecord` 中的 `binary_features` 和 `continuous_features` 打印出来，用于调试和验证数据格式。

### 调用方：NaviModelScorer 如何发起推理

`home-mixer` 中的 `NaviModelScorer`（`home-mixer/server/.../scorer/NaviModelScorer.scala:45-49`）是调用 navi 的入口：

```scala
// NaviModelScorer.scala:77-81
private val RequestBatchSize = 64
private val modelClient = new PredictionServiceGRPCClient(
    service = predictionGRPCService,
    statsReceiver = statsReceiver,
    requestBatchSize = RequestBatchSize,
    useCompact = false
)
```

关键设计：
- **批量大小 64**（`NaviModelScorer.scala:77`）：每批最多 64 条候选一起请求 navi
- **特征转换并行度 32**（`NaviModelScorer.scala:78`）：将候选的 `FeatureMap` 转成 `DataRecord` 时并行处理
- **超时 700ms**（`NaviModelClientModule.scala:25`）：gRPC 请求超时，超过此时间直接降级
- **重试 2 次**（`NaviModelClientModule.scala:24`）：对 `RESOURCE_EXHAUSTED` 和 `UNKNOWN` 状态码重试

`NaviModelClientModule`（`home-mixer/server/.../module/NaviModelClientModule.scala:21-99`）为不同场景注册了 5 个独立的 navi 客户端——Home Recap、Secondary、Realtime、GPU、Video——每个连接不同的 navi 集群，可以独立扩缩容。

### twml：为什么是"遗留"框架

`twml`（`twml/twml/__init__.py:46`）的核心代码只有一行最关键：

```python
# twml/twml/__init__.py:46
import tensorflow.compat.v1 as tf
tf.disable_eager_execution()
```

这行代码暴露了 twml 的本质：**它是基于 TensorFlow v1 的 graph/session 范式构建的**。

在 TF v1 中，你写 ML 代码的方式是：
1. 先构建一个"计算图"（Graph），定义所有张量操作（占位符、矩阵乘法、激活函数等）
2. 然后创建一个"会话"（Session），在会话中执行这个图

而 TensorFlow v2（2019 年发布）已经全面转向即时执行（eager execution）模式——像写普通 Python 一样写 ML 代码，不需要先构建图再执行。Keras 成为官方高级 API，`tf.estimator` 被边缘化。

twml 的 `Trainer` 和 `DataRecordTrainer`（`twml/twml/trainers/__init__.py:9-10`）封装了 `tf.estimator.Estimator`——这是 TF v1 时代的训练 API。twml 的 `layers` 模块（`twml/twml/layers/__init__.py`）提供了 `FullDense`、`FullSparse`、`MDL`、`Isotonic` 等自定义层，全部基于 TF v1 的 `tf.layers.Layer`。

**为什么不能一夜之间全部换掉？**

1. **模型兼容性**：大量已训练并部署的模型是基于 twml/TF v1 的 SavedModel 格式导出的，重训需要时间、数据和验证
2. **C++ 自定义算子**：`libtwml`（`twml/libtwml/`）包含了用 C++ 写的 TF v1 自定义算子（如 `DecodeAndHashBatchPredictionRequest`），这些算子与 TF v1 的图执行深度绑定
3. **风险**：在线推理是"牵一发动全身"的基础设施，换框架 = 重训所有模型 + 重新验证所有指标 + 可能引入新的性能回退

**navi 的出现正是为了逐步替代 twml**：navi 支持 ONNX（训练框架无关）和 TorchScript（PyTorch 原生），新模型可以脱离 TF v1 生态。但旧模型还在跑 twml，所以 navi 同时也保留了 TF 后端（`navi/navi/src/tf_model.rs`），实现平滑过渡。

---

## 📐 图解

### navi 推理数据流全景

```mermaid
flowchart TD
    HM["home-mixer<br/>NaviModelScorer<br/>批量 64 条候选"] -->|"gRPC + Thrift<br/>BatchPredictionRequest"| PS["navi PredictService<br/>mpsc channel<br/>容量 32,000"]
    PS --> TFQ["tf_queue_manager<br/>攒批调度循环<br/>按 batchSize/batchTimeout 触发"]
    TFQ --> BP["BatchPredictor<br/>合并多个请求<br/>为一个批次"]
    BP --> DT["dr_transform<br/>BatchPredictionRequestTo<br/>TorchTensorConverter<br/>DataRecord -> 原始张量"]
    DT --> SD["segdense<br/>FeatureMapper<br/>feature_id -> tensor_index<br/>+ index_within_tensor"]
    SD --> ORT["ONNX Runtime<br/>session.run()<br/>CPU: oneDNN<br/>GPU: CUDA/TensorRT"]
    ORT --> OUT["浮点分数数组<br/>dwell, favorite, retweet<br/>reply, share, negative..."]
    OUT --> WMS["NaviModelScorer<br/>computeWeightedModelScore<br/>多目标加权求和"]
    WMS --> RES["排序分数"]

    style HM fill:#ffe4e1
    style ORT fill:#fff4e1
    style WMS fill:#e1ffe4
```

### navi 多后端架构

```mermaid
flowchart LR
    subgraph "navi 服务进程 (Rust)"
        MT["Model trait<br/>统一接口"]
        ONNX["OnnxModel<br/>ONNX Runtime"]
        TF["TFModel<br/>TensorFlow v1<br/>SavedModel"]
        TORCH["TorchModel<br/>LibTorch<br/>TorchScript"]
        MT --> ONNX
        MT --> TF
        MT --> TORCH
    end
    CLIENT["调用方<br/>home-mixer / cr-mixer / FRS"] -->|"gRPC"| MT
    ONNX -->|"加载 .onnx 文件"| ONNXFILE["model.onnx"]
    TF -->|"加载 SavedModel"| SAVEDMODEL["saved_model.pb"]
    TORCH -->|"加载 .pt 文件"| PTFILE["model.pt"]
```

---

## 🎓 设计精妙之处与可借鉴点

1. **训推分离 via ONNX**。训练团队用 Python 生态自由迭代（PyTorch、JAX、TensorFlow），推理服务用 Rust 做到极致性能，两者通过 ONNX 文件格式解耦。可借鉴：任何 ML 系统都应该把"模型生产"和"模型消费"分成两个独立的技术栈，中间用标准格式桥接。

2. **服务端攒批（Server-Side Batching）**。navi 不是来一个请求就推理一次，而是攒到一定量或超时才执行。这充分利用了 GPU/CPU 的并行计算能力，吞吐提升数倍。可借鉴：任何高 QPS 的 ML 推理服务都应该做攒批，本质是"用少量延迟换大量吞吐"。

3. **多模型共进程 + 独立配置**。一个 navi 进程可以同时服务多个模型（Home、Video、Realtime），每个模型独立配置批次大小、超时、线程数。可借鉴：微服务不是越细越好，把同类计算密集型服务合并到一个进程，减少网络跳数和运维复杂度。

4. **热加载模型**。`model_watcher_latest`（`navi/navi/src/predict_service.rs:154-209`）循环扫描模型目录，发现新版本自动加载，旧版本保留一段时间后淘汰（`versions_per_model` 控制）。这实现了**零停机模型更新**。可借鉴：模型版本管理 + 热加载是 ML 推理服务的标配能力。

---

## ⚠️ 常见坑与注意事项

- **误以为 navi 只能跑 ONNX**：navi 同时支持 TF SavedModel（`tf_model.rs`）和 TorchScript（`torch_model.rs`），ONNX 只是当前主力后端。选型时不要被"navi = ONNX"的刻板印象限制。
- **BPR 请求格式陷阱**：navi 期望的输入格式是 Thrift 序列化的 `BatchPredictionRequest`，不是 JSON 也不是 Protobuf。如果自己写客户端调用 navi，必须正确序列化这个格式。
- **攒批的双刃剑**：攒批提升吞吐，但引入了额外延迟（等待凑够一批）。批次大小（`max_batch_size`）和超时（`batch_time_out_millis`）需要根据实际 QPS 和延迟预算仔细调优——太小浪费并行能力，太大超出延迟预算。
- **twml 的 TF v1 锁定**：使用 twml 意味着你的模型被锁定在 TF v1 生态。新项目应直接上 ONNX 或 TorchScript，避免走 twml 这条路。

---

## 🏋️ 刻意练习：缺陷预演

> 说明：以下练习请**先自己想 2 分钟**再展开参考思路。文档是地图，不是肌肉——"想"这个动作只能你自己做。

### 练习 1｜如果不用 navi，直接在 home-mixer（JVM）里加载 ONNX 模型做推理

- 🔴 **反模式预演**：你图省事，在 home-mixer 的 Scala 代码里用 ONNX Runtime 的 Java 绑定直接加载模型做推理。给一个具体故障场景：高峰期 QPS 翻倍，JVM 触发 Full GC，此时正在推理的数百个请求会发生什么？GC 停顿 200ms 对 p99 延迟的影响是什么？如果 ONNX Runtime 的 C 内存分配在 GC 堆外，会不会产生新的内存管理问题？
- 💡 **参考思路**：GC 停顿期间所有推理请求被挂起，p99 延迟从 15ms 急剧飙升至 200ms+，大量请求超时。而且推理产生的临时张量（堆外内存）不受 GC 管理，需要手动释放——在异常路径中极易泄漏。**独立推理服务**的本质是把"计算密集型、延迟敏感"的工作负载从"业务逻辑、GC 敏感"的 JVM 进程中剥离出来，让各自的运行时特性匹配各自的工作负载。

### 练习 2｜如果训练团队说"我们直接导成 Pickle 文件，navi 加载 Python 模型就行"

- 🔴 **反模式预演**：训练团队为了方便，想把 PyTorch 模型直接保存为 Python pickle 文件，让 navi 内嵌 Python 解释器加载。给一个具体故障场景：线上模型加载时 pickle 反序列化触发了某个 Python 包的副作用（比如修改了全局状态），导致后续推理结果出现随机偏差。这个问题在生产环境多久才能被发现？
- 💡 **参考思路**：Python pickle 是不安全的序列化格式，可以执行任意代码；而 ONNX 是纯数据格式，不包含可执行逻辑。**ONNX 的价值不只是"跨框架"，更是"安全边界"**——它把"任意 Python 代码"降级为"纯数据张量运算"，排除了训练环境对推理环境的代码级污染。

### 练习 3｜如果 navi 的攒批逻辑写死 batchSize=1000，不设超时

- 🟡 **陷阱预判**：深夜低峰期 QPS 极低，可能几秒才凑够 1000 条请求。此时用户的刷新请求会怎样？如果 navi 和调用方之间还有超时（700ms），会发生什么？
- 💡 **参考思路**：请求在 navi 的队列中等待数秒，但调用方 700ms 就超时了——导致大量请求超时失败，但 navi 还在傻等攒批。**攒批必须同时设置两个条件：达到批大小 OR 超时，两者满足其一就执行**。navi 正是这样实现的（`predict_service.rs:299-301`）。

---

## 🎯 决策复盘：复现作者的取舍

### 决策 1｜为什么推理服务要用 Rust 重写，而不是优化 JVM GC？

**场景**：原有的推理服务可能是基于 JVM 的（如 Deepbird v2），延迟抖动问题严重。团队面临选择。

- 方案 A：优化 JVM GC 参数（换 G1、调堆大小、用 Azul Zing 等无停顿 GC）
- 方案 B：用 Rust 从头写一个推理服务（navi）
- 方案 C：用 C++ 写（Java 同学可能更熟悉 C++ 而不是 Rust）

**你来权衡**：各方案的优势/代价？如果 QPS 只有每秒几百，选哪个？如果 QPS 是每秒数万，选哪个？

- 💡 **参考思路**：**作者选 B（Rust）**。方案 A 治标不治本——GC 调优可以把停顿从 200ms 降到 50ms，但永远做不到零停顿；而且 JVM 内存布局对神经网络计算不够友好。方案 C（C++）性能没问题，但内存安全全靠人工——在线推理服务一旦出现内存越界或 use-after-free，就是线上事故。Rust 在"性能（零开销抽象 + 无 GC）+ 安全（编译期消除内存 bug）+ 并发（无数据竞争）"三方面提供了 C++ 级别性能 + JVM 级别安全，恰好是推理服务最需要的组合。**边界**：如果团队没有 Rust 经验，且 QPS 不高（几百），方案 A 的 GC 调优可能是更务实的选择——Rust 的学习曲线和招募成本是真实代价。

### 决策 2｜为什么 navi 同时支持 ONNX、TF、Torch 三种后端，而不是只保留一种？

**场景**：navi 已经支持 ONNX 推理，为什么还要保留 TF 和 Torch 后端？

- 方案 A：只保留 ONNX，强制所有模型都导出 ONNX
- 方案 B：同时保留三种后端，各自加载不同格式的模型
- 方案 C：只保留 ONNX，但 ONNX 内部调用不同执行提供者

**你来权衡**：方案 B 增加了代码复杂度（`tf_model.rs` 约 500 行，`torch_model.rs` 约 200 行），图什么？

- 💡 **参考思路**：**作者选 B**。这不是"技术洁癖"问题，而是**迁移兼容性**问题。现实是：存量模型有些是 TF v1 SavedModel 格式（twml 训练的），有些是 TorchScript 格式，有些是 ONNX 格式。强制全量迁移到 ONNX 意味着：所有存量模型要重新导出 + 重新验证 + 重新上线——这需要数月的工程时间，且每步都有风险。方案 B 用约 700 行代码换来了"平滑迁移"的能力——新模型用 ONNX，旧模型用原格式，navi 统一管理。**边界**：长期来看，当所有模型都迁移到 ONNX 后，TF 和 Torch 后端应该被移除——保留它们会持续产生维护成本（依赖升级、安全补丁）。这个"技术债"的偿还时间点取决于模型迁移进度。

---

## 🔗 与其他模块的关系

- **上游** → [06 两级排序的工程取舍](06-两级排序的工程取舍.md)：粗排/精排的分工——本篇讲精排的具体实现
- **上游** → [10 图特征工程](10-图特征工程.md)：特征水合产出的 DataRecord 正是 navi 的输入
- **横向** → [09 TwHIN 稠密嵌入与检索打分](09-TwHIN稠密嵌入与检索打分.md)：TwHIN 嵌入作为特征输入 navi 模型
- **叙事升华** → [11 灵魂篇：一条推文的推荐之旅](11-灵魂篇-一条推文的推荐之旅.md)：跟随一条推文走完 navi 推理
- **你已有的资产**：`second-brain/foryou-pipeline-architecture-lessons.md`（思想 2：漏斗式计算预算分配——精排是昂贵计算的实现者）、`二次开发技术文档.md`（全景架构中的 navi 定位）

---

## 📚 小结

记住四句话就够了：

1. **navi = Rust 写的 gRPC 预测服务**，用无 GC + 所有权系统解决了 JVM 推理的延迟抖动问题，同时支持 ONNX/TF/Torch 三种后端。
2. **ONNX = 训推分离的桥梁**。训练用 Python 生态（PyTorch/TF），推理用 Rust 极致性能，ONNX 文件格式是它们之间的"接口"。
3. **twml = 基于 TF v1 的遗留训练框架**。不是不能用，而是被锁定在已被官方放弃的 graph/session 范式。新项目应直接走 ONNX 路线。
4. **推理服务不是"调一下模型 API"那么简单**——它需要攒批调度、特征转换、版本热加载、超时降级、多后端并存等一系列工程能力，才能扛住每秒数万 QPS 的在线压力。

下一篇我们深入 [08 SimClusters 社区检测与稀疏嵌入](08-SimClusters社区检测与稀疏嵌入.md)，看推荐系统如何用社区发现算法把用户分群，为召回和特征提供结构化信号。