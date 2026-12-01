-----

| Title     | Network IPv4 Header                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:16Z`                               |
| Updated @ | `2026-12-01T13:02:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/586) |

-----

# IPv4 报头

IP 层负责把数据报**从源主机经过多跳路由送到目的主机**，提供无连接、尽力而为的服务（不保证到达、顺序和不重复）。理解 IPv4
报头，就能读懂抓包里的 TTL、分片、协议号等字段。

## 报头结构

``` text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-------+-------+---------------+-------------------------------+
|版本(4)|IHL(4) | DSCP(6)+ECN(2)|        总长度 (16)            |
+-------+-------+---------------+-----+-------------------------+
|        标识 Identification    |标志 |   片偏移 Fragment Offset |
+---------------+---------------+-----+-------------------------+
|   TTL (8)     |  协议 (8)     |        头部校验和 (16)          |
+---------------+---------------+---------------------------------+
|                     源 IP 地址 (32)                             |
+-----------------------------------------------------------------+
|                     目的 IP 地址 (32)                           |
+-----------------------------------------------------------------+
|                     选项 Options（可选）                        |
+-----------------------------------------------------------------+
```

图中：固定部分 20 字节，每行 32 位；IHL 是头部长度（单位 4 字节，最小 5，即 20
字节）。选项很少使用，因为会让路由器走慢速路径。

## 字段详解

| 字段         | 长度      | 作用                                                         |
| ---------- | ------- | ---------------------------------------------------------- |
| 版本         | 4 位     | 固定为 4                                                      |
| IHL        | 4 位     | 头部长度，单位 4 字节，范围 5–15                                       |
| DSCP / ECN | 6 + 2 位 | 服务质量标记（优先级）与显式拥塞通告                                         |
| 总长度        | 16 位    | 头部加数据的总字节数，最大 65535                                        |
| 标识         | 16 位    | 同一原始数据报的所有分片使用相同标识，用于重组                                    |
| 标志         | 3 位     | 保留位、DF（不要分片）、MF（还有更多分片）                                    |
| 片偏移        | 13 位    | 本分片数据在原数据报中的位置，单位 8 字节                                     |
| TTL        | 8 位     | 生存时间：每经过一个路由器减 1，为 0 时丢弃并回 ICMP 超时                         |
| 协议         | 8 位     | 上层协议：1 = ICMP，6 = TCP，17 = UDP，47 = GRE，50 = ESP，89 = OSPF |
| 头部校验和      | 16 位    | 只校验头部；每个路由器因 TTL 变化都要重新计算                                  |
| 源 / 目的地址   | 各 32 位  | 发送方和接收方 IP                                                 |

表中三列：字段、长度、作用。

## 重点字段解读

### TTL 的作用与 traceroute

TTL 防止路由环路造成数据报永远转圈。初始值因系统而异（Linux 默认 64，Windows 128，网络设备常用
255），所以从抓包看到收到包的 TTL，能**估算对端经过了多少跳**：Linux 对端 TTL 为
56，约经过 $64-56=8$ 跳。`traceroute` 就是依次发送 TTL=1,2,3… 的包，利用每一跳返回的 ICMP
超时消息发现路径，见
[ICMP](https://junxnone.github.io/xwiki/#/0589_Network_ICMP)。

``` bash
sysctl net.ipv4.ip_default_ttl           # 本机发出包的默认 TTL
ping -c1 -t 5 10.0.0.5                   # 指定 TTL（Linux 的 ping -t）
```

### DSCP：服务质量

DSCP 取值如 EF（46）表示加速转发，常用于语音；AF 系列用于分级丢弃。路由器按 DSCP 把包放入不同队列。

``` bash
ping -Q 0xb8 10.0.0.5                    # 发出 DSCP=46 的包
sudo iptables -t mangle -A OUTPUT -p udp --dport 5004 -j DSCP --set-dscp 46
```

注意：跨运营商时 DSCP 常被重写或清零。

### DF 位与路径 MTU 发现

DF=1 表示不允许路由器分片，包超过下一跳 MTU 时被丢弃并回 ICMP"需要分片但 DF 已置位"（类型 3 代码 4）。TCP 通常设置
DF，借此实现路径 MTU 发现（PMTUD）。若 ICMP 被防火墙拦截，就会出现"大包卡住"的 PMTU 黑洞，见
[分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)。

### 头部校验和

16 位反码求和，只覆盖头部。TTL 每跳变化，路由器需要增量更新校验和。数据完整性由 TCP/UDP 的校验和负责。

## 用 tcpdump 对照报头

``` bash
sudo tcpdump -ni eth0 -vv icmp -c 2
```

``` text
IP (tos 0x0, ttl 64, id 54321, offset 0, flags [DF], proto ICMP (1), length 84)
    10.0.0.2 > 10.0.0.5: ICMP echo request, id 1, seq 1, length 64
```

读法：`tos 0x0` 是 DSCP/ECN；`ttl 64` 是 TTL；`id` 是标识；`offset 0, flags [DF]`
是分片信息；`proto ICMP (1)` 是协议号；`length 84` 是总长度（20 字节 IP 头 + 64 字节
ICMP）。

## 地址类别回顾

| 地址                        | 含义                          |
| ------------------------- | --------------------------- |
| 0.0.0.0/8                 | "本网络"，如 DHCP 请求的源地址 0.0.0.0 |
| 127.0.0.0/8               | 回环                          |
| 10/8、172.16/12、192.168/16 | 私有地址                        |
| 169.254.0.0/16            | 链路本地（DHCP 失败时自动分配）          |
| 224.0.0.0/4               | 组播                          |
| 255.255.255.255           | 受限广播                        |

表中两列：地址段、含义。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 下一篇：[IPv6
    报头与扩展头](https://junxnone.github.io/xwiki/#/0587_Network_IPv6_Header)
  - [TCP
    报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header)
  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [RFC 791 - Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
  - [RFC 2474 - Differentiated Services
    Field](https://www.rfc-editor.org/rfc/rfc2474)
  - [RFC 1191 - Path MTU
    Discovery](https://www.rfc-editor.org/rfc/rfc1191)
