-----

| Title     | Network Sticky Packet                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:01Z`                               |
| Updated @ | `2026-12-01T14:55:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/682) |

-----

# 粘包与拆包

**粘包 / 拆包**是 TCP 编程里最常见的"坑"：发送方分别发了两条消息，接收方一次 `recv`
却读到了**两条粘在一起**（粘包）；或者一条消息被分成**多次**才读完（拆包
/ 半包）。其实这不是 TCP 的缺陷，而是对 TCP 的**误解**——TCP
是**无边界的字节流**，从来没有承诺"发几次读几次"。分帧方案见
[字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)。

## 现象

``` text
发送方：send("Hello") ; send("World")
接收方可能读到：
  1) "Hello"       "World"           ← 恰好对应（偶然）
  2) "HelloWorld"                    ← 粘包：两条合成一次读到
  3) "Hel"  "loWorld"                ← 拆包：一条被切成两次，且第二次还粘了下一条
  4) "HelloWo"  "rld"
```

``` mermaid
flowchart LR
    A["应用写入<br/>msg1 | msg2 | msg3"] --> B["发送缓冲<br/>按流存放"]
    B --> C["TCP 按 MSS / 窗口 / Nagle 切分成段"]
    C --> D["网络"]
    D --> E["接收缓冲<br/>字节连续排列"]
    E --> F["应用 recv：读多少由缓冲区大小与到达情况决定"]
```

图中：应用写入的"消息"进入发送缓冲后就只是一串字节；TCP 按 MSS、拥塞窗口、Nagle
算法等**重新切分**成报文段；接收端把到达的字节按顺序拼成连续的流，应用每次
`recv` 读到多少取决于缓冲区大小和到达时机，**与发送时的消息边界无关**。

## 原因

| 原因               | 说明                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------- |
| **TCP 是字节流**     | 协议层面没有"消息"概念，只保证字节**按序、不丢、不重**                                                        |
| **Nagle 算法**     | 小包会被合并后再发送，见 [Nagle 与延迟确认](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle) |
| **MSS / MTU 切分** | 大消息被切成多个段（拆包）                                                                         |
| **接收缓冲与读取时机**    | 应用来不及读，多条消息在缓冲中累积（粘包）                                                                 |
| **`recv` 缓冲区大小** | 缓冲小于消息 → 拆；大于消息 → 可能含多条                                                               |
| **拥塞 / 重传 / 合并** | 到达节奏变化，改变一次读到的内容                                                                      |

表中两列：原因、说明。**在本机回环、低负载时往往恰好一一对应，上线后在真实网络与高负载下才出现问题**，所以测试时容易漏掉。

## 解决方案：在应用层分帧

核心原则：**永远不要假设一次 `recv` 对应一条消息**。协议里必须有**可判断消息边界**的信息：

1.  **长度前缀**（最常用）：`[4 字节长度][内容]`，先读够固定的头，再读指定长度；
2.  **分隔符**：以 `\n`、`\r\n`、`\0` 等结尾，读到分隔符才算一条（配合转义，内容中不能出现裸分隔符）；
3.  **定长消息**：每条固定 N 字节，不足补齐；
4.  **TLV / 自描述格式**；
5.  **特殊起始标志 + 长度**（如魔数 0xCAFE）用于错位后重新同步；
6.  使用**成熟的协议 / 框架**（HTTP、gRPC、WebSocket、MQTT），它们已经定义好了分帧。

## 实现：带缓冲的帧解析

接收端需要一个**每连接的累积缓冲**，循环尝试从缓冲里切出完整帧：

``` python
import struct

class FrameDecoder:
    """长度前缀帧解码器：[4 字节大端长度][payload]，同时处理粘包与半包"""
    HEADER = 4
    MAX = 1 << 20

    def __init__(self):
        self.buf = bytearray()

    def feed(self, data: bytes):
        self.buf.extend(data)
        frames = []
        while True:
            if len(self.buf) < self.HEADER:
                break                                              # 头都不够，等更多数据
            (length,) = struct.unpack("!I", self.buf[:self.HEADER])
            if length > self.MAX:
                raise ValueError("帧过大，拒绝")                      # 防御恶意长度
            if len(self.buf) < self.HEADER + length:
                break                                              # 半包：载荷未收齐
            frames.append(bytes(self.buf[self.HEADER:self.HEADER + length]))
            del self.buf[:self.HEADER + length]                   # 取走一帧，继续看缓冲里是否还有下一帧（粘包）
        return frames

# 使用
dec = FrameDecoder()
for chunk in [b"\x00\x00\x00\x05Hel", b"lo\x00\x00\x00\x05World"]:   # 模拟：拆 + 粘
    for f in dec.feed(chunk):
        print(f)                                                   # b'Hello'  b'World'
```

