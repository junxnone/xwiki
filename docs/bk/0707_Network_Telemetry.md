-----

| Title     | Network Telemetry                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:49Z`                               |
| Updated @ | `2026-12-01T15:06:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/707) |

-----

# 网络遥测

传统网络监控靠 **SNMP 轮询**（每 5 分钟取一次计数器）和
**syslog**，粒度粗、延迟大，难以发现秒级微突发、短时丢包、哪条流经过了哪条路径、延迟在哪一跳产生。**网络遥测（Network
Telemetry）**以**更高频率、更细粒度、由设备主动推送**的方式采集网络状态，用于容量规划、故障定位、性能优化与安全分析。

## 从轮询到流式遥测

| 维度   | 传统 SNMP / CLI         | **现代遥测（Streaming Telemetry）**                   |
| ---- | --------------------- | ----------------------------------------------- |
| 采集方式 | **拉（pull）**：监控系统定期轮询  | **推（push）**：设备按订阅**主动持续上报**                     |
| 频率   | 分钟级                   | **秒级–毫秒级**                                      |
| 数据模型 | MIB / OID，文本          | **YANG** 模型 + 结构化编码（Protobuf / JSON）            |
| 协议   | SNMP、SSH CLI 抓取       | **gNMI**（gRPC）、NETCONF、gRPC dial-out、OpenConfig |
| 开销   | 设备 CPU 开销大（逐个 OID 查询） | 低（数据平面 / 芯片直接导出）                                |
| 适用   | 容量趋势、告警               | 实时监控、AI 运维、闭环自动化                                |

表中三列：维度、SNMP / CLI、现代遥测。

## 遥测的几类数据

``` mermaid
flowchart LR
    D["网络设备 / 主机"] --> M["指标 Metrics<br/>接口计数、队列深度、CPU、温度"]
    D --> F["流记录 Flows<br/>NetFlow / IPFIX / sFlow"]
    D --> P["数据包 Packets<br/>镜像、抓包、INT 逐包元数据"]
    D --> L["日志与事件 Logs / Events<br/>syslog、告警、状态变化"]
    M --> C[采集器 Collector：Telegraf / gnmic / Prometheus]
    F --> C
    P --> C
    L --> C
    C --> S[(时序库 / 日志库：Prometheus / InfluxDB / ClickHouse / Elasticsearch)]
    S --> V[可视化 / 告警 / 分析：Grafana / AIOps]
```

图中：遥测数据分四类——**指标**（计数 / 状态）、**流**（谁和谁通信，多少）、**包**（原始报文或逐包元数据）、**日志 /
事件**；经采集器汇入时序 / 日志库，再做可视化、告警与分析。

## 流量采样与流记录

在高速网络中不可能抓全部包，用**流记录**（flow）概括"谁在和谁通信、多大流量"：

| 技术                                                                                            | 机制                                   | 说明           |
| --------------------------------------------------------------------------------------------- | ------------------------------------ | ------------ |
| **NetFlow v5 / v9**                                                                           | 设备（路由器）维护**流缓存**，按五元组聚合计数，超时 / 结束后导出 | Cisco 提出，普遍  |
| **IPFIX**（RFC 7011）                                                                           | NetFlow v9 的 IETF 标准化版本，模板可扩展        | 通用标准         |
| **sFlow**（RFC 3176）                                                                           | **包采样**（1/N）+ 接口计数器，交换机芯片直接采样，开销极低   | 适合高速、交换机；统计性 |
| **NetStream / J-Flow / cflowd**                                                               | 各厂商别名                                | —            |
| **主机侧**：`conntrack -E`、`nfdump`、`softflowd`、`pmacct`、**eBPF**（`bpftrace`、Cilium Hubble、Pixie） | 在服务器 / 容器上生成流与连接记录                   | 云原生、容器       |

表中三列：技术、机制、说明。常用采集与分析：**nfdump /
nfsen、ntopng、pmacct、Elastiflow、Kentik、Akvorado、Grafana**。

