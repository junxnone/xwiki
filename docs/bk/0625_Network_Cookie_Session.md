-----

| Title     | Network Cookie Session                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:11Z`                               |
| Updated @ | `2026-12-01T14:19:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/625) |

-----

# Cookie 与 Session

HTTP 是**无状态**协议：服务器默认不记得上一个请求来自谁。**Cookie** 和 **Session** 是让 Web
应用在无状态协议上维持"登录状态""购物车"等会话状态的机制。

## Cookie

Cookie 是服务器通过 `Set-Cookie` 响应头交给浏览器保存的小段数据，浏览器之后对**符合条件的请求**自动在 `Cookie`
请求头里带上。

``` mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务器
    B->>S: POST /login（用户名密码）
    S-->>B: 200 OK + Set-Cookie: sid=abc123; HttpOnly; Secure
    Note over B: 保存 Cookie
    B->>S: GET /profile + Cookie: sid=abc123
    S-->>B: 200 OK（识别出用户）
```

图中：登录成功后服务器通过 `Set-Cookie` 下发会话标识；浏览器之后每个同源请求自动携带它，服务器据此识别用户。

### Cookie 属性

| 属性                         | 作用                                                                                |
| -------------------------- | --------------------------------------------------------------------------------- |
| `Expires` / `Max-Age`      | 过期时间；不设置则为**会话 Cookie**，关闭浏览器即失效                                                  |
| `Domain`                   | 哪些域名会带上它（默认仅当前主机；设为 `example.com` 则子域都会带）                                         |
| `Path`                     | 哪些路径会带上它                                                                          |
| `Secure`                   | 只通过 HTTPS 发送                                                                      |
| `HttpOnly`                 | JavaScript 不能读取（`document.cookie` 看不到），**防 XSS 窃取**                               |
| `SameSite`                 | 跨站请求是否携带：`Strict`（完全不带）、`Lax`（顶级导航 GET 带，默认）、`None`（总是带，必须同时 `Secure`），**防 CSRF** |
| `__Host-` / `__Secure-` 前缀 | 强制 Secure、Path=/ 且不带 Domain，增强防护                                                  |

表中两列：属性、作用。

``` http
Set-Cookie: sid=abc123; Path=/; Max-Age=86400; Secure; HttpOnly; SameSite=Lax
```

限制：每个 Cookie 约 4 KB，每个域名约 50 个左右；Cookie
随**每个**匹配的请求发送，过大会拖慢所有请求（包括图片、静态资源）。

## Session

**Session（会话）**是**服务器端**保存的状态：服务器生成一个随机的 **Session
ID**，把用户数据存在服务器（内存、Redis、数据库）里，ID 通过
Cookie 交给浏览器。

``` text
浏览器 Cookie:  sid=7f3a9c...               服务器存储:  7f3a9c... → { user_id: 42, cart: [...], login_at: ... }
```

特点：

  - 敏感数据留在服务器，客户端只有一个不透明的 ID；
  - 服务器可随时**作废**会话（强制下线）；
  - 需要**共享存储**才能横向扩展：多台服务器间用 Redis / 数据库共享 Session，或用负载均衡的会话保持（sticky
    session）。

Session ID 的要求：足够长的随机数（≥ 128 位）、登录后**重新生成**（防会话固定）、设置过期并在登出时销毁。

## Cookie + Session 与 Token（JWT）

| 维度   | Session（服务器存状态） | JWT（客户端存状态）          |
| ---- | --------------- | -------------------- |
| 状态存放 | 服务器             | 令牌自带（签名）             |
| 扩展性  | 需要共享存储          | 无需共享，各服务验证签名即可       |
| 撤销   | 容易（删除会话）        | 困难（需要黑名单或短过期 + 刷新令牌） |
| 大小   | Cookie 很小       | 令牌较大，随每次请求发送         |
| 适用   | 传统 Web 应用       | 前后端分离、微服务、移动端 API    |

表中三列：维度、Session、JWT。JWT 本身常被放在 Cookie 里（HttpOnly）或放在 `Authorization:
Bearer` 头里。**JWT 不是加密的**，只是签名，不要放敏感信息。

## 浏览器端存储对比

| 存储             | 容量        | 是否随请求发送 | JS 可访问       | 生命周期     |
| -------------- | --------- | ------- | ------------ | -------- |
| Cookie         | \~4 KB    | **是**   | 取决于 HttpOnly | 可设置过期    |
| localStorage   | \~5–10 MB | 否       | 是            | 永久，需手动清除 |
| sessionStorage | \~5 MB    | 否       | 是            | 标签页关闭    |
| IndexedDB      | 很大        | 否       | 是            | 永久       |

表中五列：存储、容量、是否随请求发送、JS 可访问、生命周期。把令牌放 localStorage 会被 XSS 读走，高安全需求优先
HttpOnly Cookie。

## 常见安全问题

  - **XSS 窃取 Cookie**：`HttpOnly`、内容安全策略（CSP）、输出转义；
  - **CSRF（跨站请求伪造）**：用户已登录目标站，访问恶意页面时浏览器自动带 Cookie
    发起请求。防护：`SameSite=Lax/Strict`、CSRF Token、检查
    `Origin/Referer`；
  - **会话固定**：登录后必须更换 Session ID；
  - **会话劫持**：全站 HTTPS + `Secure`，防止在网络上被窃听；
  - **第三方 Cookie**：浏览器正逐步限制跨站 Cookie，广告追踪依赖的方式受限。

## 用工具观察

``` bash
curl -i -c jar.txt -d 'user=a&pass=b' https://example.com/login      # -c 保存收到的 Cookie
curl -b jar.txt https://example.com/profile                            # -b 带上 Cookie
curl -i https://example.com/ | grep -i set-cookie
```

浏览器开发者工具 → Application → Cookies 可以查看、编辑、删除每个 Cookie 及其属性。

## 常见问题

1.  **Cookie 设置了但没带上**：Domain / Path 不匹配；Secure 属性但在 HTTP 访问；SameSite
    限制跨站；
2.  **跨域请求不带 Cookie**：前端要设置 `credentials: 'include'`，后端 CORS 必须
    `Access-Control-Allow-Credentials: true` 且 Origin 不能是 `*`，见
    [CORS](https://junxnone.github.io/xwiki/#/0628_Network_CORS)；
3.  **反向代理后 Secure Cookie 丢失**：后端以为是 HTTP，没发送 Secure；需正确设置
    `X-Forwarded-Proto`；
4.  **多实例部署登录状态丢失**：Session 存在本机内存，需用共享存储；
5.  **登出后仍有效**：JWT 无法撤销，或 Session 没有销毁。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP 方法 状态码
    报头](https://junxnone.github.io/xwiki/#/0624_Network_HTTP_Methods_Status)
  - [CORS](https://junxnone.github.io/xwiki/#/0628_Network_CORS)
  - [HTTPS
    与证书部署](https://junxnone.github.io/xwiki/#/0645_Network_HTTPS_Deploy)

## Reference

  - [RFC 6265bis -
    Cookies](https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html)
  - [MDN - HTTP
    cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
  - [OWASP Session Management Cheat
    Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
