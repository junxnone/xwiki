-----

| Title     | Network MTU Jumbo                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:11:00Z`                               |
| Updated @ | `2026-12-01T14:11:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/613) |

-----

# MTU 与 Jumbo Frame

**MTU**（Maximum Transmission Unit，最大传输单元）是一条链路能传输的**最大 IP 包长度**。标准以太网
MTU 为 **1500 字节**。**Jumbo Frame（巨型帧）** 把 MTU 提高到约 9000 字节，以减少包数和 CPU 开销。

## MTU、MSS 与帧长的关系

``` text
|<------------------ 以太网帧 ------------------>|
| 以太网头 14 | IP 头 20 | TCP 头 20 |  数据 MSS  | FCS 4 |
              |<---------- MTU = 1500 ---------->|
```

图中：MTU 只指以太网载荷部分（IP 包），不含以太网头和 FCS；TCP 的 MSS = MTU − IP 头 − TCP 头：

$$ \\text{MSS} = \\text{MTU} - 20 - 20 $$

其中：两个 20 分别是 IPv4 头和无选项的 TCP 头；MTU = 1500 时 MSS = 1460；使用 TCP 时间戳选项时头部多
12 字节，实际有效数据 1448 字节。IPv6 的 IP 头是 40 字节，MSS 为 1440。

## 常见 MTU 取值

| 链路           | MTU                 |
| ------------ | ------------------- |
| 标准以太网        | 1500                |
| 带 VLAN 标签    | 载荷仍 1500，帧 1522     |
| PPPoE（宽带拨号）  | 1492                |
| WireGuard 隧道 | 约 1420              |
| VXLAN 叠加网络   | 物理 MTU − 50（如 1450） |
| GRE 隧道       | 物理 MTU − 24         |
| IPsec ESP    | 物理 MTU − 约 50–70    |
| 回环 lo        | 65536               |
| Jumbo Frame  | 9000（常见）、9216       |
| IPv6 最小 MTU  | 1280                |

表中两列：链路、MTU。

## MTU 不一致的后果

路径上最小的 MTU 决定可用的包大小（**路径 MTU**）：

  - IPv4 且 DF=0：路由器**分片**，增加开销，见
    [分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)；
  - DF=1（TCP 默认）：路由器丢弃并回 ICMP"需要分片"，发送方调小包；若 ICMP 被过滤，就是 **PMTU 黑洞**；
  - 同一二层网络里两端 MTU 不同：大帧被对端丢弃（没有 ICMP 反馈），表现为"小包通、大包不通"。

排查：

``` bash
ip link show eth0 | grep mtu
ping -M do -s 1472 10.0.0.5            # 1472 + 28 = 1500；减小直到通为止
tracepath 10.0.0.5                     # 显示路径 pmtu
ss -ti dst 10.0.0.5 | grep -o "pmtu:[0-9]*\|mss:[0-9]*"
```

## Jumbo Frame

把 MTU 增大到 9000 左右的好处：

  - **每个包携带更多数据**：头部开销占比从约 4% 降到约 0.7%；
  - **包数减少约 6 倍**，降低中断与 CPU 处理（每包处理成本固定），对 10G/40G/100G
    网络和存储（iSCSI、NFS、Ceph）、HPC 很有意义；
  - TCP 的 MSS 变大，慢启动阶段窗口增长更快（以 MSS 计）。

$$ \\text{pps}*{\\text{9000}} \\approx
\\frac{\\text{pps}*{\\text{1500}}}{6} $$

其中：$\\text{pps}$ 是传输同样数据量所需的每秒包数；大约缩减为 1/6，处理开销同比下降。

### 使用 Jumbo 的前提

1.  **路径上所有设备**（网卡、交换机端口、路由器接口、虚拟交换机）都要支持并配置大 MTU，**任何一环没配就会丢包**；
2.  只在**可控的内部网络**（存储网、集群互联）使用，不要用于互联网出口；
3.  同一二层网络里所有主机 MTU 必须一致，跨三层则每个接口自己的 MTU 可以不同（路由器会分片或回 ICMP）。

<!-- end list -->

``` bash
sudo ip link set dev eth0 mtu 9000
ip link show eth0 | grep mtu
# 验证端到端：禁止分片发 8972 字节（9000 − 28）
ping -M do -s 8972 10.0.0.5
# 持久化：Netplan 的 mtu: 9000；NetworkManager: nmcli con modify eth0 802-3-ethernet.mtu 9000
```

## 在隧道 / 容器网络里调整 MTU

叠加网络封装会额外占用字节，需要把**内层 MTU 设小**，否则外层放不下：

``` bash
docker network create --opt com.docker.network.driver.mtu=1450 mynet
ip link set dev wg0 mtu 1380
# Kubernetes CNI（如 Calico/Flannel）通常有 MTU 配置项，需要小于物理 MTU 减去封装头
```

或在边界上**钳制 MSS**，让 TCP 自动用更小的段：

``` bash
sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

## 常见问题

1.  **VPN 后网站打开一半卡住**：隧道 MTU 小，钳制 MSS 或降低客户端 MTU（如 1400）；
2.  **Jumbo 后 ping 通但大文件传输失败**：中间某台设备没开 Jumbo，小包通、大包被丢；
3.  **PPPoE 拨号 MTU**：路由器通常会设为 1492 并钳制 MSS；
4.  **MTU 过小**：效率低、分片多，不应无故调小；
5.  **云环境**：很多云的 VPC 内 MTU 为 1500 或 9001（AWS），跨公网只能 1500。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)
  - [分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)
  - [TCP
    常见故障排查](https://junxnone.github.io/xwiki/#/0580_Network_TCP_Troubleshooting)

## Reference

  - [RFC 1191 - Path MTU
    Discovery](https://www.rfc-editor.org/rfc/rfc1191)
  - [RFC 4821 - Packetization Layer Path MTU
    Discovery](https://www.rfc-editor.org/rfc/rfc4821)
  - [AWS - Jumbo
    frames](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/network_mtu.html)