``` bash
# 在 Linux 上产生 NetFlow / IPFIX（softflowd）
sudo apt install softflowd nfdump
sudo softflowd -i eth0 -n 127.0.0.1:2055 -v 9               # 导出 NetFlow v9 到本机 2055
sudo nfcapd -p 2055 -l /var/cache/nfdump -D                  # 采集器
nfdump -R /var/cache/nfdump -s srcip/bytes -n 10             # 按源地址的流量 Top 10
nfdump -R /var/cache/nfdump 'dst port 443' -s dstip/bytes -n 10
# sFlow：hsflowd
sudo apt install hsflowd && sudo systemctl enable --now hsflowd     # /etc/hsflowd.conf 配置 collector 与采样率
```

采样率的权衡：采样率 $1/N$ 越大（N 小）越精确、开销越大；统计估计：

$$ \\hat{B} = N \\times \\sum\_{i} b\_i $$

其中：$b\_i$ 是被采到的第 $i$ 个包的字节数；$N$ 是采样比（每 $N$ 个包采 1 个）；$\\hat{B}$
是对总流量的估计。对大流估计较准，对**小流 / 短流**可能漏采，不适合精确计费。

## 流式遥测：gNMI 与 YANG

``` bash
# gnmic：gNMI 客户端
sudo bash -c "$(curl -sL https://get-gnmic.openconfig.net)"
gnmic -a 10.0.0.1:57400 -u admin -p pass --insecure get --path /interfaces/interface[name=Ethernet1]/state/counters
# 订阅：每 5 秒推送一次接口计数器
gnmic -a 10.0.0.1:57400 -u admin -p pass --insecure subscribe --path /interfaces/interface/state/counters --stream-mode sample --sample-interval 5s
# 事件驱动订阅（变化时才推送）：--stream-mode on_change
```

  - **YANG**：网络数据建模语言；**OpenConfig** 提供跨厂商的统一模型（接口、BGP、LLDP……），减少厂商私有差异；
  - **订阅模式**：周期（sample）、变化触发（on\_change）、一次性（once / poll）；
  - **gRPC dial-out**：设备主动连接采集器（穿 NAT / 防火墙）；
  - 写入 Prometheus / InfluxDB / Kafka / ClickHouse：`gnmic` / `telegraf`
    的输出插件。

## 带内遥测（INT）与数据包级可见性

**INT**（In-band Network
Telemetry，**带内网络遥测**）：数据包在经过每一跳时，由**交换机芯片直接把自己的元数据**（交换机
ID、入 / 出端口、**队列深度、驻留时间**、时间戳）**写入报文头**（或导出到采集器），终点（sink）把这些信息剥离并上报：

``` mermaid
sequenceDiagram
    participant S as 源（INT 源）
    participant A as 交换机 A
    participant B as 交换机 B
    participant K as 汇点（INT sink）
    participant C as 采集器
    S->>A: 业务包（带 INT 指令头）
    A->>B: 追加元数据：A 的 ID、入队时间、驻留 3μs、队列 2 个包
    B->>K: 再追加 B 的元数据：驻留 40μs（队列拥塞！）
    K->>C: 剥离元数据，上报该流经过的路径与逐跳延迟
    K->>K: 还原原始业务包转发给目的
```

图中：每跳交换机把自己观察到的状态附加到数据包上；汇点拿到完整路径视图——**哪一跳拥塞、延迟多少、走了哪条路径**——粒度达到**单个包**。能发现
**微突发（microburst）**（毫秒甚至微秒级的队列堆积，SNMP 的 5 分钟平均完全看不到）。

