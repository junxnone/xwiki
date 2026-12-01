-----

| Title     | Network Encapsulation                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:17Z`                               |
| Updated @ | `2026-12-01T14:04:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/599) |

-----

# 数据封装与解封装

一条 HTTP
请求从浏览器到服务器，要经过应用层、传输层、网络层、链路层。**封装**就是每经过一层，就在数据前面加上该层的头部（链路层还会加尾部）；**解封装**则相反。理解封装，才能看懂抓包里一层套一层的结构，也才明白
MTU、MSS 为什么是那样的关系。

## 封装过程

``` mermaid
flowchart TB
    A["应用数据<br/>HTTP 请求"] --> B["TCP 段 = TCP 头 + 应用数据"]
    B --> C["IP 数据报 = IP 头 + TCP 段"]
    C --> D["以太网帧 = 以太网头 + IP 数据报 + FCS 尾"]
    D --> E["物理层：比特流"]
```

图中：自上而下，每一层把上一层交下来的整体当作"载荷"，前面加上自己的头；到链路层再加帧尾（校验）。最终交给物理层变成比特发送。

各层的名称（协议数据单元 PDU）：

| 层   | PDU 名称                            | 增加的部分           |
| --- | --------------------------------- | --------------- |
| 应用层 | 报文（Message）                       | 应用协议头，如 HTTP 头  |
| 传输层 | 段（TCP Segment）/ 数据报（UDP Datagram） | 源/目的端口、序号等      |
| 网络层 | 包（Packet）                         | 源/目的 IP、TTL 等   |
| 链路层 | 帧（Frame）                          | 源/目的 MAC、类型、FCS |
| 物理层 | 比特（Bit）                           | 编码、同步信号         |

表中三列：层、PDU 名称、增加的部分。

## 各层头部的大小

以太网上的一个 TCP 数据包（无选项）：

$$ \\text{帧长} = 14\_{\\text{以太网头}} + 20\_{\\text{IP 头}} +
20\_{\\text{TCP 头}} + L\_{\\text{数据}} + 4\_{\\text{FCS}} $$

其中：

  - $14$：以太网头（目的 MAC 6 + 源 MAC 6 + 类型 2）；
  - $20$：IPv4 头（无选项）；
  - $20$：TCP 头（无选项）；
  - $L\_{\\text{数据}}$：应用数据字节数；
  - $4$：帧校验序列 FCS。

以太网 MTU 1500 指的是**IP 数据报**的最大长度（不含以太网头尾），所以一个 TCP 段最多携带
$1500-20-20=1460$ 字节数据，这就是 **MSS=1460**。

## 解封装与分用

接收方逐层剥掉头部，并**根据头部里的"类型"字段决定交给上层哪个协议**（分用）：

| 字段           | 位置        | 取值举例                     | 交给谁               |
| ------------ | --------- | ------------------------ | ----------------- |
| EtherType    | 以太网头      | 0x0800 / 0x86DD / 0x0806 | IPv4 / IPv6 / ARP |
| 协议（Protocol） | IP 头      | 6 / 17 / 1               | TCP / UDP / ICMP  |
| 端口号          | TCP/UDP 头 | 80 / 443 / 53            | 对应监听该端口的应用        |

表中四列：字段、位置、取值举例、交给谁。链路层看 EtherType 选择 IP，IP 看协议号选择 TCP，TCP 看端口号交给具体进程。

## 用抓包看封装

``` bash
sudo tcpdump -nei eth0 -vv -c 1 'tcp port 80'
```

``` text
10:00:00.100 aa:bb:cc:00:00:01 > aa:bb:cc:00:00:02, ethertype IPv4 (0x0800), length 74:
    (tos 0x0, ttl 64, id 1, proto TCP (6), length 60)
    10.0.0.2.51000 > 10.0.0.5.80: Flags [S], seq 1, win 64240, options [mss 1460,...], length 0
```

读法：第一行是以太网层（MAC 与 EtherType）；第二行是 IP 层（TTL、协议号、总长度）；第三行是 TCP
层（端口、标志、序号）；最后 `length 0` 是应用数据长度。Wireshark
的"包详情"面板就是这样一层层展开，见
[Wireshark](https://junxnone.github.io/linux/#/0274_Tools_Networks_Wireshark)。

## 隧道：多层封装

隧道/VPN 把**一个完整的 IP 包当作另一个 IP 包的载荷**，出现"IP 套 IP"：

``` text
外层以太网 | 外层 IP | UDP | VXLAN / GRE / WireGuard 头 | 内层 IP | 内层 TCP | 数据
```

多出的头部会占用 MTU，所以隧道内的有效 MTU 变小（如 WireGuard 约 1420，VXLAN 比物理 MTU 少 50
字节）。MTU 没调整时，大包会被分片或丢弃，见
[分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)。

## 封装的开销

每个包都要带头部，**包越小，开销占比越大**：

$$ \\eta = \\frac{L\_{\\text{数据}}}{L\_{\\text{数据}} + H} $$

其中：$\\eta$ 是传输效率；$H$ 是各层头部总和（例如 54 字节加上 FCS 与帧间隙约 78 字节）。1 字节数据时效率不足
2%，1460 字节时约 95%，所以高吞吐场景要用大包（Jumbo Frame）和卸载技术（TSO/GRO）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [网络分层模型 OSI 与
    TCP/IP](https://junxnone.github.io/xwiki/#/0598_Network_OSI_TCPIP_Model)
  - [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)
  - [TCP
    报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header)

## Reference

  - [RFC 1122 - Requirements for Internet
    Hosts](https://www.rfc-editor.org/rfc/rfc1122)
  - [IEEE 802.3 Ethernet](https://standards.ieee.org/ieee/802.3/7071/)
