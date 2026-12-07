---
layout: default
title:  Install RocketMQ
parent: DevNotes
nav_order: 9
---


# Install RocketMQ
{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---
#  Install RocketMQ

## RocketMQ 安装准备

RocketMQ 4.9.x 是 4.x 系列的成熟维护版，没有 5.x 的 Proxy / Controller，架构就是经典的 NameServer + Broker Master/Slave，部署比 5.x 简单，但配置项错一个就起不来，所以下面每一步都写全。


JDK ： 1.8+（推荐 8 或 11） 4.9.x 官方要求 64 位 JDK 1.8+

内存 ：裸机 ≥ 4GB，Docker 容器 ≥ 1GB

端口 ：9876（NameServer）、10911（Broker 主）、10909（VIP）、10912（HA）

磁盘 ：每 Broker 建议 ≥ 50GB 独立盘


六个最容易踩的坑：

- brokerIP1 必须写"客户端能访问到的 IP"，裸机写内网 IP，Docker 写宿主机 IP，公网客户端写公网 IP。写 127.0.0.1 只在"客户端和 Broker 同一台机器"时才对。
- 容器网络里 NAMESRV_ADDR 用服务名（rmqnamesrv:9876），不要用 localhost——容器里的 localhost 是容器自己。
- 控制台（dashboard）连 NameServer 也要用容器网络名或宿主机 IP，跟 Broker 用同一套地址。
- autoCreateTopicEnable=true 只适合开发环境，生产必须关，Topic 用 mqadmin updateTopic 预建。
- 主从 pairing 靠 brokerName 相同 + brokerId 不同（Master=0，Slave=1），brokerName 写错主从就配不上。
- 关闭顺序永远是先 broker 后 nameserver：mqshutdown broker → mqshutdown namesrv。

## 二、Windows dev 环境

> 定位：本地调试，不适合生产。Windows 下 RocketMQ 进程是前台的，命令行窗口不能关。

2.1 安装 JDK

```bash
# 方式一：choco
choco install openjdk8 -y
```

```bash
# 方式二：手动下载 jdk-8uxxx-windows-x64.exe 安装

# 验证
java -version
javac -version
```

2.2 下载解压

打开 https://github.com/apache/rocketmq/releases

下载 rocketmq-all-4.9.6-bin-release.zip（Binary，不要下 Source）

解压到 `D:\dev-tools\rocketmq-all-4.9.8-bin-release`（路径不要有中文和空格）

解压后目录应有： `bin/` `conf/` `lib/` `benchmarks/`

2.3 配置环境变量

系统变量新增：
```text
ROCKETMQ_HOME = D:\dev-tools\rocketmq-all-4.9.8-bin-release
```

Path 追加：
```text
%ROCKETMQ_HOME%\bin
```

验证：新开一个 PowerShell，`echo $env:ROCKETMQ_HOME` 应输出 `D:\dev-tools\rocketmq-all-4.9.8-bin-release`。

2.4 调小 JVM 内存（Windows 本机必做）

编辑 `D:\dev-tools\rocketmq-all-4.9.8-bin-release\bin\runserver.cmd` 和 `runbroker.cmd`，

找到 set "JAVA_OPT=%JAVA_OPT% -Xms... -Xmx... -Xmn..." 那一行，改成：

```bash
set "JAVA_OPT=%JAVA_OPT% -server -Xms512m -Xmx512m -Xmn256m"
```


**注意：**
如果本地安装多个JDK版本，可以在脚本开头增加运行环境：
```bash
set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_341
set ROCKETMQ_HOME=D:\dev-tools\rocketmq-all-4.9.8-bin-release
```
如果使用JDK8， 只需要调整jvm内存大小。

如果使用JDK17, 还需要调整其他参数：

```text
-XX:+UseConcMarkSweepGC -XX:+UseCMSCompactAtFullCollection
-XX:CMSInitiatingOccupancyFraction=70 -XX:+CMSParallelRemarkEnabled
... -XX:-UseParNewGC
```
> CMS 收集器在 **JDK 9 就被标记废弃、JDK 14 起彻底移除**，所以 JDK 17 看到 `-XX:+UseConcMarkSweepGC` 直接报 "无法识别的 VM 选项"，JVM 都起不来，nameserver 自然启动失败。

```bash
set "JAVA_OPT=%JAVA_OPT% -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -XX:SurvivorRatio=8"
```
另外第 32 行的 `-XX:+PrintGCDetails -XX:+PrintGCDateStamps` 在 JDK 17 也已废弃, 需要删除。


2.5 改 broker.conf

```properties
brokerClusterName = DefaultCluster
brokerName = broker-a
brokerId = 0
deleteWhen = 04
fileReservedTime = 48
brokerRole = ASYNC_MASTER
flushDiskType = ASYNC_FLUSH

# Windows 本机调试，客户端也在本机，用 127.0.0.1 没问题
brokerIP1 = 127.0.0.1
namesrvAddr = 127.0.0.1:9876
listenPort = 10911
haListenPort = 10909
storePathRootDir = D:/dev-tools/rocketmq-all-4.9.8-bin-release/store
storePathCommitLog = D:/dev-tools/rocketmq-all-4.9.8-bin-release/commitlog
autoCreateTopicEnable = true
autoCreateSubscriptionGroup = true
```
> ⚠️ Windows 路径用 正斜杠 /，反斜杠在 properties 里会被当转义。

2.6 启动（两个窗口）

窗口 1 — NameServer

```bash
cd D:\dev-tools\rocketmq-all-4.9.8-bin-release\bin
.\mqnamesrv.cmd
```
看到 `The NameServer boot success... ` 即成功，窗口别关。

窗口 2 — Broker

```bash
cd D:\dev-tools\rocketmq-all-4.9.8-bin-release\bin
.\mqbroker.cmd -n 127.0.0.1:9876 -c D:\dev-tools\rocketmq-all-4.9.8-bin-release\conf\broker.conf
```
看到 `The broker[broker-a,127.0.0.1:10911] boot success...` 即成功。

2.7 验证

窗口 3 — 集群列表

```bash
cd D:\dev-tools\rocketmq-all-4.9.8-bin-release\bin
.\mqadmin.cmd clusterList -n 127.0.0.1:9876
```
应输出一行 `DefaultCluster  broker-a  127.0.0.1:10911  V4_9_6 `。

收发消息
```bash
$env:NAMESRV_ADDR = "127.0.0.1:9876"
.\tools.cmd org.apache.rocketmq.example.quickstart.Producer
.\tools.cmd org.apache.rocketmq.example.quickstart.Consumer
```
Producer 刷一串 `SendResult [sendStatus=SEND_OK, msgId=...]`，
Consumer 收到 `Receive New Messages: [MessageExt...] ` 即全链路通。

2.8 关闭

```bash
.\mqshutdown.cmd broker
.\mqshutdown.cmd namesrv
```

2.9 UI 控制台

> RocketMQ 官方的可视化管理工具叫 RocketMQ Dashboard（老版本叫 console-ng），不是 RocketMQ 自带的，得单独部署。它能做集群拓扑、Topic 增删改、消费组管理、消息查询、重置消费位点、发消息、死信查看这些事，替代大部分 mqadmin 命令行操作。

Dashboard 没有 exe 安装包，Windows 裸机只能源码编译出 jar 跑。

2.9.1 安装maven

确认已安装 maven 。

2.9.2 拉源码编译

```bash
cd D:\
git clone https://github.com/apache/rocketmq-dashboard.git
cd D:\rocketmq-dashboard
mvn clean package -Dmaven.test.skip=true
```
编译完 target 目录下会有 `rocketmq-dashboard-1.0.x-SNAPSHOT.jar`。

2.9.3 启动

```bash
java -jar target\rocketmq-dashboard-1.0.x-SNAPSHOT.jar ^
  --rocketmq.namesrv.addr=127.0.0.1:9876
```
看到控制台打印 `Started App in x.xxx seconds (JVM running for x.xxx) ` 即成功。

浏览器打开 http://localhost:8080

## 三、Windows Docker 部署（单机）

比裸机干净，推荐 Windows 用户优先用这套。

3.1 准备目录与配置

在 `D:\rocketmq-docker` 下建：

```text
D:\rocketmq-docker\
├── broker.conf
├── data\
│   ├── namesrv\logs\
│   └── broker\logs\
│       └── store\
└── docker-compose.yml
```
broker.conf：

```properties
brokerClusterName = DefaultCluster
brokerName = broker-a
brokerId = 0
deleteWhen = 04
fileReservedTime = 48
brokerRole = ASYNC_MASTER
flushDiskType = ASYNC_FLUSH
autoCreateTopicEnable = true
autoCreateSubscriptionGroup = true
```
> 注意：这里不要写 brokerIP1，让容器自己判断；如果你要从宿主机 Windows 上的 Java 客户端连，才需要加 brokerIP1=<宿主机LAN IP>（不是 127.0.0.1，容器里 127.0.0.1 是容器自己）。

3.2 docker-compose.yml

```yaml
version: '3.8'
services:
  namesrv:
    image: apache/rocketmq:4.9.6
    container_name: rmqnamesrv
    ports:
      - "9876:9876"
    volumes:
      - ./data/namesrv/logs:/home/rocketmq/logs
    environment:
      JAVA_OPT_EXT: "-server -Xms512m -Xmx512m -Xmn256m"
    command: sh mqnamesrv
    networks:
      - rocketmq

  broker:
    image: apache/rocketmq:4.9.6
    container_name: rmqbroker
    ports:
      - "10909:10909"
      - "10911:10911"
      - "10912:10912"
    volumes:
      - ./data/broker/logs:/home/rocketmq/logs
      - ./data/broker/store:/home/rocketmq/store
      - ./broker.conf:/home/rocketmq/rocketmq-4.9.6/conf/broker.conf
    environment:
      NAMESRV_ADDR: "rmqnamesrv:9876"
      JAVA_OPT_EXT: "-server -Xms512m -Xmx512m -Xmn256m"
    depends_on:
      - namesrv
    command: sh mqbroker -c /home/rocketmq/rocketmq-4.9.6/conf/broker.conf
    networks:
      - rocketmq

  dashboard:
    image: apacherocketmq/rocketmq-dashboard:latest
    container_name: rmqdashboard
    ports:
      - "8080:8080"
    environment:
      JAVA_OPTS: "-Drocketmq.namesrv.addr=rmqnamesrv:9876 -Dcom.rocketmq.sendMessageWithVIPChannel=false"
    depends_on:
      - namesrv
    networks:
      - rocketmq

networks:
  rocketmq:
    driver: bridge
```
> 挂载路径必须是 /home/rocketmq/rocketmq-4.9.6/conf/broker.conf，这是官方镜像内的实际路径。

3.3 启动与验证

```bash
cd D:\rocketmq-docker
docker-compose up -d
docker-compose ps          # 三个都 Up
docker logs rmqnamesrv     # The Name Server boot success
docker logs rmqbroker      # The broker[broker-a,...] boot success

# 容器内收发
docker exec -it rmqbroker bash
sh tools.sh org.apache.rocketmq.example.quickstart.Producer
sh tools.sh org.apache.rocketmq.example.quickstart.Consumer
exit
```
浏览器打开 http://localhost:8080  看到 Dashboard 且集群里有 broker-a 即全通。

3.3 启动与验证

```bash
docker-compose down
```
3.4 UI可视化

可视化已经写到docker-compose.yaml

> 关键点：networks: - rocketmq 跟 namesrv 保持一致，容器间才能用 rmqnamesrv:9876 解析。

启动验证
```bash
docker-compose up -d dashboard
docker logs rmqdashboard | grep "Started App"
```

独立 docker run 版

```bash
docker run -d --name rmqdashboard ^
  --network <你的compose网络名>_rocketmq ^
  -p 18080:8080 ^
  -e "JAVA_OPTS=-Drocketmq.namesrv.addr=rmqnamesrv:9876 -Dcom.rocketmq.sendMessageWithVIPChannel=false" ^
  apacherocketmq/rocketmq-dashboard:latest
```

网络名用 `docker network ls` 查，一般是  `<目录名>_rocketmq`。


## 四、Linux 单机

跟 Windows 裸机一样走源码编译，命令换成 Linux 版。

4.1 装 Maven

```bash
sudo apt install -y maven        # Ubuntu/Debian
sudo yum install -y maven        # CentOS/Rocky
mvn -version
```

4.2 编译

```bash
cd /opt
sudo git clone https://github.com/apache/rocketmq-dashboard.git
cd rocketmq-dashboard
sudo mvn clean package -Dmaven.test.skip=true
ls target/*.jar
```

4.3 用 systemd 托管

/etc/systemd/system/rocketmq-dashboard.service：

```ini
[Unit]
Description=RocketMQ Dashboard
After=network.target rocketmq-namesrv.service rocketmq-broker.service

[Service]
Type=simple
User=rocketmq
ExecStart=/usr/bin/java -jar /opt/rocketmq-dashboard/target/rocketmq-dashboard-1.0.x-SNAPSHOT.jar --rocketmq.namesrv.addr=192.168.1.100:9876
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
启停命令：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rocketmq-dashboard
sudo systemctl status rocketmq-dashboard
```

4.4 防火墙放行 8080

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```
浏览器 http://192.168.1.25:8080

使用docker

```yaml
dashboard:
    image: apacherocketmq/rocketmq-dashboard:latest
    container_name: rmqdashboard
    ports:
      - "8080:8080"
    environment:
      JAVA_OPTS: "-Drocketmq.namesrv.addr=rmqnamesrv:9876 -Dcom.rocketmq.sendMessageWithVIPChannel=false"
    depends_on:
      - namesrv
    networks:
      - rocketmq
    restart: unless-stopped
```

```bash
docker-compose up -d dashboard
docker logs rmqdashboard | tail -20
```
浏览器 http://192.168.1.100:8080

