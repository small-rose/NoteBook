---
layout: default
title: SB3-Pulsar
parent: SpringBoot3
has_children: false
nav_order: 1007
last_modified_date: 2026-12-04
---

Here are the Pulsar practices on SpringBoot3 .
{: .fs-6 .fw-300 }


## Table of contents
{: .no_toc .text-delta }

# Spring Boot 3.5 + Pulsar 实战指南

> 基于 Spring Boot 3.5.16 + Spring Pulsar（spring-boot-starter-pulsar）的 Pulsar 消息模式实战示例。

---

## 一、什么是 Pulsar

Apache Pulsar 是一个云原生的分布式消息与流处理一体化平台。

它既是消息队列（像 RabbitMQ 那样逐条 ack、支持工作队列），又是流处理平台（像 Kafka 那样按分区/offset 顺序消费），两者用同一套架构实现。

它出自 Yahoo（2013 内部立项，2016 开源，2018 从 Apache 毕业成为顶级项目），现在被数百家公司用于每秒百万级消息场景。

Pulsar 和 Kafka 最大的架构差异

|维度 |Kafka |Pulsar|
|----|-----|-----|
|计算与存储 |Broker 自己存数据（耦合）|Broker 无状态，存储交给 BookKeeper（存算分离）|
|扩 Broker |要搬数据（reassignment）|秒级扩，无需数据迁移|
|扩存储 |跟着 Broker 走 |单独加 Bookie 即可|
|消费模型 |主要是流（offset） |队列 + 流 双模型|
|订阅 |消费组，组内共享	|4 种订阅类型可选|
|百万 Topic	|不现实	|官方支持单集群 100 万 topic|

## 二、Pulsar 运行机制与核心架构

### 2.1 三层组件

```text
┌──────────────┐   ┌────────────────┐   ┌─────────────────┐
│  Broker 集群  │   │ BookKeeper 集群 │   │  Metadata Store │
│  (无状态计算) │──▶│  Bookie (存储)  │◀──│  (元数据/协调)   │
│  6650/8080   │   │    3181        │   │ ZK/etcd/Oxia... │
└──────────────┘   └────────────────┘   └─────────────────┘
       ▲                                          ▲
       │                                          │
    Producer / Consumer                    配置存储(全局)
```

**Broker（无状态）**

- 收生产者的消息、发给消费者、处理 ack
- 本身不落盘，热数据在 Managed Ledger Cache 里，冷数据回源 Bookie
- 挂掉一台不影响数据，客户端自动重连到其他 Broker

**BookKeeper / Bookie（有状态存储）**

- 真正的消息持久化层，Apache 顶级项目
- 存储单元是 Ledger（账本），每个 Ledger 切成 Segment，Segment 按 Quorum 写到多个 Bookie
- 典型配置 E=3, Qw=3, Qa=2：写 3 份、确认 2 份即成功

**Metadata Store（元数据存储）**

- 存 topic 元数据、schema、Broker 负载、Ledger 列表、cursor 位置
- 支持多种后端：

  - Oxia —— 新集群官方推荐，为大规模系统设计
  - ZooKeeper —— 传统默认，仍在大量生产环境
  - etcd —— K8s 环境友好
  - RocksDB —— 嵌入式，standalone 用

>💡 老教程一律写 ZooKeeper，其实新版本已经推荐 Oxia 了。你如果起的是 4.x 新集群，配置里会看到 metadataStoreUrl=oxia:... 而不是 zk:...。

还有一层叫 Configuration Store（配置存储）：跨集群共享的全局配置（租户、命名空间、集群清单），多集群/地理复制场景才用得上。


### 2.2 生命周期层（Lifecycle Layer）

```text
persistent://tenant/namespace/topic
   │           │       │        │
   │           │       │        └─ 主题名
   │           │       └────────── 命名空间（配额/权限单位）
   │           └────────────────── 租户（多租户隔离顶层）
   └────────────────────────────── persistent 或 non-persistent
```

standalone 默认使用 public/default 这对租户/命名空间，直接能用。


### 2.3 Bundle 与负载均衡

Pulsar 不把 topic 直接绑到 Broker，而是把 topic 哈希到 Bundle（虚拟分片），Bundle 再分配给 Broker。

好处：

- 扩容时搬的是 Bundle（一批 topic），不是单 topic
- 热点 Bundle 可以自动 split​ 拆成两个分到不同 Broker


## 三、消息生命周期

一条消息从产生到被物理删除，要走完下面这条链路：


```text
① Producer.send()
     ↓ 本地 Pending Queue 攒批
② Broker 收到 → 查 Metadata Store 确认自己是这个 topic 的 owner
     ↓
③ Broker 写入 Managed Ledger Cache（内存，命中即返回低延迟）
     ↓ 同时异步
④ addEntry → Bookie × Qw 个副本，等 Qa 个 ack
     ↓
⑤ Broker 回 ack 给 Producer（消息此刻算"已持久化"）
     ↓
⑥ Dispatcher 推送给 Consumer（或 Consumer 拉取到 Receive Queue）
     ↓
⑦ Consumer 处理完调 acknowledge()
     ↓
⑧ Broker 移动 cursor（markDeletePosition 指针前移）
     ↓
⑨ 【TTL 到期】未 ack 的消息被 Broker 强制 ack（**不删除**）
     ↓
⑩ 【Retention 到期】已 ack 的消息所在的 Ledger 被从 ManagedLedger 移除
     ↓
⑪ Bookie 的 compaction 线程发现 Ledger 元数据没了 → 物理擦除 entryLog
```

### 3.1 TTL 与 Retention 的区别

|维度	|TTL（messageTimeToLive）	|Retention（retentionTimeInMinutes/Size）|
|----|-----|-----|
|作用对象	|未被 ack​ 的消息	|已被 ack​ 的消息|
|动作	|Broker 代替 Consumer 强制 ack	|把 Ledger 从 topic 的 Ledger 列表移除|
|是否删数据	|❌ 不删，只是移动 cursor	|⚠️ 只删元数据，物理删除靠 Bookie GC|
|默认	|0（永不自动 ack，未消费消息永久堆积）	|默认保留一小段时间|
|典型用途	|防止 Consumer 挂了导致 backlog 爆炸	|消费完还想回查一段时间|

