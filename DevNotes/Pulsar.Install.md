---
layout: default
title: Pulsar Install
parent: DevNotes
nav_order: 9
---


# Pulsar Install
{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---
# Pulsar Install

## Pular 结构
> Pulsar 和 Kafka 的玩法完全不一样。Pulsar 没有“KRaft”这种东西，单机叫 standalone（一个 JVM 里把 broker + 元数据存储 + BookKeeper 全塞进去），集群则是 ZooKeeper/Oxia + BookKeeper + Broker​ 三层分开部署。所以下面这份教程不会套 Kafka 的思路，全部按 Pulsar 自己的架构走。

- Windows 原生不被 Pulsar 官方支持。官方文档原话：“Pulsar does not officially support Windows”，开发环境强烈建议用 WSL2​ 或 Docker Desktop（Linux 容器模式）。

- 可视化工具用 Pulsar Manager（Apache 官方出品），Web UI 跑在 9527，后端 API 在 7750。

版本基线：Pulsar 4.2.x（Java 21 必需，4.0+ 起强制 JDK 21）。

Pulsar 的消息寻址是三层结构，跟 Kafka 的“topic + partition”不一样：

```text
租户(tenant)  →  命名空间(namespace)  →  主题(topic)
public       /  default             /  my-topic
```

- 租户：多租户隔离的最高单位，不同团队/业务线各一个。
  命名空间：租户下的逻辑分组，配额、权限、TTL 都在这一层配。

- 主题：完整名字长这样 persistent://public/default/my-topic，persistent 表示持久化（还有 non-persistent）。

>standalone 启动时自动创建 public 租户和 public/default 命名空间，所以本地开发可以直接用，不用手动建。

两个端口记住：

- 6650：Pulsar 二进制协议端口，客户端（Java/Python/Go SDK）连它发消息。
- 8080：HTTP 管理端口，pulsar-admin、REST API、Pulsar Manager 都走它。



## 二、Linux 单机

> standalone 模式

目标：实现一台机器上运行一个 Kafka broker，既当 broker 又当 controller（KRaft 模式）。不需要 ZooKeeper。


### 1.1 前置条件

```bash
java -version    # 必须 JDK 21（Pulsar 4.0+）
# Ubuntu/Debian
sudo apt update && sudo apt install openjdk-21-jdk -y
# CentOS/RHEL
sudo yum install java-21-openjdk-devel -y
```
内存建议 ≥ 4GB 空闲，磁盘 ≥ 5GB。

standalone 默认 JVM 堆 2G，可在 conf/pulsar_env.sh 的 PULSAR_MEM 调小。

### 1.2 下载解压

```
cd /opt
curl -LO "https://www.apache.org/dyn/closer.lua/pulsar/pulsar-4.2.5/apache-pulsar-4.2.5-bin.tar.gz?action=download"
tar xvfz apache-pulsar-4.2.5-bin.tar.gz
sudo mv apache-pulsar-4.2.5 /opt/pulsar
sudo chown -R $USER:$USER /opt/pulsar
cd /opt/pulsar
```

目录说明：

- bin/  :pulsar、pulsar-admin、pulsar-client、pulsar-daemon 等命令
- conf/ :broker.conf、standalone.conf、bookkeeper.conf、- zookeeper.conf
- lib/ :依赖 JAR
- data/ :（启动后生成）ZooKeeper + BookKeeper 数据
- logs/（启动后生成）服务端日志

### 1.3 启动 standalone

前台启动（看得见日志，调试用）：

```bash
cd /opt/pulsar
bin/pulsar standalone
```
后台启动（长期跑）：
```
bin/pulsar-daemon start standalone
# 停止
bin/pulsar-daemon stop standalone
```

启动成功的标志日志：

```text
INFO  org.apache.pulsar.broker.web.WebService - HTTP Service started at http://0.0.0.0:8080
INFO  org.apache.pulsar.broker.PulsarService - messaging service is ready,
      broker url=pulsar://localhost:6650, cluster=standalone
```

>  standalone 内部发生了什么：ZooKeeper（元数据）+ BookKeeper（消息存储）+ Broker（服务层）三个组件全在同一个 JVM 里跑，对外只暴露 6650 和 8080。所以你不需要单独起 ZK 或 Bookie。

### 1.4 可用性验证（四步，缺一不可）

第 1 步：健康检查

```bash
bin/pulsar-admin brokers healthcheck
# 输出 "OK" 即 broker 活着
```

第 2 步：建 topic

```bash
bin/pulsar-admin topics create persistent://public/default/my-topic
bin/pulsar-admin topics list public/default
```
此时光标等待输入，随便打几行字，回车。

第 3 步：开消费者（终端 A，先开，挂着等）

```bash
cd /opt/pulsar
bin/pulsar-client consume persistent://public/default/my-topic \
  -s 'my-sub' -p Earliest -n 0
```

- -s：订阅名（Pulsar 的订阅是持久的，同名订阅会记住消费位点）
- -p Earliest：从最早未消费消息开始
- -n 0：一直消费不退出

第 4 步：开生产者（终端 B）

```bash
cd /opt/pulsar
bin/pulsar-client produce persistent://public/default/my-topic \
  --messages 'Hello Pulsar!'
```

终端 A 应该立刻打出：
```text
----- got message -----
key:[null], properties:[], content:Hello Pulsar!
```

附加验证：看 topic 统计

```bash
bin/pulsar-admin topics stats persistent://public/default/my-topic
# 关注 msgRateIn / msgRateOut / backlogSize / subscriptions
```

### 1.5 Pulsar Manager 可视化

Pulsar Manager 是独立进程，用 Docker 起最省事:

```bash
docker run -it -d \
  -p 9527:9527 -p 7750:7750 \
  -e SPRING_CONFIGURATION_FILE=/pulsar-manager/pulsar-manager/application.properties \
  --name pulsar-manager \
  apachepulsar/pulsar-manager:v0.2.0
```

初始化超级管理员账号（只做一次）：

```
CSRF_TOKEN=$(curl http://localhost:7750/pulsar-manager/csrf-token)
curl -H "X-XSRF-TOKEN: $CSRF_TOKEN" \
     -H "Cookie: XSRF-TOKEN=$CSRF_TOKEN;" \
     -H "Content-Type: application/json" \
     -X PUT http://localhost:7750/pulsar-manager/users/superuser \
     -d '{"name": "admin", "password": "apachepulsar", "description": "test", "email": "you@example.com"}'
```

浏览器打开 `http://<Linux主机IP>:9527`，用 `admin / apachepulsar` 登录。

添加环境（Environment）：

- Name: local-standalone
- Service URL: http://<Linux主机IP>:8080 ← 注意不能写 localhost，因为 Manager 跑在容器里

进去后能看到 Tenants / Namespaces / Topics / Subscriptions / Brokers 五个页签，点 public/default/my-topic 能看到刚发的消息和订阅积压说明可视化打通。

> 最常见的坑：Manager 容器里写 localhost:8080 会连到自己而不是 Pulsar。要么写宿主机 IP，要么用 --network host（Linux 专用）。


## 三、Linux 集群

生产环境高可用。

### 3.1 架构差异

Pulsar 集群是三层分离的，跟 Kafka 的“broker 合体 controller”完全不同：

```text
┌─────────────┐   ┌──────────────┐   ┌─────────────┐
│  ZooKeeper  │   │  BookKeeper  │   │   Broker    │
│  (元数据)    │   │  (消息存储)   │   │  (服务接入)  │
│  3 节点      │   │  3 Bookie    │   │  3 Broker   │
└─────────────┘   └──────────────┘   └─────────────┘
```
- ZooKeeper：存元数据（topic 在哪、schema、租户配置）
- BookKeeper：真正的消息存储，由若干 Bookie​ 节点组成
- Broker：无状态，客户端只连它，它再去 Bookie 读写

三台机器规划（每台同时跑 ZK + Bookie + Broker，测试够用；生产建议 Broker 和 Bookie 分机部署）：

目标：三台机器组成一个 KRaft 集群，每台同时扮演 broker 和 controller。一台挂了不影响整体。

假设三台机器 IP：

node1/zk1: 192.168.1.11
node2/zk2: 192.168.1.12
node3/zk3: 192.168.1.13

三台都先按第一节 1.1~1.2 装好 JDK 21 + 解压 Pulsar 到 /opt/pulsar。


### 3.2 配置 ZooKeeper（三台）

每台创建 data 目录并写 myid：

```bash
sudo mkdir -p /opt/pulsar/data/zookeeper
echo 1 | sudo tee /opt/pulsar/data/zookeeper/myid    # node1 写 1，node2 写 2，node3 写 3
sudo chown -R $USER:$USER /opt/pulsar/data
```

编辑 `conf/zookeeper.conf`，三台内容基本一致，只差 myid 文件：

```properties
dataDir=/opt/pulsar/data/zookeeper
clientPort=2181
maxClientCnxns=60
initLimit=10
syncLimit=5

# 三台互相认识（2888 是 follower 连 leader，3888 是选举端口）
server.1=192.168.1.11:2888:3888
server.2=192.168.1.12:2888:3888
server.3=192.168.1.13:2888:3888

# 4lw 白名单，健康检查要用
4lw.commands.whitelist=*
```

三台依次启动（有先后依赖，一台起来再起下一台）：

```bash
bin/pulsar-daemon start zookeeper
# 验证
echo ruok | nc 192.168.1.11 2181    # 应回 imok
```

### 3.3 初始化集群元数据（只在 node1 执行一次）

```bash
cd /opt/pulsar
bin/pulsar initialize-cluster-metadata \
  --cluster pulsar-cluster \
  --zookeeper 192.168.1.11:2181,192.168.1.12:2181,192.168.1.13:2181 \
  --configuration-store 192.168.1.11:2181,192.168.1.12:2181,192.168.1.13:2181 \
  --web-service-url http://192.168.1.11:8080 \
  --web-service-url-tls https://192.168.1.11:8443 \
  --broker-service-url pulsar://192.168.1.11:6650 \
  --broker-service-url-tls pulsar+ssl://192.168.1.11:6651
```

>--cluster 的名字后面 broker.conf 里必须一字不差地写上，否则 broker 起不来。


### 3.4 配置并启动 BookKeeper（三台）

每台创建数据目录（journal 和 ledger 强烈建议分盘，生产用 NVMe + SSD）：

```bash
sudo mkdir -p /opt/pulsar/data/bookkeeper/journal /opt/pulsar/data/bookkeeper/ledgers
sudo chown -R $USER:$USER /opt/pulsar/data
```

编辑 `conf/bookkeeper.conf`，三台只有 `advertisedAddress` 不同：

```properties
journalDirectory=/opt/pulsar/data/bookkeeper/journal
ledgerDirs=/opt/pulsar/data/bookkeeper/ledgers

# ★ 三台各写自己的 IP
advertisedAddress=192.168.1.11     # node2 改 .12，node3 改 .13

# 指向 ZK 集群
zkServers=192.168.1.11:2181,192.168.1.12:2181,192.168.1.13:2181
metadataServiceUri=zk+hierarchical://192.168.1.11:2181,192.168.1.12:2181,192.168.1.13:2181/ledgers

# 内存（按机器调）
journalMaxMemoryMB=1024
```

先格式化一次（只在首次部署、且 ZK 是空的时候执行，三台各跑一次）：

```bash
bin/bookkeeper shell metaformat
# 会提示确认，输 yes
```
> ⚠️ 如果 ZK 里已经有数据（比如之前跑过），千万别再 metaformat，会把元数据清空。


启动 Bookie（三台都要执行）：

```bash
bin/pulsar-daemon start bookie
# 验证
bin/bookkeeper shell bookiesanity    # 输出 "Bookie sanity test succeeded"
```

### 3.5 配置并启动 Broker（三台）

编辑 `conf/broker.conf`，三台只有 `advertisedAddress` 不同：

```properties
# 集群名，必须和 initialize-cluster-metadata 里的 --cluster 一致
clusterName=pulsar-cluster

# 元数据 / 配置存储
zookeeperServers=192.168.1.11:2181,192.168.1.12:2181,192.168.1.13:2181
configurationStoreServers=192.168.1.11:2181,192.168.1.12:2181,192.168.1.13:2181

# ★ 三台各写自己的 IP
advertisedAddress=192.168.1.11     # node2 改 .12，node3 改 .13
bindAddress=0.0.0.0

# 端口
brokerServicePort=6650
webServicePort=8080

# ★★ 关键：3 Bookie 集群的副本策略（默认值是 2/2/2，3 节点要改成 3/3/2）
managedLedgerDefaultEnsembleSize=3
managedLedgerDefaultWriteQuorum=3
managedLedgerDefaultAckQuorum=2

# 允许自动创建租户/命名空间（开发方便，生产关掉）
allowAutoTopicCreation=true
autoCreateTenant=true
autoCreateNamespace=true
```

三个副本参数的含义（新手最容易懵的地方）：

- EnsembleSize=3：每条消息的 ledger 分散写到 3 个 Bookie
- WriteQuorum=3：每次写入要发给 3 个 Bookie
- AckQuorum=2：只要有 2 个 Bookie 确认就算写成功（容忍 1 台挂）


启动 Broker（三台）：

```bash
bin/pulsar-daemon start broker
# 验证
bin/pulsar-admin brokers list pulsar-cluster
# 应列出三台 192.168.1.11:8080 / .12:8080 / .13:8080
bin/pulsar-admin brokers healthcheck
```

### 3.6 集群可用性验证

在任意一台执行：

```bash
# 1. 建租户 + 命名空间（集群模式不像 standalone 自动有 public/default 的跨节点权限，显式建更稳）
bin/pulsar-admin tenants create app-tenant \
  --allowed-clusters pulsar-cluster
bin/pulsar-admin namespaces create app-tenant/prod

# 2. 建分区 topic（3 分区，打散到 3 个 broker）
bin/pulsar-admin topics create-partitioned-topic \
  persistent://app-tenant/prod/events --partitions 3

# 3. 看分区分布
bin/pulsar-admin topics partitioned-stats \
  persistent://app-tenant/prod/events --per-partition
```

生产消费端到端（两个终端）：

```bash
# 终端 A（node1）
bin/pulsar-client consume persistent://app-tenant/prod/events \
  -s cluster-sub -p Earliest -n 0

# 终端 B（node3，跨节点验证！）
bin/pulsar-client produce persistent://app-tenant/prod/events \
  --messages 'cross-node-hello' -n 5
```

终端 A 收到 5 条 cross-node-hello = 跨 broker 路由正常。

### 3.7 故障演练

>>必做，验证高可用

```bash
# 停掉 node2 的 broker
ssh node2 'cd /opt/pulsar && bin/pulsar-daemon stop broker'

# 立刻在 node1 继续生产消费，不应中断（AckQuorum=2，还剩 2 个 Bookie 够写）
bin/pulsar-client produce persistent://app-tenant/prod/events --messages 'after-failover'

# 恢复
ssh node2 'cd /opt/pulsar && bin/pulsar-daemon start broker'
bin/pulsar-admin brokers list pulsar-cluster   # 三台都回来
```

### 3.8 Pulsar Manager 连集群

在任意能 ping 通三台机器的地方（比如 node1 或你的办公机）跑 Manager：

```bash
docker run -it -d \
  -p 9527:9527 -p 7750:7750 \
  --name pulsar-manager \
  apachepulsar/pulsar-manager:v0.2.0
```

初始化 superuser（同 1.5），然后浏览器打开 http://<Manager所在机器IP>:9527，添加 Environment：

- Service URL: http://192.168.1.11:8080 （填任意一台 broker 的 HTTP 地址即可，Manager 会通过它发现整个集群）

进去后 Brokers 页应显示 3 个在线节点，停掉 node2 刷新会变 2 个 = 集群可视化打通。

## 四、Windows dev 环境

Pulsar 官方不支持 Windows 原生运行。

### 方案 A（强烈推荐）：WSL2 里跑 Linux 版 standalone

### A1. 装 WSL2

管理员 PowerShell：
```bat
wsl --install -d Ubuntu-22.04
```
装完重启，打开 Ubuntu 终端，确认 wsl -l -v 显示 VERSION 2。

### A2. WSL2 里按「第一节 Linux 单机」全套走一遍

```bat
# 在 WSL Ubuntu 里
sudo apt update && sudo apt install openjdk-21-jdk -y
cd ~
curl -LO "https://www.apache.org/dyn/closer.lua/pulsar/pulsar-4.2.5/apache-pulsar-4.2.5-bin.tar.gz?action=download"
tar xvfz apache-pulsar-4.2.5-bin.tar.gz
cd apache-pulsar-4.2.5
bin/pulsar standalone
```

### A3. Windows 侧访问

WSL2 的 localhost 和 Windows 的 localhost 是互通的（WSL2 的 localhostForwarding 默认开），所以：

- Windows 上的 Java/Python 客户端直接连 pulsar://localhost:6650 ✅

- 浏览器直接开 http://localhost:8080 看 Pulsar 自带的管理台 ✅

### A4. Pulsar Manager

Windows 侧用 Docker Desktop 起 Manager：
```bat
docker run -it -d -p 9527:9527 -p 7750:7750 --name pulsar-managerbash apachepulsar/pulsar-manager:v0.2.0
```

初始化 superuser 后，浏览器开 http://localhost:9527 ，Environment 的 Service URL 填：
```text
http://host.docker.internal:8080
```
（host.docker.internal 是 Docker Desktop 提供的宿主机别名，会转发到 Windows 宿主，再由 WSL2 转发到 WSL 里的 Pulsar）。

### A5. IDE 联调

IntelliJ IDEA / VS Code 都支持直接连 WSL2 里的项目目录开发。Java 客户端依赖：
```xml
<dependency>
  <groupId>org.apache.pulsar</groupId>
  <artifactId>pulsar-client</artifactId>
  <version>4.2.5</version>
</dependency>
```
代码里
`PulsarClient.builder().serviceUrl("pulsar://localhost:6650").build() ` 直接能连上 WSL 里的 standalone。

### 方案 B：Docker Desktop 直接跑 standalone

>不想装 WSL 发行版时用

### B1. 前置

- Docker Desktop 装好，Settings → General → 勾选 "Use the WSL 2 based engine"

- 确认是 Linux 容器模式（右下角鲸鱼图标切到 Linux containers）

### B2. 一行起 standalone

PowerShell：

```
docker run -it `
  -p 6650:6650 `
  -p 8080:8080 `
  --mount source=pulsardata,target=/pulsar/data `
  --mount source=pulsarconf,target=/pulsar/conf `
  --name pulsar-standalone `
  apachepulsar/pulsar:4.2.5 bin/pulsar standalone
```
CMD 版把  `` 换成 ^`。

参数解释：

- --mount source=pulsardata：Docker 具名卷，容器重启数据不丢
- 容器内部以 UID 10000​ 运行，如果用 -v 挂宿主机目录，要保证目录对 UID 10000 或 GID 0 可写

### B3. 进容器验证

```bash
docker exec -it pulsar-standalone bash
# 容器内
bin/pulsar-admin brokers healthcheck
bin/pulsar-client produce persistent://public/default/win-test --messages 'hello from windows'
bin/pulsar-client consume persistent://public/default/win-test -s win-sub -p Earliest -n 1
```

### B4. Windows 侧客户端连
```java
PulsarClient client = PulsarClient.builder()
    .serviceUrl("pulsar://localhost:6650")
    .build();
```
端口已映射到宿主，localhost:6650 直接通。

### B5. Pulsar Manager（同方案 A4）

```bash
docker run -it -d -p 9527:9527 -p 7750:7750 --name pulsar-manager apachepulsar/pulsar-manager:v0.2.0
```

Service URL 填 http://host.docker.internal:8080。


>💡 方案 A vs B 怎么选：
>
> 要在 WSL 里写代码、跑 Functions、调 bookkeeper 参数采用方案A
>
>只想快速起一个 Pulsar 给 Windows 上的 Java/Python 程序当消息中间件用方案B则更省事


## 五、应用案例

### 5.1 核心组件

Spring Pulsar 的自动配置给你准备好了四个核心 Bean，只需要注入使用即可。

- PulsarClient ：底层客户端，连 6650
- PulsarTemplate ：生产者入口，send() / sendAsync()
- PulsarAdministration ：管理端，连 8080，可建/改 topic
- @PulsarListener ：消费者注解，Spring Boot 自动启用监听容器

两个端口必须分清：

- 6650 = 数据面，客户端发消息走它 → spring.pulsar.client.service-url
- 8080 = 管理面，admin API / Pulsar Manager 走它 → spring.pulsar.admin.service-url

> 默认值就是 pulsar://localhost:6650 和 http://localhost:8080 ，本机 standalone 甚至可以不配。

### 5.2 工程依赖

- Pulsar 4.x 服务端要 JDK 21，但客户端 Spring Boot 应用 JDK 17 就够
- 工程 Spring Boot 3.x + Java 17+

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-pulsar</artifactId>
</dependency>
```
如果要发 JSON 对象， Jackson 一般已被 web starter 带上；没带 web 就补：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

工程规划：

```text
src/main/java/com/example/pulsar/demo/
├── PulsarDemoApplication.java
├── dto/OrderEvent.java
├── producer/OrderProducer.java
├── consumer/OrderConsumer.java
└── controller/OrderController.java
src/main/resources/application.yml
pom.xml
```
启动顺序：先 Pulsar standalone → 再 Spring Boot → curl 发一条 → 控制台看回显。

基础收发链路已经跑通，接下来可以选一个更贴近生产的方向继续：

### 5.3 application.yml 配置

```yaml
spring:
  pulsar:
    client:
      service-url: pulsar://localhost:6650     # 数据面
      connection-timeout: 10s
      operation-timeout: 30s
    admin:
      service-url: http://localhost:8080       # 管理面（建 topic 用）
    defaults:
      topic:
        tenant: public                          # 简写 topic 时默认租户
        namespace: default                      # 简写 topic 时默认命名空间
    consumer:
      subscription:
        type: Shared                            # 默认 Exclusive，开发建议 Shared
        initial-position: Earliest              # 新订阅从最早开始读，方便调试
    producer:
      batching-enabled: true
      batching-max-messages: 1000
```


> 💡 因为配了 defaults.topic.tenant=public / namespace=default，代码里写 "spring-demo" 就等于 persistent://public/default/spring-demo ，省得每处都敲全名。

### 5.4 消息模型（DTO）

```java
package com.example.pulsar.demo.dto;

public class OrderEvent {
    private String orderId;
    private String userId;
    private double amount;

    public OrderEvent() {}                       // Jackson 反序列化必须有

    public OrderEvent(String orderId, String userId, double amount) {
        this.orderId = orderId;
        this.userId = userId;
        this.amount = amount;
    }
    // getter / setter 省略
}
```
非原始类型（POJO）Spring Pulsar 会自动推断成 Schema.JSON​ ，不用手动注册。


### 5.5 生产者：用 PulsarTemplate

```java
package com.example.pulsar.demo.producer;

import com.example.pulsar.demo.dto.OrderEvent;
import org.apache.pulsar.client.api.MessageId;
import org.apache.pulsar.client.api.Schema;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.pulsar.core.PulsarTemplate;
import org.springframework.stereotype.Service;

import java.util.concurrent.CompletableFuture;

@Service
public class OrderProducer {

    public static final String TOPIC = "spring-demo";

    private final PulsarTemplate<OrderEvent> template;

    public OrderProducer(PulsarTemplate<OrderEvent> template) {
        this.template = template;
    }

    /** 同步发送：等 broker 落盘后返回 MessageId */
    public MessageId sendSync(OrderEvent event) {
        return template.send(TOPIC, event);
    }

    /** 同步发送 + 显式指定 JSON Schema */
    public MessageId sendSyncWithSchema(OrderEvent event) {
        return template.send(TOPIC, event, Schema.JSON(OrderEvent.class));
    }

    /** 异步发送：非阻塞，返回 CompletableFuture */
    public CompletableFuture<MessageId> sendAsync(OrderEvent event) {
        return template.sendAsync(TOPIC, event);
    }

    /** 发字符串（原始类型自动推断 Schema，不用写） */
    public MessageId sendText(String text) {
        PulsarTemplate<String> stringTemplate = new PulsarTemplate<>(null); // 仅示意，实际注入
        return null;
    }
}
```
> 📌 send() 阻塞直到消息被 broker 确认持久化；sendAsync() 返回 CompletableFuture<MessageId>，高并发场景用异步 。

加个 REST 接口方便手动触发：

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderProducer producer;

    public OrderController(OrderProducer producer) {
        this.producer = producer;
    }

    @PostMapping("/send")
    public String send(@RequestParam String orderId,
                       @RequestParam String userId,
                       @RequestParam double amount) {
        MessageId id = producer.sendSync(new OrderEvent(orderId, userId, amount));
        return "sent, msgId=" + id;
    }

    @GetMapping("/send-text")
    public String sendText(@RequestParam String text) {
        return "see TextProducer";
    }
}
```

### 5.6 消费者：@PulsarListener

```java
package com.example.pulsar.demo.consumer;

