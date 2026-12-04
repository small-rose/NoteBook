---
layout: default
title: SB3-Kafka
parent: SpringBoot3
has_children: false
nav_order: 1007
last_modified_date: 2026-12-04
---

Here are the Kafka practices on SpringBoot3 .
{: .fs-6 .fw-300 }


## Table of contents
{: .no_toc .text-delta }

# Spring Boot 3.5 + Kafka 实战指南

> 基于 Spring Boot 3.5.16 + Spring Kafka（spring-boot-starter-Kafka）的 Kafka 消息模式实战示例。

---

## 一、什么是 Kafka

Apache Kafka 是一个分布式事件流平台（Event Streaming Platform），官方一句话定义：

    Kafka 把“发布/订阅事件流、持久存储事件流、实时或回溯处理事件流”这三件事合在一个经过实战检验的分布式系统里。

事件（Event / Record / Message） 是 Kafka 的基本单位，结构上就是一个带 key + value + timestamp + headers 的记录。

它到底是什么？三种视角都成立：

- 分布式提交日志：append-only、不可变、按 offset 索引
- 消息中间件：producer/consumer 解耦，支持工作队列和发布订阅
- 流处理底座：配合 Kafka Streams / Connect 做实时 ETL 和数据管道

和 Pulsar 最本质的差别：Kafka 是 Broker 自己存数据（存算耦合），分区日志就是本地磁盘上的 .log 文件；Pulsar 是 Broker 无状态 + BookKeeper 有状态（存算分离）。这一条差异决定了后面所有的架构取舍——Kafka 赢在顺序 IO + 零拷贝的极致吞吐，Pulsar 赢在扩容不用搬数据。

官方给出的核心能力：
- 分布式、可弹性扩缩、容错、安全
- 裸机 / VM / 容器 / 云都能跑
- 客户端覆盖 Java/Scala（含 Kafka Streams）、Go、Python、C/C++ 及社区几十种语言


## 二、运行机制与核心架构

### 2.1 组件拓扑（4.x KRaft 模式）

```text
┌─────────────────────────┐   ┌──────────────────────────┐
│   Broker 节点 (1..N)     │   │  Controller 节点 (3 或 5) │
│   存分区日志 + 服务读写    │◀──│  Raft quorum 管元数据      │
│   process.roles=broker  │   │  process.roles=controller│
└─────────────────────────┘   └──────────────────────────┘
          ▲                              ▲
          │        高性能 TCP 协议        │
     Producer / Consumer / Connect / Streams
```

Broker：真正存数据的节点。每个 topic 拆成多个 partition，每个 partition 对应磁盘上一个目录（.log + .index + .timeindex）。

Controller（KRaft）：4.0 起唯一的元数据管理方式，ZooKeeper 已被彻底移除。Controller 用 Raft 共识协议维护一份 metadata log，里面存 topic/partition/ISR/配置等所有集群元数据变更。

- 3 节点 quorum 容忍 1 台故障，5 节点容忍 2 台
- 周期性把元数据快照落盘，类似 log compaction 的思路
- Leader 叫 active controller，处理所有 broker 发起的 RPC

三种角色组合：

- broker：只做存储
- controller：只做元数据
- broker,controller：混合模式，开发和快速上手用，生产不建议。


ZooKeeper 模式组件拓扑（Kafka 3.x 及更早）

```text
┌──────────────────────────────────────────┐   ┌──────────────────────────┐
│            Broker 集群 (1..N)             │   │  ZooKeeper 集群 (3 或 5)  │
│  ┌────────────────────────────────────┐  │   │  ZAB 共识 / 临时节点        │
│  │ Broker-1  ← 兼任 Controller (唯一)   │  │◀─▶│  /controller  ← 选举临时节点│
│  │ Broker-2   (普通 Broker)            │  │   │  /brokers/ids/*  ← 成员注册│
│  │ Broker-3   (普通 Broker)            │  │   │  /config/topics/* ← 配置  │
│  │ Broker-N   (普通 Broker)            │  │   │  /admin/...      ← ACL 等 │
│  └────────────────────────────────────┘  │   │  端口 2181                │
│   数据面：分区日志 + 客户端读写               │   │  控制面：元数据真源         │
└──────────────────────────────────────────┘   └──────────────────────────┘
              ▲                                              ▲
              │  LeaderAndIsr / UpdateMetadata RPC            │ Watch 回调
              └──────────────── Controller 推送 ───────────────┘
```

