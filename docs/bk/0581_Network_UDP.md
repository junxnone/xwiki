-----

| Title     | Network UDP                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:37:34Z`                               |
| Updated @ | `2026-12-01T12:37:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/581) |

-----

# UDP 协议

UDP（User Datagram Protocol）是传输层最简单的协议：**无连接、不可靠、保留消息边界**。它只在 IP
之上加了端口和校验和，其余（重传、排序、拥塞控制）都留给应用。

## 报文头

``` text
 0      7 8     15 16    23 24    31
+--------+--------+--------+--------+
|   源端口 (16)   |  目的端口 (16)  |
+--------+--------+--------+--------+
|   长度 (16)     |  校验和 (16)    |
+--------+--------+--------+--------+
|             数据 ...              |
```

图中：头部固定 8 字节，共四个字段；"长度"是头部加数据的总字节数，校验和覆盖头部、数据和伪头部（IPv4 中可为 0 表示不校验，IPv6
中必须计算）。

与 [TCP 报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header)
对比，UDP 没有序号、确认号、窗口和标志位，所以没有握手，也没有连接状态。

## 与 TCP 的区别

| 特性      | UDP                                | TCP      |
| ------- | ---------------------------------- | -------- |
| 连接      | 无，直接发送                             | 需要三次握手   |
| 可靠性     | 不保证到达、不保证顺序、可能重复                   | 确认、重传、排序 |
| 消息边界    | **保留**：一次 `sendto` 对应一次 `recvfrom` | 字节流，无边界  |
| 流量/拥塞控制 | 无                                  | 有        |
| 头部开销    | 8 字节                               | 至少 20 字节 |
| 支持多播/广播 | 支持                                 | 不支持      |

表中三列：特性、UDP、TCP。UDP
适合：**延迟敏感**（实时音视频、游戏）、**一问一答的小报文**（DNS、DHCP、NTP）、**需要多播/广播**，以及在其上自建可靠协议（QUIC、KCP）。

## 数据报大小与分片

一个 UDP 数据报的最大负载是 65507 字节（IPv4）。但超过路径 MTU 时 IP
层会分片，**任何一个分片丢失整个数据报就丢失**，且分片常被防火墙丢弃。经验值：

$$ \\text{payload}\_{\\max} = \\text{MTU} - 20 - 8 $$

其中：MTU 是路径最大传输单元（以太网 1500）；20 是 IPv4 头；8 是 UDP 头。所以 1500 的 MTU 下应用负载不超过
1472 字节，经过隧道或 IPv6 时更保守（如 1200 字节，QUIC 就据此设计）。

## 编程模型

``` python
# 服务端
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.bind(("0.0.0.0", 9999))
while True:
    data, addr = s.recvfrom(2048)       # 一次得到一个完整数据报和发送方地址
    s.sendto(b"echo:" + data, addr)

# 客户端
c = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
c.settimeout(1.0)
c.sendto(b"hello", ("127.0.0.1", 9999))
print(c.recvfrom(2048))
```

要点：没有 `listen/accept`；`recvfrom`
的缓冲区小于数据报时多出的部分**直接被丢弃**；客户端要自己做超时与重试；`connect()`
对 UDP 只是记录默认对端并过滤别的来源，不发送任何包。

## 在 Linux 上观察

``` bash
nc -u -l 9999                          # 监听 UDP
echo hi | nc -u 127.0.0.1 9999         # 发送
ss -uanp                               # UDP 套接字与进程
nstat -az UdpInDatagrams UdpInErrors UdpRcvbufErrors UdpSndbufErrors UdpNoPorts
sudo tcpdump -ni any udp port 9999
```

`UdpRcvbufErrors` 增长说明**接收缓冲溢出丢包**：应用读得太慢或缓冲区太小，可用 `sysctl -w
net.core.rmem_max=...` 并在应用中 `SO_RCVBUF` 调大；`UdpNoPorts`
表示发往无人监听的端口（对端会回 ICMP 端口不可达）。

## 常见问题

1.  **丢包没有任何报错**：UDP 本身不报告丢失，只能由应用层确认；
2.  **本机发得出去、对方收不到**：多半是防火墙 / NAT；UDP 的 NAT 映射空闲超时很短（常 30 秒左右），需要定期发保活包；
3.  **大数据报偶发丢失**：分片所致，降低负载到 MTU 内；
4.  **放大攻击**：开放的 UDP 服务（DNS、NTP、memcached）可能被伪造源地址用作反射放大，应限制来源或关闭递归。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - [TCP
    报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header)
  - 下一篇：[QUIC 协议](https://junxnone.github.io/xwiki/#/0582_Network_QUIC)
  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)

## Reference

  - [RFC 768 - User Datagram
    Protocol](https://www.rfc-editor.org/rfc/rfc768)
  - [RFC 8085 - UDP Usage
    Guidelines](https://www.rfc-editor.org/rfc/rfc8085)
