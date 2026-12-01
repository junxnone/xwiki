-----

| Title     | Network Cache CDN                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:15Z`                               |
| Updated @ | `2026-12-01T14:19:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/626) |

-----

# 缓存与 CDN

缓存是让 Web 变快的最有效手段：**把内容保存在离用户更近的地方，避免重复获取**。缓存分多层——浏览器缓存、代理 / CDN
缓存、服务器缓存。

## 缓存的层次

``` mermaid
flowchart LR
    U[用户浏览器缓存] --> CDN[CDN 边缘节点缓存]
    CDN --> RP[源站反向代理缓存]
    RP --> APP[应用 / 数据库]
```

图中：请求从左向右逐层向后端回源；任何一层命中缓存，就直接返回，不再继续往后。越靠近用户，延迟越低，对源站压力越小。

## HTTP 缓存控制

### Cache-Control

`Cache-Control` 响应头指示谁可以缓存、缓存多久：

| 指令                          | 含义                          |
| --------------------------- | --------------------------- |
| `max-age=3600`              | 3600 秒内可直接使用缓存，无需询问服务器      |
| `s-maxage=600`              | 只对共享缓存（CDN、代理）有效，覆盖 max-age |
| `public`                    | 任何缓存（含 CDN）都可存储             |
| `private`                   | 只能被浏览器缓存，不能被共享缓存（含用户特定内容）   |
| `no-cache`                  | **可以存储**，但每次使用前必须向服务器**校验** |
| `no-store`                  | **完全不要存储**（敏感数据）            |
| `must-revalidate`           | 过期后必须校验，不能直接用过期内容           |
| `immutable`                 | 内容在有效期内不会改变，刷新时也无需校验        |
| `stale-while-revalidate=60` | 过期后可先返回旧内容，同时后台更新           |
| `stale-if-error=86400`      | 源站出错时可继续使用旧内容               |

表中两列：指令、含义。常见的配置：

``` http
Cache-Control: public, max-age=31536000, immutable        # 带内容哈希的静态资源（app.3f9a1c.js）
Cache-Control: no-cache                                   # HTML：可缓存，但每次校验
Cache-Control: private, no-store                          # 用户私密接口
```

### 校验：ETag 与 Last-Modified

缓存过期后，不一定要重新下载，而是**条件请求**询问服务器资源是否改变：

``` http
# 首次响应
HTTP/1.1 200 OK
ETag: "v1-abc"
Last-Modified: Sat, 01 Nov 2026 10:00:00 GMT

# 过期后的请求
GET /app.css
If-None-Match: "v1-abc"
If-Modified-Since: Sat, 01 Nov 2026 10:00:00 GMT

# 未改变时
HTTP/1.1 304 Not Modified
```

`304` 没有正文，只花一个 RTT，省了带宽。**ETag** 是内容指纹（更准确），**Last-Modified**
是修改时间（秒级精度）。

### 缓存新鲜度

$$ \\text{fresh} \\iff \\text{age} \< \\text{max-age} $$

其中：$\\text{age}$ 是该响应已存在的时间（含在各级缓存中停留的时间，由 `Age` 头给出）；$\\text{max-age}$
是服务器声明的新鲜期。新鲜则直接使用，过期则校验。

### 缓存键与 Vary

缓存以 URL（及部分头）为键。如果响应根据请求头变化（压缩、语言），需要 `Vary: Accept-Encoding`
之类的头，告诉缓存按该头区分不同版本；`Vary: *` 或 `Vary: Cookie`
会让缓存几乎失效。

## 缓存更新策略

  - **内容哈希文件名**（`app.3f9a1c.js`）：永久缓存，改动就换名字——前端构建工具的标准做法；
  - **HTML 不长期缓存**：让 HTML 总能拿到最新的资源引用；
  - **主动清除（Purge）**：向 CDN 发送 API 请求清除指定 URL 或标签；
  - **版本号 / 查询字符串**：`style.css?v=2`，部分 CDN 默认忽略查询字符串，需配置。

## CDN

**CDN**（Content Delivery
Network，内容分发网络）在全球部署大量**边缘节点（PoP）**，把源站内容缓存到离用户最近的节点，并优化回源链路。

### 工作原理

1.  用户访问 `www.example.com`，DNS 返回的不是源站 IP，而是 CDN 的 CNAME（如
    `xxx.cdn.example.net`）；
2.  CDN 的 **DNS 调度**或 **Anycast** 根据用户位置、节点负载返回最近的边缘节点 IP；
3.  边缘节点命中缓存则直接返回；未命中则**回源**取得内容、缓存、再返回；
4.  一个节点没有时可先向**上层 / 区域节点**取，再回源，降低源站压力。

<!-- end list -->

``` bash
dig www.example.com +short                  # 看到 CNAME 到 cdn 域名
dig www.example.com +trace | tail -5
curl -sI https://www.example.com/ | grep -i -E "cache|age|via|x-cache|cf-ray|server"
# x-cache: HIT / MISS，age: 123，说明是否命中及缓存了多久
```

### CDN 的价值

  - **降低延迟**：就近访问，缩短 RTT（见 [带宽 延迟 丢包
    抖动](https://junxnone.github.io/xwiki/#/0601_Network_Performance_Metrics)）；
  - **降低源站负载与带宽成本**：命中率 $h$ 时回源流量约为 $(1-h)$ 的原流量；
  - **抗峰值与攻击**：分散大流量，部分 DDoS 防护与 WAF；
  - **TLS 终结、HTTP/2/3、压缩、图片优化**。

$$ T\_{\\text{平均}} = h\\cdot T\_{\\text{边缘}} + (1-h)\\cdot
(T\_{\\text{边缘}} + T\_{\\text{回源}}) $$

其中：$h$ 是缓存命中率；$T\_{\\text{边缘}}$ 是用户到边缘节点的时间；$T\_{\\text{回源}}$
是边缘到源站取内容的额外时间。命中率越高越接近
$T\_{\\text{边缘}}$，所以提高命中率（规范 URL、忽略无关参数、合理 TTL）是
CDN 优化的核心。

### 适用与不适用

  - 适合：图片、JS/CSS、视频、软件包、下载；
  - 动态内容也可以用 CDN 做**动态加速**（优化回源链路、复用连接）；
  - 不适合缓存：含用户私有数据的响应（用 `private` / `no-store`）、写请求。

## 常见问题

1.  **更新后用户看到旧内容**：强缓存还没过期；HTML 被缓存了；CDN 未清除；使用哈希文件名；
2.  **缓存了不该缓存的**：带 Cookie 的个性化页面被 CDN 缓存导致串用户数据——严重事故，务必 `Cache-Control:
    private` 并让 CDN 按 Cookie 绕过；
3.  **命中率低**：URL 带随机参数、`Vary` 过多、TTL 过短；
4.  **回源压力突发（缓存击穿 / 雪崩）**：同一热点同时过期，使用请求合并（collapsed
    forwarding）、`stale-while-revalidate`、错开 TTL；
5.  **用户真实 IP**：回源后看到的是 CDN 地址，要读 `X-Forwarded-For` / `CF-Connecting-IP`
    等。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP 方法 状态码
    报头](https://junxnone.github.io/xwiki/#/0624_Network_HTTP_Methods_Status)
  - [反向代理
    Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)
  - [DNS
    解析流程与记录类型](https://junxnone.github.io/xwiki/#/0634_Network_DNS_Resolution)

## Reference

  - [RFC 9111 - HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
  - [MDN - HTTP
    caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
  - [web.dev - HTTP Cache](https://web.dev/articles/http-cache)
