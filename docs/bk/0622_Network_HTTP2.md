-----

| Title     | Network HTTP2                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:01Z`                               |
| Updated @ | `2026-12-01T14:19:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/622) |

-----

# HTTP/2

HTTP/2（RFC 9113，源自 2015 年的 RFC 7540）保持 HTTP
的语义（方法、状态码、头部不变），但把底层传输改成**二进制、多路复用**的帧，解决了
[HTTP/1.1](https://junxnone.github.io/xwiki/#/0621_Network_HTTP1)
的应用层队头阻塞和连接数问题。

## 核心改进

| 特性    | HTTP/1.1          | HTTP/2                            |
| ----- | ----------------- | --------------------------------- |
| 格式    | 文本                | **二进制帧**                          |
| 并发    | 一连接一个请求（浏览器开 6 条） | **一个连接**上多路并发                     |
| 头部    | 每次完整重复发送          | **HPACK 压缩**，增量编码                 |
| 服务端推送 | 无                 | 有（Server Push，已被主流浏览器弃用）          |
| 优先级   | 无                 | 流依赖与权重（后改为 Extensible Priorities） |
| 流控制   | 仅 TCP             | 流级 + 连接级                          |
| 连接数   | 多                 | 通常每个源 1 条                         |

表中三列：特性、HTTP/1.1、HTTP/2。

## 帧、流与消息

``` mermaid
flowchart TB
    C[一条 TCP + TLS 连接] --> S1[流 1：GET /index.html]
    C --> S3[流 3：GET /style.css]
    C --> S5[流 5：GET /app.js]
    S1 --> F1["HEADERS 帧 / DATA 帧 ..."]
    S3 --> F3["HEADERS 帧 / DATA 帧 ..."]
    S5 --> F5["HEADERS 帧 / DATA 帧 ..."]
```

图中：一个连接里有多个**流**（每个流是一次请求—响应交换，编号客户端发起为奇数）；每个流的数据被拆成**帧**，不同流的帧可以在连接上**交错传输**，接收方按流
ID 重组。

主要帧类型：

| 帧                        | 作用                   |
| ------------------------ | -------------------- |
| HEADERS                  | 携带（压缩的）请求头 / 响应头     |
| DATA                     | 携带正文                 |
| SETTINGS                 | 连接参数（最大并发流、初始窗口、帧大小） |
| WINDOW\_UPDATE           | 流控窗口更新               |
| PING                     | 保活与测 RTT             |
| RST\_STREAM              | 终止某个流                |
| GOAWAY                   | 优雅关闭连接               |
| PRIORITY / PUSH\_PROMISE | 优先级 / 推送承诺           |

表中两列：帧、作用。

## 多路复用

浏览器对一个域名只需 **1 个连接**，所有请求并行。好处：

  - 避免多条 TCP 连接各自的握手、慢启动；
  - 不再需要域名分片、雪碧图等 HTTP/1.1 的优化；
  - 单连接更充分地"热身"拥塞窗口。

但 HTTP/2 仍运行在 TCP 上，**TCP 层队头阻塞**依然存在：一个包丢失会阻塞该连接上的**所有**流，因为 TCP
只提供单一有序字节流。丢包率较高的网络（移动网络）里，HTTP/2 单连接可能比 HTTP/1.1 的 6
条连接更差。这是 HTTP/3 改用
[QUIC](https://junxnone.github.io/xwiki/#/0582_Network_QUIC) 的主要原因，见
[HTTP/3](https://junxnone.github.io/xwiki/#/0623_Network_HTTP3)。

## HPACK 头部压缩

HTTP 头部（Cookie、User-Agent 等）重复内容多。HPACK 使用：

  - **静态表**（61 个常见头）；
  - **动态表**（本连接已发送过的头，之后只发索引号）；
  - **霍夫曼编码**压缩字符串。

典型的第二次请求头部可压缩 80–90%。动态表有大小限制，且设计上避免了 CRIME 之类的压缩侧信道攻击。

## 协商方式

  - **HTTPS（h2）**：TLS 握手中通过 **ALPN** 扩展协商应用层协议，客户端列出 `h2,
    http/1.1`，服务器选择；
  - **明文（h2c）**：使用 `Upgrade: h2c` 或先验知识，浏览器不支持，主要用于内部服务（如 gRPC 的明文模式）。

<!-- end list -->

``` bash
curl -I --http2 https://example.com/              # 使用 HTTP/2
curl -v --http2 https://example.com/ 2>&1 | grep -i -E "ALPN|HTTP/2|using HTTP"
curl --http1.1 -I https://example.com/             # 对比 HTTP/1.1
nghttp -nv https://example.com/                    # nghttp2 客户端，显示每个帧
h2load -n 1000 -c 10 -m 10 https://example.com/    # HTTP/2 压测
openssl s_client -alpn h2 -connect example.com:443 < /dev/null 2>/dev/null | grep -i ALPN
```

Chrome 开发者工具 Network 面板的 Protocol 列显示 `h2`；Wireshark 解密后可看到帧。

## 服务端配置示例（Nginx）

``` nginx
server {
    listen 443 ssl http2;                  # 新版本用 `http2 on;`
    ssl_certificate     /etc/ssl/example.crt;
    ssl_certificate_key /etc/ssl/example.key;
    http2_max_concurrent_streams 128;
}
```

## 流量控制

HTTP/2 在 TCP 流控之外实现了**应用层流控**：每个流和整个连接都有窗口，接收方通过 `WINDOW_UPDATE`
更新，避免一个大流占满缓冲、饿死其他流。默认初始窗口 65535 字节，大文件传输场景要提高
`SETTINGS_INITIAL_WINDOW_SIZE`。

## 已知问题与安全

  - **TCP 队头阻塞**（见上）；
  - **Rapid Reset
    攻击**（CVE-2023-44487）：客户端大量创建并立即取消流，耗尽服务器资源；应限制每连接的流创建速率；
  - **HPACK 炸弹、CONTINUATION 洪水**：要限制头部大小；
  - **请求走私**在 HTTP/2 降级到 HTTP/1.1 的网关处依然可能出现；
  - Server Push 因复杂且收益有限已被 Chrome 移除，使用 `103 Early Hints` 或 `<link
    rel=preload>` 替代。

## 常见问题

1.  **站点开启了 HTTP/2 但浏览器显示 HTTP/1.1**：只支持 HTTPS，或前面的 CDN / 负载均衡 /
    反向代理没有开启；
2.  **gRPC 依赖 HTTP/2**：反向代理要支持 HTTP/2 到后端（`grpc_pass`），见 [gRPC 与
    Protobuf](https://junxnone.github.io/xwiki/#/0631_Network_gRPC_Protobuf)；
3.  **优化策略变化**：不要再过度合并文件或域名分片，小文件按需拆分反而更利于缓存。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP/1.1](https://junxnone.github.io/xwiki/#/0621_Network_HTTP1)
  - [HTTP/3](https://junxnone.github.io/xwiki/#/0623_Network_HTTP3)
  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)

## Reference

  - [RFC 9113 - HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
  - [RFC 7541 - HPACK](https://www.rfc-editor.org/rfc/rfc7541)
  - [HTTP/2 explained](https://http2-explained.haxx.se/)