分隔符版本：

``` python
class LineDecoder:
    def __init__(self): self.buf = b""
    def feed(self, data):
        self.buf += data
        *lines, self.buf = self.buf.split(b"\n")                   # 最后一个元素可能是半行，保留到下次
        return lines
```

### C / 事件驱动里的写法

``` c
// per-connection：uint8_t rbuf[N]; size_t rlen;
n = recv(fd, rbuf + rlen, sizeof rbuf - rlen, 0);
if (n > 0) rlen += n;
for (;;) {
    if (rlen < 4) break;
    uint32_t len = ntohl(*(uint32_t *)rbuf);                       // 注意对齐，可用 memcpy
    if (len > MAX) { close_conn(); break; }
    if (rlen < 4 + len) break;                                     // 等更多数据
    handle_frame(rbuf + 4, len);
    memmove(rbuf, rbuf + 4 + len, rlen - 4 - len);                 // 或使用环形缓冲避免搬移
    rlen -= 4 + len;
}
```

发送端也要处理**部分写入**：`send` 返回值可能小于请求，非阻塞下还可能 `EAGAIN`，需要保存剩余数据等待可写事件，见
[Reactor 与
Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)。

## 各框架里的现成工具

| 框架                       | 工具                                                                                                            |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| Netty                    | `LengthFieldBasedFrameDecoder`、`LineBasedFrameDecoder`、`DelimiterBasedFrameDecoder`、`FixedLengthFrameDecoder` |
| Go                       | `bufio.Scanner`（自定义 `SplitFunc`）、`bufio.Reader.ReadBytes('\n')`、`io.ReadFull`、`encoding/binary`               |
| Python asyncio           | `StreamReader.readline()`、`readexactly(n)`、`readuntil(sep)`                                                   |
| Java NIO                 | `ByteBuffer` + 自己的状态机                                                                                         |
| libuv / Boost.Asio       | `async_read_until`、`async_read`（读满 N 字节）                                                                      |
| Protobuf / gRPC / Thrift | 自带长度前缀分帧                                                                                                      |

表中两列：框架、工具。

## 容易犯的错误

1.  **假设一次 `recv` = 一条消息**：最典型；
2.  **长度字段字节序处理不一致**：见
    [字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)；
3.  **不限制长度**：攻击者发送巨大长度让服务器分配海量内存；
4.  **只处理半包不处理粘包**：读到一次数据后只解析一条，丢掉缓冲里剩下的；
5.  **丢失同步后无法恢复**：一次出错后所有后续帧错位——使用魔数 / 校验，错位时断开连接而不是继续；
6.  **用 `sleep` 掩盖问题**：发送端每条消息后 `sleep` 能"避免"粘包，但并不可靠；
7.  **用 `TCP_NODELAY` 当解决方案**：它只改变发送合并行为，**不保证边界**；
8.  **UDP 误认为需要分帧**：UDP 保留数据报边界，不存在粘包，但可能丢失 / 乱序，见 [UDP
    收发示例](https://junxnone.github.io/xwiki/#/0680_Network_Socket_UDP_Example)。

## 测试方法

在测试里**故意制造拆包与粘包**，而不是只靠回环：

``` python
# 把一段合法数据任意切碎喂给解码器
import random
data = b"".join(struct.pack("!I", len(m)) + m for m in [b"a", b"hello", b"x" * 1000])
i = 0
while i < len(data):
    j = i + random.randint(1, 7)                 # 随机 1~7 字节一片
    frames += dec.feed(data[i:j]); i = j
# 以及：一次喂入全部数据；每次 1 字节
```

用 `tc netem` 或 `nc` / 慢速发送脚本模拟分片到达；Fuzz 测试覆盖异常长度、截断、乱序输入。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)
  - [TCP
    客户端与服务端示例](https://junxnone.github.io/xwiki/#/0679_Network_Socket_TCP_Example)
  - [TCP Nagle
    与延迟确认](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)

## Reference

  - [RFC 9293 - TCP（字节流语义）](https://www.rfc-editor.org/rfc/rfc9293)
  - [Netty - Frame
    decoders](https://netty.io/4.1/api/io/netty/handler/codec/package-summary.html)
  - [Beej's Guide - Handling partial send()s / Son of Data
    Encapsulation](https://beej.us/guide/bgnet/html/#sonofdataencap)
