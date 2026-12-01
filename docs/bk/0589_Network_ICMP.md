-----

| Title     | Network ICMP                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:27Z`                               |
| Updated @ | `2026-12-01T13:02:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/589) |

-----

# ICMP 与 ping traceroute

ICMP（Internet Control Message Protocol）是 IP
的"配套协议"，用于**报告错误和做网络诊断**，不承载用户数据。`ping`、`traceroute`、"目标不可达"、PMTU
发现都靠它。ICMP 报文封装在 IP 数据报里（IPv4 协议号 1，IPv6 为 ICMPv6，下一个头 58）。

## 报文格式

``` text
+--------+--------+-------------------+
| 类型(8)| 代码(8)|   校验和 (16)     |
+--------+--------+-------------------+
|        随类型而定（如 标识 + 序号）  |
+-------------------------------------+
|        数据（错误报文里含出错包的 IP 头 + 前 8 字节） |
+-------------------------------------+
```

图中：类型和代码共同决定含义；错误报文会携带引起错误的原始数据报头和前 8 字节，使发送方能判断是哪条连接出的问题（前 8 字节正好包含
TCP/UDP 的端口和序号）。

## 常见类型

| 类型 | 代码 | 含义                 | 典型原因                                                                           |
| -- | -- | ------------------ | ------------------------------------------------------------------------------ |
| 0  | 0  | Echo Reply（回显应答）   | ping 的响应                                                                       |
| 8  | 0  | Echo Request（回显请求） | ping 的请求                                                                       |
| 3  | 0  | 网络不可达              | 没有到目的网络的路由                                                                     |
| 3  | 1  | 主机不可达              | ARP 不到目标                                                                       |
| 3  | 3  | 端口不可达              | UDP 端口无人监听                                                                     |
| 3  | 4  | 需要分片但 DF 已置位       | PMTUD，见 [分片](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation) |
| 3  | 13 | 管理性禁止              | 被防火墙拒绝                                                                         |
| 11 | 0  | TTL 在传输中超时         | traceroute 依赖它                                                                 |
| 5  | —  | 重定向                | 路由器告诉主机有更优网关                                                                   |
| 12 | —  | 参数问题               | IP 头字段错误                                                                       |

表中四列：类型、代码、含义、典型原因。

## ping：测试连通性与延迟

``` bash
ping -c 4 10.0.0.5                     # 发 4 个 Echo Request
ping -c 4 -i 0.2 -s 1000 10.0.0.5      # 间隔 0.2 秒，负载 1000 字节
ping -M do -s 1472 10.0.0.5            # 禁止分片，测路径 MTU
ping -I eth1 10.0.0.5                  # 指定出接口
ping -f -c 1000 10.0.0.5               # 洪泛 ping（需要 root，慎用）
ping -6 fe80::1%eth0
```

输出：

``` text
64 bytes from 10.0.0.5: icmp_seq=1 ttl=63 time=0.82 ms
--- 10.0.0.5 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 0.78/0.85/0.93/0.06 ms
```

读法：`ttl=63` 是返回包的剩余 TTL，可估算跳数；`time` 是往返时延 RTT；`mdev` 反映抖动；丢包率直接看
`packet loss`。**ping 不通不等于服务不可用**：很多主机或防火墙会屏蔽 ICMP；反之能 ping 通也不代表 TCP
端口可达。

## traceroute：发现路径

原理：发送 TTL=1 的探测包，第一个路由器把 TTL 减为 0，丢弃并回 ICMP 超时（类型 11）；再发
TTL=2，依此类推，每个返回的路由器地址就是路径上的一跳；到达目的后目标回端口不可达（UDP
方式）或 Echo Reply（ICMP 方式）。

``` mermaid
sequenceDiagram
    participant S as 源
    participant R1 as 路由器 1
    participant R2 as 路由器 2
    participant D as 目的
    S->>R1: TTL=1
    R1-->>S: ICMP 11 超时（得知 R1）
    S->>R1: TTL=2
    R1->>R2: TTL=1
    R2-->>S: ICMP 11 超时（得知 R2）
    S->>D: TTL=3（经过 R1 R2）
    D-->>S: 端口不可达 / Echo Reply（到达）
```