> ⚠️ 生产事故高发点：TTL 默认 0 意味着没人消费的消息永远不消失，磁盘会被慢慢吃光。上线前一定要在 namespace 上显式设 set-message-ttl。


### 3.2 物理删除的两段式

Retention 触发后并不会立刻从磁盘抹掉，而是：

- Broker 把 Ledger 从 ManagedLedger 列表移除 + 更新元数据
- Bookie 的 minorCompaction / majorCompaction 线程周期性扫描，发现 Ledger 元数据不存在了，才真正回收 entryLog 文件

- 所以你会看到“Retention 设了 1 小时，但磁盘没降”——正常，等 compaction 跑完（默认 minor 每小时一次）。


### 3.3 孤儿 Ledger

如果第 1 步成功、第 2 步失败（Broker 重启等），Ledger 数据在 Bookie 上但元数据没了, 于是产生孤儿 Ledger，磁盘永远不释放。

生产环境要定期用 pulsar-admin bookies + Bookie 的 list-files-under-ledger-dir 排查。

## 四、核心特征


### 4.1 存算分离

Broker 无状态、Bookie 有状态，两边独立扩缩容，扩容不做数据搬迁。这是 Pulsar 区别于 Kafka 的根。

### 4.2 多租户（一等公民）

Tenant → Namespace → Topic 三级隔离，可以在 Namespace 上配配额、权限、TTL、Retention、复制策略；极端场景还能把某些 Broker 独占给某个 Tenant。

### 4.3 四种订阅模型（决定你的消费语义）

|类型	|消费者数	|顺序	|典型场景|
|-------|-----------|-------|-------|
|Exclusive	|1（多了报错）	|全局有序	|严格单消费者、状态机|
|Failover	|多，主备切换	|全局有序	|主备高可用|
|Shared	|多，轮询分发	|不保证	|工作队列、并行处理|
|Key_Shared	|多，同 Key 固定到同一消费者	|Key 内有序	|按用户/订单保序并行|

>Key_Shared 从 2.4.0 实验、2.6.0 beta、2.9.5 才 stable，老集群用要小心。


### 4.4 地理复制（Geo-replication）

跨机房/跨地域自动复制，客户端还能自动 failover 到健康集群。金融异地多活常用。

### 4.5 其他关键能力

- 延迟消息：deliverAfter / deliverAt，做超时关单神器（2.6.0 stable）
- 重试 + 死信队列：Shared/Key_Shared 订阅下自动 -RETRY / -DLQ topic
- 消息去重：Producer 带 sequence name + Broker 端去重窗口，实现生产者幂等
- 事务：跨 topic 原子提交，2.9.3 在 Shared 订阅上 stable
- Schema：Avro/JSON/KeyValue/Protobuf 内置，也能接第三方 Schema Registry（4.1 起）
- 分层存储：冷 Ledger 自动搬到 S3/GCS，热数据留 Bookie
- Pulsar Functions：不用部署应用，直接跑 Java/Go/Python 小函数做流处理
- IO 连接器：MySQL/ES/Cassandra/Kafka/RabbitMQ 等 source/sink 官方维护



## 五、常见应用场景

### 5.1 场景 → 配置速查

|业务场景	|订阅类型	|关键配置|
|------|-----|------|
|订单创建 → 库存/优惠券/物流 多消费者并行	|Shared	|enableRetry=true + DLQ|
|用户行为日志采集	|Shared	|大 batch + maxMessageSize 调大|
|支付流水（同一订单必须顺序）	|Key_Shared	|Key = orderId|
|CDC 数据同步到 ES/数仓	|Exclusive 或 Failover	|Pulsar IO sink|
|定时任务 / 超时关单	|Shared	|deliverAfter 延迟消息|
|跨地域多活	|任意	|geo-replication + namespace 级复制策略|
|IoT 设备上报（百万 topic）	|Shared	|利用百万 topic 能力，一设备一 topic|
|审计日志长期留存	|任意	|Retention 长 + Tiered Storage 到 S3|

### 5.1 个性化技巧

① 用 Key_Shared 替代“分区保序”

>Kafka 里想保序必须建很多 partition，Pulsar 直接 Key_Shared，Key 相同落同一消费者，不用预先定分区数，扩容也不打乱顺序。

② 用 TTL 当“死线”
>给 namespace 设 ttl=24h，未消费消息超过一天自动跳过，避免下游挂了把 backlog 撑爆磁盘。

③ 用 Retention + Tiered Storage 做“可回查日志”
>retentionTime=30d + 分层存储，30 天内任意时间点都能重放，30 天后冷数据还在 S3。

④ 事务 + 幂等消费 = 端到端恰好一次
>Producer 用 executeInTransaction 跨 topic 原子发；Consumer 用 msgId 或业务键做 DB 唯一索引去重 + 手动 ack。

⑤ Functions 做轻量 ETL
>不想为“把 A topic 转成 B topic”单独起一个 Spring Boot 服务，直接写个 20 行 Python Function 挂上去。

⑥ Bundle 拆分救热点
>某个 topic 突然爆炸，先 split-bundle 把它所在 Bundle 拆开，比“加分区”更灵活。


## 六 重要版本变化（选型与避坑）

### 6.1 特性成熟时间线（官方 Feature Matrix）

|能力	|实验	|Beta	|Stable|
|-----|-----|-----|-----|
|Shared / Failover 订阅	|2.2.0	|—	|2.2.0|
|Key_Shared 订阅|	2.4.0	|2.6.0	|2.9.5|
|死信队列	|2.2.0	|2.3.0	|2.4.0 |
|延迟消息	|2.4.0	|2.5.0	|2.6.0 |
|事务（Shared 订阅）	|2.8.0	|2.9.0	|2.9.3 |
|Exclusive 生产者	|2.11.0	|3.0.0	|3.0.0 |

> 结论：生产环境最低建议 2.11+，新项目直接 4.x。 2.8 以下的事务、Key_Shared 都别碰。

### 6.2  3.x → 4.x 的关键断点

- Java 版本：4.1 起 Java 客户端 SDK 最低 Java 17（PIP-421）；服务端 4.x 也需要 JDK 17+。
- 元数据后端：新集群推荐 Oxia，ZooKeeper 仍支持但不再是首选。
- 4.1 新增：按时间戳消费（startTimestamp/endTimestamp）、第三方 Schema Registry 集成、蓝绿迁移支持、topic 统计加创建/最后发布时间戳。
- 4.2 新增：

  - Metadata Store Migration Framework（ZK → Oxia 在线迁移）
  - Pulsar Functions 支持托管事务包装
  - Java 客户端原生 OpenTelemetry Tracing
  - 固定延迟/细粒度投递策略（PIP-437）
  - 弃用旧 Jackson JSON Schema 格式

