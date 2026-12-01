-----

| Title     | Network MQTT                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:37Z`                               |
| Updated @ | `2026-12-01T14:19:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/632) |

-----

# MQTT

**MQTT**（Message Queuing Telemetry
Transport）是一个轻量级的**发布/订阅**消息协议，为资源受限设备和不稳定网络设计，是物联网（IoT）的事实标准。运行在
TCP 之上（默认端口 **1883**，TLS 为 **8883**，WebSocket 为 80/443/9001）。

## 发布 / 订阅模型

发布者和订阅者互不知道对方，通过\*\*代理（Broker）**按**主题（Topic）\*\*转发：

``` mermaid
flowchart LR
    P1["传感器 A<br/>发布 home/livingroom/temp"] --> B((Broker))
    P2["传感器 B<br/>发布 home/kitchen/temp"] --> B
    B -- "订阅 home/+/temp" --> S1[仪表盘]
    B -- "订阅 home/#" --> S2[数据库写入]
    B -- "订阅 home/kitchen/temp" --> S3[报警服务]
```

图中：两个设备向不同主题发布；三个订阅者各自用不同的主题过滤器订阅，Broker
负责把每条消息转发给所有匹配的订阅者。发布者与订阅者在**空间、时间、同步**上都解耦。

## 主题与通配符

主题是以 `/` 分层的字符串，如 `home/livingroom/temp`：

| 通配符        | 含义              | 示例过滤器         | 匹配                                      |
| ---------- | --------------- | ------------- | --------------------------------------- |
| `+`        | 单层通配            | `home/+/temp` | `home/kitchen/temp`、`home/bedroom/temp` |
| `#`        | 多层通配（只能在末尾）     | `home/#`      | `home` 下的所有主题                           |
| `$SYS/` 开头 | 系统主题（Broker 状态） | `$SYS/#`      | 通配符订阅 `#` 默认不匹配它                        |

表中四列：通配符、含义、示例过滤器、匹配。主题设计建议：层次清晰（区域/设备/指标）、不以 `/` 开头、不含空格、不在主题里放变量可高变的
ID 以外的信息。

## 服务质量（QoS）

| QoS 级别 | 语义            | 报文交互                                | 适用            |
| ------ | ------------- | ----------------------------------- | ------------- |
| 0      | **至多一次**，发完即忘 | PUBLISH                             | 高频、可丢的遥测数据    |
| 1      | **至少一次**，可能重复 | PUBLISH → PUBACK                    | 大多数场景（需要幂等处理） |
| 2      | **恰好一次**      | PUBLISH → PUBREC → PUBREL → PUBCOMP | 计费、指令（开销最大）   |

表中四列：QoS 级别、语义、报文交互、适用。QoS 是**发布者→Broker** 与
**Broker→订阅者**两段**分别**协商的，实际投递的 QoS 取两者较低值。

## 关键特性

  - **保留消息（Retained）**：Broker
    为主题保存**最后一条**消息，新订阅者立刻收到当前状态（如设备在线状态、最新温度）；发空载荷的保留消息可清除；
  - **遗嘱消息（LWT，Last Will）**：连接时登记，客户端**异常断开**时 Broker 代为发布（如
    `devices/42/status` = `offline`），实现在线检测；
  - **持久会话（Clean Session = false / Clean Start）**：Broker 为客户端保存订阅与未确认的
    QoS 1/2 消息，离线重连后补发；
  - **心跳**：Keep Alive 秒数，客户端定期发 `PINGREQ`，超过 1.5 倍间隔无数据 Broker 就判定断线，见
    [连接池与心跳](https://junxnone.github.io/xwiki/#/0687_Network_Connection_Pool_Heartbeat)；
  - **MQTT
    5.0**（2019）增加：原因码、用户属性、共享订阅（`$share/group/topic`，负载均衡消费）、消息过期、主题别名、请求/响应模式。

## 报文结构

固定头部仅 **2 字节起**：第一字节高 4 位是报文类型（CONNECT 1、PUBLISH 3、SUBSCRIBE 8…），低 4
位是标志（DUP、QoS、RETAIN），随后是变长的"剩余长度"。极小的开销使它适合 2G/NB-IoT 这类窄带链路。

## 动手

``` bash
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
# 终端 1：订阅
mosquitto_sub -h localhost -t 'home/+/temp' -v
# 终端 2：发布
mosquitto_pub -h localhost -t 'home/kitchen/temp' -m '23.5'
mosquitto_pub -h localhost -t 'home/kitchen/status' -m 'online' -r -q 1      # 保留消息，QoS 1
mosquitto_sub -h localhost -t '$SYS/#' -C 20                                  # Broker 统计
```

Python（paho-mqtt）：

``` python
import paho.mqtt.client as mqtt
c = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="dev-42")
c.will_set("devices/42/status", "offline", qos=1, retain=True)
c.on_message = lambda cl, ud, m: print(m.topic, m.payload.decode())
c.connect("localhost", 1883, keepalive=30)
c.subscribe("home/#", qos=1)
c.publish("devices/42/status", "online", qos=1, retain=True)
c.loop_forever()
```

## 安全

  - **传输加密**：TLS（8883），设备使用客户端证书（mTLS）或用户名/密码 / Token；
  - **认证与授权**：Broker 的 ACL，限制每个客户端能发布/订阅的主题（`pattern readwrite
    devices/%c/#`，其中 `%c` 为客户端 ID）；
  - 不要开放匿名的公网 Broker；限制消息大小、连接数、订阅数；
  - 避免在主题里暴露敏感信息（主题本身是明文且会被日志记录）。

## 常见 Broker 与选型

| Broker    | 特点                                 |
| --------- | ---------------------------------- |
| Mosquitto | 轻量，单机，适合边缘与开发                      |
| EMQX      | 高并发集群，百万级连接，规则引擎                   |
| HiveMQ    | 企业级，集群，监控                          |
| VerneMQ   | 分布式，Erlang                         |
| 云服务       | AWS IoT Core、Azure IoT Hub、阿里云 IoT |

表中两列：Broker、特点。

## 与其他协议对比

| 协议        | 模型             | 特点                  |
| --------- | -------------- | ------------------- |
| MQTT      | 发布/订阅，经 Broker | 轻量、可靠投递、IoT 首选      |
| HTTP/REST | 请求/响应          | 通用，但设备需主动轮询，开销大     |
| CoAP      | 请求/响应 over UDP | 更轻，适合极小设备，受限网络      |
| AMQP      | 消息队列，功能丰富      | 企业消息系统（RabbitMQ），较重 |
| Kafka     | 分布式日志          | 大吞吐的数据管道，不适合直连海量小设备 |

表中三列：协议、模型、特点。

## 常见问题

1.  **客户端 ID 冲突**：两个客户端用同一 ID 会互相踢掉线，表现为不断重连；
2.  **订阅不到消息**：主题大小写敏感、过滤器写错、ACL 禁止、QoS 降级；
3.  **消息积压**：离线持久会话的队列过长，设置上限与过期；
4.  **重复消息**：QoS 1 可能重复，业务要幂等（带消息 ID / 序号）；
5.  **NAT 下断连**：保持较小的 keep alive（30–60 秒）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket)
  - [蓝牙网络](https://junxnone.github.io/xwiki/#/0619_Network_Bluetooth)
  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)

## Reference

  - [MQTT 5.0 Specification
    (OASIS)](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
  - [MQTT.org](https://mqtt.org/)
  - [Eclipse Mosquitto](https://mosquitto.org/)
