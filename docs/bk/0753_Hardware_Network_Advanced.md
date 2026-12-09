-----

| Title     | Hardware Network Advanced                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:51:09Z`                               |
| Updated @ | `2026-12-09T10:58:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/753) |

-----

# 网络进阶：Ultra Ethernet PTP 光模块与 SmartNIC DPU

本文讲四项数据中心网络的前沿与基础：为 AI 重新设计的 **Ultra Ethernet**，微秒到纳秒级的 **PTP
时钟同步**，**光模块与线缆**的选型，**SmartNIC 与 DPU** 的编程。前置见《[网卡
NIC](/0442_Hardware_Network_NIC)》《[RDMA 与
InfiniBand](/0443_Hardware_Network_RDMA)》《[网络性能指标](/0601_Network_Performance_Metrics)》。

## Ultra Ethernet

**UEC（Ultra Ethernet Consortium）**（2023 年成立，Linux 基金会旗下）目标是**让以太网满足 AI 与
HPC**的需求，对标 InfiniBand。动机：传统 RoCE 依赖 **PFC 无损**与**按流
ECMP**，在大规模下易出现**队头阻塞、哈希冲突与死锁风险**，且 RoCEv2
的传输层（基于 IB 的可靠连接 RC）扩展性有限。

| 方向                                    | UEC 的做法                                                                           |
| ------------------------------------- | --------------------------------------------------------------------------------- |
| **传输层 UET（Ultra Ethernet Transport）** | 新传输协议，**无连接或轻连接**、**可靠与乱序到达**（以消息语义保证，允许包乱序交付到内存）、**包喷洒**（单个流的包分散到所有路径）、**选择性重传** |
| 多路径与负载均衡                              | 原生支持**包级多路径**，充分利用 Fat-Tree 的全部链路，见《[网络性能 数据中心拓扑](/0752_Hardware_Network_Stack)》  |
| **拥塞控制**                              | 发送端与接收端协同，基于**延迟、ECN、可选的网络内遥测**；目标是不依赖或少依赖 PFC                                    |
| 链路层                                   | 可选的 **LLR（链路层重传）**、**CBFC（基于信用的流控）**，以降低尾延迟                                       |
| 语义                                    | 与 libfabric、MPI、NCCL 等通信库对接（以 **libfabric/OFI** 为主要软件接口），支持 AI 集合通信与 HPC 的 RMA 操作 |
| 安全                                    | 传输层内建加密与认证                                                                        |
| 兼容                                    | 运行在**以太网**交换基础设施上，**新特性**需要网卡与（部分）交换机支持                                           |

表中两列：「方向」「UEC 的做法」。**对比**：InfiniBand = 封闭的整套端到端（成熟、基于信用流控）；RoCE = 以太网承载
IB 传输（成本好、调优复杂）；UEC = **开放标准的新一代以太网 AI
传输**。**现状**：规范与产品处于推进与早期部署阶段，细节与成熟度以
UEC 规范与厂商公告为准。与相关概念：**NVIDIA Spectrum-X**（以太网加增强，含自适应路由与拥塞控制）、**Broadcom
Tomahawk Ultra / Jericho**，\*\*SUE（Scale-Up Ethernet）\*\*面向机柜内加速器互连。

## PTP 时钟同步

**为什么需要**：分布式训练的日志与追踪对齐、金融交易时间戳、5G 前传、工业控制、音视频同步，都需要**远高于 NTP
精度**的同步（见《[NTP](/0636_Network_NTP)》，NTP 约毫秒级）。

**PTP（IEEE 1588）精度可达亚微秒甚至纳秒**，核心是**硬件时间戳**：

``` mermaid
sequenceDiagram
    participant M as 主时钟 Master
    participant S as 从时钟 Slave
    M->>S: Sync（t1 在网卡发出时打硬件时间戳）
    M->>S: Follow_Up（携带 t1，两步模式）
    S->>M: Delay_Req（t3 发出）
    M->>S: Delay_Resp（携带 t4）
    Note over S: 在 S 收到 Sync 时记录 t2
```

图中：从时钟得到 $t\_1, t\_2, t\_3, t\_4$，假设路径对称：

$$ \\text{offset} = \\frac{(t\_2 - t\_1) - (t\_4 - t\_3)}{2}, \\qquad
\\text{delay} = \\frac{(t\_2 - t\_1) + (t\_4 - t\_3)}{2} $$