import com.example.pulsar.demo.dto.OrderEvent;
import org.apache.pulsar.client.api.SubscriptionType;
import org.springframework.pulsar.annotation.PulsarListener;
import org.springframework.stereotype.Component;

@Component
public class OrderConsumer {

    @PulsarListener(
            topics = OrderProducer.TOPIC,
            subscriptionName = "order-sub",
            subscriptionType = SubscriptionType.Shared,
            schemaType = "JSON"
    )
    public void onMessage(OrderEvent event) {
        System.out.printf(">> 收到订单: orderId=%s, userId=%s, amount=%.2f%n",
                event.getOrderId(), event.getUserId(), event.getAmount());
    }

    /** 再挂一个字符串监听，演示同一 topic 多订阅互不影响 */
    @PulsarListener(topics = "spring-demo-text", subscriptionName = "text-sub")
    public void onText(String msg) {
        System.out.println(">> 收到文本: " + msg);
    }
}
```
订阅类型怎么选（新手最容易混）：

|类型	|特点	|适用|
|----|---|---|
|Exclusive	|一个订阅只能有一个消费者，多开报错	|严格顺序|
|Failover	|主消费者挂了备胎顶上	|主备高可用|
|Shared	|多消费者轮询分摊，不保序​	|吞吐优先、开发默认|
|Key_Shared	|相同 key 固定到同一消费者，key 内保序 |按用户/订单分区保序|

### 5.7 端到端验证（四步）

步骤 1：确认 Pulsar 活着
```bash
# Linux standalone
curl http://localhost:8080/admin/v2/clusters
# 或
/opt/pulsar/bin/pulsar-admin brokers healthcheck
```

步骤 2：（可选）预建 topic

standalone 默认 allowAutoTopicCreation=true，不建也能自动创建。想显式建：
```
/opt/pulsar/bin/pulsar-admin topics create persistent://public/default/spring-demo
```
想用分区 topic 就：
```
/opt/pulsar/bin/pulsar-admin topics create-partitioned-topic \
  persistent://public/default/spring-demo --partitions 3
