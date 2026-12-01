-----

| Title     | Network HTTP Client                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:30Z`                               |
| Updated @ | `2026-12-01T14:55:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/691) |

-----

# HTTP 客户端库

几乎每个程序都要调用 HTTP API。直接用 socket 手写 HTTP 既费力又容易出错，各语言都有成熟的 **HTTP
客户端库**。选对库、用对配置（**超时、重试、连接复用、TLS、代理**）比"能发出请求"重要得多——大多数线上事故来自缺少超时、连接泄漏、无限重试。协议基础见
[HTTP/1.1](https://junxnone.github.io/xwiki/#/0621_Network_HTTP1)，命令行工具见
[curl 与
wget](https://junxnone.github.io/xwiki/#/0656_Network_Curl_Wget)。

## 一个好的 HTTP 客户端要考虑什么

| 关注点            | 说明                                                                                                                                     |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **超时**         | 连接超时、TLS 握手超时、读取超时、**总超时**；默认通常"永不超时"                                                                                                  |
| **连接复用 / 连接池** | Keep-Alive、HTTP/2 多路复用；**复用 Client 对象**，不要每次请求新建，见 [连接池与心跳](https://junxnone.github.io/xwiki/#/0687_Network_Connection_Pool_Heartbeat) |
| **重试与退避**      | 只对幂等请求或明确可重试的错误重试，指数退避 + 抖动，限制次数与总时长                                                                                                   |
| **重定向**        | 跟随次数上限；跨域重定向要去除 `Authorization`                                                                                                        |
| **TLS 校验**     | 默认校验证书与主机名，**不要随意 `verify=False`**，见 [证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain)                             |
| **代理**         | 环境变量 `HTTP(S)_PROXY`、`NO_PROXY`，见 [代理 Proxy](https://junxnone.github.io/linux/#/0080_Tools_Networks_Proxy)                             |
| **压缩 / 编码**    | 自动 gzip / br 解压；字符集判断                                                                                                                  |
| **流式与大文件**     | 流式读取，避免一次性读入内存                                                                                                                         |
| **认证与 Cookie** | Bearer / Basic / OAuth2、Cookie Jar                                                                                                     |
| **可观测**        | 日志、指标、链路追踪（`traceparent`）、请求 ID                                                                                                        |
| **并发与背压**      | 限制同时请求数，避免压垮下游                                                                                                                         |

表中两列：关注点、说明。

## Python

### requests（同步，最常用）

``` python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

session = requests.Session()                                     # 复用连接（keep-alive）
retry = Retry(total=3, backoff_factor=0.5, status_forcelist=[502, 503, 504],
              allowed_methods=["GET", "HEAD", "PUT", "DELETE"])      # 只对幂等方法重试
adapter = HTTPAdapter(max_retries=retry, pool_connections=20, pool_maxsize=50)
session.mount("https://", adapter); session.mount("http://", adapter)
session.headers.update({"User-Agent": "myapp/1.0"})

r = session.get("https://api.example.com/users", params={"page": 1},
                timeout=(3.05, 10))                              # (连接超时, 读超时)，务必设置！
r.raise_for_status()                                             # 4xx/5xx 抛异常
data = r.json()

session.post(url, json={"name": "alice"}, timeout=10)           # JSON 请求体
session.post(url, files={"file": open("a.png", "rb")}, timeout=60)
with session.get(big_url, stream=True, timeout=30) as resp:      # 流式下载
    for chunk in resp.iter_content(1 << 16): f.write(chunk)
```

**requests 的 `timeout` 不是总超时**：是连接与"两次读取之间"的超时，慢速持续滴数据可永不超时，需要总时限时用线程 /
`signal` / 换 `httpx`。

### httpx（同步 + 异步，支持 HTTP/2）

``` python
import httpx, asyncio

timeout = httpx.Timeout(10.0, connect=3.0)                        # 默认 5 秒
limits = httpx.Limits(max_connections=100, max_keepalive_connections=20)
async def main():
    async with httpx.AsyncClient(http2=True, timeout=timeout, limits=limits, follow_redirects=True) as client:
        rs = await asyncio.gather(*(client.get(f"https://api.example.com/items/{i}") for i in range(20)))
        print([r.status_code for r in rs])
asyncio.run(main())
```

另有 **aiohttp**（异步，同时有服务端）、`urllib3`（底层）、`urllib.request`（标准库，功能简单）。

## Go：net/http

``` go
client := &http.Client{
    Timeout: 15 * time.Second,                                   // 整个请求（含读取 body）的总超时！
    Transport: &http.Transport{
        Proxy:                 http.ProxyFromEnvironment,
        DialContext:           (&net.Dialer{Timeout: 3 * time.Second, KeepAlive: 30 * time.Second}).DialContext,
        TLSHandshakeTimeout:   3 * time.Second,
        ResponseHeaderTimeout: 10 * time.Second,
        MaxIdleConns:          100,
        MaxIdleConnsPerHost:   20,                                // 默认只有 2！高并发访问同一主机时必须调大
        IdleConnTimeout:       90 * time.Second,
        ForceAttemptHTTP2:     true,
    },
}                                                                 // 全局复用同一个 client，不要每次 new

req, _ := http.NewRequestWithContext(ctx, http.MethodGet, "https://api.example.com/users", nil)
req.Header.Set("Authorization", "Bearer "+token)
resp, err := client.Do(req)
if err != nil { return err }
defer resp.Body.Close()                                          // 必须关闭
io.Copy(io.Discard, resp.Body)                                   // 读完 body，连接才能复用
if resp.StatusCode != 200 { /* 处理错误 */ }
```

陷阱：**`http.DefaultClient` 没有超时**；忘记 `Body.Close()` 会泄漏连接；不读完 body
就关闭会让连接无法复用；`MaxIdleConnsPerHost` 默认仅 2。

## Java / JVM

  - **`java.net.http.HttpClient`**（JDK
    11+，HTTP/2、异步）：`HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(3)).build()`，请求上设
    `.timeout(Duration.ofSeconds(10))`；
  - **OkHttp**（Android 与服务端广泛使用）：连接池、拦截器、HTTP/2、缓存，`new
    OkHttpClient.Builder().connectTimeout(3, SECONDS).readTimeout(10,
    SECONDS).callTimeout(15, SECONDS)`；
  - **Apache HttpClient 5**、Spring `WebClient`（响应式）/ `RestClient`、Feign
    / Retrofit。

## JavaScript / Node.js

``` javascript
// 浏览器与 Node 18+ 内置 fetch
const ctrl = new AbortController();
const t = setTimeout(() => ctrl.abort(), 10000);                  // fetch 本身没有超时参数，用 AbortSignal
try {
  const res = await fetch("https://api.example.com/users", { signal: ctrl.signal, headers: { Authorization: `Bearer ${token}` } });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);              // fetch 对 4xx/5xx 不会抛异常！
  const data = await res.json();
} finally { clearTimeout(t); }
// 更简洁：fetch(url, { signal: AbortSignal.timeout(10000) })
```

Node 上还有 **undici**（`fetch` 的底层，连接池强）、axios、got、ky、superagent。

## 其他语言

  - **Rust**：`reqwest`（基于 hyper +
    Tokio），`Client::builder().timeout(...).pool_max_idle_per_host(20)`；
  - **C / C++**：**libcurl**（几乎所有语言的底层）、cpr、Boost.Beast、cpp-httplib；
  - **C\#**：`HttpClient`（复用单例，或用 `IHttpClientFactory`；每次 new 会导致端口耗尽）；
  - **PHP**：Guzzle；**Ruby**：Faraday、Net::HTTP。

## 超时：层次与取值

``` mermaid
flowchart LR
    A[请求开始] --> B["DNS 解析"]
    B --> C["TCP 连接超时<br/>(1–3 s)"]
    C --> D["TLS 握手超时<br/>(1–3 s)"]
    D --> E["等待响应首字节超时<br/>(业务 SLA)"]
    E --> F["读取 body 超时 / 总超时<br/>(兜底上限)"]
```

图中：一次请求要依次经过 DNS、TCP 连接、TLS
握手、等待首字节、读取响应体。每个阶段都可能卡住，需要**分别设置**超时，并再设一个**总超时**兜底。取值建议：连接
/ 握手 1–3 秒（同机房更短），读超时按下游 P99 的 2–3 倍，总超时 ≤ 调用方自己的 SLA；并保证 **下游超时 \<
上游超时**，避免上游已放弃、下游仍在处理。

## 重试策略

  - **只重试幂等请求**（GET/PUT/DELETE/HEAD）或带**幂等键**的 POST，见 [REST 与 API
    设计](https://junxnone.github.io/xwiki/#/0627_Network_REST_API)；
  - 只对**可恢复的错误**重试：连接失败、超时、`429`（尊重 `Retry-After`）、`502/503/504`；不重试
    `400/401/403/404/422`；
  - **指数退避 + 抖动**：$\\text{delay}=\\min(\\text{cap},,\\text{base}\\cdot
    2^{n})\\times U(0.5,1)$；
  - **限制总次数与总时长**，防止重试风暴放大故障（重试预算：重试请求占总请求比例 ≤ 10%）；
  - 配合**熔断**（Circuit Breaker）与**限流**；
  - **对冲请求**（hedging）对尾延迟敏感的只读请求有效，但会增加负载。

## 安全注意

1.  **不要关闭证书校验**（`verify=False`、`InsecureSkipVerify:
    true`、`-k`）——这等于允许中间人；自签 / 内部 CA 用 `cafile`
    指定，见 [数字证书与
    PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)；
2.  **SSRF**：服务端根据用户输入去请求 URL 时，限制协议（仅
    http/https）、禁止访问内网与元数据地址（169.254.169.254）、校验重定向目标、解析后再校验
    IP；
3.  **敏感信息**：不要把 token 放 URL（会进日志）；日志里脱敏 `Authorization`、`Cookie`；
4.  **重定向泄露**：跨域重定向不应携带认证头；
5.  **响应大小限制**：防止恶意服务返回巨大响应耗尽内存；
6.  依赖保持更新（HTTP 库曾多次出现请求走私、代理头注入漏洞）。

## 排错

``` bash
# 与 curl 对比，判断是库的问题还是网络 / 服务问题
curl -v --http1.1 https://api.example.com/users
export HTTPS_PROXY=http://proxy:8080 NO_PROXY=localhost,.internal       # 代理设置
# Python：requests 日志
python -c "import logging, http.client as h; h.HTTPConnection.debuglevel=1; logging.basicConfig(level=logging.DEBUG)"
# Go：GODEBUG=http2debug=2；Java：-Djavax.net.debug=ssl:handshake
ss -tn state established '( dport = :443 )' | wc -l                      # 连接是否被复用，还是每次新建
sudo tcpdump -ni any 'host api.example.com' -c 30                        # 看是否反复握手
```

常见问题：

1.  **请求偶发挂住**：没设超时；对端只发一半数据；
2.  **每次请求都新建连接**：没复用 Client / Session，没读完 body，服务端不支持 keep-alive；
3.  **`Connection reset by peer`**：复用了已被服务端关闭的空闲连接，缩短 `IdleConnTimeout`
    或开启重试；
4.  **证书错误**：缺少根 / 中间证书、企业 TLS 检查代理；
5.  **内存暴涨**：一次性读取大响应，改流式；
6.  **HTTP/2 相关问题**：代理或旧服务器不支持，强制 HTTP/1.1 对比。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [REST 与 API
    设计](https://junxnone.github.io/xwiki/#/0627_Network_REST_API)
  - [curl 与
    wget](https://junxnone.github.io/xwiki/#/0656_Network_Curl_Wget)
  - [连接池与心跳](https://junxnone.github.io/xwiki/#/0687_Network_Connection_Pool_Heartbeat)

## Reference

  - [Requests documentation](https://requests.readthedocs.io/)
  - [HTTPX](https://www.python-httpx.org/)
  - [Go net/http - Client and
    Transport](https://pkg.go.dev/net/http#Client)
  - [OkHttp](https://square.github.io/okhttp/)
  - [OWASP - SSRF Prevention Cheat
    Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
