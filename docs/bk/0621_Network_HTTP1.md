-----

| Title     | Network HTTP1                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:18:58Z`                               |
| Updated @ | `2026-12-01T14:18:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/621) |

-----

# HTTP/1.1

HTTP（HyperText Transfer Protocol）是 Web 的应用层协议，**请求—响应**模型，运行在 TCP
之上（HTTPS 则在 TCP + TLS 之上）。HTTP/1.1（RFC 9110/9112，原 RFC 2616）自 1997
年起沿用至今，是理解
[HTTP/2](https://junxnone.github.io/xwiki/#/0622_Network_HTTP2) 和
[HTTP/3](https://junxnone.github.io/xwiki/#/0623_Network_HTTP3) 的基础。

## 报文格式

HTTP/1.1 是**文本协议**，一个请求由起始行、头部、空行、可选正文构成：

``` http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: curl/8.0
Accept: */*
Connection: keep-alive

```

响应：

``` http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 1256
Cache-Control: max-age=3600
Date: Mon, 01 Dec 2026 10:00:00 GMT

<!doctype html>...
```

图中（文本）：第一行是请求行 / 状态行；其后每行一个 `名字: 值`
的头部；空行（`\r\n\r\n`）标志头部结束；之后是正文。方法、状态码和常见头部见
[HTTP 方法 状态码
报头](https://junxnone.github.io/xwiki/#/0624_Network_HTTP_Methods_Status)。

用 curl 直接观察：

``` bash
curl -v http://example.com/                # > 开头是发出的请求，< 开头是收到的响应
curl -I https://example.com/               # 只看响应头（HEAD）
printf 'GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n' | nc example.com 80    # 手写 HTTP
```

## 关键特性

### Host 头

HTTP/1.1 **要求**每个请求带 `Host`，使一个 IP 地址上可以托管多个域名（**虚拟主机**），这是 1.0 到 1.1
最重要的变化之一。HTTPS 里对应的是 TLS 的 SNI。

### 持久连接（Keep-Alive）

HTTP/1.0 每个请求都要新建一个 TCP 连接；HTTP/1.1 默认**复用连接**（`Connection:
keep-alive`），减少握手开销。服务器用 `Connection: close` 或空闲超时（`Keep-Alive:
timeout=5`）结束连接。

### 分块传输（Chunked）

内容长度未知时（动态生成、流式输出），用 `Transfer-Encoding: chunked`，正文分块发送，每块前有长度，最后以 0
长度块结束：

``` http
HTTP/1.1 200 OK
Transfer-Encoding: chunked

5\r\n
Hello\r\n
6\r\n
 World\r\n
0\r\n
\r\n
```

### 范围请求与断点续传

`Range: bytes=1000-1999` → 服务器返回 `206 Partial Content` 和
`Content-Range`。下载工具的断点续传、视频拖动播放都依赖它。

### 内容协商与压缩

`Accept`、`Accept-Language`、`Accept-Encoding: gzip, br`
让客户端表明偏好，服务器选择表示形式（如返回 gzip
压缩的响应，`Content-Encoding: gzip`）。

### 条件请求与缓存

`If-None-Match` / `ETag`、`If-Modified-Since` / `Last-Modified`
使客户端可确认本地缓存是否仍然有效，服务器返回 `304 Not Modified` 而不传正文，见
[缓存与 CDN](https://junxnone.github.io/xwiki/#/0626_Network_Cache_CDN)。

## 性能问题：队头阻塞与连接数

HTTP/1.1
在一个连接上**一次只能处理一个请求—响应**。虽然规范里有**管线化**（Pipelining，不等响应就发下一个请求），但响应必须按序返回，一个慢响应会阻塞后面的所有响应（**应用层队头阻塞**），实际上几乎所有浏览器都已禁用。

浏览器的变通办法：

  - **对同一域名开 6 个并发 TCP 连接**；
  - **域名分片**（把资源分散到多个子域名，规避 6 个的限制）——在 HTTP/2 下反而有害；
  - **资源合并**：雪碧图、CSS/JS 打包，减少请求数；
  - 内联小资源（base64）。

$$ T\_{\\text{总}} \\approx \\left\\lceil \\frac{N}{C} \\right\\rceil
\\times (RTT + T\_{\\text{传输}}) $$

其中：$N$ 是需要请求的资源数；$C$ 是并发连接数（浏览器每域名约 6）；$RTT$ 是往返时延；$T\_{\\text{传输}}$
是单个资源的传输时间；向上取整表示分批请求。资源多且 RTT 大时延迟明显，这正是 HTTP/2 多路复用要解决的。

## 常见 Header 与行为一览

| 头部                                     | 方向      | 作用                                                                                        |
| -------------------------------------- | ------- | ----------------------------------------------------------------------------------------- |
| `Host`                                 | 请求      | 目标主机（必须）                                                                                  |
| `Connection`                           | 双向      | keep-alive / close / upgrade                                                              |
| `Content-Length` / `Transfer-Encoding` | 双向      | 正文长度 / 分块                                                                                 |
| `Content-Type`                         | 双向      | 正文的媒体类型                                                                                   |
| `Accept-Encoding` / `Content-Encoding` | 请求 / 响应 | 压缩协商                                                                                      |
| `Cache-Control` / `ETag`               | 响应      | 缓存策略与校验器                                                                                  |
| `Cookie` / `Set-Cookie`                | 请求 / 响应 | 状态管理，见 [Cookie 与 Session](https://junxnone.github.io/xwiki/#/0625_Network_Cookie_Session) |
| `Location`                             | 响应      | 重定向目标                                                                                     |
| `Upgrade`                              | 双向      | 协议升级（WebSocket）                                                                           |

表中三列：头部、方向、作用。

## 请求走私与安全注意

HTTP/1.1 的 **`Content-Length` 与 `Transfer-Encoding`
的歧义**（前端代理与后端服务器解析不一致）会导致**请求走私**（HTTP
Request Smuggling）。防护：升级到统一的 HTTP 栈、拒绝同时含两者的请求、前后端使用 HTTP/2 或严格解析。HTTP
明文传输，内容可被窃听或篡改，生产环境应使用 HTTPS，见 [HTTPS
与证书部署](https://junxnone.github.io/xwiki/#/0645_Network_HTTPS_Deploy)。

## 排错

``` bash
curl -v -o /dev/null https://example.com/ 2>&1 | grep -E "^[<>]"
curl --http1.1 -I https://example.com/                 # 强制 HTTP/1.1
curl -w '@-' -o /dev/null -s https://example.com/ <<'EOF'
dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}
EOF
ss -tn state established '( dport = :80 or dport = :443 )' | wc -l    # 连接数
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP/2](https://junxnone.github.io/xwiki/#/0622_Network_HTTP2)
  - [HTTP 方法 状态码
    报头](https://junxnone.github.io/xwiki/#/0624_Network_HTTP_Methods_Status)
  - [curl 与
    wget](https://junxnone.github.io/xwiki/#/0656_Network_Curl_Wget)

## Reference

  - [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
  - [RFC 9112 - HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
  - [MDN - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
