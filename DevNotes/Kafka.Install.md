---
layout: default
title: Kafka Install
parent: DevNotes
nav_order: 9
---


# Kafka Install
{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Kafka Install

> 版本基线：Kafka 3.9.x / 4.x（Scala 2.13 编译包），Java 17（Kafka 4.x 要求 JDK 17+，3.x 兼容 8/11/17）

## 一、前置准备

Kafka 3.x 可以用 JDK 8/11/17，但 4.x 强制 JDK 17。

不管是 `Linux` 还是 `Windows` 都需要JDK，不能确认版本先安装 `JDK17`

**前置环境**

```bash
# Linux
# Ubuntu/Debian
sudo apt update && sudo apt install openjdk-17-jdk -y

# CentOS/RHEL 7+
sudo yum install java-17-openjdk-devel -y

# 验证
java -version   # 应该显示 openjdk version "17.0.x"
```

下载Kafka

```bash
cd /opt
sudo wget https://downloads.apache.org/kafka/3.9.1/kafka_2.13-3.9.1.tgz
sudo tar -xzf kafka_2.13-3.9.1.tgz
sudo mv kafka_2.13-3.9.1 kafka
sudo chown -R $USER:$USER /opt/kafka
```

Windows手动下载 [kafka_2.13-3.9.1.tgz](https://dlcdn.apache.org/kafka/3.9.1/kafka_2.13-3.9.1.tgz) 解压到 `D:\kafka`（可自定义其他）。
>路径不要有中文和空格

可视化统一用 AKHQ（开源、Docker 一行起、支持 topic/消费组/消息浏览/Schema Registry/Connect）。

## 二、Windows 单机

**目标**：在 Windows 笔记本上跑一个单节点 Kafka，方便本地调试代码。

### 步骤 1：配置

编辑 `D:\apps\kafka\config\kraft\server.properties`，内容如下（注意路径用双反斜杠）：

```properties
process.roles=broker,controller
node.id=1
controller.quorum.voters=1@127.0.0.1:9093
listeners=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
advertised.listeners=PLAINTEXT://127.0.0.1:9092
controller.listener.names=CONTROLLER
listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
log.dirs=D:\\kafka\\data
num.partitions=2
offsets.topic.replication.factor=1
transaction.state.log.replication.factor=1
transaction.state.log.min.isr=1
```

### 步骤 2：创建数据目录并格式化

```bat
mkdir D:\apps\kafka\data
cd /d D:\apps\kafka\bin\windows
kafka-storage.bat random-uuid
:: 会输出一个 UUID，例如 "abcd1234"，记下来
kafka-storage.bat format -t abcd1234 -c  D:\apps\kafka\config\kraft\server.properties
```

### 步骤 3：启动 Kafka

窗口 1（启用窗口）：

```bat
cd /d D:\apps\kafka\bin\windows
kafka-server-start.bat D:\apps\kafka\config\kraft\server.properties
```

不要关闭这个命令行窗口。看到 started (kafka.server.KafkaServer) 就成功了。

### 步骤 4：验证可用性（开三个 CMD 窗口）

窗口 2（生产者）：

```bat
cd /d D:\apps\kafka\bin\windows
kafka-console-producer.bat --topic win-test --bootstrap-server 127.0.0.1:9092
```
输入一些文字，回车。

窗口 3（消费者）：

```bat
cd /d D:\apps\kafka\bin\windows
kafka-console-consumer.bat --topic win-test --from-beginning --bootstrap-server 127.0.0.1:9092
```

应该能看到窗口 2 输入的内容。

### 步骤 5：AKHQ 可视化

#### 方案A：独立jar

Windows 本机不用 Docker，直接跑 AKHQ 的 JAR

AKHQ 官方支持 standalone 模式：下载 release 里的 -all.jar，用 java -Dmicronaut.config.files=... -jar akhq.jar 启动，默认监听 8080。

#### A1. 准备环境

JDK：AKHQ 新版本对 JDK 要求较高（0.28+ 需要 JDK 25，老版本 0.24/0.25 用 JDK 17 即可）。建议下 JDK 17​ 配 AKHQ 0.25.x，最稳。

    确认 java -version 能跑通，JAVA_HOME 已配好。

#### A2. 下载 JAR

打开 AKHQ 的 GitHub Releases 页面：

> https://github.com/tchiotludo/akhq/releases

下载文件名形如 akhq-0.25.1-all.jar（带 -all 的是胖包，依赖都打进去了）。放到 `D:\apps\akhq\akhq.jar`。

#### A3. 写配置文件

新建 `D:\apps\akhq\application.yml`：

```yaml
akhq:
  connections:
    local-win:            # 集群显示名，只能用字母数字下划线中划线，不能有点
      properties:
        bootstrap.servers: "127.0.0.1:9092"
```
> 因为 AKHQ 和 Kafka 都在 Windows 本机，用 127.0.0.1:9092 就行，不涉及容器网络问题。

#### A4. 启动

```bat
cd /d D:\akhq
java -Dmicronaut.config.files=D:\akhq\application.yml -jar akhq.jar
```
看到日志出现 `Started Server / Listening on 8080` 即成功。

#### A5. 验证

浏览器打开 http://localhost:8080 ，左侧能看到 `local-win` 连接，点进去 Nodes 页显示 1 个 broker，Topics 页能看到 win-test，Messages 能读到之前生产的消息 = 打通。'

#### A6. 后台常驻（可选）

CMD 直接关窗口会杀进程，用 javaw 或做个 .bat：

```bat
@echo off
start "AKHQ" /MIN java -Dmicronaut.config.files=D:\akhq\application.yml -jar D:\akhq\akhq.jar
```

或者用 WinSW 注册成 Windows 服务，跟 Kafka 一起开机自启。

#### A7. 常见坑

|现象 |原因 |处理|
|----|-----|----|
|UnsupportedClassFileMajorVersion	|JDK 版本低于 AKHQ 要求	|换更高 JDK，或降 AKHQ 版本到 0.25.x|
|页面能开但 Topics 空 / 报 Timeout	|bootstrap.servers 写错，或 Kafka 没起 |`netstat -ano \| findstr 9092` 确认端口在听|
|配置文件没生效	|-Dmicronaut.config.files 路径写错 |用绝对路径，反斜杠在 CMD 里不用转义|
|端口 8080 被占	|其他服务占了 |加 -Dmicronaut.server.port=8081 换端口|


#### 方案B：docker desktop

> 需要在 Windows 环境安装 docker desktop for windows

创建 `D:\apps\akhq\application.yml`：

```yaml
akhq:
  connections:
    local-win:
      properties:
        bootstrap.servers: "host.docker.internal:9092"
```
>为什么用 host.docker.internal？
>
>因为 AKHQ 运行在 Docker 容器里，容器内的 localhost 指的是容器自己，不是你的 Windows 宿主机。Docker Desktop 提供了一个特殊 DNS 名称 host.docker.internal 指向宿主机，所以容器可以通过它连接到 Windows 上运行的 Kafka。

启动容器：
```bat
docker run -d --name akhq -p 8080:8080 -v D:\apps\akhq\application.yml:/app/application.yml tchiotludo/akhq
```

浏览器打开 http://localhost:8080 ，应该能看到 local-win 集群。



#### 方案C：docker 

> Windows 本机 Kafka(9092)  ←── 局域网 ──→  Linux 服务器 Docker 跑 AKHQ(8080)

关键点只有一个：Windows 上的 Kafka 必须把 advertised.listeners 改成 Windows 的局域网 IP，不能是 127.0.0.1，否则 Linux 上的 AKHQ 连上 bootstrap 后会被"通告"回 127.0.0.1，然后去连自己。

#### C1. 先改 Windows Kafka 配置

编辑 `D:\apps\kafka\config\kraft\server.properties`：

```properties
listeners=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
advertised.listeners=PLAINTEXT://192.168.1.100:9092   # ← 改成 Windows 本机局域网 IP
```
查 Windows 局域网 IP：

```bat
ipconfig
```
找"无线局域网适配器 WLAN"或"以太网适配器"下的 IPv4 地址，比如 `192.168.1.100`。

重启 Kafka：

```bat
cd /d D:\apps\kafka\bin\windows
kafka-server-stop.bat
kafka-server-start.bat D:\apps\kafka\config\kraft\server.properties
```

#### C2. 放行 Windows 防火墙

入站规则放行 9092（不然 Linux 那边连过来会被拦）：

```bat
# 管理员 PowerShell
New-NetFirewallRule -DisplayName "Kafka 9092" -Direction Inbound -LocalPort 9092 -Protocol TCP -Action Allow
```

#### C3. 在 Linux 服务器上部署 AKHQ

假设 Linux 服务器 IP 是 `192.168.1.50`，已装 Docker。

写配置 `/opt/akhq/application.yml`：

```yaml
akhq:
  connections:
    win-kafka:
      properties:
        bootstrap.servers: "192.168.1.100:9092"   # ← Windows 的局域网 IP
```
启动容器（官方标准命令）：

```bash
docker run -d --name akhq \
  -p 8080:8080 \
  -v /opt/akhq/application.yml:/app/application.yml \
  tchiotludo/akhq
```
>-v 挂载的必须是绝对路径。

日志确认连上

```bash
docker logs --tail 100 akhq
```

没有 `TimeoutException` / `Invalid cluster` 就 OK。

#### C4. 验证

浏览器打开 http://192.168.1.50:8080

左侧 win-kafka 能列出 topic、Nodes 页显示 broker host 为 `192.168.1.100:9092` = 打通。

再回 Windows 用 console producer 发几条消息，AKHQ 的 Live Tail 或 Messages 页能刷出来，就是端到端可用。

#### C5. 变体：AKHQ 跑在 Linux 虚拟机（VirtualBox/VMware）

跟 B3 一样，只是把"Linux 服务器"换成虚拟机。网络选桥接模式（Bridged），让虚拟机拿到和 Windows 同网段的 IP（比如 192.168.1.51），其余步骤完全一致。不要用 NAT 模式，NAT 下 Windows 主动连虚拟机 8080 要做端口转发，麻烦。

#### C6. 变体：Kafka 也在 Linux 上，AKHQ 也在 Linux 上

那就回到最干净的场景——两者同机或同 Docker 网络，bootstrap.servers 写 `localhost:9092` 或容器服务名都行，跟 Windows 完全解耦。

参考 docker-compose 一把梭哈：

```yaml
services:
  akhq:
    image: tchiotludo/akhq
    ports: ["8080:8080"]
    environment:
      AKHQ_CONFIGURATION: |
        akhq:
          connections:
            docker-kafka:
              properties:
                bootstrap.servers: "kafka:9092"
    depends_on: [kafka]
```

#### C7. 常见坑

|现象 |原因 |处理|
|----|----|----|
|AKHQ 页面能开，Topics 加载转圈后 Timeout	|Windows Kafka 的 advertised.listeners 还是 127.0.0.1	|改成 Windows 局域网 IP 并重启 Kafka|
|连都连不上，docker logs 报 Connection refused	|Windows 防火墙没放 9092	|加入站规则|
|家里路由器重启后 IP 变了，AKHQ 又连不上	|Windows 用的是 DHCP 动态 IP	|给 Windows 配静态 IP，或在路由器做 DHCP 保留|
|公司网络隔离，Linux 服务器 ping 不通 Windows	|跨 VLAN / 网段策略	|用 VPN 或把 AKHQ 改回 Windows 本机 JAR 方案（方案 A）|


## 二、Linux 单机

> 使用KRaft模式，单机作为开发/测试使用

**目标**：实现一台机器上运行一个 Kafka broker，既当 broker 又当 controller（KRaft 模式）。不需要 ZooKeeper。


### 步骤 1：修改配置文件

编辑 /opt/kafka/config/kraft/server.properties，把内容替换成下面的（只改必要的行，其他保持默认即可）

```properties
# ① 角色：这台机器既是 broker（存数据）又是 controller（管元数据）
process.roles=broker,controller

# ② 节点唯一 ID
node.id=1

# ③ Controller 选举的投票成员列表：只有自己，端口 9093
controller.quorum.voters=1@localhost:9093

# ④ 监听器：PLAINTEXT 用于客户端连接（9092），CONTROLLER 用于节点间通信（9093）
listeners=PLAINTEXT://:9092,CONTROLLER://:9093

# ⑤ 告诉客户端怎么连我：因为客户端也在本机，所以用 localhost
advertised.listeners=PLAINTEXT://localhost:9092

# ⑥ 日志目录（先创建）
log.dirs=/opt/kafka/data

# ⑦ 单机下副本因子只能设为 1，否则内部 topic（如 __consumer_offsets）会因为无法达到副本数而创建失败
offsets.topic.replication.factor=1
transaction.state.log.replication.factor=1
transaction.state.log.min.isr=1
```

>为什么单机副本因子必须为 1？
>
>因为 Kafka 内部 topic 默认要求至少 3 个副本，但你只有 1 台机器，无法分配副本到其他节点。所以必须显式改成 1，否则启动时会报 NotEnoughReplicasException。

### 步骤 2：生成集群 ID 并格式化存储目录

KRaft 需要一个唯一的集群 ID（类似 UUID），第一次启动前必须用这个 ID 初始化日志目录。

```bash
cd /opt/kafka

# 生成随机 UUID
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
echo $KAFKA_CLUSTER_ID   # 记下来，后面会用

# 用这个 ID 格式化日志目录（只会创建元数据文件，不会清空已有数据）
bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/kraft/server.properties
```

### 步骤 3：启动 Kafka

```bash
bin/kafka-server-start.sh -daemon config/kraft/server.properties

# 查看启动日志
tail -f logs/server.log
```

> 看到 [KafkaServer] started 就成功了。如果报错，检查日志中的异常原因（通常是端口被占用、目录权限、JDK 版本不对）。

### 步骤 4：验证可用性（必须做）

开两个终端窗口：

终端 1（生产者）：

```bash
cd /opt/kafka
bin/kafka-console-producer.sh --topic test-topic --bootstrap-server localhost:9092
```
此时光标等待输入，随便打几行字，回车。

终端 2（消费者）：

```bash
cd /opt/kafka
bin/kafka-console-consumer.sh --topic test-topic --from-beginning --bootstrap-server localhost:9092
```
如果你在终端 1 输入的消息立即出现在终端 2，说明 Kafka 正常工作。

额外检查：列出 topic 描述:

```bash
bin/kafka-topics.sh --describe --topic test-topic --bootstrap-server localhost:9092
```

输出应显示 PartitionCount=1（因为我们没指定分区数，默认用 server.properties 里的 num.partitions=3，但这里为了简单可以提前指定分区数，不过不影响验证）。


### 步骤 5：安装可视化 AKHQ

AKHQ 是一个 Web UI，可以查看 topics、消费组、消息内容。

```bash
# 创建配置文件
mkdir -p /opt/akhq
cat > /opt/akhq/application.yml << 'EOF'
akhq:
  connections:
    local:
      properties:
        bootstrap.servers: "localhost:9092"
EOF

# 启动 Docker 容器（假设已安装 docker）
docker run -d --name akhq -p 8080:8080 \
  -v /opt/akhq/application.yml:/app/application.yml \
  tchiotludo/akhq
```

浏览器打开 http://你的LinuxIP:8080 ，左侧应该能看到 local 集群，点进去可以看到刚才创建的 test-topic，还能浏览消息内容。

{.tips}
>注意：如果 AKHQ 和 Kafka 不在同一台机器，需要把 application.yml 里的 localhost:9092 改成 Kafka 所在机器的实际 IP，同时 Kafka 的 advertised.listeners 也要改成那个 IP（而不是 localhost），否则客户端连不上。


## 三、Linux 集群

生产环境高可用。

目标：三台机器组成一个 KRaft 集群，每台同时扮演 broker 和 controller。一台挂了不影响整体。

假设三台机器 IP：

node1: 192.168.1.11
node2: 192.168.1.12
node3: 192.168.1.13

### 步骤 1：三台机器分别安装 JDK 17 和解压 Kafka

> 参考前置环境

### 步骤 2：配置 server.properties（三台不同）

node1 (/opt/kafka/config/kraft/server.properties)：

```properties
process.roles=broker,controller
node.id=1
# 投票者列表：三台机器都写在这里，端口 9093 用于 controller 通信
controller.quorum.voters=1@192.168.1.11:9093,2@192.168.1.12:9093,3@192.168.1.13:9093

listeners=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
advertised.listeners=PLAINTEXT://192.168.1.11:9092   # 客户端用这个 IP 连我
controller.listener.names=CONTROLLER
listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT

log.dirs=/opt/kafka/data
num.partitions=3
default.replication.factor=3
offsets.topic.replication.factor=3
transaction.state.log.replication.factor=3
transaction.state.log.min.isr=2
min.insync.replicas=2
```

node2：只需改两处

```properties
node.id=2
advertised.listeners=PLAINTEXT://192.168.1.12:9092
```

node3：只需改两处

```properties
node.id=3
advertised.listeners=PLAINTEXT://192.168.1.13:9092
```

>为什么 default.replication.factor 要设 3？
>
>这样新建 topic 时如果不指定副本数，默认就会在三台机器上都存一份，保证一台挂了数据不丢。
>为什么 min.insync.replicas=2？
>
>表示写入时至少要有 2 个副本确认才算成功，防止数据只写在 leader 上就返回成功。

### 步骤 3：生成同一个集群 ID，三台分别格式化

在 node1 上执行：

```bash
cd /opt/kafka
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
echo $KAFKA_CLUSTER_ID   # 例如 "MkU3OEVBNTcwNTJENDM2Qk"
```

然后把这个 ID（例如 MkU3OEVBNTcwNTJENDM2Qk）复制下来，三台机器必须用同一个 ID。

在**三台机器**上分别执行（用同一个 ID）：

```bash
cd /opt/kafka
bin/kafka-storage.sh format -t MkU3OEVBNTcwNTJENDM2Qk -c config/kraft/server.properties
```

### 步骤 4：依次启动三台

```bash
# 三台分别执行
cd /opt/kafka
bin/kafka-server-start.sh -daemon config/kraft/server.properties
```

建议先启动 node1，等它日志中出现 [ControllerServer] started 后再启动 node2、node3。不过 KRaft 会自动选举，即使同时启动也能收敛。

### 步骤 5：验证集群可用性

在任意一台执行：

```bash
# 创建一个 3 分区 3 副本的 topic
bin/kafka-topics.sh --create --topic cluster-test \
  --bootstrap-server 192.168.1.11:9092,192.168.1.12:9092,192.168.1.13:9092 \
  --partitions 3 --replication-factor 3

# 查看 topic 详情
bin/kafka-topics.sh --describe --topic cluster-test --bootstrap-server 192.168.1.11:9092
```
期望输出类似：

```text
Topic: cluster-test	PartitionCount: 3	ReplicationFactor: 3
	Topic: cluster-test	Partition: 0	Leader: 1	Replicas: 1,2,3	Isr: 1,2,3
	Topic: cluster-test	Partition: 1	Leader: 2	Replicas: 2,3,1	Isr: 2,3,1
	Topic: cluster-test	Partition: 2	Leader: 3	Replicas: 3,1,2	Isr: 3,1,2
```

- Leader 分布在不同的节点（1,2,3）——负载均衡。
- Isr 列显示所有副本都在同步状态——高可用。

故障演练：

（1）停掉 node2（ssh node2 'bin/kafka-server-stop.sh'），
（2）然后在 node1 上执行生产和消费，应该不受影响。
（3）再查看 topic 描述，Isr 会变成 1,3（少了 node2）。
（4）恢复 node2 后，过一会 Isr 会重新变成 1,2,3。

### 步骤 6：AKHQ 可视化

配置文件 `/opt/akhq/application.yml`：

```yaml
akhq:
  connections:
    prod-cluster:
      properties:
        bootstrap.servers: "192.168.1.11:9092,192.168.1.12:9092,192.168.1.13:9092"
```
启动方式同单机。打开 Web 界面后，在 Nodes 标签页应该能看到 3 个 broker 在线。

