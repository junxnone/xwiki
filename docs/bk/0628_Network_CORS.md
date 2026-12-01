-----

| Title     | Network CORS                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:22Z`                               |
| Updated @ | `2026-12-01T14:19:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/628) |

-----

# CORS

**CORS**（Cross-Origin Resource
Sharing，跨源资源共享）是浏览器的一套机制：**网页脚本默认不能读取其他"源"的响应**（同源策略），服务器可以通过
CORS 响应头显式授权哪些源可以访问。CORS 是**浏览器**强制的，`curl`、服务端代码不受影响。

## 源（Origin）与同源策略

**源** = 协议 + 域名 + 端口。三者**完全相同**才算同源：

| 页面源 `https://a.example.com` 访问   | 是否同源 | 原因   |
| -------------------------------- | ---- | ---- |
| `https://a.example.com/api`      | 是    |      |
| `http://a.example.com/api`       | 否    | 协议不同 |
| `https://b.example.com/api`      | 否    | 域名不同 |
| `https://a.example.com:8443/api` | 否    | 端口不同 |

表中三列：被访问地址、是否同源、原因。同源策略防止恶意网页借助用户的登录态读取其他站点的数据。**CORS
不阻止请求被发出**（简单请求会到达服务器），而是阻止页面 JS
**读取响应**。

## 简单请求

满足条件的请求被浏览器直接发出，并检查响应头：

  - 方法为 GET、HEAD、POST；
  - 头部只含"安全"头（Accept、Content-Type 等）；
  - `Content-Type` 只能是
    `application/x-www-form-urlencoded`、`multipart/form-data`、`text/plain`。

<!-- end list -->

``` http
GET /data HTTP/1.1
Host: api.example.com
Origin: https://a.example.com

HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://a.example.com
```

响应头里的 `Access-Control-Allow-Origin` 与请求的 `Origin` 匹配（或为
`*`），脚本才能读取响应；否则浏览器报 CORS 错误。

## 预检请求（Preflight）

**非简单请求**（如 `PUT`/`DELETE`、`Content-Type: application/json`、带自定义头
`Authorization`）发出前，浏览器先发一个 **OPTIONS 预检**，问服务器"允许吗？"：

``` mermaid
sequenceDiagram
    participant B as 浏览器（页面源 a.example.com）
    participant S as api.example.com
    B->>S: OPTIONS /data<br/>Origin: https://a.example.com<br/>Access-Control-Request-Method: PUT<br/>Access-Control-Request-Headers: authorization, content-type
    S-->>B: 204<br/>Access-Control-Allow-Origin: https://a.example.com<br/>Access-Control-Allow-Methods: GET, PUT<br/>Access-Control-Allow-Headers: authorization, content-type<br/>Access-Control-Max-Age: 86400
    B->>S: PUT /data（真正的请求）
    S-->>B: 200 + Access-Control-Allow-Origin
```

图中：预检通过后浏览器才发送真实请求；`Max-Age` 让浏览器缓存预检结果，避免每次都多一个往返。

## 常用 CORS 响应头

| 头部                                       | 作用                          |
| ---------------------------------------- | --------------------------- |
| `Access-Control-Allow-Origin`            | 允许的源（单个源或 `*`）              |
| `Access-Control-Allow-Methods`           | 允许的方法（预检响应）                 |
| `Access-Control-Allow-Headers`           | 允许的请求头（预检响应）                |
| `Access-Control-Allow-Credentials: true` | 允许携带 Cookie / 认证信息          |
| `Access-Control-Expose-Headers`          | 允许 JS 读取的额外响应头（默认只有少数几个）    |
| `Access-Control-Max-Age`                 | 预检结果缓存秒数                    |
| `Vary: Origin`                           | 服务器按 Origin 动态返回时必须加，避免缓存串用 |

表中两列：头部、作用。

## 携带凭证（Cookie）

``` javascript
fetch("https://api.example.com/me", { credentials: "include" })
```

要求：

  - 服务器返回 `Access-Control-Allow-Credentials: true`；
  - `Access-Control-Allow-Origin` **必须是具体的源，不能是 `*`**；
  - Cookie 本身还受 `SameSite` 约束，见 [Cookie 与
    Session](https://junxnone.github.io/xwiki/#/0625_Network_Cookie_Session)。

## 服务端配置示例

Nginx：

``` nginx
location /api/ {
    if ($http_origin ~* ^https://(a|b)\.example\.com$) { set $cors_origin $http_origin; }
    add_header Access-Control-Allow-Origin  $cors_origin always;
    add_header Access-Control-Allow-Credentials true always;
    add_header Vary Origin always;
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "Authorization, Content-Type";
        add_header Access-Control-Max-Age 86400;
        return 204;
    }
    proxy_pass http://backend;
}
```

Express（Node.js）：

``` javascript
const cors = require("cors");
app.use(cors({ origin: ["https://a.example.com"], credentials: true, maxAge: 86400 }));
```

## 调试

``` bash
# 模拟预检
curl -i -X OPTIONS https://api.example.com/data \
  -H 'Origin: https://a.example.com' \
  -H 'Access-Control-Request-Method: PUT' \
  -H 'Access-Control-Request-Headers: authorization,content-type'
# 模拟简单请求并看 CORS 头
curl -i https://api.example.com/data -H 'Origin: https://a.example.com' | grep -i '^access-control'
```

浏览器 Console 的错误信息会明确指出缺什么：

  - `No 'Access-Control-Allow-Origin' header is
    present`：响应没带该头（服务器未配置，或错误响应如
    500/302 没带 CORS 头）；
  - `The 'Access-Control-Allow-Origin' header has a value ... that is
    not equal to the supplied origin`：值与请求源不符；
  - `Response to preflight request doesn't pass access control
    check`：预检响应缺失或不允许；
  - `... must not be the wildcard '*' when the request's credentials
    mode is 'include'`。

## 常见误区

1.  **CORS 不是服务端安全机制**：不能用它阻止别人调用你的 API，非浏览器客户端不受限；真正的保护是认证与授权；
2.  **`*` 并不总是安全**：若接口依赖 Cookie 或内网访问，`*` 加上凭证被禁，但不要反射任意 Origin
    并同时允许凭证（等同于任意站点可读用户数据）；
3.  **预检被网关拦截**：OPTIONS 被认证中间件拒绝（返回 401）导致失败，预检请求不带凭证；
4.  **错误响应缺 CORS 头**：404/500/网关超时时没有 CORS 头，前端只看到"CORS 错误"，其实是服务问题；
5.  **开发环境用代理绕过**：开发服务器反向代理（Vite/Webpack proxy）让浏览器认为同源；生产也可以用同域反向代理
    `/api`，彻底避免 CORS；
6.  **私有网络访问**：公网页面访问内网地址会触发额外的 Private Network Access 预检。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [Cookie 与
    Session](https://junxnone.github.io/xwiki/#/0625_Network_Cookie_Session)
  - [REST 与 API
    设计](https://junxnone.github.io/xwiki/#/0627_Network_REST_API)
  - [反向代理
    Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)

## Reference

  - [MDN - Cross-Origin Resource Sharing
    (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
  - [Fetch Standard - CORS
    protocol](https://fetch.spec.whatwg.org/#http-cors-protocol)
  - [OWASP - CORS
    misconfiguration](https://owasp.org/www-community/attacks/CORS_OriginHeaderScrutiny)
