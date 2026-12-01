-----

| Title     | Network PTP                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:46Z`                               |
| Updated @ | `2026-12-01T15:06:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/706) |

-----

# PTP 与精确时钟

[NTP](https://junxnone.github.io/xwiki/#/0636_Network_NTP)
在局域网里通常能达到亚毫秒精度，公网几毫秒到几十毫秒。但很多场景需要**微秒到纳秒级**的时间同步：**金融交易**（监管要求
MiFID II 要求 100 μs 内）、**5G / 电信**（相位同步）、**工业自动化与运动控制**、**音视频制作（SMPTE
2110）**、**电力**、**分布式数据库**（Spanner 的
TrueTime）、**高精度测量**。**PTP**（Precision Time
Protocol，IEEE 1588）就是为此设计的，在硬件支持下精度可达**亚微秒（\< 100 ns）**。

## 为什么 NTP 做不到

NTP 的误差主要来自**时间戳打得不准**与**网络延迟不对称、抖动**：

  - 软件在用户态 / 内核打时间戳，经过**中断、调度、协议栈**才处理，引入几十到几百微秒不确定性；
  - 网络路径上的**排队延迟**随负载变化，且来回不对称。

PTP 的关键改进：

1.  **硬件时间戳**：在**网卡 PHY / MAC 层**、包进出线缆的瞬间打时间戳，消除软件栈抖动；
2.  **透明时钟 / 边界时钟**：路径上的交换机**参与协议**，测量并补偿自己的驻留时间（residence time）；
3.  更高的同步频率（每秒多个 Sync）与专用的主从架构（最佳主时钟算法 BMCA）。

## PTP 基本原理

主时钟（Grandmaster）周期性发送 Sync 消息，从时钟用四个时间戳计算偏差与路径延迟（与 NTP 类似，但时间戳是硬件打的）：

``` mermaid
sequenceDiagram
    participant M as 主时钟 Master
    participant S as 从时钟 Slave
    M->>S: Sync（t1 = 主发送时刻，硬件时间戳）
    Note over S: t2 = 从接收时刻
    M->>S: Follow_Up（携带精确的 t1，两步模式）
    S->>M: Delay_Req（t3 = 从发送时刻）
    Note over M: t4 = 主接收时刻
    M->>S: Delay_Resp（携带 t4）
```

图中：主发出 Sync 并记录发送时刻 $t\_1$，从记录接收时刻 $t\_2$；从再发 Delay\_Req 记录发送时刻
$t\_3$，主记录接收时刻 $t\_4$ 并回告。

$$ \\text{offset} = \\frac{(t\_2 - t\_1) - (t\_4 - t\_3)}{2}, \\qquad
\\text{delay} = \\frac{(t\_2 - t\_1) + (t\_4 - t\_3)}{2} $$

其中：offset 是从时钟相对主时钟的偏移，从时钟据此调整；delay 是单向路径延迟（假定对称）。$t\_1,t\_4$
是主时钟的时间，$t\_2,t\_3$ 是从时钟的时间。**路径不对称**是 PTP 精度的最大敌人：延迟不对称
$\\Delta$ 会带来 $\\Delta/2$ 的固定误差，所以要用**支持 PTP 的交换机**（透明时钟 /
边界时钟）来消除交换机内的排队抖动。

### 设备类型

| 类型                        | 作用                                                            |
| ------------------------- | ------------------------------------------------------------- |
| **主时钟 / Grandmaster（GM）** | 整个网络的时间源，通常连接 GNSS（GPS / 北斗）接收机与原子钟 / 铷钟做守时                   |
| **普通时钟（OC）**              | 主机上的从时钟                                                       |
| **边界时钟（BC）**              | 交换机 / 路由器：作为上游的从、对下游的主，**重新生成**时间，隔离网络抖动                      |
| **透明时钟（TC）**              | 交换机转发 PTP 报文时测量**驻留时间**写入 correctionField，**端到端 TC / 点对点 TC** |
| **管理 / 监控节点**             | 配置与观察                                                         |

### 协议配置与档案（Profile）

  - **IEEE 1588-2019（PTPv2.1）**；
  - **默认档案**：IPv4/IPv6 + UDP（事件 319、通用 320），组播 224.0.1.129；
  - **电信档案 G.8275.1**（物理层 + 边界时钟，相位同步，5G）、**G.8275.2**（跨 IP，部分时间支持）；
  - **电力档案（IEEE C37.238）**、**SMPTE ST 2059-2（广播）**、**AES67 /
    AES-R16（音频）**、**IEC 61850-9-3**、**802.1AS（gPTP，时间敏感网络 TSN /
    车载）**；
  - **SyncE**（同步以太网）：在物理层传递频率，与 PTP 配合提升相位同步稳定性。

## 在 Linux 上使用：linuxptp

``` bash
sudo apt install linuxptp ethtool
ethtool -T eth0                                    # 检查硬件时间戳能力
# Capabilities: hardware-transmit hardware-receive hardware-raw-clock
# PTP Hardware Clock: 0  → 对应 /dev/ptp0
ls /dev/ptp*
# 在从机上运行 ptp4l（同步网卡的 PHC 到主时钟）
sudo ptp4l -i eth0 -m -s -H                        # -s 仅从模式，-H 硬件时间戳，-m 日志打印到终端
# 主机还需要把系统时钟（CLOCK_REALTIME）同步到网卡的 PHC
sudo phc2sys -s eth0 -c CLOCK_REALTIME -O 0 -m     # -s 源 PHC，-c 目标；-w 等待 ptp4l 稳定
# 作为主时钟（有 GPS 授时源时）
sudo ptp4l -i eth0 -m --masterOnly 1 -H
pmc -u -b 0 'GET CURRENT_DATA_SET'                 # 管理工具：查看 offsetFromMaster、meanPathDelay
pmc -u -b 0 'GET TIME_STATUS_NP'
sudo phc_ctl eth0 get                              # 读取 PHC
```

``` text
# ptp4l 输出（节选）
ptp4l[1234.5]: master offset  -12  s2 freq  +3141  path delay  520
# offset 单位 ns：-12 ns；s2 = 已锁定；path delay 路径延迟 520 ns
```

``` ini
# /etc/linuxptp/ptp4l.conf 关键项
[global]
domainNumber 24
time_stamping hardware
network_transport L2            # 或 UDPv4：L2 档案走以太网 0x88F7，免 IP
delay_mechanism E2E             # 端到端；点对点用 P2P
tx_timestamp_timeout 10
```

要点：

  - 需要**支持硬件时间戳的网卡**（Intel i210/i350/X710/E810、Mellanox
    ConnectX、Broadcom 等）；虚拟机里用 `ptp_kvm`（KVM）或 Hyper-V 的 PTP
    设备，把宿主机时钟暴露给客户机；
  - `chrony` 也可以用 PHC 作为参考时钟（`refclock PHC /dev/ptp0 poll 0 dpoll -2
    offset 0`）；
  - **`ts2phc`** 把 GNSS 接收机的 1PPS 信号同步到网卡 PHC，做主时钟的时间源；
  - **网卡的 PPS 输入 / 输出**用于测量与分发；
  - 云上：AWS Time Sync（Nitro 上的 PTP 硬件时钟 `/dev/ptp0`）、Azure / GCP 提供的 PTP
    时间源。

## 精度与调优

| 影响因素        | 做法                                                              |
| ----------- | --------------------------------------------------------------- |
| 软件时间戳 vs 硬件 | 必须用硬件时间戳（`-H`）；`ethtool -T` 确认                                  |
| **中间交换机**   | 使用支持 BC / TC 的交换机；普通交换机会引入几十 μs 抖动                              |
| 流量与 QoS     | 给 PTP 报文最高优先级（DSCP 46 / 802.1p 7），避免排队                          |
| 路径对称        | 去、回走同一路径，避免 LAG / ECMP 把 Sync 与 Delay\_Req 分到不同路径（用对称哈希或 L2 单播） |
| 温度与晶振       | 使用 TCXO / OCXO 稳定的网卡 / 守时设备                                     |
| PHC 到系统时钟   | `phc2sys` 的 servo 参数、更新间隔                                       |
| CPU 抖动      | 隔离核、关闭节能（`intel_pstate`、C-state）、实时内核                           |
| 主时钟质量       | GPS 天线位置、铷钟 / 铯钟守时、多源冗余、BMCA 优先级设置                              |

表中两列：影响因素、做法。**典型精度**：普通网络下 NTP 为 0.1–10 ms；PTP 软件时间戳约 10–100 μs；PTP
硬件时间戳 + 支持 PTP 的交换机可达 **\< 1 μs，甚至 10–50 ns**；White Rabbit（CERN
扩展，基于 SyncE + PTP）可达**亚纳秒**。

## 监控与排错

``` bash
journalctl -u ptp4l -u phc2sys -f
pmc -u -b 0 'GET PORT_DATA_SET'                    # 端口状态 MASTER / SLAVE / LISTENING / FAULTY
sudo tcpdump -ni eth0 'ether proto 0x88f7 or udp port 319 or udp port 320'     # 抓 PTP 报文
sudo tcpdump -ni eth0 --time-stamp-type adapter_unsynced -j adapter_unsynced ... # 使用网卡时间戳抓包（支持的网卡）
# 与 chrony 并存时：确保系统时钟只有一个权威来源
chronyc sources -v; chronyc tracking
```

常见问题：

1.  **offset 抖动大 / 无法收敛**：中间设备不支持 PTP、流量拥塞、非对称路径；
2.  **端口一直 `LISTENING` / `FAULTY`**：domainNumber 不一致、网络（L2 vs
    UDP）不一致、网卡不支持硬件时间戳、`tx_timestamp_timeout`；
3.  **系统时间与 PHC 不一致**：忘了运行 `phc2sys`，或与 chronyd / ntpd 冲突；
4.  **虚拟机里精度差**：使用 `ptp_kvm` / `/dev/ptp_hyperv`，而不是在虚拟网卡上跑 ptp4l；
5.  **闰秒与 TAI / UTC**：PTP 使用 **TAI**（国际原子时），与 UTC 差
    `currentUtcOffset`（目前 37 秒），`phc2sys` 通过 `-O` 偏移处理；
6.  **安全**：PTP 默认无认证，可被伪造主时钟，使用 IEEE 1588 的认证 TLV / 网络隔离 / 802.1X。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [NTP 时间同步](https://junxnone.github.io/xwiki/#/0636_Network_NTP)
  - [网络遥测](https://junxnone.github.io/xwiki/#/0707_Network_Telemetry)
  - [SmartNIC 与
    DPU](https://junxnone.github.io/xwiki/#/0698_Network_SmartNIC_DPU)

## Reference

  - [IEEE 1588-2019 - Precision Time
    Protocol](https://standards.ieee.org/ieee/1588/6825/)
  - [linuxptp Project](https://linuxptp.nwtime.org/)
  - [Red Hat - Configuring
    PTP](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/configuring-ptp-using-ptp4l_configuring-basic-system-settings)
  - [ITU-T G.8275.1](https://www.itu.int/rec/T-REC-G.8275.1)
  - [White Rabbit](https://white-rabbit.web.cern.ch/)
