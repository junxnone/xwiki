-----

| Title     | Network HTTP Methods Status                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:08Z`                               |
| Updated @ | `2026-12-01T14:19:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/624) |

-----

# HTTP 方法 状态码 报头

HTTP 的"语义"由三部分组成：**方法**（要做什么）、**状态码**（结果如何）、**头部**（附加元数据）。这些在
HTTP/1.1、2、3 中保持一致。

## 请求方法

| 方法      | 语义                 | 安全 | 幂等    | 有请求体  |
| ------- | ------------------ | -- | ----- | ----- |
| GET     | 获取资源               | 是  | 是     | 否（通常） |
| HEAD    | 与 GET 相同但只返回头部     | 是  | 是     | 否     |
| POST    | 提交数据 / 创建资源 / 触发动作 | 否  | **否** | 是     |
| PUT     | 用请求体**整体替换**资源     | 否  | 是     | 是     |
| PATCH   | 对资源做**部分修改**       | 否  | 否（通常） | 是     |
| DELETE  | 删除资源               | 否  | 是     | 通常否   |
| OPTIONS | 查询支持的方法；CORS 预检    | 是  | 是     | 否     |
| CONNECT | 建立到目标的隧道（代理，HTTPS） | 否  | 否     | 否     |
| TRACE   | 回显请求（诊断，常被禁用）      | 是  | 是     | 否     |

表中五列：方法、语义、安全、幂等、有请求体。**安全**表示不修改服务器状态；**幂等**表示重复执行与执行一次效果相同——重试时很重要：对
GET/PUT/DELETE 可放心重试，POST 重试可能重复下单。

## 状态码

状态码是 3 位数字，首位表示类别：

| 类别  | 含义            |
| --- | ------------- |
| 1xx | 信息：请求已收到，继续处理 |
| 2xx | 成功            |
| 3xx | 重定向：需要进一步操作   |
| 4xx | **客户端**错误     |
| 5xx | **服务器**错误     |

表中两列：类别、含义。

### 常见状态码

| 码         | 名称                     | 说明与排查                               |
| --------- | ---------------------- | ----------------------------------- |
| 100       | Continue               | 配合 `Expect: 100-continue` 先确认再发大请求体 |
| 101       | Switching Protocols    | 升级到 WebSocket                       |
| 200       | OK                     | 成功                                  |
| 201       | Created                | 创建成功，`Location` 指向新资源               |
| 202       | Accepted               | 已接受，异步处理                            |
| 204       | No Content             | 成功但无正文（DELETE、PUT）                  |
| 206       | Partial Content        | 范围请求                                |
| 301       | Moved Permanently      | 永久重定向（浏览器缓存，GET 方法可能改写）             |
| 302       | Found                  | 临时重定向                               |
| 304       | Not Modified           | 缓存仍有效，无正文                           |
| 307 / 308 | 临时 / 永久重定向             | **保持原方法**（POST 仍是 POST）             |
| 400       | Bad Request            | 请求格式错误、参数不合法                        |
| 401       | Unauthorized           | **未认证**：需要凭证，配合 `WWW-Authenticate`  |
| 403       | Forbidden              | **已认证但无权限**，或被策略拒绝                  |
| 404       | Not Found              | 资源不存在                               |
| 405       | Method Not Allowed     | 方法不被允许，`Allow` 头列出支持的               |
| 408       | Request Timeout        | 客户端发送太慢                             |
| 409       | Conflict               | 与当前状态冲突（版本、重复）                      |
| 413       | Content Too Large      | 请求体太大（Nginx `client_max_body_size`） |
| 414       | URI Too Long           | URL 太长                              |
| 415       | Unsupported Media Type | Content-Type 不支持                    |
| 422       | Unprocessable Content  | 语义错误（校验失败）                          |
| 429       | Too Many Requests      | 限流，`Retry-After` 告知等待时间             |
| 500       | Internal Server Error  | 服务器内部错误（看日志）                        |
| 502       | Bad Gateway            | 网关从上游收到无效响应（上游挂了）                   |
| 503       | Service Unavailable    | 暂时不可用（过载、维护）                        |
| 504       | Gateway Timeout        | 网关等上游超时                             |

