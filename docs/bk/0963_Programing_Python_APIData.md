-----

| Title     | Programing Python APIData                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:20:56Z`                               |
| Updated @ | `2026-12-17T10:20:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/963) |

-----

# API 数据获取

很多数据源以 **HTTP API**（多为 REST + JSON）提供数据：天气、金融、公开数据平台、内部服务。相比
[网页抓取](0962_Programing_Python_WebScraping.md)，API
返回的是结构化数据，稳定、规范、合法性更清晰，是首选方案。

## 基本请求

``` python
import requests

resp = requests.get(
    "https://api.example.com/v1/items",
    params={"category": "book", "limit": 100},       # 自动拼接成 ?category=book&limit=100
    headers={"Accept": "application/json"},
    timeout=10,
)
resp.raise_for_status()
data = resp.json()
```

| 方法              | 用途        | 参数位置                          |
| --------------- | --------- | ----------------------------- |
| `GET`           | 查询        | `params=`（URL 查询串）            |
| `POST`          | 创建 / 复杂查询 | `json=`（JSON 请求体）、`data=`（表单） |
| `PUT` / `PATCH` | 更新        | 同 POST                        |
| `DELETE`        | 删除        |                               |

``` python
requests.post(url, json={"query": "abc"}, headers=h, timeout=10)
```

## 认证

| 方式                    | 写法                                             |
| --------------------- | ---------------------------------------------- |
| API Key（请求头）          | `headers={"X-API-Key": key}`                   |
| API Key（查询参数）         | `params={"api_key": key}`                      |
| Bearer Token / OAuth2 | `headers={"Authorization": f"Bearer {token}"}` |
| Basic Auth            | `auth=("user", "password")`                    |

**密钥不要写在代码里**，也不要提交到 Git：

``` python
import os
key = os.environ["API_KEY"]            # 从环境变量读取
```

## JSON → DataFrame

``` python
import pandas as pd

df = pd.DataFrame(data["items"])                      # 结构平坦
df = pd.json_normalize(data["items"], sep="_")        # 有嵌套字典，展平
```

嵌套结构、列表展开见 [读写
JSON](0912_Pandas_UseCase_IO_JSON.md)、[explode](0936_Pandas_UseCase_explode.md)。

## 分页

API 几乎都分页，要循环取完：

### 页码 / offset

``` python
import time

rows, page = [], 1
while True:
    r = requests.get(url, params={"page": page, "per_page": 100}, headers=h, timeout=10)
    r.raise_for_status()
    items = r.json()["items"]
    if not items:
        break
    rows.extend(items)
    page += 1
    time.sleep(0.2)
df = pd.json_normalize(rows)
```

### 游标（cursor / next 链接）

``` python
next_url = url
while next_url:
    r = requests.get(next_url, headers=h, timeout=10)
    body = r.json()
    rows.extend(body["data"])
    next_url = body.get("next")             # 或从 r.links["next"]["url"] 读取 GitHub 风格的 Link 头
```

## 限流与重试

| 状态码       | 含义        | 处理                      |
| --------- | --------- | ----------------------- |
| 401 / 403 | 未认证 / 无权限 | 检查密钥与权限                 |
| 404       | 资源不存在     | 检查路径                    |
| 429       | 请求太频繁     | 读 `Retry-After` 头，等待后重试 |
| 5xx       | 服务端错误     | 指数退避重试                  |

``` python
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

s = requests.Session()
s.headers.update(h)
s.mount("https://", HTTPAdapter(max_retries=Retry(total=5, backoff_factor=0.5,
        status_forcelist=[429, 500, 502, 503, 504], respect_retry_after_header=True)))
r = s.get(url, timeout=10)
```

## 并发（谨慎）

遵守服务方的限流策略。小批量并发可以用线程池：

``` python
from concurrent.futures import ThreadPoolExecutor

def fetch(i):
    return s.get(f"{url}/{i}", timeout=10).json()

with ThreadPoolExecutor(max_workers=5) as ex:
    results = list(ex.map(fetch, ids))
```

异步方式（`httpx` + `asyncio`）适合大量请求，见
[Asyncio](0689_Network_Python_Socket_Asyncio.md)。

## 缓存与增量更新

  - 把原始响应存下来（JSON 文件 / 数据库），之后只拉新数据，减少请求和费用；
  - 用 `If-Modified-Since` / `ETag` 或「最后更新时间」参数做增量；
  - 开发阶段用 `requests-cache` 缓存响应。

<!-- end list -->

``` python
df.to_parquet("items.parquet")                 # 见读写 Parquet
```

存储方案见 [读写
Parquet](0913_Pandas_UseCase_IO_Parquet.md)、[SQLite](0965_Programing_database_SQLite.md)。

## 数据质量检查

API 返回的数据同样要体检：

``` python
df.info()                                  # 类型与缺失，见 head tail info describe
df["created_at"] = pd.to_datetime(df["created_at"], utc=True)     # 时间多为 UTC / ISO 8601
df.duplicated("id").sum()                  # 分页过程中数据变化可能产生重复
```

时间解析与时区见 [datetime 解析
to\_datetime](0942_Pandas_TimeSeries_to_datetime.md)、[时区处理](0947_Pandas_TimeSeries_Timezone.md)。

## 示例：公开 API → 图表

``` python
r = requests.get("https://api.github.com/repos/pandas-dev/pandas/stargazers",
                 params={"per_page": 100}, headers={"Accept": "application/vnd.github+json"}, timeout=10)
```

GitHub API 未认证每小时 60 次，带 token 为 5000 次，需要关注限流。

## 常见问题

| 现象                | 处理                                                             |
| ----------------- | -------------------------------------------------------------- |
| `JSONDecodeError` | 返回的不是 JSON（错误页、HTML）；先看 `resp.status_code` 与 `resp.text[:200]` |
| `SSLError`        | 证书 / 代理问题；不要简单 `verify=False`，企业代理下配置 `REQUESTS_CA_BUNDLE`     |
| 中文乱码              | 一般 JSON 是 UTF-8，检查 `resp.encoding`                             |
| 数据量大内存不足          | 流式处理 / 分批写入文件，不要全部堆在内存里                                        |
| 超时                | 设置 `timeout=(连接超时, 读取超时)`                                      |
| 返回字段缺失            | 用 `.get()`，API 版本升级可能改字段                                       |

## Reference

  - [Requests
    Quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/)
  - [HTTP status codes
    (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
  - [httpx](https://www.python-httpx.org/)