```

步骤 3：启动 Spring Boot 应用

观察控制台，应看到类似：
```text
Started PulsarDemoApplication in 3.2 seconds
```

@PulsarListener 已经自动连上 order-sub 订阅在等着。

步骤 4：发消息
```bash
curl -X POST "http://localhost:8081/api/orders/send?orderId=O-1001&userId=U-88&amount=199.5"
```

> 注意 Spring Boot web 端口如果是 8081（因为 8080 被 Pulsar admin 占了），记得区分开。建议 server.port: 8081 显式写进 yml。

应用控制台立刻打印：
```text
>> 收到订单: orderId=O-1001, userId=U-88, amount=199.50
```
看到这行 = Spring Boot ↔ Pulsar 全链路打通。

步骤 5：Pulsar Manager 里复核

打开 http://localhost:9527 → 选 environment → Topics → public/default/spring-demo：

- Subscriptions​ 页能看到 order-sub
- Stats​ 页 msgRateIn / msgRateOut 各 ≥ 1
- 点 Messages​ 能看到刚发的 JSON 报文

### 5.8 进阶：几种常用写法备查

5.8.1 发带 key 的消息（配合 Key_Shared 保序）

```java
template.newMessage(event)
        .withTopic(TOPIC)
        .withMessageCustomizer(mb -> mb.key(event.getUserId()))
        .send();