关键点：

- 没有独立的 Controller 进程。Controller 是某个普通 Broker 抢到的一个角色——谁先在 ZK 里创建成功 /controller 临时节点，谁就是 Controller。
- Controller 有且只有一个，其他 Broker 全是普通数据节点。它挂了靠 ZK 会话超时触发重新选举，新 Controller 要从 ZK 全量拉一遍元数据才能接管。
- 元数据真源在 ZooKeeper：Broker 注册、Topic/Partition 分配、ISR、config、ACL、Controller epoch 全以 znode 形式存在 ZK。
- 两条通信链路并存：Broker↔ZK（注册/监听）+ Controller↔Broker（RPC 推送 LeaderAndIsr / UpdateMetadata）。

ZooKeeper 和 KRaft 模式的对照

|维度	|ZooKeeper 模式（≤3.x）	|KRaft 模式（3.3+ 可用，4.0 唯一）|
|--------|--------|--------|
|元数据存放	|ZK 的 znode 树	|Kafka 内部 __cluster_metadata 日志|
|共识协议	|ZAB（ZooKeeper 自己的）	|Raft（Kafka 内置）|
|Controller	|单节点，从 Broker 里选	|quorum，独立 process.roles=controller 节点|
|Controller 故障切换	|重新选举 + 全量加载 ZK 元数据，慢	|Standby 已回放日志，秒级接管|
|要维护的集群	|Kafka + ZooKeeper 两套	|只 Kafka 一套 |
|关键配置	|zookeeper.connect、controlled.shutdown.*、inter.broker.protocol.version	|process.roles、controller.quorum.voters、node.id|
|端口	|Broker 9092 / ZK 2181	|Broker 9092 / Controller 9093|

> KRaft 把这些 ZooKeeper 时代的配置全部删掉了：zookeeper.*、controlled.shutdown.*、leader.imbalance.per.broker.percentage、reserved.broker.max.id、broker.id.generation.enable 等等。


### 2.2  Topic / Partition / Offset 三层寻址

```text
topic: orders
 ├── partition-0   ── 有序、不可变、append-only 日志
 │     offset: 0,1,2,3,4...（分区内单调递增，跨分区无全局序）
 ├── partition-1
 └── partition-2
```

- Partition 是并发单位：不同 partition 可以分布在不同 broker 上并行读写
- 顺序保证只在 partition 内：想要某个业务实体（如订单号）严格有序，就把它的 key 固定路由到同一个 partition（默认 key 的 hash 取模）
- Offset 是分区内位置指针，一旦分配永不改变，即使那条消息被 compact 掉了 offset 依然有效

分区数怎么定：

- 太少 → 并发上不去，单分区磁盘压力大
- 太多 → 元数据膨胀、leader 选举变慢、随机 IO 增加
- 经验值：单 partition 峰值不超过 5MB/s，按目标吞吐反推分区数

 
### 2.3 副本与 ISR

每个 partition 有 N 个副本（replication-factor），其中一个是 leader，其余是 follower：

- 所有读写都走 leader
- follower 从 leader 拉数据
- ISR（In-Sync Replicas） = 跟 leader 保持同步的副本集合
- acks=all 时，等 ISR 里所有副本都写入才返回 ack

Kafka 4.0 新增 ELR（Eligible Leader Replicas，KIP-966）：那些掉出 ISR 但数据其实完整的副本，会被 KRaft controller 记录在 ELR 里，故障时优先选 ELR 里的副本当 leader，避免选到落后副本导致数据丢失。

### 2.3 Consumer Group

- 同一个 group.id 下的 consumer 实例瓜分 topic 的 partition，一个 partition 只能被组内一个 consumer 消费
- 不同 group 之间互不影响，各自维护自己的 offset——这就是 Kafka 能同时支撑“订单服务”和“数仓同步”读同一份数据的原因
- 组内 consumer 数 > partition 数时，多出来的 consumer 空闲
- 想横向扩消费并发，就得加 partition 数



## 三、消息生命周期

一条消息从产生到被物理删除，要走完下面这条链路：


