-----

| Title     | Network Terms Units                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:20Z`                               |
| Updated @ | `2026-12-01T14:04:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/600) |

-----

# 网络术语与单位速查

读网络文档、看监控、算带宽时，最容易出错的是**单位**和**术语**。这篇是速查表。

## 速率与数据量单位

| 单位                   | 含义                        | 换算                                    |
| -------------------- | ------------------------- | ------------------------------------- |
| bit（b）               | 比特                        | 1 B = 8 b                             |
| Byte（B）              | 字节                        | 1 B = 8 b                             |
| kbit/s、Mbit/s、Gbit/s | **网络带宽**用的单位，十进制（SI）      | 1 Gbit/s = 1000 Mbit/s = $10^9$ bit/s |
| KB、MB、GB             | 文件大小常用，十进制（1 KB = 1000 B） |                                       |
| KiB、MiB、GiB          | 二进制（1 KiB = 1024 B）       | 1 MiB = 1024 KiB                      |
| pps                  | 每秒包数                      | 小包场景的关键指标                             |

表中三列：单位、含义、换算。**最常见的坑**：运营商说的 100 Mbit/s 是比特，下载工具显示的 MB/s 是字节：

$$ \\text{下载速度 (MB/s)} \\approx \\frac{\\text{带宽 (Mbit/s)}}{8} $$

其中：带宽的单位是 Mbit/s，除以 8 得到每秒兆字节；100 Mbit/s 理论上约 12.5 MB/s，实际还要扣除协议头开销，通常只有
11–11.8 MB/s。

## 延迟与时间

  - **RTT**（Round-Trip Time）：往返时延，ping 显示的 `time`；
  - **单向延迟**：约等于 RTT 的一半（只有在两端时钟同步且路径对称时才可靠）；
  - **TTFB**（Time To First Byte）：首字节时间，含 DNS、连接、TLS、服务端处理；
  - **抖动（Jitter）**：延迟的变化；
  - 数量级：局域网 \< 1 ms；同城 1–5 ms；跨省 20–50 ms；跨洲 100–300 ms；卫星 500+ ms。

## 带宽相关术语

| 术语                   | 含义                                                                                       |
| -------------------- | ---------------------------------------------------------------------------------------- |
| 带宽（Bandwidth）        | 链路的最大传输速率（容量）                                                                            |
| 吞吐量（Throughput）      | 实际达到的速率，通常小于带宽                                                                           |
| goodput              | 应用真正收到的有效数据速率（去掉重传和头部）                                                                   |
| BDP（带宽时延积）           | 带宽 × RTT，管道里能容纳的数据量，见 [滑动窗口](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window) |
| 线速（Line Rate）        | 设备以接口最大速率转发                                                                              |
| 超售（Oversubscription） | 上联带宽小于下联总和，如 3:1                                                                         |

表中两列：术语、含义。

## 常见网络术语

| 术语          | 含义                                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------------ |
| MTU / MSS   | 链路层最大传输单元 / TCP 最大段长度，见 [MTU 与 Jumbo Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo) |
| NAT         | 网络地址转换，见 [NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)                             |
| CIDR        | 无类别域间路由，如 10.0.0.0/8，见 [子网掩码与 CIDR](https://junxnone.github.io/xwiki/#/0604_Network_Subnet_CIDR)       |
| VLAN        | 虚拟局域网，见 [VLAN](https://junxnone.github.io/xwiki/#/0610_Network_VLAN)                                   |
| 网关（Gateway） | 通往其他网络的出口路由器                                                                                           |
| 子网（Subnet）  | 一个 IP 网段                                                                                               |
| 广播域 / 冲突域   | 广播能到达的范围 / 能发生碰撞的范围                                                                                    |
| QoS         | 服务质量，按优先级分配带宽                                                                                          |
| ACL         | 访问控制列表                                                                                                 |
| SDN         | 软件定义网络                                                                                                 |
| CDN         | 内容分发网络，见 [缓存与 CDN](https://junxnone.github.io/xwiki/#/0626_Network_Cache_CDN)                          |
| LB          | 负载均衡                                                                                                   |
| VPN / VPC   | 虚拟专用网 / 虚拟私有云                                                                                          |
| AS / ASN    | 自治系统 / 编号，见 [BGP 基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)                              |
| PoP / IXP   | 接入点 / 互联网交换中心                                                                                          |
| 东西向 / 南北向流量 | 数据中心内部 / 进出数据中心                                                                                        |

表中两列：术语、含义。

## 以太网速率档位

| 速率                   | 常见标准                    | 典型介质                        |
| -------------------- | ----------------------- | --------------------------- |
| 10/100 Mbit/s        | 10BASE-T、100BASE-TX     | Cat5 双绞线                    |
| 1 Gbit/s             | 1000BASE-T              | Cat5e/Cat6                  |
| 2.5 / 5 Gbit/s       | 2.5GBASE-T、5GBASE-T     | Cat5e/Cat6                  |
| 10 Gbit/s            | 10GBASE-T、10GBASE-SR/LR | Cat6a、多模/单模光纤               |
| 25 / 40 / 100 Gbit/s | 25G、40G、100G            | SFP28、QSFP+、QSFP28、DAC / 光纤 |
| 400 Gbit/s           | 400GBASE                | QSFP-DD 光模块                 |

表中三列：速率、常见标准、典型介质。

## 关于"0.1% 丢包"这类百分比

百分比的分母是**什么**要说清：包丢失率、段重传率、连接失败率含义各不相同。例如 TCP 重传率 = 重传段数 ÷ 发送段数，见 [TCP
重传](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [带宽 延迟 丢包
    抖动](https://junxnone.github.io/xwiki/#/0601_Network_Performance_Metrics)
  - [网络分层模型 OSI 与
    TCP/IP](https://junxnone.github.io/xwiki/#/0598_Network_OSI_TCPIP_Model)

## Reference

  - [IEEE 802.3 Ethernet
    Standard](https://standards.ieee.org/ieee/802.3/7071/)
  - [NIST - Prefixes for binary
    multiples](https://physics.nist.gov/cuu/Units/binary.html)
