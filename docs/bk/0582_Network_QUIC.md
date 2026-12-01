-----

| Title     | Network QUIC                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:37:38Z`                               |
| Updated @ | `2026-12-01T12:37:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/582) |

-----

# QUIC 协议

QUIC 是基于 **UDP** 的现代传输协议，集成了 TLS 1.3、多路复用和拥塞控制，是 **HTTP/3** 的底层。它解决了 TCP
难以演进、队头阻塞、握手慢的问题。

## 为什么需要 QUIC

TCP 的痛点：

  - **握手慢**：TCP 三次握手加 TLS 握手，建立连接要 2–3 个 RTT（见
    [握手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)）；
  - **队头阻塞**：HTTP/2 在一条 TCP 连接上多路复用，一个包丢失会阻塞**所有**流，因为 TCP 只提供单一有序字节流；
  - **难以升级**：TCP 实现在操作系统内核，中间设备（NAT、防火墙）又会"理解"并干预 TCP，新特性很难部署；
  - **连接绑定四元组**：手机从 Wi-Fi 切到蜂窝网络，IP 变化，TCP 连接必然断开。

QUIC 把传输逻辑放到**用户态、UDP 之上**，头部和载荷基本全部加密，中间设备看不到也改不了，从而能快速迭代。

## 协议栈对比

``` mermaid
flowchart TB
    subgraph H2[HTTP/2 over TCP]
      A1[HTTP/2] --> A2[TLS 1.2/1.3] --> A3[TCP] --> A4[IP]
    end
    subgraph H3[HTTP/3 over QUIC]
      B1[HTTP/3] --> B2[QUIC：流 可靠性 拥塞控制 TLS 1.3] --> B3[UDP] --> B4[IP]
    end
```

图中：左边是传统栈，TLS 与 TCP 是两个独立层；右边 QUIC 把可靠传输、流、拥塞控制和 TLS 1.3 合并在一层，下面只用 UDP
承载。

## 核心特性

| 特性           | 说明                                              |
| ------------ | ----------------------------------------------- |
| **1-RTT 握手** | 传输握手与 TLS 1.3 握手合并，首次连接 1 个 RTT 即可发应用数据         |
| **0-RTT**    | 重连时用之前保存的会话票据，在第一个包里就带上应用数据；有**重放攻击**风险，只适合幂等请求 |
| **独立的流**     | 一个连接内多条流，各自有序；某条流丢包只阻塞该流，不影响其他流                 |
| **连接 ID**    | 用 Connection ID 而不是四元组标识连接，IP 或端口变化时连接可迁移（连接迁移） |
| **强制加密**     | 绝大多数头部与全部载荷加密，只有极少数字段明文                         |
| **每包独立序号**   | 包号单调递增、**重传使用新包号**，RTT 测量没有歧义，不像 TCP 要处理重传二义性   |
| **可插拔拥塞控制**  | 用户态实现，可使用 Cubic、BBR 等，升级无需改内核                   |

表中两列：特性、说明。

## 建立连接

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: Initial：ClientHello（含 Connection ID）
    S->>C: Initial：ServerHello + Handshake：证书与完成
    C->>S: Handshake：Finished，随后即可发 1-RTT 应用数据
    Note over C,S: 共 1 个 RTT；有票据时可在第一个飞行里 0-RTT 发数据
```

图中：QUIC 的加密握手直接承载在 QUIC 包里；客户端在收到服务端第一组响应后就能开始发送应用数据，比 TCP+TLS 少 1–2 个
RTT。

## 可靠性与拥塞控制

QUIC 保留了 TCP 的思想：确认（ACK 帧可携带多个区间，类似 SACK）、丢包检测（基于包号与时间，类似
RACK）、拥塞控制。区别在于：

  - 流控制分**连接级**与**流级**两层窗口；
  - ACK 带有接收方延迟时间，发送方可精确扣除，RTT 估计更准；
  - 防放大：服务端在验证客户端地址前，响应的字节数不超过收到的 3 倍。

## 在 Linux 上使用与观察

``` bash
curl --http3 -I https://cloudflare.com        # 需要支持 HTTP/3 的 curl 构建
curl -sI https://example.com | grep -i alt-svc # 服务端通过 Alt-Svc: h3=":443" 声明支持 HTTP/3
sudo tcpdump -ni any 'udp port 443' -c 5      # QUIC 默认使用 UDP 443，看到的内容是加密的
```

Chrome 可在 `chrome://net-export` 记录并分析；要解密 QUIC 需要导出 TLS
密钥（`SSLKEYLOGFILE`）再用 Wireshark 加载。

## 部署注意

  - 企业防火墙常**只放行 TCP 443**，直接封锁 UDP 443；浏览器会自动回退到 HTTP/2；
  - UDP 的 NAT 映射超时较短，QUIC 用 PING 帧保活；
  - 内核态硬件卸载（TSO、校验和）对 UDP 支持不如 TCP，CPU 开销可能更高，可用 UDP
    GSO（`UDP_SEGMENT`）缓解；
  - 服务端实现：nginx（官方 QUIC 支持）、Caddy、HAProxy、quiche、msquic、ngtcp2 等。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
  - 下一篇：[SCTP](https://junxnone.github.io/xwiki/#/0583_Network_SCTP)
  - [代理中的 QUIC
    传输](https://junxnone.github.io/linux/#/0159_Tools_Networks_Proxy_Transport_QUIC)

## Reference

  - [RFC 9000 - QUIC: A UDP-Based Multiplexed and Secure
    Transport](https://www.rfc-editor.org/rfc/rfc9000)
  - [RFC 9001 - Using TLS to Secure
    QUIC](https://www.rfc-editor.org/rfc/rfc9001)
  - [RFC 9002 - QUIC Loss Detection and Congestion
    Control](https://www.rfc-editor.org/rfc/rfc9002)
  - [RFC 9114 - HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
