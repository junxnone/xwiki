-----

| Title     | Network Byte Order Framing                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:54:58Z`                               |
| Updated @ | `2026-12-01T14:54:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/681) |

-----

# 字节序与协议封包

网络通信中，两端的 CPU 可能用不同的**字节序**，数据在 TCP
里还是一条**无边界的字节流**。要让两端正确理解对方，必须约定：**多字节整数怎么编码（字节序）**、**消息怎么切分（封包
/ 分帧）**、**字段怎么布局**。边界问题的详细处理见
[粘包与拆包](https://junxnone.github.io/xwiki/#/0682_Network_Sticky_Packet)，序列化格式见
[序列化 JSON
Protobuf](https://junxnone.github.io/xwiki/#/0692_Network_Serialization)。

## 字节序（Endianness）

一个 32 位整数 `0x12345678` 在内存中占 4 字节，有两种排列：

| 字节序                   | 内存中依次存放（低地址 → 高地址）    | 使用者                                                    |
| --------------------- | --------------------- | ------------------------------------------------------ |
| **大端（Big-Endian）**    | `12 34 56 78`（高位字节在前） | **网络字节序**；TCP/IP 头部、多数网络协议、Java 虚拟机、早期 PowerPC / SPARC |
| **小端（Little-Endian）** | `78 56 34 12`（低位字节在前） | x86、x86-64、ARM（常见配置）、RISC-V                            |

表中三列：字节序、内存排列、使用者。**网络字节序固定为大端**，所以主机字节序（Host Order）与网络字节序之间需要转换。

``` mermaid
flowchart LR
    A["主机字节序<br/>(小端 x86)"] -- "htonl / htons" --> B["网络字节序（大端）<br/>在网线上传输"]
    B -- "ntohl / ntohs" --> C["对端主机字节序"]
```

图中：发送前把多字节整数从主机序转成网络序（`h→n`），接收后再转回主机序（`n→h`）；单字节数据（ASCII
字符串、字节数组）**没有字节序问题**。

### 转换函数

``` c
#include <arpa/inet.h>
uint16_t htons(uint16_t host16);   // host → network, short（端口号）
uint32_t htonl(uint32_t host32);   // host → network, long（IPv4 地址、长度字段）
uint16_t ntohs(uint16_t net16);
uint32_t ntohl(uint32_t net32);
// 64 位：htobe64 / be64toh（<endian.h>），或手工拆分
```

``` python
import struct, socket
struct.pack("!I", 0x12345678)      # b'\x12\x34\x56\x78'  "!" = 网络字节序（大端）
struct.pack("<I", 0x12345678)      # b'\x78\x56\x34\x12'  "<" = 小端
struct.pack(">H", 8080)            # 大端 16 位
socket.htons(8080)                 # 同 C
int.from_bytes(b"\x12\x34", "big") # 4660
(0x1234).to_bytes(2, "big")
```

``` go
import "encoding/binary"
binary.BigEndian.PutUint32(buf, 0x12345678)
n := binary.BigEndian.Uint32(buf)
```

判断本机字节序：`lscpu | grep "Byte Order"`，或 C 里 `union { uint16_t v; uint8_t
b[2]; } u = {0x0102}; // b[0]==1 大端, 2 小端`。

### 常见坑

  - **忘记转换端口号 / 长度**：绑定 `htons(80)`，写成 `80` 会绑到端口 20480；
  - **直接把结构体当网络报文发送**（`send(fd, &st, sizeof
    st, 0)`）：存在**字节序、对齐填充、类型大小不同**三重问题，两端编译器或平台不同就会解析错乱；
  - **浮点数**：IEEE 754 通常一致，但字节序仍需统一；
  - **位域**的排列顺序由编译器和平台决定，不可用于协议定义。

## 对齐与结构体填充

编译器会为了对齐在结构体里插入**填充字节**：

``` c
struct Bad { uint8_t a; uint32_t b; uint16_t c; };     // sizeof = 12（a 后填 3 字节，c 后填 2 字节）
struct __attribute__((packed)) Hdr { uint8_t a; uint32_t b; uint16_t c; };   // sizeof = 7，但访问未对齐字段在某些 CPU 上慢或出错
```

**正确做法**：在协议里**逐字段显式序列化**（`memcpy` 到缓冲区并转换字节序），不依赖结构体内存布局。

``` c
uint8_t buf[7]; uint32_t b_n = htonl(b); uint16_t c_n = htons(c);
buf[0] = a; memcpy(buf + 1, &b_n, 4); memcpy(buf + 5, &c_n, 2);
```

## 封包（Framing）：给字节流划边界

TCP 不保留消息边界，必须在应用层约定**如何分割消息**。常见方案：

| 方案                         | 格式                        | 优点              | 缺点 / 例子                                       |
| -------------------------- | ------------------------- | --------------- | --------------------------------------------- |
| **定长消息**                   | 每条固定 N 字节                 | 最简单             | 浪费空间 / 不灵活；某些二进制协议                            |
| **分隔符**                    | 消息以 `\n`、`\r\n`、`\0` 结尾   | 人类可读、易调试        | 内容不能含分隔符（需转义）；HTTP 头、SMTP、Redis RESP、行协议      |
| **长度前缀**                   | `[长度][内容]`，长度用固定宽度整数（网络序） | **通用、高效、二进制安全** | 需要处理半包；gRPC、MySQL、Kafka、Protobuf 帧、TLS Record |
| **TLV**（Type-Length-Value） | `[类型][长度][值]`             | 可扩展，字段可选        | 多一层解析；DHCP 选项、BGP、TLS 扩展、Protobuf 的 field     |
| **自定界（自描述）**               | JSON / XML 的括号配对          | 灵活              | 解析复杂，需要边读边判断结束                                |
| **块 / chunked**            | 每块带长度，0 长度结束              | 适合长度未知          | HTTP chunked                                  |

表中四列：方案、格式、优点、缺点 / 例子。**长度前缀**是自定义二进制协议的首选。

### 一个典型的自定义协议帧

``` text
 0       1       2       3       4              8        ... 
+-------+-------+-------+-------+---------------+---------+
| Magic (2B)    | Ver(1)| Type(1)|  Length (4B) | Payload |
+-------+-------+-------+-------+---------------+---------+
  0xCAFE          0x01    0x02     网络字节序      Length 字节
```

  - **Magic**（魔数）：快速识别协议、检测流错位；
  - **Version**：协议演进；
  - **Type**：消息类型；
  - **Length**：载荷长度（要设**上限**，防止恶意超大长度耗尽内存）；
  - 可选 **校验和 / CRC**、序号、请求 ID（用于匹配异步响应）。

## 读写帧的正确方式

读取必须处理**半包**（一次 `recv` 没收齐）和**粘包**（一次收到多帧）：

``` python
import struct, socket

def recv_exact(sock, n):
    """精确读取 n 字节，处理半包"""
    buf = bytearray()
    while len(buf) < n:
        chunk = sock.recv(n - len(buf))
        if not chunk:
            raise ConnectionError("对端关闭")
        buf.extend(chunk)
    return bytes(buf)

MAX_FRAME = 1 << 20                                          # 上限 1 MiB，防御恶意长度
def read_frame(sock):
    header = recv_exact(sock, 8)
    magic, ver, typ, length = struct.unpack("!HBBI", header)  # 网络字节序
    if magic != 0xCAFE or length > MAX_FRAME:
        raise ValueError("非法帧")
    return typ, recv_exact(sock, length)

def write_frame(sock, typ, payload: bytes):
    sock.sendall(struct.pack("!HBBI", 0xCAFE, 1, typ, len(payload)) + payload)
```

``` c
// 非阻塞 + 缓冲的状态机思路：
// 读到的数据先追加到 per-connection 缓冲；循环：
//   if (buf.len >= HDR) { len = ntohl(...); if (buf.len >= HDR + len) { 处理一帧; 从缓冲删除; continue; } }
//   break;   // 数据不足，等待下次可读事件
```

## 文本协议与二进制协议

| 维度        | 文本（HTTP/1.1、SMTP、Redis RESP） | 二进制（Protobuf、gRPC、MQTT、DNS） |
| --------- | ---------------------------- | --------------------------- |
| 可读性 / 调试  | 好（`nc`、`telnet` 可直接测试）       | 需要工具                        |
| 体积 / 解析速度 | 大 / 较慢                       | **小 / 快**                   |
| 可扩展       | 靠约定                          | 靠 TLV / schema              |
| 字节序问题     | 无（ASCII）                     | **必须约定**                    |

选择：对外开放、易调试优先文本；高性能、带宽敏感用二进制，并用 Schema 工具（Protobuf、FlatBuffers、Cap'n
Proto）而不是手写。

## 版本与兼容

  - 报文里放**版本号**；
  - 只**新增**可选字段，不改变已有字段的含义与大小；
  - 忽略未知的 TLV 类型（向前兼容）；
  - 预留字段设为 0 / 忽略；
  - 对长度、计数、嵌套深度做**上限检查**，所有来自网络的数据都不可信（缓冲区溢出、整数溢出、拒绝服务）。

## 抓包验证

``` bash
sudo tcpdump -ni lo 'tcp port 9000' -X -c 4                        # 十六进制 + ASCII，核对长度字段与字节序
# 例：长度 0x00000005 = 00 00 00 05（大端）；小端会看到 05 00 00 00
python3 -c "import struct;print(struct.pack('!I',5).hex())"          # 00000005
```

在 Wireshark 里可以用 **Lua 解析器** 或 **Protobuf / 自定义 dissector** 把自定义协议显示成字段。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [粘包与拆包](https://junxnone.github.io/xwiki/#/0682_Network_Sticky_Packet)
  - [序列化 JSON
    Protobuf](https://junxnone.github.io/xwiki/#/0692_Network_Serialization)
  - [TCP
    客户端与服务端示例](https://junxnone.github.io/xwiki/#/0679_Network_Socket_TCP_Example)

## Reference

  - [RFC 1700 / IANA - Network Byte
    Order](https://www.rfc-editor.org/rfc/rfc1700)
  - [byteorder(3) - Linux manual
    page](https://man7.org/linux/man-pages/man3/byteorder.3.html)
  - [Python struct - format
    characters](https://docs.python.org/3/library/struct.html#format-characters)
  - [Beej's Guide -
    Serialization](https://beej.us/guide/bgnet/html/#serialization)