图中：每次把 TTL 加 1，探测包多走一跳，在更远处"死亡"，沿途路由器的超时报告暴露了路径。

``` bash
traceroute -n 8.8.8.8                  # -n 不做 DNS 反解，更快
traceroute -I -n 8.8.8.8               # 使用 ICMP Echo 探测
traceroute -T -p 443 -n example.com    # 用 TCP SYN 探测，穿过只放行 443 的防火墙
tracepath -n 8.8.8.8                   # 不需要 root，同时显示 pmtu
mtr -rwzbc 100 8.8.8.8                 # 把 ping 和 traceroute 合并，逐跳统计丢包与延迟
```

结果里的 `* * *` 表示该跳没有回应（路由器不回 ICMP 或被过滤），不一定有问题——关键看**最后一跳之后是否继续有回应**。

### mtr 怎么读

``` text
HOST: host                  Loss%   Snt   Last   Avg  Best  Wrst StDev
  1. 192.168.1.1             0.0%   100    0.5   0.6   0.4   1.2   0.1
  2. 10.10.0.1               0.0%   100    5.2   5.5   4.9   9.0   0.7
  3. 203.0.113.9            30.0%   100   20.1  21.0  19.5  40.2   3.0
  4. 198.51.100.4            0.0%   100   25.0  25.2  24.8  26.1   0.4
```

第 3 跳丢包 30% 但第 4 跳 0%：说明第 3 跳只是对 ICMP
限速，**并非真正丢包**；只有"这一跳之后每一跳都持续丢包"才是真实问题。延迟同理，只关注从某跳开始持续升高的部分。

## ICMP 的限速与安全

  - 路由器和 Linux 内核对 ICMP 错误报文有**限速**：`net.ipv4.icmp_ratelimit`（默认约每秒 1
    个）、`icmp_ratemask`；
  - `net.ipv4.icmp_echo_ignore_all=1` 可让主机不应答 ping；
  - ICMP 被滥用于 **Smurf 攻击**（向广播地址 ping，伪造源地址）、**ICMP
    重定向劫持**（关闭：`net.ipv4.conf.all.accept_redirects=0`）、**ping
    of death**（超大包，现已修复）；
  - 防火墙应**有选择**地放行：类型 3（尤其代码 4）、11、12 通常不应拦截；对 Echo Request 可限速。

<!-- end list -->

``` bash
sudo iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/s -j ACCEPT
sudo iptables -A INPUT -p icmp --icmp-type destination-unreachable -j ACCEPT
sudo iptables -A INPUT -p icmp --icmp-type time-exceeded -j ACCEPT
```

## ICMPv6

ICMPv6 比 ICMPv4 更重要：除了错误报告和 ping6，还承载**邻居发现**（邻居请求/通告，取代
ARP）、**路由器通告**（SLAAC）、**Packet Too
Big**（PMTUD）和组播监听发现（MLD）。过滤 ICMPv6 会直接导致 IPv6
无法正常工作。

## 常见问题

1.  **ping 通域名但无法访问网站**：ICMP 可达不代表 TCP/443 可达，改用 `nc -zv host 443` 或
    `curl -v`；
2.  **ping 不通但网站正常**：目标屏蔽了 ICMP；
3.  **traceroute 在某跳之后全是 `* * *`**：中间设备过滤了回应，改用 `-T -p 443` 或 `-I` 方式；
4.  **时延忽高忽低**：看 mtr 的 StDev 与 Wrst，可能是链路拥塞或无线干扰。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)
  - 下一篇：[路由表与最长前缀匹配](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)
  - [IPv4
    报头](https://junxnone.github.io/xwiki/#/0586_Network_IPv4_Header)
  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)

## Reference

  - [RFC 792 - Internet Control Message
    Protocol](https://www.rfc-editor.org/rfc/rfc792)
  - [RFC 4443 - ICMPv6](https://www.rfc-editor.org/rfc/rfc4443)
  - [RFC 1812 - Requirements for IP Version 4
    Routers](https://www.rfc-editor.org/rfc/rfc1812)
