-----

| Title     | Network IP Fragmentation                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:23Z`                               |
| Updated @ | `2026-12-01T13:02:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/588) |

-----

# 分片与重组

链路有最大传输单元（MTU），以太网通常 1500 字节。当 IP 数据报大于出口链路的 MTU
时，需要**分片（Fragmentation）**；到达目的主机后再**重组（Reassembly）**。分片代价高、问题多，现代网络尽量避免它。

## IPv4 分片机制

分片用到 IP 头里的三个字段（见 [IPv4
报头](https://junxnone.github.io/xwiki/#/0586_Network_IPv4_Header)）：

  - **标识**：同一数据报的所有分片相同；
  - **标志**：DF（不允许分片）、MF（后面还有分片）；
  - **片偏移**：分片数据在原数据报载荷中的起点，**单位 8 字节**。

例：4000 字节的 IP 数据报（头 20 + 数据 3980）经过 MTU=1500 的链路。每个分片数据部分最多
$1500-20=1480$ 字节，且必须是 8 的倍数（1480 恰好是）：

| 分片 | 数据长度 | 片偏移（字节 / 8）     | MF |
| -- | ---- | --------------- | -- |
| 1  | 1480 | 0               | 1  |
| 2  | 1480 | 185（= 1480 / 8） | 1  |
| 3  | 1020 | 370（= 2960 / 8） | 0  |

表中四列：分片序号、数据长度、片偏移、MF 标志。三个分片总数据 $1480+1480+1020=3980$，重新加上头部恢复原数据报。

$$ \\text{offset}*{i} = \\frac{\\sum*{k\<i} L\_k}{8} $$

其中：$L\_k$ 是第 $k$ 个分片的数据长度，$\\text{offset}\_i$ 是第 $i$ 个分片写进头部的片偏移值；因为单位是
8 字节，除最后一片外每片数据长度必须是 8 的倍数。

## 重组

  - **只有目的主机重组**，中间路由器不重组（它们不知道所有分片是否走同一路径）；
  - 接收方按（源 IP、目的 IP、协议、标识）把分片归到一起，按偏移排列，收到 MF=0 的最后一片且无空洞时完成；
  - 重组期间有**超时**（Linux 默认 30 秒，`net.ipv4.ipfrag_time`），超时丢弃整个数据报并回
    ICMP"重组超时"；
  - 内存占用有上限（`ipfrag_high_thresh` / `ipfrag_low_thresh`），防止分片攻击耗尽内存。

## 分片的问题

1.  **可靠性下降**：任何一个分片丢失，整个数据报作废，需上层（TCP）重传整个数据报；丢包率为 $p$ 时，$n$
    个分片的数据报到达概率为 $(1-p)^n$；
2.  **效率低**：每个分片都带 IP 头，路由器和主机处理成本更高；
3.  **防火墙与 NAT 难处理**：只有第一个分片带有端口信息，基于端口的规则无法匹配后续分片，很多设备直接丢弃分片；
4.  **安全问题**：重叠分片、微小分片攻击、分片洪水。

## 避免分片：MSS 与 PMTUD

**TCP 通过 MSS 避免分片**：握手时协商 MSS = MTU − 40（IPv4 + TCP 头），让每个段刚好放进一个包。

**路径 MTU 发现（PMTUD）**：发送方设置 DF=1，发出较大的包；若路径上某链路 MTU 更小，路由器丢弃并回 ICMP"需要分片但
DF 已设"（类型 3 代码 4，含下一跳 MTU），发送方据此缩小包。

``` mermaid
sequenceDiagram
    participant S as 发送方
    participant R as 路由器（出口 MTU 1400）
    participant D as 目的
    S->>R: 1500 字节，DF=1
    R-->>S: ICMP 3/4：需要分片，下一跳 MTU=1400
    Note over S: 把路径 MTU 缓存为 1400，缩小后续包
    S->>R: 1400 字节，DF=1
    R->>D: 转发
```

图中：路由器无法转发过大的包，也不能分片（DF=1），于是丢弃并告诉发送方下一跳 MTU；发送方降低包大小后重发即可通过。

**PMTU 黑洞**：如果防火墙拦截 ICMP，发送方收不到这个消息，大包会被一直丢弃，表现为"握手和小包正常，大数据卡住"。对策：不要过滤
ICMP 类型 3 代码 4；在隧道/VPN 出口钳制 MSS；开启 `net.ipv4.tcp_mtu_probing`。

IPv6 中路由器**从不分片**，只有源主机可以通过分片扩展头分片，PMTUD 是强制的。

## UDP 与分片

UDP 没有 MSS 概念，应用写入超过 MTU 的数据报会被 IP 层分片。建议应用控制 UDP 负载不超过 MTU 减 28（IPv4），如
1472 字节；对隧道和 IPv6 更保守（1200 字节左右），见 [UDP
协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)。

## 在 Linux 上实验与排查

``` bash
# 找路径 MTU：禁止分片发送不同大小的包
ping -M do -s 1472 10.0.0.5          # 1472 + 8 (ICMP) + 20 (IP) = 1500
ping -M do -s 1400 10.0.0.5
tracepath 10.0.0.5                   # 自动探测路径 MTU（pmtu）
ip link show eth0 | grep mtu
# 抓分片：IP 头的 MF 位或片偏移非 0
sudo tcpdump -ni eth0 '(ip[6:2] & 0x3fff) != 0'
# 内核的分片与重组统计
nstat -az IpFragCreates IpFragOKs IpFragFails IpReasmReqds IpReasmOKs IpReasmFails
sysctl net.ipv4.ipfrag_time net.ipv4.ipfrag_high_thresh
# 钳制 MSS（网关上）
sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

`IpReasmFails` 持续增加说明重组失败（分片丢失或超时）。抓包时若看到 `frag` 或 `[+]` 标记，即为分片。

## 常见问题

1.  **VPN/隧道后部分网站打不开或下载卡住**：隧道头占用 MTU，内层包超过隧道 MTU；降低客户端 MTU（如 1400）或钳制
    MSS；
2.  **Jumbo Frame 不通**：路径上有设备 MTU 仍是 1500，需要全程一致，见链路层的 MTU 文章；
3.  **大 DNS 响应失败**：UDP 响应分片被丢弃，可改用 TCP 或减小 EDNS 缓冲区（1232）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[IPv6
    报头与扩展头](https://junxnone.github.io/xwiki/#/0587_Network_IPv6_Header)
  - 下一篇：[ICMP 与 ping
    traceroute](https://junxnone.github.io/xwiki/#/0589_Network_ICMP)
  - [TCP
    常见故障排查](https://junxnone.github.io/xwiki/#/0580_Network_TCP_Troubleshooting)

## Reference

  - [RFC 791 - Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
  - [RFC 1191 - Path MTU
    Discovery](https://www.rfc-editor.org/rfc/rfc1191)
  - [RFC 8201 - Path MTU Discovery for IP
    version 6](https://www.rfc-editor.org/rfc/rfc8201)
  - [RFC 4963 - IPv4 Reassembly Errors at High Data
    Rates](https://www.rfc-editor.org/rfc/rfc4963)