```text
① Producer.send(record)
     ↓ 分区器决定目标 partition（key hash 或 round-robin）
     ↓ 客户端攒批（linger.ms / batch.size）
② 发送到 partition leader 所在 Broker
     ↓
③ Broker append 到分区日志（顺序写磁盘 + page cache）
     ↓ 同步给 ISR 中的 follower
④ 等 acks 策略满足（0 / 1 / all）→ 回 ack 给 Producer
     ↓
⑤ Consumer 用 fetch 拉取（不是 Broker 推送）
     ↓
⑥ Consumer 处理完 commit offset
     ↓    （offset 存在 __consumer_offsets 这个内部 topic 里，
            不是存在消息本身上——消息不会被“消费掉”）
⑦ 【Retention 触发】按时间或大小滚动 segment，
     整个 segment 过期才删（不是逐条删）[8](@ref)
     ↓
⑧ 【或 Compact 触发】log cleaner 后台线程重拷贝 segment，
     每个 key 只保留最新值，null value 作为墓碑删除[14](@ref)
```


### 3.1 Kafka 的消息不会因消费而消失

Kafka 的消息不会因消费而消失。这是和 RabbitMQ / Pulsar 最大的心智差异——consumer 读消息不改变日志。想重放历史，把 offset 重置到最早就行。

数据何时消失只由两件事决定：

|机制	|作用对象	|触发条件	|默认|
|-------|-------|-------|-------|
|Retention（delete）	|整个 segment 文件	|retention.ms 或 retention.bytes 任一满足	|7 天（168h）|
|Log Compaction	|按 key 去重	|cleanup.policy=compact	|关闭|


### 3.2 Retention 的两个反直觉点

（1）Kafka 以 segment 为单位删除，不是逐条删。活跃 segment（正在写的那个）哪怕里面的消息都超时了也不会删。

（2）实际保留时间 ≈ 配置值 + 一个 segment 的滚动周期。低流量 topic 因为 segment 迟迟不滚动，消息可能比 retention.ms 多留一个 segment.ms（默认 7 天）。想精确控制保留 1 小时，得同时把 segment.ms 也调小。

3.3 Log Compaction 的四条保证

适合“保存实体当前状态”的 topic（如用户资料变更流）：

- 追平到 log head 的 consumer 能看到每一条写入的消息，offset 连续
- 顺序永不改变，compaction 只删不重排
- offset 永久有效，被 compact 掉的位置等价于下一个还存在的位置
- 墓碑（key + null value）在 delete.retention.ms（默认 24h）内对从头读的 consumer 可见，之后会被清理

- 可以两个策略叠加：cleanup.policy=delete,compact，先按保留期过滤再压缩。

## 四、核心特征

### 4.1 高吞吐的三个物理基础

- 顺序 IO：append-only 日志，磁盘顺序写
- Page Cache：数据先进 OS 页缓存，由内核后台刷盘，不主动 fsync（靠副本保证持久性）
- 零拷贝：sendfile 把数据从 page cache 直接推到网卡 socket，不经过用户态
 

### 4.2 副本与容错

- ISR 机制 + acks=all 保证不丢
- 幂等 Producer（enable.idempotence=true）：解决单分区重试重复
- 事务 Producer（transactional.id）：跨分区原子提交 + 读已提交隔离

### 4.3 消费模型

- Consumer Group 天然支持发布订阅（多 group 各读各的）和工作队列（同 group 内分摊 partition）
- 4.0 起 KIP-848 新一代消费协议 GA：增量协作式 rebalance，替代老的 stop-the-world 全停重平衡，大 group 扩缩容不再“全体卡顿”
- 4.1 起 Share Groups（KIP-932）preview：给 Kafka 加上传统的逐条 ack 队列语义，多个 consumer 可以协同消费同一批 partition，不再受“一个 partition 只能一个 consumer”的限制
 

### 4.4 生态三件套

- Kafka Connect：CDC / ES / S3 / JDBC 等几百个官方和社区 connector，做数据进出管道
- Kafka Streams：Java 库，直接在应用里做流处理，不用另起 Flink/Spark
- MirrorMaker 2：跨集群复制（4.0 已移除老 MM1）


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

|场景	|关键设计|
|-------|------|
|微服务解耦（订单→库存/优惠券/物流）	|一个 topic，多个 consumer group|
|数据库 CDC 同步数仓	|Debezium + Kafka Connect|
|日志/指标采集	|大 partition 数 + 高吞吐 producer + 短 retention|
|用户画像状态流	|cleanup.policy=compact topic|
|实时风控/大屏	|Kafka Streams 或 Flink 消费|
|跨地域多活	|MirrorMaker 2 双向复制|
|事件溯源（Event Sourcing）	|超长 retention + key 保序|
|类消息队列（点对点、逐条 ack）	|4.1+ Share Groups（preview）|


