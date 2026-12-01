-----

| Title     | Network WebSocket                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:27Z`                               |
| Updated @ | `2026-12-01T14:19:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/629) |

-----

# WebSocket

HTTP
是"客户端问、服务器答"。需要**服务器主动推送**或**低延迟双向通信**（聊天、行情、协同编辑、游戏）时，轮询既浪费又慢。**WebSocket**（RFC
6455）在一条 TCP 连接上提供**全双工**的消息通道，通过 HTTP 握手升级而来，URL 为 `ws://` 或
`wss://`（TLS 加密）。

## 握手：从 HTTP 升级

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: GET /chat HTTP/1.1<br/>Upgrade: websocket<br/>Connection: Upgrade<br/>Sec-WebSocket-Key: dGhlIHNhbXBsZQ==<br/>Sec-WebSocket-Version: 13
    S-->>C: HTTP/1.1 101 Switching Protocols<br/>Upgrade: websocket<br/>Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
    Note over C,S: 此后同一 TCP 连接上传输 WebSocket 帧，双方可随时发送
```

图中：客户端用普通 HTTP/1.1 请求要求升级；服务器返回 `101` 后，这条连接不再说 HTTP，改传 WebSocket
帧。`Sec-WebSocket-Accept` 是对 `Key` 拼接固定 GUID 后做 SHA-1 再 Base64
的结果，用来证明服务器确实理解 WebSocket（并不是认证）。

## 帧格式

数据以**帧**为单位，头部很小（2–14 字节），远小于每次 HTTP 请求的头部：

| 字段             | 含义                                       |
| -------------- | ---------------------------------------- |
| FIN            | 是否是消息的最后一帧（支持分片）                         |
| Opcode         | 0x1 文本、0x2 二进制、0x8 关闭、0x9 Ping、0xA Pong  |
| MASK           | 客户端→服务器的帧**必须掩码**（4 字节随机掩码异或载荷），防止代理缓存污染 |
| Payload length | 7 / 7+16 / 7+64 位，表示载荷长度                 |

表中两列：字段、含义。关闭时发 Close 帧并带状态码（1000 正常、1001 离开、1006 异常断开、1009 消息过大）。

## 浏览器与服务器示例

``` javascript
const ws = new WebSocket("wss://example.com/chat");
ws.onopen    = () => ws.send(JSON.stringify({ type: "hello" }));
ws.onmessage = (e) => console.log("收到", e.data);
ws.onclose   = (e) => console.log("关闭", e.code, e.reason);
ws.onerror   = (e) => console.error("错误", e);
```

``` python
# 服务端（websockets 库）
import asyncio, websockets
async def handler(ws):
    async for msg in ws:
        await ws.send("echo: " + msg)
async def main():
    async with websockets.serve(handler, "0.0.0.0", 8765):
        await asyncio.Future()
asyncio.run(main())
```

命令行测试：`websocat ws://127.0.0.1:8765`、`wscat -c wss://example.com/chat`，或
`curl --include --no-buffer -H "Connection: Upgrade" -H "Upgrade:
websocket" -H "Sec-WebSocket-Key: x" -H "Sec-WebSocket-Version: 13"
http://host/chat`。

## 心跳与断线重连

长连接会被**NAT / 负载均衡 / 代理的空闲超时**悄悄断开（常 60 秒），所以需要：

  - **心跳**：协议层 Ping/Pong 帧，或应用层定期发消息，见
    [连接池与心跳](https://junxnone.github.io/xwiki/#/0687_Network_Connection_Pool_Heartbeat)；
  - **断线检测**：超过 $2\\times$ 心跳间隔未收到任何数据就认为连接已断；
  - **重连策略**：**指数退避 + 抖动**，避免服务重启后所有客户端同时重连造成"惊群"：

$$ \\text{delay} = \\min(\\text{cap},\\ \\text{base}\\cdot 2^{n}) +
\\text{random}(0, \\text{jitter}) $$

其中：$n$ 是第几次重试；$\\text{base}$ 是初始间隔（如 1 秒）；$\\text{cap}$ 是最大间隔（如 30
秒）；$\\text{jitter}$ 是随机抖动幅度。

  - **会话恢复**：重连后用消息序号 / 游标补发错过的消息；
  - TCP 层
    [Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)
    可兜底。

## 反向代理与扩展

Nginx 代理 WebSocket 必须转发升级头并调大超时：

``` nginx
location /ws/ {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
```

水平扩展：连接是有状态的长连接，不同连接落在不同服务器，向某个用户推送需要**消息总线**（Redis
Pub/Sub、Kafka、NATS）把消息路由到该用户所在的节点；负载均衡对长连接按**最少连接**而不是轮询更均匀。

## 与其他方案对比

| 方案                                                                               | 方向       | 特点               | 适用               |
| -------------------------------------------------------------------------------- | -------- | ---------------- | ---------------- |
| 轮询 / 长轮询                                                                         | 客户端拉     | 简单，延迟高、开销大       | 兼容性优先            |
| [SSE](https://junxnone.github.io/xwiki/#/0630_Network_SSE)                       | 服务器→客户端  | 基于 HTTP，自动重连，单向  | 通知、实时看板、LLM 流式输出 |
| **WebSocket**                                                                    | 双向       | 低延迟、帧小，需自己做心跳与重连 | 聊天、游戏、协同         |
| [WebRTC](https://junxnone.github.io/xwiki/#/0633_Network_WebRTC) DataChannel     | 双向，可 P2P | UDP，可不可靠         | 音视频、P2P          |
| [HTTP/2 / gRPC](https://junxnone.github.io/xwiki/#/0631_Network_gRPC_Protobuf) 流 | 双向流      | 强类型              | 微服务              |

表中四列：方案、方向、特点、适用。

## 安全

  - 始终用 `wss://`，避免明文被窃听或被中间设备破坏；
  - 校验 **Origin** 头，防止**跨站 WebSocket 劫持**（浏览器 WebSocket 不受同源策略限制，但会带
    Cookie）；
  - 握手时认证（Cookie / 查询参数 token / 首条消息），不要依赖连接建立后才鉴权；
  - 限制消息大小、连接数与速率，防止资源耗尽；
  - 浏览器 WebSocket 不能自定义请求头（无法加 `Authorization`），常用
    Cookie、`Sec-WebSocket-Protocol` 或 URL 里的短期 token。

## 常见问题

1.  **连接几十秒后断开**：中间设备空闲超时，发心跳；
2.  **经过代理失败**：代理不支持升级，或 Nginx 缺 `Upgrade` 头；
3.  **1006 异常关闭**：网络中断或服务器直接断开，没有 Close 帧；
4.  **移动端后台被系统杀死连接**：应用回前台时重连并补消息。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP/1.1](https://junxnone.github.io/xwiki/#/0621_Network_HTTP1)
  - [Server-Sent
    Events](https://junxnone.github.io/xwiki/#/0630_Network_SSE)
  - [TCP
    Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)

## Reference

  - [RFC 6455 - The WebSocket
    Protocol](https://www.rfc-editor.org/rfc/rfc6455)
  - [MDN - WebSockets
    API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
  - [RFC 8441 - Bootstrapping WebSockets with
    HTTP/2](https://www.rfc-editor.org/rfc/rfc8441)