```

5.8.2 延迟消息（Pulsar 的杀手锏，Kafka 没有）

```java
template.newMessage(event)
        .withTopic(TOPIC)
        .withMessageCustomizer(mb -> mb.deliverAfter(10, TimeUnit.SECONDS))
        .send();
```

10 秒后消费者才收到——做超时关单、定时提醒非常顺手 。

5.8.3 手动 Ack（防消息丢失）

```java
@PulsarListener(topics = TOPIC, subscriptionName = "order-sub",
                ackMode = AckMode.MANUAL)
public void onMessage(OrderEvent event, Consumer<OrderEvent> consumer, Message<OrderEvent> msg) {
    try {
        bizHandle(event);
        consumer.acknowledge(msg);
    } catch (Exception e) {
        consumer.negativeAcknowledge(msg);   // 触发重投
    }
}
```

5.8.4 死信队列（重试 N 次后进 DLQ）

```yaml
spring:
  pulsar:
    consumer:
      retry-enable: true
      dead-letter-policy:
        max-redeliver-count: 3
        dead-letter-topic: spring-demo-dlq
        initial-subscription-name: order-sub-dlq
```

重试 3 次还失败的消息自动进 spring-demo-dlq，方便事后排查 。

5.8.5 自定义 Schema 映射（不想每次写 Schema.JSON）

```yaml
spring:
  pulsar:
    defaults:
      type-mappings:
        - message-type: com.example.pulsar.demo.dto.OrderEvent
          schema-info:
            schema-type: JSON