### 5.1 用得好小技巧

① 用 key 换顺序，而不是加分区
> 想要“同一个订单的所有事件按顺序处理”，把 orderId 设为 key，默认分区器保证同 key 落同 partition。不要为了减少热点就随机 key，顺序就没了。

② compact topic 当“持久化 KV 表”
> users-profile 这种 topic 设 cleanup.policy=compact，重启任何 consumer 从 offset 0 重放就能重建全量状态，比外挂 Redis 更抗灾。

③ 幂等 + 事务分清边界

> 只是怕网络重试产生重复 → 开 enable.idempotence=true 就够了
> 
>要让“消费 offset + 输出消息 + 外部 DB 更新”原子一致 → 才上事务 + ReadCommitted 隔离

④ rebalance 痛点用 KIP-848 解
> 4.0 升级完成后新协议在 broker 端自动启用，consumer 端显式设 group.protocol=consumer 即可享受增量协作 rebalance。大 group（几百个 consumer）场景收益最明显。

⑤ 分区数一次给够
> Kafka 不支持减少分区数。新建 topic 时按“峰值吞吐 / 单分区 5MB/s”再 ×1.5 预留，宁可多给别少给。

⑥ 别乱调 flush.messages
> 官方明确建议不要主动 fsync，靠副本 + OS 后台刷盘更高效。强一致场景用 acks=all + min.insync.replicas=2，而不是靠 flush。

## 六 重要版本变化（选型与避坑）

### 6.1 特性成熟时间线（官方 Feature Matrix）

|版本	|关键变化|
|0.x ~ 2.x	|只有 ZooKeeper 模式|
|2.8	|KRaft 首次以早期版亮相|
|3.0	|KRaft 首次以早期预览出现|
|3.3	|KRaft 标记为生产可用|
|3.5~3.9	|ZooKeeper→KRaft 迁移工具链成熟，3.9.x 是存量 ZK 集群升级 4.0 前的桥接版本。两种模式并存，配置决定走哪套。process.roles 不设 + 配了 zookeeper.connect 就是老模式；设了 process.roles 就是 KRaft|
|4.0.0（2025-03）	|ZooKeeper 彻底移除，KRaft-only；KIP-848 新消费协议 GA；KIP-932 Share Groups early access；KIP-966 ELR preview；Broker/Connect/工具要求 Java 17，客户端 Java 11；Log4j2 替代 Log4j 1.x；MirrorMaker 1 移除|
|4.0.1 / 4.0.2（2025-10 / 2026-03）	|修 topic 路由竞态、日志目录误标 offline、Streams at-least-once 违规、group coordinator RecordTooLarge 等问题|
|4.1（2025-09）	|Share Groups 升 preview；Streams 服务端协调 rebalance early access；KRaft 动态 voter（KIP-853）；连接器多版本共存|
|4.2 / 4.3（2026）	|Tiered Storage、coordinator、运维治理继续补强|
|4.4.0（2026-10）	|当前最新主线版本|

> 结论：生产环境最低建议 2.11+，新项目直接 4.x。 2.8 以下的事务、Key_Shared 都别碰。

### 6.2  升级 4.x 的硬门槛

这几条是升级前必须知道的，踩了就升不动：

- 1、ZooKeeper 模式的集群必须先迁到 KRaft，才能升 4.0
- 2、源集群版本至少 3.3.x（KRaft 首个生产就绪版）；低于 3.3 的先升到 3.9.x 再跳 4.0
- 3、客户端（含 Connect、Streams）必须 ≥ 2.1，否则老协议 API 已被移除会直接报错
- 4、元数据降级不支持——4.0 的 metadata 有结构变更，升上去就回不来
- 5、KRaft 模式下这些配置已删除：zookeeper.connect、controlled.shutdown.*、inter.broker.protocol.version、leader.imbalance.per.broker.percentage、一堆 password.encoder.*
- 6、新消费协议一旦被 group 启用，集群最低只能降到 3.4.1


### 6.3 选型建议

- 新集群：直接 4.4.x，KRaft-only，3 或 5 个 controller
- 存量 3.3~3.9 KRaft 集群：滚动升 4.0.x → 4.2/4.4，升完跑 kafka-features.sh --upgrade 固化元数据版本
- 存量 ZooKeeper 集群：先按官方 zk2kraft 迁移流程走，别想着一步到位
- Java 版本：Broker 侧 17+，客户端 11+ 就够


