-----

| Title     | Network Socket UDP Example                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:54:55Z`                               |
| Updated @ | `2026-12-01T14:54:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/680) |

-----

# UDP 收发示例

UDP 编程比 TCP 简单：**没有连接、没有 listen / accept**，每次 `sendto`
发一个独立的**数据报**，`recvfrom`
收一个完整的数据报并得到发送方地址。同时它**不保证到达、顺序、不重复**，这些要由应用自己处理。协议基础见
[UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)，对比 TCP 见
[TCP
客户端与服务端示例](https://junxnone.github.io/xwiki/#/0679_Network_Socket_TCP_Example)。

## 与 TCP 编程的差异

| 方面           | TCP                             | UDP                                 |
| ------------ | ------------------------------- | ----------------------------------- |
| socket 类型    | `SOCK_STREAM`                   | `SOCK_DGRAM`                        |
| 建立连接         | `connect` / `listen` / `accept` | **无**                               |
| 收发           | `send` / `recv`（字节流）            | `sendto` / `recvfrom`（**数据报，保留边界**） |
| 对端地址         | 连接绑定                            | **每个数据报都带源地址**                      |
| 可靠性          | 内核保证                            | **无**，应用自己做确认 / 重传                  |
| 一个服务端 socket | 每客户端一个新 socket                  | **一个 socket 服务所有客户端**               |
| 大小           | 任意（流）                           | 单个数据报 ≤ 65507 字节，实际应 ≤ MTU          |

表中三列：方面、TCP、UDP。

## Python 示例

``` python
# udp_server.py
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.bind(("0.0.0.0", 9001))
print("UDP server on 9001")
while True:
    data, addr = s.recvfrom(2048)                 # 一次得到一个完整数据报，addr = (ip, port)
    print(f"{addr}: {data!r}")
    s.sendto(b"ack:" + data, addr)                # 回复给发送方
```

``` python
# udp_client.py：带超时与重试（UDP 丢包要自己处理）
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.settimeout(1.0)
msg = b"hello"
for attempt in range(1, 4):
    s.sendto(msg, ("127.0.0.1", 9001))
    try:
        data, addr = s.recvfrom(2048)
        print("reply:", data, "from", addr)
        break
    except socket.timeout:
        print(f"timeout, retry {attempt}")
else:
    print("no response")
```

要点：

  - `recvfrom` 缓冲区**小于**数据报时，多出的部分会被**直接丢弃**（不会留到下次读）；
  - 校验回复的**来源地址**，避免被伪造响应；
  - `connect()` 在 UDP 上只是**记录默认对端并过滤其他来源**，不发包，之后可用 `send` /
    `recv`，同时能收到 ICMP 不可达导致的错误（`ConnectionRefusedError`）。

## C 示例

``` c
// udp_server.c
int s = socket(AF_INET, SOCK_DGRAM, 0);
struct sockaddr_in a = {.sin_family = AF_INET, .sin_addr.s_addr = htonl(INADDR_ANY), .sin_port = htons(9001)};
bind(s, (struct sockaddr *)&a, sizeof a);
for (;;) {
    char buf[2048]; struct sockaddr_in cli; socklen_t len = sizeof cli;
    ssize_t n = recvfrom(s, buf, sizeof buf, 0, (struct sockaddr *)&cli, &len);
    if (n < 0) { perror("recvfrom"); continue; }
    sendto(s, buf, n, 0, (struct sockaddr *)&cli, len);              // 回显
}
```

高吞吐时用 **`recvmmsg` / `sendmmsg`** 一次系统调用收发多个数据报，减少系统调用开销。

## Go 示例

``` go
// server
pc, _ := net.ListenPacket("udp", ":9001")
defer pc.Close()
buf := make([]byte, 2048)
for {
    n, addr, err := pc.ReadFrom(buf)
    if err != nil { continue }
    pc.WriteTo(buf[:n], addr)
}
// client
conn, _ := net.Dial("udp", "127.0.0.1:9001")
conn.SetDeadline(time.Now().Add(time.Second))
conn.Write([]byte("hello"))
n, _ := conn.Read(buf)
```

## 广播与组播

``` python
# 广播发送（需要开启 SO_BROADCAST）
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)
s.sendto(b"who is there?", ("255.255.255.255", 9002))

# 组播接收（加入组 239.1.1.1）
import struct
r = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
r.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
r.bind(("", 9003))
mreq = struct.pack("4s4s", socket.inet_aton("239.1.1.1"), socket.inet_aton("0.0.0.0"))
r.setsockopt(socket.IPPROTO_IP, socket.IP_ADD_MEMBERSHIP, mreq)
data, addr = r.recvfrom(1500)
```

详见 [广播 组播
单播](https://junxnone.github.io/xwiki/#/0616_Network_Cast_Types) 和
[组播与
IGMP](https://junxnone.github.io/xwiki/#/0585_Network_Multicast_IGMP)。

## 在 UDP 上自己实现可靠性

最小的"停等"协议：每个请求带序号，等待带相同序号的确认，超时重发：

``` python
import socket, struct, itertools
seq = itertools.count(1)

def request(sock, addr, payload, retries=3, timeout=0.5):
    n = next(seq)
    pkt = struct.pack("!I", n) + payload                       # 4 字节序号（网络字节序）
    sock.settimeout(timeout)
    for _ in range(retries):
        sock.sendto(pkt, addr)
        try:
            data, src = sock.recvfrom(2048)
            if src == addr and struct.unpack("!I", data[:4])[0] == n:     # 校验来源与序号，丢弃过期 / 重复 / 伪造的响应
                return data[4:]
        except socket.timeout:
            continue
    raise TimeoutError
```

更完整的需求（窗口、乱序、拥塞控制）见 [可靠 UDP 与
KCP](https://junxnone.github.io/xwiki/#/0584_Network_ReliableUDP_KCP)、[QUIC
协议](https://junxnone.github.io/xwiki/#/0582_Network_QUIC)，并参考
[字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)
设计报文格式。

## 缓冲、丢包与观察

``` bash
ss -ulnp | grep 9001                                  # UDP 监听，Recv-Q 累积表示应用读得慢
nstat -az UdpInDatagrams UdpOutDatagrams UdpRcvbufErrors UdpInErrors UdpNoPorts    # 缓冲溢出、无监听端口
sudo sysctl -w net.core.rmem_max=26214400              # 增大接收缓冲上限，并在应用中 setsockopt(SO_RCVBUF)
echo hello | nc -u 127.0.0.1 9001                      # 用 nc -u 作为客户端
sudo tcpdump -ni lo udp port 9001 -X                   # 抓包看数据报
```

`UdpRcvbufErrors` 增长表示**接收缓冲溢出丢包**：应用读得慢或缓冲太小，见
[缓冲区与窗口大小](https://junxnone.github.io/xwiki/#/0672_Network_Buffers)。

## 注意事项

1.  **报文大小**：控制在 MTU 以下（约 1200–1472 字节），避免 IP 分片，见
    [分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)；
2.  **乱序与重复**：应用要能容忍或用序号处理；
3.  **没有流控**：发送方过快会淹没接收方或网络，要自己限速；
4.  **NAT 超时**：UDP 映射空闲约 30 秒就失效，需要保活包，见 [NAT
    穿透](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)；
5.  **放大攻击**：公开的 UDP 服务不要对小请求返回大响应，且验证来源；
6.  **安全**：UDP 易伪造源地址，重要场景用 DTLS / QUIC；
7.  **选择**：只有在需要低延迟、一问一答、广播 / 组播、或自建传输协议时才选 UDP，否则用 TCP。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [TCP
    客户端与服务端示例](https://junxnone.github.io/xwiki/#/0679_Network_Socket_TCP_Example)
  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
  - [字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)

## Reference

  - [udp(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/udp.7.html)
  - [RFC 8085 - UDP Usage
    Guidelines](https://www.rfc-editor.org/rfc/rfc8085)
  - [Beej's Guide - Datagram
    Sockets](https://beej.us/guide/bgnet/html/#datagram)