表中三列：码、名称、说明与排查。

排错经验：

  - **502/504** 多半是反向代理与后端之间的问题（后端宕机、超时太短、连接被重置）；
  - **401 vs 403**：前者"你是谁？"，后者"我知道你是谁，但不行"；
  - **301/302 死循环**：HTTP↔HTTPS 重定向互相跳转，常因前端 CDN 终止了 TLS 而后端又强制 HTTPS；
  - **404 vs 410**：410 表示资源已永久删除。

## 常用头部

### 请求头

| 头部                                | 作用             | 示例                           |
| --------------------------------- | -------------- | ---------------------------- |
| Host                              | 目标主机           | `Host: api.example.com`      |
| User-Agent                        | 客户端标识          | `curl/8.0`                   |
| Accept                            | 可接受的内容类型       | `application/json`           |
| Accept-Encoding                   | 可接受的压缩         | `gzip, br`                   |
| Accept-Language                   | 语言偏好           | `zh-CN,zh;q=0.9`             |
| Authorization                     | 凭证             | `Bearer <token>`、`Basic ...` |
| Content-Type                      | 请求体类型          | `application/json`           |
| Content-Length                    | 请求体长度          | `128`                        |
| Cookie                            | 携带 Cookie      | `sid=abc123`                 |
| Referer                           | 来源页面           |                              |
| Origin                            | 来源（CORS）       | `https://a.example.com`      |
| If-None-Match / If-Modified-Since | 条件请求           |                              |
| Range                             | 范围请求           | `bytes=0-999`                |
| X-Forwarded-For                   | 经过代理时的原始客户端 IP |                              |

表中三列：头部、作用、示例。

### 响应头

| 头部                                               | 作用                                                                  |
| ------------------------------------------------ | ------------------------------------------------------------------- |
| Content-Type / Content-Length / Content-Encoding | 正文类型 / 长度 / 压缩方式                                                    |
| Location                                         | 重定向目标或新资源地址                                                         |
| Set-Cookie                                       | 设置 Cookie                                                           |
| Cache-Control / ETag / Last-Modified / Expires   | 缓存控制与校验                                                             |
| Allow                                            | 允许的方法                                                               |
| Retry-After                                      | 多久后重试                                                               |
| WWW-Authenticate                                 | 认证方式                                                                |
| Server                                           | 服务器软件（可隐藏）                                                          |
| Strict-Transport-Security（HSTS）                  | 要求浏览器之后只用 HTTPS                                                     |
| Content-Security-Policy                          | 限制页面可加载的资源，防 XSS                                                    |
| X-Content-Type-Options: nosniff                  | 禁止 MIME 嗅探                                                          |
| Access-Control-Allow-\*                          | CORS，见 [CORS](https://junxnone.github.io/xwiki/#/0628_Network_CORS) |

表中两列：头部、作用。

## 动手

``` bash
curl -i https://httpbin.org/get                          # -i 显示响应头
curl -X POST https://httpbin.org/post -H 'Content-Type: application/json' -d '{"a":1}'
curl -X PUT -d 'x=1' https://httpbin.org/put
curl -s -o /dev/null -w '%{http_code}\n' https://example.com/missing
curl -I -X OPTIONS https://example.com/ -H 'Origin: https://a.com' -H 'Access-Control-Request-Method: POST'
curl -L -v http://example.com/                           # 跟随重定向并看每一跳
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP/1.1](https://junxnone.github.io/xwiki/#/0621_Network_HTTP1)
  - [REST 与 API
    设计](https://junxnone.github.io/xwiki/#/0627_Network_REST_API)
  - [缓存与 CDN](https://junxnone.github.io/xwiki/#/0626_Network_Cache_CDN)

## Reference

  - [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
  - [MDN - HTTP response status
    codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
  - [MDN - HTTP
    headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)