### 6.4 注意事项

- 以为 consumer ack 会删消息​ —— 不会，只有 retention 和 compaction 会删
- retention.ms 设 1 小时却发现消息留了 1 天​ —— 因为 segment 没滚动，活跃段不删
- 想减少分区数​ —— 不支持，只能新建 topic 换名字迁数据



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
boot3-kafka/
├── README.md                          # 案例总文档（含规划全文 + 实测结果）
├── pom.xml                            # Boot 3.5.16 + spring-kafka 3.3.16
├── .gitignore / .gitattributes / mvnw* / .mvn/   # 与 boot3-pulsar 骨架一致
├── docs/kafka/
│   ├── docker-compose.yml             # Kafka 3.9.2 KRaft 单节点 + Kafka UI（仅提供，未执行）
│   └── init-topics.sh                 # kafka-topics.sh 建全部 Topic（分区/副本）
└── src/
    ├── main/java/com/small/rose/boot3kafka/
    │   ├── Boot3KafkaApplication.java
    │   ├── common/
    │   │   ├── TopicConstants.java      # Topic / Group / Header 常量集中定义
    │   │   └── MessageHeaders.java      # traceId / source Header 键
    │   ├── config/
    │   │   ├── KafkaProducerConfig.java # 默认 / 事务 / 请求响应三模板
    │   │   ├── KafkaConsumerConfig.java # 多容器工厂：批量 / 手动 ack / 批量监听 / 重平衡 / 应答
    │   │   ├── KafkaTopicConfig.java    # NewTopic Bean 自动补建 Topic
    │   │   ├── KafkaErrorHandlerConfig.java # 重试策略说明占位（声明式注解实现）
    │   │   └── KafkaListenerConfig.java # Header 链路日志工具 Bean
    │   ├── dto/
    │   │   ├── OrderEvent.java          # 订单事件（统一消息体）
    │   │   ├── PaymentEvent.java        # 支付事件（差异化消息体）
    │   │   ├── DelayEnvelope.java       # 延迟投递信封
    │   │   └── ReplyEvent.java          # 请求-响应应答体
    │   ├── producer/
    │   │   ├── SimpleProducer.java      # 同步/异步回调/幂等/Header/支付消息
    │   │   ├── PartitionProducer.java   # 指定分区 + key 路由
    │   │   ├── OrderedProducer.java     # 按 key 保序
    │   │   ├── BatchProducer.java       # 批量发送
    │   │   ├── DelayProducer.java       # 延迟消息入 delay Topic
    │   │   ├── TransactionalProducer.java # 事务提交 / 回滚
    │   │   └── ReplyProducer.java       # ReplyingKafkaTemplate 请求-响应
    │   ├── consumer/
    │   │   ├── p2p/OneToOneConsumer.java
    │   │   ├── fanout/FanoutConsumerA/B/C.java
    │   │   ├── competing/CompetingWorkerA/B.java
    │   │   ├── ordered/KeyPartitionedConsumer.java、PartitionConsumer.java
    │   │   ├── batch/BatchConsumer.java
    │   │   ├── delay/DelayScheduler.java、DelayTargetConsumer.java
    │   │   ├── txn/TxnConsumer.java
    │   │   ├── idempotent/IdempotentConsumer.java
    │   │   ├── retry/RetryConsumer.java
    │   │   ├── manual/ManualAckConsumer.java
    │   │   ├── seek/SeekConsumer.java
    │   │   ├── assign/AssignConsumer.java
    │   │   ├── reply/ReplyConsumer.java
    │   │   └── trace/HeaderTraceConsumer.java
    │   └── controller/DemoController.java    # 16 个案例统一 REST 触发入口
    ├── main/resources/application.yaml       # 端口 8083
    └── test/java/com/small/rose/boot3kafka/Boot3KafkaApplicationTests.java

