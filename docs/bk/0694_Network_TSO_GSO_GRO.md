-----

| Title     | Network TSO GSO GRO                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:05:49Z`                               |
| Updated @ | `2026-12-01T15:05:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/694) |

-----

# TSO GSO GRO

即使有 RSS 与中断合并，协议栈对**每个包**的处理（路由、netfilter、协议头解析、socket
查找）仍有固定开销。**卸载与合并**技术的思路是：**让协议栈一次处理一个"大包"，而不是几十个
MTU 大小的小包**，把拆包 / 合包的工作推迟到最靠近网卡（甚至网卡硬件里）。这三个缩写是 Linux 网络性能的关键。完整路径见
[一个包的接收与发送路径](https://junxnone.github.io/xwiki/#/0667_Network_Packet_Path)。

## 一图看懂

``` mermaid
flowchart LR
    subgraph TX[发送方向]
      A["应用 / TCP：一个 64 KB 大段"] --> B["GSO / TSO：切分成多个 MTU 大小的包"]
      B --> C[网卡发送]
    end
    subgraph RX[接收方向]
      D[网卡收到多个小包] --> E["LRO / GRO：合并成一个大包"]
      E --> F["协议栈：处理一个 64 KB 包"]
    end
```

图中：发送时，TCP 可以直接构造最大约 64 KB
的"超级包"，**越晚切分越好**——由网卡硬件（TSO）或在驱动前的最后一刻（GSO）切成
MTU 大小；接收时，把属于同一流的连续小包合并（GRO），协议栈只处理一次。

## TSO：TCP Segmentation Offload

  - **发送方向**，由**网卡硬件**把大 TCP 段切分成 MSS 大小的包，并**计算每个包的 TCP / IP
    校验和、填充头部**；
  - 内核只需向网卡提交一个大 `skb`（可达 64 KB），极大减少协议栈、驱动、DMA 描述符的开销；
  - 仅适用于 TCP（UDP 的对应技术是 **UFO**，已被移除，由 **UDP GSO / USO** 取代）。

## GSO：Generic Segmentation Offload

  - **纯软件**实现，在内核里**尽可能晚**（进入驱动前）才切分，网卡不支持 TSO
    时也能享受大包穿越协议栈（路由、netfilter、qdisc）的好处；
  - 适用于所有协议（TCP、UDP、隧道封装如 VXLAN / GRE）；
  - 若网卡支持 TSO，GSO 直接把大包交给网卡；不支持则软件切分。

## GRO：Generic Receive Offload

  - **接收方向**，在 NAPI 软中断里，把**同一条流**（五元组相同、序号连续、标志兼容）的连续小包合并成一个大包再上送协议栈；
  - 软件实现，**对所有网卡有效**；是 **LRO（Large Receive Offload，硬件实现）的安全替代品**——LRO
    会无条件合并，丢失头部信息，破坏转发 / 桥接 /
    路由场景（合并后的包无法再按原样重新分段），所以**用于路由、桥接、虚拟化宿主机时应关闭
    LRO**，使用 GRO（可逆）；
  - GRO 的合并是**可逆**的（保留了足够信息，转发时由 GSO 再分段）。

$$ \\text{每包开销降低} \\approx \\frac{N\_{\\text{合并}}}{1} = \\frac{\\text{64
KB}}{\\text{MSS}} \\approx 45 $$

其中：$N\_{\\text{合并}}$ 是一次合并的小包数；以太网 MSS 1448 字节时，64 KB 大包相当于约 45
个小包，协议栈对每包的固定处理成本被摊薄约 45 倍。

## 查看与配置

``` bash
ethtool -k eth0 | grep -E "segmentation|receive-offload|checksum|scatter"
# tcp-segmentation-offload: on        ← TSO
# generic-segmentation-offload: on    ← GSO
# generic-receive-offload: on         ← GRO
# large-receive-offload: off [fixed]  ← LRO（一般关闭）
# rx-checksumming: on  tx-checksumming: on   ← 校验和卸载
# scatter-gather: on
sudo ethtool -K eth0 tso off gso off gro off      # 全部关闭（排查问题时）
sudo ethtool -K eth0 gro on lro off
sudo ethtool -K eth0 tx-udp-segmentation on       # UDP GSO（QUIC 友好）
ethtool -k eth0 | grep -i "tx-udp_tnl\|esp\|tls"  # 隧道 / IPsec / kTLS 卸载
```

`[fixed]` 表示硬件不支持或不可更改。以太网设备上的"大包"最大受 `gso_max_size`（默认 65536，`ip link
set eth0 gso_max_size 185000` 在 BIG TCP 里可调到更大，用于 100G+ 网络）限制。

## 对抓包与排错的影响

这是最常见的困惑来源：

  - **抓包看到大于 MTU 的包**（如 `length 64240`）：抓包点在 GSO / TSO 之前（发送）或 GRO
    之后（接收），**线路上实际是切分后的小包**；
  - **本机发出的包校验和显示 `incorrect`**：校验和卸载，抓包时网卡还没计算；Wireshark 里关闭"验证校验和"即可；
  - **丢包统计与抓包数不一致**：合并后的包数少于线路上的包数；
  - 在**路由器 / 防火墙 / 桥**上，GRO 合并会改变包大小，影响 `tc`、限速、`iptables length` 匹配；
  - **PMTU / MSS 问题排查**时，临时关闭：`ethtool -K eth0 gro off tso off gso off`
    观察真实线路上的包；
  - **容器 / veth / 隧道**：offload 在虚拟设备上也有效（`veth` 支持 GSO/GRO），但某些组合有
    bug（如特定内核的 VXLAN 校验和卸载），表现为跨节点 TCP 偶发变慢或校验和错误，可针对性关闭
    `tx-checksumming`。

<!-- end list -->

``` bash
sudo tcpdump -ni eth0 -c 5 -vv 'tcp port 8080'                    # length 可能 > 1500
sudo ethtool -K eth0 gro off tso off gso off                      # 临时关闭以看到真实线路包
sudo tcpdump -ni eth0 -c 5 'tcp port 8080'                        # 现在是 ≤ MTU
tshark -r cap.pcap -o tcp.check_checksum:FALSE                    # 忽略校验和
```

## 对性能的影响

  - **吞吐**：单核可从几个 Gbit/s 提升到 10–40 Gbit/s；
  - **CPU**：每 Gbit/s 的 CPU 占用显著降低；
  - **延迟**：GRO 需要等待后续包以便合并（受 `gro_flush_timeout`
    控制），可能增加微秒级延迟；低延迟场景可在特定接口关闭
    GRO，或使用 `napi_defer_hard_irqs` + 较小的 flush timeout；
  - **小包 / 请求—响应**业务收益有限，因为本来就没有可合并的包。

<!-- end list -->

``` bash
# 基准：对比开启与关闭的吞吐与 CPU
iperf3 -c <server> -t 20 -P 4
sudo ethtool -K eth0 tso off gso off gro off
iperf3 -c <server> -t 20 -P 4            # 通常吞吐下降、CPU 上升
mpstat 1 20
```

## 与其他卸载的关系

| 卸载                                                            | 作用                                                                                        |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **校验和卸载**（rx/tx-checksumming）                                 | 网卡计算 / 校验 IP、TCP、UDP 校验和                                                                  |
| **Scatter-Gather**                                            | 网卡通过 DMA 直接读取分散在内存中的多段数据，避免拷贝合并                                                           |
| **VLAN 卸载**（rxvlan/txvlan）                                    | 网卡插入 / 剥离 VLAN 标签                                                                         |
| **隧道卸载**（tx-udp\_tnl-segmentation）                            | VXLAN / GRE / Geneve 封装包的分段与校验和                                                           |
| **IPsec / kTLS 卸载**                                           | 网卡完成 ESP / TLS 记录加密，节约 CPU                                                                |
| **RSS / RPS / XPS**                                           | 分散到多核，见 [网卡中断合并与 RSS](https://junxnone.github.io/xwiki/#/0693_Network_NIC_Coalescing_RSS) |
| **BIG TCP**                                                   | 允许 \> 64 KB 的 GSO / GRO 包（Linux 5.19+，IPv6；6.3+ IPv4），降低 100G+ 的每包开销                      |
| **TCP / UDP zerocopy**（`MSG_ZEROCOPY`、`TCP_ZEROCOPY_RECEIVE`） | 减少 CPU 拷贝                                                                                 |

表中两列：卸载、作用。

## 什么时候关闭

  - 做**路由 / NAT / 桥接 / 防火墙**的主机：关闭 **LRO**，GRO 通常保留（内核转发时会自动 GSO 回切分）；
  - **抓包分析 / 排错**：临时关闭，看真实线路包；
  - 特定网卡驱动 / 内核 bug，表现为性能异常或连接重置，作为变通手段；
  - 极端低延迟（交易）场景：关闭 GRO，调小中断合并；
  - 虚拟机：宿主机的 `vhost-net` 与客户机的 `virtio-net` 都应启用 `tso/gso/gro`，除非遇到问题。

## 持久化

`ethtool -K` 重启后失效。可用：

``` bash
# NetworkManager: nmcli connection modify eth0 ethtool.feature-gro off
# systemd-networkd: 在 .link 文件里 [Link] GenericSegmentationOffload=false / GenericReceiveOffload=false
# Netplan：generic-receive-offload: false
# udev 规则或 systemd 单元在网卡 up 后执行 ethtool -K
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [网卡中断合并与
    RSS](https://junxnone.github.io/xwiki/#/0693_Network_NIC_Coalescing_RSS)
  - [一个包的接收与发送路径](https://junxnone.github.io/xwiki/#/0667_Network_Packet_Path)
  - [MTU 与 Jumbo
    Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)

## Reference

  - [Segmentation Offloads - Linux kernel
    documentation](https://www.kernel.org/doc/html/latest/networking/segmentation-offloads.html)
  - [Generic Receive Offload (LWN)](https://lwn.net/Articles/358910/)
  - [BIG TCP (LWN)](https://lwn.net/Articles/884104/)
  - [ethtool(8)](https://man7.org/linux/man-pages/man8/ethtool.8.html)
