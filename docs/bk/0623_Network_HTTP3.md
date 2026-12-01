-----

| Title     | Network HTTP3                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:05Z`                               |
| Updated @ | `2026-12-01T14:19:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/623) |

-----

# HTTP/3

HTTP/3（RFC 9114，2022）把 HTTP 语义运行在
**[QUIC](https://junxnone.github.io/xwiki/#/0582_Network_QUIC)**（基于
UDP）之上，而不是 TCP。它保留了
[HTTP/2](https://junxnone.github.io/xwiki/#/0622_Network_HTTP2)
的多路复用思想，但彻底消除了 TCP 层的队头阻塞，并减少了连接建立时延。

## 三代 HTTP 的传输栈

``` mermaid
flowchart LR
    subgraph H1[HTTP/1.1]
      A1[HTTP 文本] --> A2[TLS] --> A3[TCP]
    end
    subgraph H2[HTTP/2]
      B1[HTTP 二进制帧 多路复用] --> B2[TLS] --> B3[TCP]
    end
    subgraph H3[HTTP/3]
      C1[HTTP 帧] --> C2[QUIC：流 + TLS 1.3 + 拥塞控制] --> C3[UDP]
    end
```

图中：HTTP/1.1 和 HTTP/2 都叠在 TLS 和 TCP 上；HTTP/3 的 QUIC 把传输、加密和多路复用合在一层，下层只用
UDP 承载。

## 相对 HTTP/2 的改进

| 问题     | HTTP/2（TCP）             | HTTP/3（QUIC）             |
| ------ | ----------------------- | ------------------------ |
| 队头阻塞   | TCP 丢一个包，**所有流**停下等重传   | 每个流独立，丢包只影响**所在的流**      |
| 连接建立   | TCP 3 次握手 + TLS，1–3 RTT | **1 RTT**，重连可 **0-RTT**  |
| 连接迁移   | 切换网络（Wi-Fi→4G）必须重建      | 用 Connection ID，**连接保持** |
| 中间设备干扰 | NAT/防火墙常"理解"并修改 TCP     | 头部加密，难以干预，易于演进           |
| 头部压缩   | HPACK（依赖有序）             | **QPACK**（适应流乱序到达）       |
| 拥塞控制升级 | 改内核                     | 用户态库，更新方便                |

表中三列：问题、HTTP/2、HTTP/3。

## QPACK

HPACK 假设帧按序到达，在 QUIC 里各流可乱序，用 HPACK 会引入新的队头阻塞。**QPACK**
使用**独立的单向流**传输动态表的更新，请求在引用尚未到达的表项时可以选择阻塞或不引用，从而在压缩率与阻塞之间可调。

## 如何发现与升级到 HTTP/3

浏览器通常先用 HTTP/2 访问，服务器通过 **`Alt-Svc`** 响应头告知"我也支持 HTTP/3"，浏览器之后（或并行）改用
QUIC：

``` http
HTTP/2 200
alt-svc: h3=":443"; ma=86400
```

新规范还有 DNS 的 **HTTPS / SVCB 记录**，允许在解析阶段就告知支持的协议（`alpn=h3,h2`），从第一次请求就能用
HTTP/3：

``` bash
curl -sI https://cloudflare.com | grep -i alt-svc
dig +short HTTPS cloudflare.com                # 看 alpn=h3,h2 与 ipv4hint
curl --http3 -I https://cloudflare.com          # 需要支持 HTTP/3 的 curl
curl --http3-only -v https://cloudflare.com
```

Chrome 的 Protocol 列显示 `h3`。若 UDP 443 被封，浏览器会**自动回退**到 HTTP/2，用户无感知。

## 服务端部署

``` nginx
server {
    listen 443 quic reuseport;             # UDP 443，QUIC
    listen 443 ssl;                        # TCP 443，HTTP/1.1 & 2
    http3 on;
    ssl_protocols TLSv1.3;
    add_header Alt-Svc 'h3=":443"; ma=86400';
}
```

  - 防火墙 / 安全组需**放行 UDP 443**；
  - 负载均衡要支持 QUIC（按 Connection ID 路由，避免连接迁移后落到别的后端）；
  - 常见实现：nginx、Caddy、Envoy、HAProxy、Cloudflare、各大 CDN。

## 实际效果与代价

  - 在**高延迟、丢包较多、移动**网络中提升明显（首屏和尾部延迟）；
  - 在低延迟、稳定网络（数据中心内部）收益较小；
  - **CPU 开销更高**：UDP 缺少 TCP 的内核优化（TSO、校验和卸载），用户态实现需要更多拷贝；可借助 UDP GSO /
    GRO 缓解；
  - 流量可能被某些企业网络**限速或阻断** UDP 443；
  - 抓包看到的是加密的 UDP，排错需要 qlog / 密钥日志。

## 观察与调试

``` bash
sudo tcpdump -ni any 'udp port 443' -c 5               # 看到的是加密 QUIC 包
export SSLKEYLOGFILE=$HOME/sslkeys.log                 # 浏览器 / curl 导出密钥，Wireshark 解密
# Chrome：chrome://net-export/ 记录；chrome://flags/#enable-quic
# 服务端：qlog（JSON）+ qvis 可视化
```

## 常见问题

1.  **站点启用了 HTTP/3，但用户没有使用**：缺少 `Alt-Svc`、UDP 被拦、首次访问总走 HTTP/2，直到收到
    Alt-Svc；
2.  **只在部分网络慢**：QUIC 与某些 QoS 策略不友好（UDP 被降级）；
3.  **0-RTT 的重放风险**：只对幂等（GET）请求启用；
4.  **与代理的关系**：普通 HTTP 代理（CONNECT）只能转发 TCP，HTTP/3 需要 CONNECT-UDP /
    MASQUE 或直接 UDP；因此企业代理后通常自动退回 HTTP/2。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP/2](https://junxnone.github.io/xwiki/#/0622_Network_HTTP2)
  - [QUIC 协议](https://junxnone.github.io/xwiki/#/0582_Network_QUIC)
  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)

## Reference

  - [RFC 9114 - HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
  - [RFC 9204 - QPACK](https://www.rfc-editor.org/rfc/rfc9204)
  - [RFC 9460 - SVCB and HTTPS Resource
    Records](https://www.rfc-editor.org/rfc/rfc9460)
  - [curl - HTTP/3](https://curl.se/docs/http3.html)