```

### 4.4 场景一览

**A 层 · 基础消息模型（5 个，对标 Pulsar）**

| # | 场景 | Topic | 关键机制 | 生产者 → 消费者 |
|---|------|-------|----------|-----------------|
| 1 | 点对点 | `order-p2p`（1 分区） | 单 group 单实例，分区内有序 | `SimpleProducer` → `OneToOneConsumer` |
| 2 | 扇出 | `order-fanout` | 3 个独立 group，各收全量 | `SimpleProducer` → `FanoutConsumerA/B/C` |
| 3 | 竞争消费 | `order-m2m`（6 分区） | 同 group 2 实例分摊 + 重平衡监听 | `SimpleProducer` → `CompetingWorkerA/B` |
| 4 | 按 key 保序 | `order-ordered`（12 分区） | 同 key 固定分区，分区内有序 | `OrderedProducer` → `KeyPartitionedConsumer` |
| 5 | 延迟消息 | `order-delay` → `order-delay-target` | 延迟 Topic + 内存优先队列 + `@Scheduled` 转发 | `DelayProducer` → `DelayScheduler` → `DelayTargetConsumer` |

**B 层 · Kafka 特有机制（11 个）**

| # | 场景 | Topic | 关键机制 | 代码位置 |
|---|------|-------|----------|----------|
| 6 | 指定分区路由 | `order-partition`（4 分区） | `ProducerRecord` 指定 partition | `PartitionProducer` / `PartitionConsumer` |
| 7 | 批量发送与消费 | `order-batch`（2 分区） | `linger.ms`/`batch.size` + batch listener | `BatchProducer` / `BatchConsumer` |
| 8 | 事务消息 | `order-txn-in/out` | `executeInTransaction` + `read_committed` | `TransactionalProducer` / `TxnConsumer` |
| 9 | 幂等生产者 | `order-idempotent` | `enable.idempotence=true` + `acks=all` | `SimpleProducer.sendIdempotent` |
| 10 | 重试与死信 | `order-retry` | `@RetryableTopic` 4 次尝试 + `-dlt` | `RetryConsumer` |
| 11 | 手动提交 offset | `order-manual` | `MANUAL_IMMEDIATE` + `acknowledge()` | `ManualAckConsumer` |
| 12 | offset 回溯 + 手动分配 | `order-seek` / `order-m2m` | `ConsumerSeekAware` + `@TopicPartition` | `SeekConsumer` / `AssignConsumer` |
| 13 | 请求-响应 | `order-reply` → `order-reply-target` | `ReplyingKafkaTemplate` + `@SendTo` | `ReplyProducer` / `ReplyConsumer` |
| 14 | Header 链路透传 | 复用各 Topic | `traceId` / `source` 自定义 Header | `SimpleProducer.sendWithHeaders` / `HeaderTraceConsumer` |
| 15 | 重平衡监听 | `order-m2m` | `ConsumerRebalanceListener` 打印分区分配 | `KafkaConsumerConfig` / `CompetingWorkerA/B` |
| 16 | 拦截器埋点 | 全局 | `RecordInterceptor` 打印 topic/partition/offset/traceId | `KafkaConsumerConfig` |


### 4.4 完整代码

仓库代码：[https://github.com/small-rose/springboot3-all/tree/main/boot3-kafka](https://github.com/small-rose/springboot3-all/tree/main/boot3-kafka)

## 五、实现注意事项

实现注意事项（踩坑提示）

- Kafka 无原生延迟：场景 5 采用内存优先队列，仅适合演示；生产请改用 Redis ZSET / DB 延迟表 / RocketMQ。
- 幂等 ≠ 业务去重：enable.idempotence 只防网络重试重复，业务层仍需按 orderId 去重（见 C 层 19）。
- 有序性边界：按 key 保序只保证同一分区内有序；分区数变更会改变 key→partition 映射。
- 事务隔离级别：read_committed 对非事务消息同样可见，但会增加一点消费延迟。
- @SendTo 依赖 replyTemplate：自定义容器工厂必须 setReplyTemplate(kafkaTemplate)，否则启动报 a KafkaTemplate is required to support replies。
- 多 KafkaTemplate 注入歧义：事务模板、请求响应模板与默认模板并存时，默认模板需标 @Primary。
- Embedded Kafka Topic 数：不要在 @EmbeddedKafka(topics=...) 里一次建太多高分区 Topic（16×12 会超时）；交给 NewTopic Bean 建更稳。
- 手动 ack 方法名：Spring Kafka 3.3.x 是 acknowledgment.acknowledge()，不是 ack()。
- 重试注解的 Backoff 包：@RetryableTopic(backoff = @Backoff(...)) 用的是 org.springframework.retry.annotation.Backoff。
- 批量消费的 ack 粒度：整批共用一次 ack，单条失败需自定义 ErrorHandler，否则可能丢消息。
- 端口错开：8083（Kafka）/ 8081（Pulsar）/ 8082（JTA）可同时启动；Kafka UI 为 8084。