其中：$t\_1$ 为主时钟发送 Sync 的时刻，$t\_2$ 为从时钟收到的时刻，$t\_3$ 为从时钟发送 Delay\_Req
的时刻，$t\_4$ 为主时钟收到的时刻；offset 是从时钟相对主时钟的偏差，delay 是单向路径时延。

| 概念                    | 说明                                                                                       |
| --------------------- | ---------------------------------------------------------------------------------------- |
| **硬件时间戳**             | 网卡 PHC（PTP Hardware Clock）在 PHY/MAC 处打戳，避开操作系统与协议栈抖动；`ethtool -T eth0` 查看支持              |
| **最佳主时钟算法（BMCA）**     | 自动选举主时钟（Grandmaster）                                                                     |
| **边界时钟（BC）与透明时钟（TC）** | 交换机参与：BC 终结并重新产生 PTP；TC 修正报文在交换机内的**驻留时间**，使跨交换机的误差更小                                    |
| **配置文件（Profile）**     | 默认、电信（G.8275.1，要求全链路支持 PTP）、电力、**SMPTE ST 2059**（广播）、**White Rabbit**（亚纳秒）               |
| **Linux 工具**          | **linuxptp**：`ptp4l`（协议）、`phc2sys`（把 PHC 同步到系统时钟）、`pmc`（管理）、`ts2phc`（从 GPS 的 PPS 同步 PHC） |
| **时间源**               | GPS/GNSS 接收机（原子钟，可提供 PPS）、铯钟、**Grandmaster 设备**                                          |
| 误差来源                  | 路径不对称、交换机不支持 TC、网卡时间戳精度、温度漂移、虚拟化                                                         |
| 云与机架                  | 云厂商提供 PTP 服务（如 AWS 的 PHC）；**Open Compute 的 Time Appliance Project** 开放时钟设计               |

表中两列：「概念」「说明」。**实践**：使用支持硬件时间戳的网卡与交换机，路径对称；`ptp4l -i eth0 -m
-S`（软件时间戳仅作演示）；`phc_ctl`、`phc2sys -s eth0 -c
CLOCK_REALTIME -w` 同步系统时钟；观察 `offset` 收敛；与系统时间机制的关系见《[定时器与
TSC](/0427_Hardware_CPU_Timer)》。

## 光模块与线缆

| 类型                  | 距离与介质                                           | 特点                                                  |
| ------------------- | ----------------------------------------------- | --------------------------------------------------- |
| **DAC（直连铜缆，无源）**    | 约 1 到 3 米（400G 常到 2 米内）                         | 最便宜、功耗近零、延迟低；机柜内（ToR 到服务器）                          |
| **ACC / AEC（有源铜缆）** | 到约 3 到 7 米                                      | 带信号调理芯片，距离更长                                        |
| **AOC（有源光缆）**       | 到约 100 米                                        | 两端光模块固定在缆上，轻、布线灵活                                   |
| **可插拔光模块 + 光纤**     | 多模（MMF，OM3/OM4/OM5，约几十到 100 米）、单模（SMF，数百米到几十公里） | 灵活，成本与功耗较高                                          |
| **共封装光学（CPO）**      | 交换芯片旁的光引擎                                       | 降低功耗，前沿方向，见《[光互连与硅光](/0758_Hardware_Chip_Frontier)》 |

表中三列：「类型」「距离与介质」「特点」。**外形与速率**：

| 外形                 | 常见速率                                           | 通道    |
| ------------------ | ---------------------------------------------- | ----- |
| SFP / SFP+ / SFP28 | 1G / 10G / 25G                                 | 1 条   |
| QSFP+ / QSFP28     | 40G / 100G                                     | 4 条   |
| **QSFP56**         | 200G                                           | 4×50G |
| **QSFP-DD、OSFP**   | **400G**（8×50G）与 **800G**（8×100G）、1.6T（8×200G） | 8 条   |