- 4.0.x 是 LTS 线，安全补丁持续到 2026 年仍在发（4.0.14 / 2026-10）

### 6.3 当前版本线（2026-12 视角）

|基线	|最新	|定位|
|-------|-------|----|
|5.0.x 	|5.0.1（2026-10）	|最新主线，尝鲜/新项目|
|4.2.x	|4.2.5（2026-10）	|当前推荐生产版本|
|4.0.x	|4.0.14（2026-10）	|LTS，保守生产首选|
|3.3.x	|3.3.9	|维护期，老集群过渡|
|3.0.x	|3.0.17	|EOL 边缘，尽快升|

> 升级路径：4.0.x → 4.1.x → 4.2.x 可滚动升级；跨大版本（3.x→4.x）先读对应 release note 的 breaking changes，尤其是 Jetty/Athenz/Prometheus metrics 那几个。

### 6.4 注意事项

- TTL 不删数据，Retention 才触发删除（且物理删除还要等 Bookie compaction）
- advertisedAddress / metadataStoreUrl 写错，客户端连得上 bootstrap 却收不到消息
- Key_Shared 在 2.9.5 之前不稳，老集群别拿来保序



## 四、实战案例

### 4.1 案例目标


基于 Spring Boot 3.5.16 + Spring Pulsar（spring-boot-starter-pulsar）的 Pulsar 消息模式实战示例

所有场景统一使用订单事件 OrderEvent（JSON Schema）作为消息体，覆盖点对点、扇出、竞争消费、按 key 保序、延迟投递、事务消息（含双方案对照）六类典型应用场景。

### 4.2 技术栈

- Spring Boot: 3.5.16
- Spring Pulsar: 1.2.18
- Maven: 3.9+
- JDK: 17+

### 4.3 项目结构

```text
boot3-pulsar/
├── README.md                          # 本文档：版本、目录、场景总览与案例详解
├── pom.xml                            # Boot 3.5.16 parent（Java 17）
├── .gitignore / .gitattributes        # 工程骨架
├── mvnw / mvnw.cmd / .mvn/wrapper/    # Maven Wrapper（Maven 3.10.2）
└── src/
    ├── main/java/com/small/rose/boot3pulsar/
    │   ├── Boot3PulsarApplication.java          # 启动类
    │   ├── common/
    │   │   └── TopicConstants.java              # Topic / 订阅名 / 死信常量（persistent://public/default/）
    │   ├── config/
    │   │   ├── PulsarConfig.java                # JSON Schema 映射 + 事务超时 30s
    │   │   ├── PulsarTopicConfig.java           # CommandLineRunner 启动时补建 Topic
    │   │   ├── ConsumerCustomizerConfig.java    # 全局消费者定制：接收队列 1000 + retry
    │   │   └── BackoffConfig.java               # nack 退避（1s→2s→…→30s）+ 死信策略
    │   ├── dto/
    │   │   └── OrderEvent.java                  # 统一订单事件消息体（JSON Schema）
    │   ├── producer/
    │   │   ├── SimpleProducer.java              # 通用发送（p2p / fanout / m2m / txn-in）
    │   │   ├── OrderedProducer.java             # 按 key + CustomPartition 路由保序
    │   │   ├── DelayedProducer.java             # deliverAfter / deliverAt 延迟投递
    │   │   └── txn/
    │   │       ├── TransactionalProducerServiceA.java  # 容器级事务内 send
    │   │       └── TransactionalProducerServiceB.java  # executeInTransaction 本地事务
    │   ├── consumer/
    │   │   ├── p2p/OneToOneConsumer.java              # 场景 1：Exclusive 独占
    │   │   ├── fanout/FanoutConsumerA/B/C.java        # 场景 2：多订阅名扇出
    │   │   ├── competing/CompetingWorkerA/B.java      # 场景 3/4：Shared 竞争消费
    │   │   ├── ordered/KeySharedConsumer.java         # 场景 5：Key_Shared 保序
    │   │   ├── delay/DelayConsumer.java               # 场景 6：延迟消息接收
    │   │   └── txn/TxnConsumeProduceConsumerA/B.java  # 场景 7：事务收发对照
    │   └── controller/
    │       └── DemoController.java              # 统一 REST 触发入口
    ├── main/resources/
    │   ├── application.yaml                     # 端口 8081、Client/Admin 地址、事务与默认生产消费配置
    │   └── broker/
    │       ├── broker.conf.snippet              # Broker 事务三开关配置片段
    │       └── init-topics.sh                   # Topic / 命名空间 / 事务元数据初始化脚本
    └── test/java/com/small/rose/boot3pulsar/
        └── Boot3PulsarApplicationTests.java     # Spring 上下文加载测试
```

### 4.4 场景一览

| # | 场景 | Topic | 订阅类型 | 生产者 | 消费者 | 核心机制 |
|---|------|-------|----------|--------|--------|----------|
| 1 | 1 对 1 点对点 | `order-p2p` | Exclusive | `SimpleProducer` | `OneToOneConsumer` | 单订阅单消费者，全局有序 |
| 2 | 1 对 N 扇出 | `order-fanout` | Exclusive（多订阅名） | `SimpleProducer` | `FanoutConsumerA/B/C` | 每个订阅独立收到全量消息 |
| 3/4 | N 对 N 竞争消费 | `order-m2m` | Shared（同订阅名） | `SimpleProducer` | `CompetingWorkerA/B` | 消息轮流分发 + ack 超时 + 退避 + 死信 |
| 5 | 按 key 保序消费 | `order-ordered`（12 分区） | Key_Shared | `OrderedProducer` | `KeySharedConsumer` | 同 key 固定落到同一分区/消费者 |
| 6 | 延迟消息 | `order-delay` | Exclusive | `DelayedProducer` | `DelayConsumer` | `deliverAfter` / `deliverAt` |
| 7 | 事务消息（双方案） | `order-txn-in` → `order-txn-out` | Shared | `TransactionalProducerServiceA/B` | `TxnConsumeProduceConsumerA/B` | 容器级事务 / 手动本地事务 |

