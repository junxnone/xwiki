-----

| Title     | Network SSE                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:30Z`                               |
| Updated @ | `2026-12-01T14:19:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/630) |

-----

# Server-Sent Events

**SSE**（Server-Sent Events）是一种基于普通 HTTP 的**服务器→客户端单向推送**技术：客户端发一个 GET
请求，服务器保持连接不关闭，持续以 `text/event-stream` 格式写入事件。浏览器内置 `EventSource`
API，自动重连。今天最典型的用途是大语言模型的**流式输出**。

## 协议格式

响应头：

``` http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
```

正文是由空行分隔的事件，每个事件由若干 `字段: 值` 行组成：

``` text
: 这是注释，常用于心跳保活

id: 101
event: price
data: {"symbol":"AAPL","price":201.5}
retry: 5000

data: 第一行
data: 第二行（多个 data 行用换行拼接）

```

| 字段      | 含义                                                   |
| ------- | ---------------------------------------------------- |
| `data`  | 事件数据，可多行                                             |
| `event` | 事件类型名（默认 `message`），客户端用 `addEventListener(type)` 监听 |
| `id`    | 事件 ID；断线重连时浏览器自动带上 `Last-Event-ID` 头                 |
| `retry` | 建议的重连间隔（毫秒）                                          |
| `:` 开头  | 注释，用作心跳                                              |

表中两列：字段、含义。

## 客户端

``` javascript
const es = new EventSource("/stream");
es.onmessage = (e) => console.log("消息", e.data);
es.addEventListener("price", (e) => console.log(JSON.parse(e.data)));
es.onerror = () => console.log("断开，浏览器会自动重连");
// es.close();   // 主动关闭
```

`EventSource` 只支持 GET，且无法自定义请求头（不能直接加 `Authorization`）。需要 POST
和自定义头（例如调用 LLM API）时，用 `fetch` 读取流，或
`fetch-event-source` 之类的库：

``` javascript
const res = await fetch("/chat", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ q: "hi" }) });
const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
for (;;) { const { value, done } = await reader.read(); if (done) break; console.log(value); }
```

## 服务端示例

``` python
# FastAPI
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import asyncio, json
app = FastAPI()

@app.get("/stream")
async def stream():
    async def gen():
        for i in range(10):
            yield f"id: {i}\nevent: tick\ndata: {json.dumps({'n': i})}\n\n"
            await asyncio.sleep(1)
    return StreamingResponse(gen(), media_type="text/event-stream",
                             headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"})
```

命令行观察：

``` bash
curl -N http://127.0.0.1:8000/stream          # -N 关闭 curl 缓冲，实时看到事件
```

## 反向代理注意事项（最常见的坑）

SSE 依赖响应**逐块实时送达**。代理的**缓冲**会让事件攒到一起才发出：

``` nginx
location /stream {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;           # 关闭缓冲
    proxy_cache off;
    proxy_read_timeout 1h;
    chunked_transfer_encoding on;
}
```

也可由后端用 `X-Accel-Buffering: no` 通知 Nginx 不缓冲；CDN 与 gzip
压缩也可能缓冲，需关闭对该路径的压缩与缓存。

## 与 HTTP/1.1 / HTTP/2 的关系

  - HTTP/1.1 下浏览器**对同一域名最多 6 个连接**，每个 SSE 占一个，多标签页会耗尽连接；
  - **HTTP/2 / 3 下多路复用**，一个连接可承载上百个流，这个限制基本消失，所以现代部署都应启用 HTTP/2，见
    [HTTP/2](https://junxnone.github.io/xwiki/#/0622_Network_HTTP2)。

## SSE 与 WebSocket 对比

| 维度          | SSE                | [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket) |
| ----------- | ------------------ | ---------------------------------------------------------------------- |
| 方向          | 服务器→客户端（单向）        | 双向                                                                     |
| 底层          | 普通 HTTP            | 升级到 WebSocket 协议                                                       |
| 自动重连、事件 ID  | **内置**             | 需自己实现                                                                  |
| 数据类型        | 文本（UTF-8）          | 文本和二进制                                                                 |
| 代理 / 防火墙兼容性 | 好（就是 HTTP）         | 偶有问题                                                                   |
| 头部与认证       | 随 HTTP，Cookie 自然支持 | 握手后不能再带头                                                               |
| 典型用途        | 通知、日志流、进度、LLM 流式输出 | 聊天、游戏、协同                                                               |

表中三列：维度、SSE、WebSocket。只需要服务端推送时，SSE 通常比 WebSocket **更简单可靠**。

## 可靠性设计

  - 每个事件带 `id`，服务器支持根据 `Last-Event-ID` **补发**错过的事件；
  - 定期发送注释行心跳（如每 15–30 秒 `: ping\n\n`），防止空闲超时断连；
  - 设置 `retry`，并在服务端对重连风暴做限流；
  - 生产环境用消息队列把事件广播到所有节点（与 WebSocket 类似）；
  - 大量连接占用服务端文件描述符与内存，使用异步框架并设置连接数上限。

## 常见问题

1.  **事件延迟、批量到达**：代理或 CDN 缓冲 / gzip，关掉；
2.  **一直重连**：服务器返回了非 200 或错误的 `Content-Type`（必须是 `text/event-stream`）；返回
    204 会让浏览器停止重连；
3.  **跨域**：需要 CORS，`new EventSource(url, { withCredentials: true })` 才带
    Cookie，见
    [CORS](https://junxnone.github.io/xwiki/#/0628_Network_CORS)；
4.  **事件被截断**：数据里的换行必须拆成多个 `data:` 行；
5.  **移动端省电**：后台标签页可能暂停连接，回到前台自动重连。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket)
  - [HTTP/2](https://junxnone.github.io/xwiki/#/0622_Network_HTTP2)
  - [反向代理
    Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)

## Reference

  - [HTML Standard - Server-sent
    events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
  - [MDN - Using server-sent
    events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