表中三列：「外形」「常见速率」「通道」。**模块命名**（如
100G-SR4、100G-LR4、400G-DR4、400G-FR4）：**SR**（短距，多模，约 100
米）、**DR**（500 米，单模，并行光纤）、**FR**（2 公里）、**LR**（10
公里）、**ER/ZR**（40/80 公里）；数字 4/8 是通道数。**选型与运维要点**：**速率与调制**（NRZ
与 PAM4，PAM4 对信噪比与 **FEC**（前向纠错）要求高，开 FEC
增加少量延迟）；**兼容性**（交换机常对第三方模块有白名单或要求编码）；**功耗与散热**（800G
模块功耗可达十几瓦，机框风道要核对）；**清洁光纤端面**（污染是链路错误的首要原因）；**监测**：`ethtool -m eth0` 读
**DOM（数字诊断）**：温度、电压、**发射与接收光功率**、偏置电流；对比阈值判断老化或脏污；误码看 `ethtool -S` 的 FEC
与 CRC 计数；**极性与布线**（多芯 MPO 的 A/B/C
极性）；长距离的**色散**。排障流程见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》。

## SmartNIC 与 DPU 编程

**SmartNIC** 在网卡上带可编程处理单元；**DPU（Data Processing Unit）**更进一步：**通用 Arm 核 +
网络加速引擎 + 独立运行 Linux**，作为服务器上的「第二台计算机」，把**基础设施任务**从主机 CPU 卸载出来。

| 产品                               | 特点                                  |
| -------------------------------- | ----------------------------------- |
| **NVIDIA BlueField-2/3**（DOCA）   | Arm 核 + ConnectX 网卡 + 加密、存储、虚拟交换机加速 |
| **AMD Pensando**                 | P4 可编程数据面 + Arm 核                   |
| **Intel IPU（Mount Evans、E2000）** | Arm 核 + 可编程的 P4 管线 + NVMe 与加密加速     |
| **Marvell OCTEON**               | 多核 Arm 与加速引擎                        |
| **FPGA SmartNIC**                | AMD Alveo、Intel Agilex，可完全自定义逻辑     |
| 云厂商自研                            | AWS Nitro、阿里云 CIPU、Google Titanium  |

表中两列：「产品」「特点」。**卸载的内容**：**虚拟网络与 vSwitch**（OVS
卸载、VXLAN、安全组）、**存储**（NVMe-oF 目标、NVMe
仿真、压缩与加密，见《[存储进阶
NVMe-oF](/0734_Hardware_Storage_Advanced)》）、**加密**（IPsec、TLS、磁盘加密）、**RDMA**、**裸金属云的管理平面**（把云控制逻辑放在
DPU
上，使主机完全给用户，见《[云上实例类型与裸金属](/0755_Hardware_Practice_Deployment)》）、遥测。**编程模型**：

| 层次                        | 工具                                                                                                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **控制面（运行在 DPU 的 Arm 核上）** | 标准 Linux 应用，容器，OVS-DPDK、**DOCA**（NVIDIA）SDK、DPDK                                                                                                                    |
| **数据面（硬件管线）**             | **P4**（可编程交换语言，描述解析与匹配动作表）、**eBPF/XDP 卸载**（见《[网络性能 DPDK 与 XDP](/0752_Hardware_Network_Stack)》）、DOCA Flow、**OVS 的 TC flower 卸载**（`ethtool -K eth0 hw-tc-offload on`） |
| **加速引擎**                  | DOCA 的加密、压缩、正则（Regex）、DMA 等 API                                                                                                                                     |
| **管理**                    | 带外管理口，DPU 自带 BMC 与固件升级，见《[BMC 与带外管理](/0445_Hardware_Management_BMC)》                                                                                                |

表中两列：「层次」「工具」。**使用建议**：评估**卸载比例与主机 CPU 的节省**；注意 DPU 自身的内存与核数限制；固件、驱动与
DOCA 版本需配套；调试同时要看主机侧与 DPU 侧；安全上 DPU
提供**主机隔离的信任域**，见《[硬件信任根](/0768_Hardware_Security_Trust)》。

## 相关文章

  - 网络性能与协议栈见《[网络性能](/0752_Hardware_Network_Stack)》；机架与光模块的功耗见《[机架与供电
    PDU](/0759_Hardware_Datacenter_Infra)》。

## Reference

  - [Ultra Ethernet Consortium](https://ultraethernet.org/)
  - [linuxptp](https://linuxptp.sourceforge.net/)；IEEE 1588-2019
  - [NVIDIA DOCA](https://developer.nvidia.com/networking/doca)
  - [P4 Language](https://p4.org/)