```

配完之后 template.send(TOPIC, event) 不用再带 Schema 参数 。

### 5.9 常见踩坑

（1）启动报 Failed to create PulsarClient / 连不上

> service-url 端口写错（写成 8080）。数据面是 6650，管理面才是 8080

（2）@PulsarListener 不消费

>订阅名和之前 CLI 消费用过同一个，位点已推进。需要换订阅名，或 initial-position: Earliest

（3）收到消息但 JSON 反序列化失败

>DTO 缺无参构造 / getter setter 。需要补上，Jackson 强依赖

（4）Schema 不匹配报 IncompatibleSchemaException

> 先用 String 发过、后用 POJO 发同一 topic。需要换 topic，或删 topic 重建

（5）8080 端口冲突（Spring Boot 默认也是 8080）

> Pulsar admin 占了 8080 。Spring Boot 改 server.port: 8081

（6）Docker 里 boot 连 Pulsar 超时

> 写了 localhost，改成容器服务名或 host.docker.internal

（7）分区 topic 只有一个消费者在干活

>订阅类型是 Exclusive，需要改 Shared 或 Key_Shared

（8）依赖引了但 PulsarTemplate 注入失败

> 引了第三方 starter 不是官方的，需要换成 org.springframework.boot:spring-boot-starter-pulsar