Topic 常量统一定义在 `com.small.rose.boot3pulsar.common.TopicConstants`，完整路径前缀为 `persistent://public/default/`。


### 4.4 完整代码

仓库代码：[https://github.com/small-rose/springboot3-all/tree/main/boot3-pulsar](https://github.com/small-rose/springboot3-all/tree/main/boot3-pulsar)

## 六、总结

实现注意事项（踩坑提示）

- 端口已错开：application.yaml 已固定 server.port: 8081，与 Pulsar Admin 的 8080 不冲突；需要改端口时用 --server.port=xxxx 覆盖即可。
- 全局消费者定制已生效：ConsumerCustomizerConfig 带 @Configuration，globalConsumerCustomizer 会注册；但 enableRetry 仅对 Shared / Key_Shared 订阅生效，Exclusive 订阅不受影响。
- 事务依赖 Broker 三开关：transactionCoordinatorEnabled、systemTopicEnabled、acknowledgmentAtBatchIndexLevelEnabled 缺一不可；initialize-transaction-coordinator-metadata 在 Pulsar 4.0.x 仍是官方要求的初始化步骤（需 -cs 指向配置存储、-c 指定集群名）。
- 全局事务开关的影响：spring.pulsar.transaction.enabled=true 会让所有 @PulsarListener 运行在事务中；方案 B 的 MANUAL ack 与全局事务并存时，建议单独验证 ack 行为，或为不同场景拆分独立应用。
- 死信 Topic 配置写法不一致：BackoffConfig 中使用完整路径 persistent://public/default/dlq-common，application.yaml 中使用 public/default/dlq-common；两处语义相同但写法不同，排障时需留意。
- 死信 Topic 不会被应用自动创建：PulsarTopicConfig 启动只补建 6 个业务 Topic 和 1 个 12 分区 Topic，不含 dlq-common；必须先执行 init-topics.sh，否则重试耗尽后死信投递会失败。
- 幂等要求：方案 B 的「先发送后 ack」存在崩溃窗口，下游消费者必须按 orderId 做幂等；竞争消费场景的重投同样要求业务幂等。
- 常量命名历史遗留：TopicConstants.ORDER_DEAD_QUEEN 中的 QUEEN 为历史拼写（语义应为 QUEUE），但值 persistent://public/default/dlq-common 正确，不影响功能。
- 配置类保留的旧代码：PulsarConfig 中 containerCustomizer / pulsarTransactionTemplate 两段已被注释（且 PulsarTransactionTemplate 类并不存在），当前实际生效的是 txContainerCustomizer、pulsarTemplateTxCustomizer、schemaCustomizer 三个 Bean。

## 六、容量规划与调优清单

按“先量输入 → 再算容量 → 定组件规格 → 落配置文件 → 客户端调优 → 监控告警 → 上线变更”的顺序给，每一条都标注了官方依据，方便做容量评审表。

### 6.1 容量规划数据收集

|#	|输入项	|说明	 |收集生成值|
|---|------|------|------|
|1	|峰值写入 TPS（msg/s）	|全集群合计，不是单 topic	|___|
|2	|平均消息大小（ Byte）	|压缩前	|___
|3	|峰值读取 TPS（msg/s）	|所有订阅扇出后合计	|___
|4	|订阅扇出倍数	|一条消息被几个订阅消费	|___
|5	|Retention 时长 / 大小	|已 ack 数据保留多久	|___
|6	|最大可接受 backlog	|下游挂了能扛多久	|___
|7	|Topic 总数 + 分区数	|影响 bundle 和元数据压力	|___
|8	|是否开事务 / 延迟消息 / 分层存储	|影响 Broker 内存和 Bookie 盘	|___|


### 6.2 容量估算公式（起点值，压测后校准）

6.2.1 Bookie 磁盘容量

```text
单 Bookie 需求 = 写入吞吐 × Retention时长 × Qw / Bookie数 × (1 + 余量)
```

- Journal 盘：低延迟 NVMe/SSD，必须独立设备，容量按“峰值写入 × 5~10 分钟”预留即可（journal 会周期性滚动）
- Ledger 盘：容量 ≈ 热数据总量 × Qw / Bookie 数 × 1.3（compaction 期间会临时翻倍）
- 强制预留：diskUsageThreshold 触发只读后要能腾挪，至少留 20% 空盘

> ⚠️ Qw=3 意味着同样的数据在集群里存 3 份，磁盘预算直接 ×3，这是新手最常算漏的一项。


6.2.2 Broker 数量

官方推荐起点：3 个 Broker 起。扩容触发条件：

- 单 Broker CPU 持续 > 70%
- 单 Broker 连接数 > 5000
- Bundle 自动拆分已经顶到 loadBalancerNamespaceMaximumBundles

6.2.3 Bookie 数量

- 最少 3 个（self-verifying 模式），通用条目建议 4 个起
- 生产常见 4~6 个
- 扩容 Bookie 不需要动 Broker，加完自动被新 ledger 用上

6.2.4 元数据节点（ZK 或 Oxia）

- 3 个节点，2 vCPU + 4GB + 小 SSD 足够
- 新集群（5.x）优先 Oxia，老集群继续 ZooKeeper

6.2.5 官方硬件基线（照抄起点）

|场景	|组件	|CPU	|内存	|存储|
|----|-----|----|----|----|
|最低（250 topic）	|Broker	|0.2	|256MB	|— |
|最低（250 topic）	|Bookie	|0.2	|256MB	|Journal 8GB SSD + Ledger 16GB|
|推荐（1000 topic）	|Broker	|8	|8GB	|— |
|推荐（1000 topic）	|Bookie	|4	|8GB	|Journal 256GB SSD + Ledger 2TB|
|推荐（1000 topic）	|ZooKeeper	|1	|2GB	|Log 64GB SSD + Data 256GB |

数据来源：Apache Pulsar 官方裸机部署文档。

> 📌 这张表是“1000 topic 单节点”的参考，不是集群总量。真实集群按你的 TPS 线性外推后再 ×1.5 余量。

### 6.3 组件级规格清单

3.1 Broker

- CPU：8 vCPU 起，IO 线程数 numIOThreads 按核数调
- 内存：heap 4~8GB，direct memory 至少 2× heap（entry cache + Netty buffer 都吃 direct）
- 网络：10GbE 起，Broker↔Bookie 之间带宽 = 写入吞吐 × Qw
- 部署位置：Broker 和 Bookie 分机部署，别混在一台，内存和 page cache 会打架

3.2 Bookie

- CPU：4~8 vCPU
- 内存：16GB 起，DbLedgerStorage 的读写缓存吃 direct memory
- 磁盘：journal 和 ledger 必须在不同物理设备，官方原话“ideally on different devices”
  - Journal：NVMe SSD，不开 RAID，写延迟直接决定 publish 延迟
  - Ledger：SSD 或带 BBWC 的 HDD RAID

- 网络：10GbE

3.3 元数据节点

- 3 节点，奇数台，SSD 小盘，跟 Broker/Bookie 分机

### 6.4 broker.conf 关键调优项

```properties
# ---------- 副本策略（3 Bookie 集群必改，默认是 2/2/2）----------
managedLedgerDefaultEnsembleSize=3
managedLedgerDefaultWriteQuorum=3
managedLedgerDefaultAckQuorum=2      # 严格持久可设 3[5,7](@ref)

# ---------- 缓存（从 direct memory 里切，默认 1/5）----------
managedLedgerCacheSizeMB=8192        # 8GB 起步，按 direct memory 的 20~30% 给[7](@ref)
managedLedgerCacheEvictionWatermark=0.9
managedLedgerCacheEvictionFrequency=100.0

# ---------- 未 ack 保护（防慢消费者拖垮 Broker）----------
maxUnackedMessagesPerConsumer=50000
maxUnackedMessagesPerSubscription=200000   # 默认值，按订阅数缩放[7](@ref)

# ---------- Bookie 客户端 ----------
bookkeeperClientTimeoutInSeconds=30
bookkeeperClientHealthCheckEnabled=true
bookkeeperClientHealthCheckIntervalSeconds=60
bookkeeperClientHealthCheckErrorThresholdPerInterval=5
bookkeeperClientHealthCheckQuarantineTimeInSeconds=1800
bookkeeperEnableStickyReads=true    # E==Qw 时才生效[7,9](@ref)
bookkeeperClientRackawarePolicyEnabled=true   # 跨机架部署必开

# ---------- 并发限流 ----------
maxConcurrentLookupRequest=50000
maxConcurrentTopicLoadRequest=5000

# ---------- 分发限流（优先级：topic > namespace > broker）----------
dispatchThrottlingRateInMsg=-1       # 默认不限，按需设
dispatchThrottlingRateInByte=-1
ratePeriodInSecond=1
preciseDispatcherFlowControl=false   # 与 dispatchThrottlingOnBatchMessageEnabled 互斥[2](@ref)
dispatchThrottlingOnNonBacklogConsumerEnabled=true

# ---------- 负载均衡 ----------
loadBalancerAutoBundleSplitEnabled=true
loadBalancerAutoUnloadSplitBundlesEnabled=true
loadBalancerNamespaceBundleMaxTopics=1000
loadBalancerNamespaceBundleMaxSessions=1000
loadBalancerNamespaceBundleMaxMsgRate=30000
loadBalancerNamespaceBundleMaxBandwidthMbytes=100
loadBalancerOverrideBrokerNicSpeedGbps=   # 云主机网卡探测不准时手动填
```

Bundle 预分配：预判大流量的 namespace，创建时就多给 bundle，别等自动拆分：

```bash
bin/pulsar-admin namespaces create prod/events --bundles 64
```

JVM 与 OS（pulsar_env.sh）

```bash
# 官方推荐 Java 25 + ZGC，PULSAR_GC 留空让启动器给默认值[1](@ref)
export PULSAR_MEM='-Xms8g -Xmx8g -XX:MaxDirectMemorySize=16g \
  -XX:+UseTransparentHugePages -XX:+AlwaysPreTouch'
# unset PULSAR_GC   # 别覆盖，让 launcher 自己配 ZGC
```

OS 层：

```bash
# THP（ZGC 大堆必备，shmem 也要开，否则 ZGC 堆享受不到）
kernel/mm/transparent_hugepage/enabled=madvise
kernel/mm/transparent_hugepage/shmem_enabled=advise
kernel/mm/transparent_hugepage/defrag=defer

# swap 尽量不用
vm.swappiness=1
```
以上均来自官方 Broker 性能调优文档。Kubernetes 场景记得给 pod memory limit 留出 heap + direct + native + OS 的余量，否则 OOMKill。

## 6.5 bookkeeper.conf 关键调优项

```properties
# ---------- 目录分离（硬性要求）----------
journalDirectory=/data/bookkeeper/journal      # NVMe 独立盘
ledgerDirectories=/data/bookkeeper/ledgers     # SSD/RAID 独立盘[9,12](@ref)

# ---------- Journal（决定 publish 延迟）----------
journalSyncData=true              # ★ 生产绝对不能关，关了断电丢数据[12](@ref)
journalAdaptiveGroupWrites=true   # 组提交提吞吐
journalMaxGroupWaitMSec=2
journalBufferedWritesThreshold=524288
journalPreAllocSizeMB=16
journalWriteBufferSizeKB=64
journalMaxSizeMB=2048
journalQueueSize=10000

# ---------- Ledger 存储 ----------
ledgerStorageClass=org.apache.bookkeeper.bookie.storage.ldb.DbLedgerStorage
# 给 DbLedgerStorage 的 read/write cache 留足 direct memory[5](@ref)

# ---------- GC ----------
gcWaitTime=3600000                # 别调太频繁，伤性能[11](@ref)
flushInterval=60000               # journal/ledger 同盘时才需要调大[11](@ref)

# ---------- 磁盘水位 ----------
diskUsageThreshold=0.95
diskUsageWarnThreshold=0.90
minUsableSizeForEntryLogCreation=...   # 保持默认 1.2*logSizeLimit[12](@ref)
```

Bookie JVM：

```bash
export BOOKIE_MEM='-Xms4g -Xmx4g -XX:MaxDirectMemorySize=8g'
# GC 用 G1 或 ZGC 都行[5](@ref)
```

6.6 Namespace / Topic 策略（建 topic 前先设）

顺序很重要：先设策略，再建 topic，否则已有数据不受新策略约束。

```bash
# 保留策略（已 ack 数据）
bin/pulsar-admin namespaces set-retention prod/events \
  --time 72h --size 500G

# TTL（未 ack 消息强制过期，默认 0 = 永不过期，磁盘杀手）
bin/pulsar-admin namespaces set-message-ttl prod/events 86400   # 24h

# Backlog 配额（未消费积压上限）
bin/pulsar-admin namespaces set-backlog-quota prod/events \
  --limit 100G --limitTime 24h --policy producer_request_hold

# Schema 生产环境锁死
bin/pulsar-admin namespaces set-is-allow-auto-update-schema prod/events --disable
bin/pulsar-admin namespaces set-schema-validation-enforce prod/events --enable
```

Backlog 策略三选一（按业务选，别默认）：

|策略	|行为	|适用|
|-------|-------|---|
|producer_request_hold	|到配额后阻塞生产	|能接受背压的交易/任务|
|producer_exception	|到配额后生产报错	|想快速暴露容量问题|
|consumer_backlog_eviction	|驱逐老积压	|日志/遥测，可丢历史|

> ⚠️ TTL 不是磁盘清理工具，它是业务有效期。想控磁盘用 retention + backlog quota 。

6.7 客户端调优

Producer
```text
client.newProducer()
  .topic("persistent://prod/events/order")
  .batchingEnabled(true)                       // 高吞吐开，低延迟关
  .batchingMaxMessages(1000)
  .batchingMaxBytes(128 * 1024)
  .batchingMaxPublishDelay(5, TimeUnit.MILLISECONDS)  // 别超 10ms，否则端到端延迟飙升
  .compressionType(CompressionType.LZ4)        // 消息 > 200 Byte 才划算
  .maxPendingMessages(1000)
  .blockIfQueueFull(true)                      // 背压优于无限堆积
  .sendTimeout(30, TimeUnit.SECONDS)
  .create();
```

事务消息必须 batchingEnabled(false)，Pulsar 事务不允许批。

Consumer:
```text
client.newConsumer()
  .topic(...)
  .subscriptionName("order-sub")
  .subscriptionType(SubscriptionType.Shared)
  .receiverQueueSize(1000)                     // 默认 1000，吞吐优先
  .maxTotalReceiverQueueSizeAcrossPartitions(50000)  // 分区消费者总上限[13](@ref)
  .ackGroupingTime(100)                        // ack 聚合窗口 ms[13](@ref)
  .ackGroupingMaxSize(1000)                    // 聚合条数[13](@ref)
  .negativeAckRedeliveryDelay(1, TimeUnit.MINUTES)
  .subscribe();
```

receiverQueueSize 取舍：

- 吞吐优先 → 保持 1000
- 公平分发（任务队列，慢消费者别囤货）→ 调到 10 甚至 0
- queue=0 的限制：不能用 receive(timeout)、不能用于分区 topic、不支持批量消息

6.8 监控告警清单（Prometheus + Grafana）

Broker 层

|指标	|告警阈值|
|-------|-------|
|pulsar_broker_load	|持续 5min > 85%|
|pulsar_subscription_backlog	|超 namespace quota 80%|
|pulsar_topic_publish_latency P99	|> 100ms 持续 5min（P1）|
|pulsar_topic_delivery_latency P99	|> 500ms|
|JVM direct memory usage	|> 85%|
|unacked messages per sub	|接近 maxUnackedMessagesPerSubscription|


Bookie 层

|指标	|告警阈值|
|-------|-------|
|bookkeeper_journal_write_latency P99	|> 10ms（NVMe 应 < 2ms）|
|bookkeeper_ledgers_open	|突增（可能 fd 泄漏）|
|bookie_disk_usage	|> 85% warn，> 90% critical|
|readonly bookie 数量	|≥ 1 即告警|

元数据层

|指标	|告警阈值|
|-------|------|
|ZK/Oxia pending syncs	|> 100|
|ZK watch count	|突增|
|metadata op latency P99	|> 50ms|

客户端层

- producer send error rate > 1%
- consumer nack rate 突增
- 连接重连频次 > 5/min

6.9 上线前 Checklist

容量

- [ ] 8 个输入项全部填实，公式算过一遍
- [ ] Journal / Ledger 分物理盘，Journal 是 NVMe
- [ ] 磁盘留 ≥ 20% 余量给 compaction
- [ ] Broker 与 Bookie 分机部署
- [ ] 网络 10GbE，Broker↔Bookie 带宽 ≥ 写入 × Qw

配置

- [ ] managedLedgerDefault*Quorum 改成 3/3/2（或 3/3/3）
- [ ] journalSyncData=true（没关）
- [ ] managedLedgerCacheSizeMB 按 direct memory 20~30% 设
- [ ] THP enabled=madvise + shmem_enabled=advise
- [ ] vm.swappiness=1
- [ ] PULSAR_MEM 里 Xms=Xmx，direct ≥ 2× heap
- [ ] namespace retention / TTL / backlog quota 建 topic 前设好
- [ ] Schema auto-update 关闭 + validation enforce 打开

客户端

- [ ] 事务生产者 batching 已关
- [ ] 消费者 receiverQueueSize 按吞吐/公平性取舍过
- [ ] blockIfQueueFull=true（生产端背压）

可观测

- [ ] Prometheus 抓到 Broker / Bookie / ZK 三套指标
- [ ] Grafana 官方 dashboard 导入
- [ ] 上表告警规则全部配置并做过一次演练

变更

- [ ] 所有参数改动走灰度：先 1 个 Broker / 1 个 Bookie，观察 24h 再全量
- [ ] 动态配置优先用 pulsar-admin 改（存元数据，全集群生效，不用重启）
- [ ] 需要重启的参数放进变更窗口，滚动重启

6.10 上线前 Checklist

官方明确说：“Benchmark with representative message sizes, batching, backlogs, and subscription counts before changing them”。

用 Pulsar 自带的 perf 工具：

```bash
# 写压测
bin/pulsar-perf produce -r 50000 -s 1024 \
  persistent://prod/events/bench -o 5000

# 读压测
bin/pulsar-perf consume -s bench-sub \
  persistent://prod/events/bench
```

观测四项同时看：publish latency P99、backlog drain 速率、CPU、direct memory。哪一项先到瓶颈就调哪一项，不要一次性改一堆参数——出问题定位不了。

6.11 常见容量事故对照

|现象	|根因	|对应清单项|
|-------|-------|--------|
|磁盘慢慢涨满但 topic 不多	|TTL=0，未消费消息永不过期	|第六节 TTL|
|Retention 设了磁盘不降	|Bookie compaction 没跑完	|第五节 gcWaitTime|
|Publish 延迟忽高忽低	|Journal 和 Ledger 同盘	|第五节目录分离|
|Broker OOMKill（K8s）	|limit 只给了 heap，没算 direct	|第四节 PULSAR_MEM|
|扩容 Bookie 后吞吐没涨	|Qw/Qa 没跟着调，或 ensemble 已固定	|第四节副本策略|
|某 namespace 把整个集群拖垮	|没设 backlog quota	|第六节配额|
|Bundle 热点	|创建时 bundles 太少	|第四节预分配 64|

6.12  容量评审表

表1

|序号	|输入项	|符号	|单位	|你的值	|说明|
|-------|-------|-------|-------|-------|-------|
|1	|峰值写入 TPS	|\(W\)	|msg/s	|	|全集群合计|
|2	|平均消息大小	|\(S\)	|bytes	|	|压缩前|
|3	|峰值读取 TPS	|\(R\)	|msg/s	|	|所有订阅扇出合计|
|4	|订阅扇出倍数	|\(F\)	|—	|	|一条消息被几个订阅消费|
|5	|Retention 时长	|\(RT\)	|hours	|	|已 ack 数据保留时间|
|6	|最大可接受 backlog 时长	|\(BT\)	|hours	|	|下游挂了能扛多久|
|7	|Topic 总数	|\(T\)	|—	|	|含分区数|
|8	|是否开事务 / 延迟消息 / 分层存储	|—	|Y/N	|	|影响内存和磁盘|
|9	|Bookie 数量	|\(B\)	|—	|	|至少 3|
|10	|Qw (write quorum)	|\(Qw\)	|—	|	|默认 3|
|11	|Qa (ack quorum)|	\(Qa\)	|—	|	|默认 2|
|12	|冗余系数	|\(\alpha\)|	—	|	|建议 1.3 (compaction)|

表1

|配置项	|当前值	|推荐值	|
|-------|---|-----|
|managedLedgerDefaultEnsembleSize|		|3	|	
|managedLedgerDefaultWriteQuorum|		|3	|	
|managedLedgerDefaultAckQuorum|		|2|		
|journalSyncData|	|	true	|	
|diskUsageThreshold|	|0.95|		
|TTL (namespace)|	|86400	|	
|retentionTime|	|72h|		
|backlogQuota|	|100G|		


表3

|项目	| 公式	            |结果	|单位	|推荐范围	|是否达标|
|-------|----------------|-------|-------|-------|-------|
|总写入带宽	| W x S          |		|MB/s	|< 网卡带宽 40%||
|总读取带宽	| R x S x F      |		|MB/s	|< 网卡带宽 40%||
|单 Bookie 写入带宽	| W x S x Qw / B |		|MB/s	|< 500 MB/s (NVMe)
|单 Bookie Ledger 盘容量	| (W x S x RT x 3600 x Qw) / B x a |		|GB|	留 20% 余量||
|单 Bookie Journal 盘容量	| W x S x 600 x Qw / B|		|GB	|5~10 分钟写入||
|Broker 所需 direct memory	| \(managedLedgerCacheSizeMB + Netty\) |		|GB	|≥ 2× heap||
|元数据节点数	| —              |		|台	|3||
|预估 bundle 数	| \(\max(T, 16)\) |		|个	|建议 64 起步| |

> 公式说明：W×S 得到字节/秒，乘以 3600 得每小时，再乘 Retention 小时得总量。除以 Bookie 数 B 得单 Bookie 分担量，再乘 Qw 得副本放大，乘 α 得 compaction 膨胀。

把这三个 Sheet 建在 Excel 里，填入你自己的值，公式会自动算出结果。

6.13  Pulsar 一键巡检脚本

将以下内容保存为 pulsar_check.sh，在任意一台 Pulsar 节点（Broker/Bookie）上以 root 或有 sudo 的用户运行：

```bash
#!/bin/bash
# Pulsar 集群巡检脚本
# 使用方法: bash pulsar_check.sh [pulsar_home] [admin_service_url]
# 默认: /opt/pulsar , http://localhost:8080

set -euo pipefail

PULSAR_HOME=${1:-/opt/pulsar}
ADMIN_URL=${2:-http://localhost:8080}

PASS=0
FAIL=0
WARN=0

pass() { echo "[PASS] $1"; ((PASS++)); }
fail() { echo "[FAIL] $1"; ((FAIL++)); }
warn() { echo "[WARN] $1"; ((WARN++)); }

echo "============================================"
echo " Pulsar 集群巡检报告"
echo " 时间: $(date)"
echo " Pulsar Home: $PULSAR_HOME"
echo " Admin URL: $ADMIN_URL"
echo "============================================"

# 1. 检查 Java 版本
echo ""
echo "--- 1. Java 环境 ---"
JAVA_VER=$(java -version 2>&1 | head -1 | awk -F '"' '{print $2}')
if [[ "$JAVA_VER" =~ ^(17|21|25) ]]; then
    pass "Java 版本 $JAVA_VER (符合要求)"
else
    warn "Java 版本 $JAVA_VER (Pulsar 4.x 推荐 17+, 5.x 推荐 21+)"
fi

# 2. 检查 Pulsar 进程
echo ""
echo "--- 2. 进程状态 ---"
for proc in pulsar-broker bookie pulsar-zookeeper; do
    if pgrep -f "$proc" > /dev/null 2>&1; then
        pass "$proc 进程运行中"
    else
        fail "$proc 进程未运行"
    fi
done

# 3. Broker 健康检查
echo ""
echo "--- 3. Broker 健康 ---"
if curl -sf "$ADMIN_URL/admin/v2/brokers/health" > /dev/null 2>&1; then
    pass "Broker health check 通过"
else
    fail "Broker health check 失败"
fi

# 4. Broker 列表
echo ""
echo "--- 4. 集群 Broker 列表 ---"
BROKERS=$(curl -sf "$ADMIN_URL/admin/v2/brokers/cluster" 2>/dev/null || echo "")
if [ -n "$BROKERS" ]; then
    COUNT=$(echo "$BROKERS" | python3 -c "import sys,json; print(len(json.load(sys.stdin)))" 2>/dev/null || echo "0")
    pass "在线 Broker 数量: $COUNT"
    if [ "$COUNT" -lt 3 ]; then
        warn "Broker 少于 3 台，生产建议至少 3 台"
    fi
else
    fail "无法获取 Broker 列表"
fi

# 5. Bookie 健康检查
echo ""
echo "--- 5. Bookie 状态 ---"
BOOKIES_INFO=$($PULSAR_HOME/bin/bookkeeper shell listbooksies 2>/dev/null || echo "")
READONLY_COUNT=$(echo "$BOOKIES_INFO" | grep -i "readonly" | wc -l)
RW_COUNT=$(echo "$BOOKIES_INFO" | grep -i "available" | wc -l)
if [ "$READONLY_COUNT" -eq 0 ] && [ "$RW_COUNT" -gt 0 ]; then
    pass "Bookie 全部读写正常 (RW: $RW_COUNT)"
elif [ "$READONLY_COUNT" -gt 0 ]; then
    fail "存在 $READONLY_COUNT 个 ReadOnly Bookie！"
else
    fail "无法获取 Bookie 列表"
fi

# 6. 检查 journal 和 ledger 是否分盘
echo ""
echo "--- 6. 磁盘布局 ---"
JOURNAL_DIR=$(grep "^journalDirectory" $PULSAR_HOME/conf/bookkeeper.conf 2>/dev/null | cut -d= -f2 | tr -d ' ')
LEDGER_DIR=$(grep "^ledgerDirectories" $PULSAR_HOME/conf/bookkeeper.conf 2>/dev/null | cut -d= -f2 | tr -d ' ')
if [ -n "$JOURNAL_DIR" ] && [ -n "$LEDGER_DIR" ]; then
    J_DEV=$(df --output=source "$JOURNAL_DIR" 2>/dev/null | tail -1)
    L_DEV=$(df --output=source "$LEDGER_DIR" 2>/dev/null | tail -1)
    if [ "$J_DEV" != "$L_DEV" ]; then
        pass "Journal ($J_DEV) 与 Ledger ($L_DEV) 在不同设备"
    else
        fail "Journal 与 Ledger 在同一设备 ($J_DEV)，生产必须分离"
    fi
else
    warn "无法读取 bookkeeper.conf 中的目录配置"
fi

# 7. 磁盘使用率
echo ""
echo "--- 7. 磁盘使用率 ---"
THRESHOLD=85
for dir in "$JOURNAL_DIR" "$LEDGER_DIR"; do
    if [ -d "$dir" ]; then
        USAGE=$(df "$dir" | tail -1 | awk '{print $5}' | sed 's/%//')
        if [ "$USAGE" -gt "$THRESHOLD" ]; then
            fail "$dir 使用率 ${USAGE}% (超过 ${THRESHOLD}%)"
        else
            pass "$dir 使用率 ${USAGE}%"
        fi
    fi
done

# 8. 检查关键配置
echo ""
echo "--- 8. 关键配置检查 ---"
CONFIG_FILE="$PULSAR_HOME/conf/broker.conf"
if [ -f "$CONFIG_FILE" ]; then
    # managedLedgerDefaultEnsembleSize
    ENSEMBLE=$(grep "^managedLedgerDefaultEnsembleSize=" "$CONFIG_FILE" | cut -d= -f2)
    WRITE_Q=$(grep "^managedLedgerDefaultWriteQuorum=" "$CONFIG_FILE" | cut -d= -f2)
    ACK_Q=$(grep "^managedLedgerDefaultAckQuorum=" "$CONFIG_FILE" | cut -d= -f2)
    if [ "$ENSEMBLE" -ge 3 ] && [ "$WRITE_Q" -ge 3 ] && [ "$ACK_Q" -ge 2 ]; then
        pass "副本策略: E=$ENSEMBLE Qw=$WRITE_Q Qa=$ACK_Q"
    else
        fail "副本策略不满足生产最低要求 (推荐 3/3/2)，当前: $ENSEMBLE/$WRITE_Q/$ACK_Q"
    fi
    # journalSyncData
    SYNC=$(grep "^journalSyncData=" "$PULSAR_HOME/conf/bookkeeper.conf" | cut -d= -f2)
    if [ "$SYNC" = "true" ]; then
        pass "journalSyncData=true"
    else
        fail "journalSyncData 应为 true，当前: $SYNC"
    fi
else
    fail "找不到 broker.conf"
fi

# 9. 检查 TTL 和 Retention 设置（遍历所有 namespace）
echo ""
echo "--- 9. Namespace 策略抽查 ---"
NAMESPACES=$($PULSAR_HOME/bin/pulsar-admin namespaces list public 2>/dev/null || echo "")
for ns in $NAMESPACES; do
    TTL=$($PULSAR_HOME/bin/pulsar-admin namespaces get-message-ttl "$ns" 2>/dev/null || echo "0")
    RETENTION=$($PULSAR_HOME/bin/pulsar-admin namespaces get-retention "$ns" 2>/dev/null || echo "")
    if [ "$TTL" = "0" ]; then
        warn "Namespace $ns TTL=0（未设置，消息永不过期，注意磁盘）"
    else
        pass "Namespace $ns TTL=${TTL}s"
    fi
    if [ -z "$RETENTION" ] || [ "$RETENTION" = "{}" ]; then
        warn "Namespace $ns Retention 未设置"
    fi
done

# 10. 检查 ZooKeeper/Oxia 健康
echo ""
echo "--- 10. 元数据存储 ---"
if command -v nc &> /dev/null; then
    ZK_PORT=$(grep "^metadataStoreUrl\|^zookeeperServers" $PULSAR_HOME/conf/broker.conf 2>/dev/null | head -1 | grep -oP '\d+(?=/)' | tail -1)
    if [ -n "$ZK_PORT" ]; then
        echo ruok | nc -w 2 localhost "$ZK_PORT" 2>/dev/null | grep -q imok && pass "ZooKeeper/Oxia 响应正常" || fail "ZooKeeper/Oxia 无响应"
    else
        warn "无法识别元数据端口"
    fi
else
    warn "nc 命令不存在，跳过元数据检查"
fi

# 汇总
echo ""
echo "============================================"
echo " 巡检完成: PASS=$PASS  FAIL=$FAIL  WARN=$WARN"
echo "============================================"
```