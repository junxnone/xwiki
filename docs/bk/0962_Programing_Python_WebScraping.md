-----

| Title     | Programing Python WebScraping                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:20:54Z`                               |
| Updated @ | `2026-12-17T10:20:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/962) |

-----

# 网页抓取 requests 与 BeautifulSoup

网页抓取（web scraping）是从网页 HTML 中提取结构化数据的过程。Python 经典组合：**requests**
负责下载页面，**BeautifulSoup**（bs4）负责解析 HTML。表格类数据还可以直接用
`pandas.read_html`。若网站提供 API，应优先使用 API，见 [API
数据获取](0963_Programing_Python_APIData.md)。

## 先守规矩

  - 查看站点的
    `robots.txt`（`https://example.com/robots.txt`）与服务条款，不抓取禁止的路径和个人隐私数据；
  - **控制频率**：加 `time.sleep`，不要并发轰炸服务器；
  - 标明身份：设置合理的 `User-Agent`；
  - 有公开 API、数据集下载时优先使用，不要抓取页面。

## 安装

``` bash
pip install requests beautifulsoup4 lxml
```

## 下载页面

``` python
import requests

headers = {"User-Agent": "Mozilla/5.0 (compatible; MyResearchBot/1.0; +mailto:me@example.com)"}
resp = requests.get("https://example.com/list", headers=headers, timeout=10)
resp.raise_for_status()                 # 4xx / 5xx 时抛异常
resp.encoding = resp.apparent_encoding  # 中文页面乱码时用 apparent_encoding 重新判断编码
html = resp.text
```

| 检查点                  | 说明                                    |
| -------------------- | ------------------------------------- |
| `timeout`            | **必须设置**，否则可能无限等待                     |
| `status_code`        | 200 成功；403 被拒绝；429 请求太频繁              |
| `resp.encoding`      | 乱码时调整，或直接用 `resp.content` 交给 bs4 自动检测 |
| `requests.Session()` | 复用连接和 Cookie，多次请求同一站点时使用              |

## 解析：BeautifulSoup

``` python
from bs4 import BeautifulSoup

soup = BeautifulSoup(html, "lxml")            # 解析器：lxml 快；html.parser 内置

soup.title.get_text(strip=True)
soup.find("div", class_="content")            # 第一个匹配
soup.find_all("a", href=True)                 # 所有带 href 的链接
soup.select("ul.items > li a")                # CSS 选择器（推荐）
soup.select_one("#price").get_text(strip=True)
```

| 需求         | 写法                                                 |
| ---------- | -------------------------------------------------- |
| 取文本        | `el.get_text(strip=True)`                          |
| 取属性        | `el["href"]`、`el.get("src")`                       |
| 相对 → 绝对链接  | `urllib.parse.urljoin(base_url, href)`             |
| 父 / 子 / 兄弟 | `el.parent`、`el.children`、`el.find_next_sibling()` |

## 抓取列表并整理为 DataFrame

``` python
import pandas as pd

rows = []
for li in soup.select("ul.items > li"):
    rows.append({
        "title": li.select_one("h3").get_text(strip=True),
        "price": li.select_one(".price").get_text(strip=True),
        "url": li.select_one("a")["href"],
    })

df = pd.DataFrame(rows)
df["price"] = pd.to_numeric(df["price"].str.replace(r"[^\d.]", "", regex=True), errors="coerce")
```

清洗价格等文本字段见 [正则清洗文本](0930_Pandas_UseCase_RegexClean.md)，类型转换见 [类型转换
astype](0923_Pandas_UseCase_astype.md)。

### 翻页

``` python
import time

all_rows = []
for page in range(1, 6):
    r = requests.get("https://example.com/list", params={"page": page}, headers=headers, timeout=10)
    r.raise_for_status()
    all_rows += parse(r.text)           # parse 把 HTML 转成字典列表
    time.sleep(1)                       # 礼貌间隔
df = pd.DataFrame(all_rows)
```

## 表格：read\_html

页面里的 `<table>` 可以直接读成 DataFrame：

``` python
from io import StringIO
tables = pd.read_html(StringIO(html))         # 返回 DataFrame 列表
tables = pd.read_html(url, match="价格")       # 只保留含有关键字的表
df = tables[0]
```

需要 `lxml` 或 `bs4 + html5lib`。图片中的表格识别见
[表格识别工具](0240_X_SheetOCRTools.md)。

## 动态网页

页面内容由 JavaScript 加载时，`requests` 拿到的 HTML 里没有数据。办法依次为：

1.  浏览器开发者工具 → Network → XHR / Fetch，找到**真正返回数据的接口**（通常是 JSON），直接请求它，见
    [API 数据获取](0963_Programing_Python_APIData.md)；
2.  用无头浏览器（Playwright、Selenium）渲染后再解析；
3.  页面里嵌入的 JSON（`<script type="application/ld+json">` 或 `window.__DATA__
    = {...}`）可以用正则提取后 `json.loads`，见
    [json](0292_Programing_Python_json.md)。

## 健壮性

``` python
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

s = requests.Session()
s.headers.update(headers)
s.mount("https://", HTTPAdapter(max_retries=Retry(total=3, backoff_factor=1, status_forcelist=[429, 500, 502, 503])))
```

  - 缓存已下载的页面（`requests-cache`），调试解析逻辑时不必重复请求；
  - 选择器写得过于依赖层级会在页面改版后失效，优先使用有语义的 class / id / 属性；
  - 对每个字段做空值判断：`el = li.select_one(".x"); val = el.get_text(strip=True)
    if el else None`；
  - 保存原始 HTML，解析失败时能复盘。

## 存储

抓取结果先落盘再分析：

``` python
df.to_csv("items.csv", index=False, encoding="utf-8-sig")
df.to_parquet("items.parquet")
```

编码问题见 [CSV 与编码问题](0967_Programing_Python_FileFormat_CSV.md)，数据库存储见
[SQLite](0965_Programing_database_SQLite.md)。

## 常见问题

| 现象       | 处理                                       |
| -------- | ---------------------------------------- |
| 返回 403   | 缺少 `User-Agent`，或被反爬；降低频率，勿绕过明确的访问限制     |
| 中文乱码     | `resp.encoding = resp.apparent_encoding` |
| 选择器找不到元素 | 页面是 JS 渲染的，检查 `html` 里是否有目标内容            |
| 请求偶尔超时   | 重试 + 退避                                  |
| 抓到的是登录页  | 需要登录会话；确认你有权限访问并遵守条款                     |

## Reference

  - [Requests](https://requests.readthedocs.io/)
  - [Beautiful
    Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
  - [pandas.read\_html](https://pandas.pydata.org/docs/reference/api/pandas.read_html.html)
