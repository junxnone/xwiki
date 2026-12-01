-----

| Title     | Network NTP                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:50Z`                               |
| Updated @ | `2026-12-01T14:19:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/636) |

-----

# NTP 时间同步

分布式系统、证书校验（有效期）、日志关联、Kerberos 认证、定时任务、金融交易……都依赖**准确的时间**。**NTP**（Network
Time Protocol，UDP
**123**）通过网络把本机时钟同步到权威时间源，精度通常在局域网内达到亚毫秒、公网几毫秒到几十毫秒。更高精度（亚微秒）需要硬件时间戳的
[PTP](https://junxnone.github.io/xwiki/#/0706_Network_PTP)。

## 层级结构（Stratum）

``` mermaid
flowchart TB
    A["Stratum 0：原子钟 / GPS / 北斗接收机（参考时钟）"] --> B["Stratum 1：直连参考时钟的 NTP 服务器"]
    B --> C["Stratum 2：从 Stratum 1 同步"]
    C --> D["Stratum 3：企业内网服务器"]
    D --> E["Stratum 4+：终端、设备"]
```

图中：层级数越小越接近权威时间源；每经过一层，层数加 1，精度略有下降；Stratum 最大为 15，16 表示未同步。

## 测量原理：四个时间戳

客户端与服务器交换一个来回，记录四个时间：

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    Note over C: T1 发出请求（客户端时钟）
    C->>S: NTP 请求
    Note over S: T2 收到请求（服务器时钟）
    Note over S: T3 发出响应（服务器时钟）
    S-->>C: NTP 响应
    Note over C: T4 收到响应（客户端时钟）
```

图中：T1、T4 来自客户端时钟，T2、T3 来自服务器时钟；据此可同时估计往返延迟和时钟偏差。

$$ \\delta = (T\_4 - T\_1) - (T\_3 - T\_2), \\qquad \\theta =
\\frac{(T\_2 - T\_1) + (T\_3 - T\_4)}{2} $$

其中：

  - $\\delta$：网络往返延迟（总耗时减去服务器处理时间）；
  - $\\theta$：客户端时钟相对服务器的**偏移量**，正值表示客户端慢；
  - 假设上行和下行延迟对称，这是 NTP 精度的主要误差来源（非对称路径会带来 $\\pm\\delta/2$ 的误差）。

客户端据此**调整**时钟：偏差小用**平滑调速（slew）**让时钟走快或走慢一点（不会回跳）；偏差大（\> 128
ms）才一次性**跳变（step）**；偏差过大（\> 1000
s）默认拒绝，需人工确认。同时用多个服务器、选择算法剔除异常源，滤波后得到最佳估计。

## 客户端实现

| 实现                | 说明                                         |
| ----------------- | ------------------------------------------ |
| **chrony**        | 现代默认（RHEL、Ubuntu 25+ 等），收敛快，适合间歇联网、虚拟机、笔记本 |
| ntpd（ntp.org）     | 经典实现，仍广泛使用                                 |
| systemd-timesyncd | 轻量 SNTP 客户端，桌面/小设备，精度较低                    |
| SNTP              | 简化版，不做复杂滤波，只对时一次                           |

表中两列：实现、说明。

``` bash
timedatectl                                   # System clock synchronized: yes；NTP service: active
timedatectl timesync-status                   # systemd-timesyncd 状态
chronyc tracking                              # 当前偏移、频率误差、Stratum
chronyc sources -v                            # 时间源列表：* 当前选中，+ 可用
chronyc sourcestats
ntpq -p                                       # ntpd：对等体表，offset/jitter（毫秒）
```

``` text
# chronyc tracking 关键行
Reference ID    : A9FEA97B (time.cloudflare.com)
Stratum         : 3
System time     : 0.000012345 seconds fast of NTP time     ← 当前偏差
Last offset     : +0.000008 seconds
RMS offset      : 0.000021 seconds
Frequency       : 12.345 ppm slow                          ← 晶振频率误差
Leap status     : Normal
```

## 配置示例（chrony）

``` ini
# /etc/chrony/chrony.conf
pool ntp.aliyun.com iburst maxsources 4
server time.cloudflare.com iburst nts          # NTS：带认证的 NTP
makestep 1.0 3                                 # 启动前 3 次更新若偏差 >1s 则直接跳变
rtcsync                                        # 同步硬件时钟 RTC
allow 192.168.0.0/16                           # 作为内网 NTP 服务器时，允许这些客户端
driftfile /var/lib/chrony/drift
```

``` bash
sudo systemctl restart chrony
sudo chronyc makestep                           # 立即校正
sudo timedatectl set-ntp true
```

国内常用公共源：`ntp.aliyun.com`、`ntp.ntsc.ac.cn`（国家授时中心）、`cn.pool.ntp.org`；国际：`pool.ntp.org`、`time.cloudflare.com`、`time.google.com`（Google
使用闰秒平滑）。

## 部署建议

  - 内网部署 **2–3 台** 内部 NTP 服务器（同步到多个上游或 GPS），其余机器指向它们，减少对公网依赖和出口压力；
  - 至少配置 **3–4 个源**，以便识别"假时钟"（`falseticker`）；
  - 虚拟机：优先用宿主机提供的 PTP/`ptp_kvm` 时钟，或确保 NTP 工作，**不要同时启用多种时间同步**；
  - 容器共享宿主机内核时钟，不需要在容器内跑 NTP。

## 时区、UTC 与闰秒

  - 系统内部使用 **UTC**，时区只是显示转换；服务器建议统一 UTC；
  - **闰秒**：UTC 偶尔插入 1 秒，处理方式不一（平滑 smear、跳过）；各云厂商的 NTP 对闰秒处理不同，不要混用；
  - 硬件时钟 RTC 可存本地时间（Windows）或 UTC（Linux），双系统会差若干小时：`timedatectl
    set-local-rtc 0`。

## 安全

  - **NTP 放大攻击**：旧的 `monlist` 命令被用作 DDoS
    反射源，应升级并限制查询（`restrict`、`noquery`）；
  - **时间欺骗**：攻击者伪造 NTP 响应让时钟错误，导致证书验证失败、重放攻击；使用 **NTS**（Network Time
    Security，RFC 8915）认证；
  - 防火墙只放行 UDP 123 到可信时间源；服务器限制客户端范围。

## 常见问题

1.  **时间对不上**：NTP 未运行、防火墙阻断 UDP 123、源不可达；`chronyc sources` 看到 `?` 或
    `Reach 0`；
2.  **证书"尚未生效 / 已过期"**：先检查系统时间；
3.  **偏差越来越大**：晶振漂移严重或虚拟机时钟问题；
4.  **日志时间乱序**：多台机器未同步；
5.  **Kerberos / AD 登录失败**：时间偏差超过 5 分钟。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [PTP 与精确时钟](https://junxnone.github.io/xwiki/#/0706_Network_PTP)
  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
  - [数字证书与
    PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)

## Reference

  - [RFC 5905 - Network Time Protocol
    Version 4](https://www.rfc-editor.org/rfc/rfc5905)
  - [RFC 8915 - Network Time
    Security](https://www.rfc-editor.org/rfc/rfc8915)
  - [chrony
    documentation](https://chrony-project.org/documentation.html)
  - [NTP Pool Project](https://www.ntppool.org/)