相关技术：

  - **INT / IOAM**（In-situ OAM，IETF）、**Postcard**（每跳单独上报）；
  - **Mirror on Drop / 丢包遥测**（如 Cisco Tetration、Broadcom
    BroadView、NVIDIA What Just
    Happened）：交换机在**丢弃包的瞬间**上报原因（队列满、ACL、TTL、路由未命中）；
  - **主动测量**：TWAMP、**IP SLA**、Pingmesh（全网两两探测）、**Google
    Pingmesh**、**RIPE Atlas**、`mtr` 定时任务；
  - **时间同步是基础**：延迟类遥测依赖精确时钟，见 [PTP
    与精确时钟](https://junxnone.github.io/xwiki/#/0706_Network_PTP)。

## 主机与容器侧遥测（eBPF）

服务器和容器内的网络可观测性主要用 **eBPF**（见 [eBPF 与 XDP
网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP)）：

  - **Cilium Hubble**：Pod 间的流量拓扑、HTTP / DNS / gRPC 请求、被网络策略丢弃的流量；
  - **Pixie、Parca、Coroot、Beyla**：无侵入采集应用层协议、RED 指标、调用链；
  - **BCC /
    bpftrace**：`tcpconnect`、`tcpretrans`、`tcplife`、`tcprtt`、`tcpdrop`；
  - **node\_exporter**：`/proc/net` 计数（见 [网络流量监控 iftop
    nethogs](https://junxnone.github.io/xwiki/#/0665_Network_Traffic_Monitor)）；
  - **OpenTelemetry**：统一的指标 / 追踪 / 日志标准与采集器。

<!-- end list -->

``` bash
sudo tcpretrans-bpfcc                                       # 实时重传事件
sudo tcprtt-bpfcc -i 1 -d 10                                # 每秒 RTT 直方图
sudo bpftrace -e 'kprobe:tcp_retransmit_skb { @[comm, pid] = count(); } interval:s:5 { print(@); clear(@); }'
cilium hubble observe --verdict DROPPED -f                  # 被丢弃的流量
```

## 构建遥测系统的架构

| 层           | 内容                                                                                                    |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| **采集源**     | 设备指标（gNMI / SNMP）、流（IPFIX / sFlow）、主机（node\_exporter / eBPF）、主动探测、日志（syslog）                          |
| **采集与转换**   | gnmic、Telegraf、Logstash / Vector / Fluent Bit、OpenTelemetry Collector                                 |
| **传输 / 缓冲** | Kafka / Pulsar / NATS（削峰、解耦、重放）                                                                       |
| **存储**      | 时序库（Prometheus / VictoriaMetrics / Thanos / InfluxDB）、列式库（ClickHouse，适合流记录）、日志库（Elasticsearch / Loki） |
| **分析与可视化**  | Grafana 仪表盘、告警（Alertmanager）、异常检测 / AIOps、拓扑与根因分析                                                     |
| **闭环**      | 触发自动化（Ansible / 控制器）：限流、切换路径、扩容                                                                       |

表中两列：层、内容。

## 关键设计与取舍

1.  **采样率与精度**：全量（INT、镜像）成本高，采样统计足以应对趋势，要定位单次故障需要触发式全量捕获（如丢包时上报）；
2.  **基数（cardinality）**：给每个五元组打标签会使时序库爆炸，流级数据应走列式库或聚合后再存；
3.  **时钟**：跨设备比较时间戳必须同步；
4.  **数据量**：1 Tbit/s 交换机的 INT 数据量巨大，要在设备或边缘聚合；
5.  **安全与隐私**：流记录和镜像含通信关系 / 内容，要访问控制、脱敏、保留期；
6.  **告警设计**：基于 SLO（延迟、丢包、可用性）而不是单一计数器，避免告警风暴；
7.  **统一数据模型**：OpenConfig / OpenTelemetry 降低多厂商接入成本；
8.  **可视化**：拓扑 + 热力图 + 流 Top N + 路径追踪，让运维快速缩小范围。

## 与排错的关系

遥测让"事后猜测"变成"实时观测"：丢包计数 → 哪个接口 / 队列 → INT 看哪一跳队列堆积 → 流记录看是哪些流造成 → 主机侧
eBPF 看是哪个进程 / Pod。结合
[丢包与重传分析](https://junxnone.github.io/xwiki/#/0664_Network_Loss_Retransmission_Analysis)
和
[带宽与时延测量方法](https://junxnone.github.io/xwiki/#/0663_Network_Bandwidth_Latency_Measure)
的方法，可以形成完整的**监控 → 定位 → 验证**闭环。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [网络流量监控 iftop
    nethogs](https://junxnone.github.io/xwiki/#/0665_Network_Traffic_Monitor)
  - [PTP 与精确时钟](https://junxnone.github.io/xwiki/#/0706_Network_PTP)
  - [eBPF 与 XDP
    网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP)

## Reference

  - [OpenConfig
    gNMI](https://www.openconfig.net/docs/gnmi/gnmi-specification/)
  - [RFC 7011 - IPFIX](https://www.rfc-editor.org/rfc/rfc7011)
  - [In-band Network Telemetry (INT)
    Specification](https://p4.org/p4-spec/docs/INT_v2_1.pdf)
  - [sFlow.org](https://sflow.org/)
  - [OpenTelemetry](https://opentelemetry.io/)
