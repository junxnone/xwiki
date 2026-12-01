-----

| Title     | Network Multicast IGMP                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:37:48Z`                               |
| Updated @ | `2026-12-01T12:37:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/585) |

-----

# 组播与 IGMP

**单播**一对一，**广播**一对所有，\*\*组播（Multicast）\*\*一对多：发送方只发一份，网络在需要的分叉处复制，只有加入了该"组"的主机才接收。典型用途：IPTV、视频会议、股票行情分发、服务发现（mDNS）、OSPF
等路由协议。

## 三种传输方式对比

| 方式 | 目的地址                     | 发送方流量            | 谁会收到              |
| -- | ------------------------ | ---------------- | ----------------- |
| 单播 | 某一台主机的 IP                | $N$ 个接收者要发 $N$ 份 | 指定的一台             |
| 广播 | 子网广播地址 / 255.255.255.255 | 1 份，但覆盖整个子网      | 子网内所有主机（无关主机也要处理） |
| 组播 | 一个组地址（D 类）               | 1 份，路由器按需复制      | 已加入该组的主机          |

表中四列：方式、目的地址、发送方流量、谁会收到。单播给 $N$ 个观众发流需要 $N\\times$ 带宽，组播只需
$1\\times$，节省的是**发送端和骨干链路**的带宽。

## 组播地址

  - IPv4 组播地址范围 **224.0.0.0/4**（224.0.0.0–239.255.255.255）；
  - 224.0.0.0/24：链路本地，路由器不转发（224.0.0.1 所有主机、224.0.0.2 所有路由器、224.0.0.5/6
    OSPF、224.0.0.251 mDNS）；
  - 232.0.0.0/8：源特定组播 SSM；239.0.0.0/8：组织内部使用（类似私有地址）；
  - IPv6 组播以 **ff00::/8** 开头（如 ff02::1 链路本地所有节点），IPv6 取消了广播，用组播替代。

组播 IP 映射到以太网 MAC：固定前缀 `01:00:5e` + 组地址低 23 位。IPv4 地址 28 位可变而 MAC 只取 23
位，所以**32 个不同的组可能映射到同一个 MAC**，主机需要在 IP 层再过滤一次。

$$ \\text{MAC} = \\texttt{01:00:5e} ,\\Vert, 0 ,\\Vert,
\\text{IP}\_{\[23\\text{ bits}\]} $$

其中：$\\Vert$ 表示拼接；IP$\_{\[23\\text{ bits}\]}$ 是组播 IP 地址的低 23 位；中间的 0 是固定的
1 位，使 MAC 前 25 位保持为组播前缀。例：`239.1.2.3` → `01:00:5e:01:02:03`。

## IGMP：主机如何加入组

IGMP（Internet Group Management
Protocol）工作在**主机与本地路由器之间**，让路由器知道某个接口下**是否有人想接收某个组**。IPv6
对应协议是 MLD。

``` mermaid
sequenceDiagram
    participant H as 主机
    participant R as 路由器/查询者
    H->>R: Membership Report：加入 239.1.1.1
    R->>H: General Query（周期，默认 125s）：谁还在组里
    H->>R: Membership Report（响应）
    H->>R: Leave Group：离开 239.1.1.1
    R->>H: Group-Specific Query：还有人吗
    Note over R: 无应答则停止向该接口转发
```

图中：主机加入时发送 Report；路由器周期性发 Query 确认组成员仍在，成员以 Report 回应；主机离开发
Leave，路由器再发特定组查询，确认没人后停止转发该组。

IGMP 版本：v1 加入/查询；v2 增加 Leave，降低离开延迟；v3 支持**源过滤**（只接收某些源，SSM 的基础）。

## 二层交换机与 IGMP Snooping

交换机默认把组播当广播处理，会泛洪到所有端口。**IGMP Snooping** 让交换机偷听 IGMP
报文，记录哪些端口有组成员，只向这些端口转发组播。排查"组播流让整个
VLAN 卡顿"时，首先检查交换机是否启用 Snooping 以及是否有查询者（Querier）。

## 组播路由

跨网段的组播需要路由器运行组播路由协议，构建**组播分发树**：

  - **PIM-SM（稀疏模式）**：最常用，通过汇聚点 RP 建立共享树，再切换到最短路径树；
  - **PIM-SSM**：已知源，直接建立源树，不需要 RP，配合 IGMPv3；
  - 组播路由必须做 **RPF（反向路径检查）**：只接受从"到达源的最短路径接口"进来的组播包，防止环路。

## 在 Linux 上实践

``` bash
ip maddr show                              # 查看接口加入的组播组
ip -6 maddr show dev eth0
cat /proc/net/igmp                         # 内核 IGMP 状态
sudo tcpdump -ni eth0 igmp                 # 抓 IGMP 报文
ip route add 239.0.0.0/8 dev eth0          # 指定组播流量出接口
sysctl net.ipv4.conf.all.mc_forwarding      # 路由器是否转发组播（需要 pimd / smcroute 等守护进程）
sysctl net.ipv4.igmp_max_memberships        # 单个套接字最多加入的组数
```

``` python
# 加入组播组并接收
import socket, struct
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("", 5007))
mreq = struct.pack("4s4s", socket.inet_aton("239.1.1.1"), socket.inet_aton("0.0.0.0"))
s.setsockopt(socket.IPPROTO_IP, socket.IP_ADD_MEMBERSHIP, mreq)   # 触发 IGMP Report
print(s.recvfrom(1500))

# 发送端：TTL 控制传播范围
t = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
t.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_TTL, 4)
t.sendto(b"hello", ("239.1.1.1", 5007))
```

测试组播可用 iperf2（iperf3 不支持组播）：`iperf -u -c 239.1.1.1 -T 4`。

## 常见问题

1.  **收不到组播**：防火墙拦截（需放行 IGMP 协议和 UDP 端口）、接口未加入组（`ip maddr`）、TTL 为 1
    跨不过路由器、交换机 Snooping 无查询者；
2.  **Wi-Fi 下组播极慢或丢包**：无线对组播使用最低速率发送且不重传；
3.  **多网卡时走错接口**：`IP_MULTICAST_IF` 指定出接口，或在 `ip_mreq` 中指定本地接口地址；
4.  **`rp_filter` 丢包**：`sysctl net.ipv4.conf.all.rp_filter=0`（或
    2）以避免严格反向路径检查丢弃组播；
5.  **云网络**：多数公有云 VPC 不支持组播，需要隧道或叠加网络（如 AWS Transit Gateway 的组播功能）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[可靠 UDP 与
    KCP](https://junxnone.github.io/xwiki/#/0584_Network_ReliableUDP_KCP)
  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)

## Reference

  - [RFC 3376 - IGMPv3](https://www.rfc-editor.org/rfc/rfc3376)
  - [RFC 2236 - IGMPv2](https://www.rfc-editor.org/rfc/rfc2236)
  - [RFC 7761 - PIM-SM](https://www.rfc-editor.org/rfc/rfc7761)
  - [RFC 5771 - IANA Guidelines for IPv4 Multicast Address
    Assignments](https://www.rfc-editor.org/rfc/rfc5771)
