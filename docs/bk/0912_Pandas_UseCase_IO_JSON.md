-----

| Title     | Pandas UseCase IO JSON                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:00:42Z`                               |
| Updated @ | `2026-12-17T10:00:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/912) |

-----

# 读写 JSON

JSON 是 Web API 与配置文件的通用格式，数据常常是**嵌套**的，不像 csv 那样天然是二维表。pandas 提供
`read_json` / `to_json` 处理结构规整的 JSON，嵌套结构则用 `json_normalize` 展平。Python
自带的 json 模块见 [json](0292_Programing_Python_json.md)，其他格式总览见
[读写文件](0188_Pandas_UseCase_IO.md)。

## 读取

``` python
import pandas as pd

df = pd.read_json("data.json")
df = pd.read_json('[{"a":1,"b":2},{"a":3,"b":4}]')     # 新版本建议包一层 StringIO
```

`orient` 参数决定 JSON 的结构：

| orient        | JSON 结构                     | 示例                                                         |
| ------------- | --------------------------- | ---------------------------------------------------------- |
| `records`     | 对象列表（最常见）                   | `[{"a":1,"b":2},{"a":3,"b":4}]`                            |
| `columns`（默认） | 外层是列名                       | `{"a":{"0":1,"1":3},"b":{"0":2,"1":4}}`                    |
| `index`       | 外层是行索引                      | `{"0":{"a":1,"b":2},"1":{"a":3,"b":4}}`                    |
| `split`       | 分开存放 columns / index / data | `{"columns":["a","b"],"index":[0,1],"data":[[1,2],[3,4]]}` |
| `values`      | 只有数据                        | `[[1,2],[3,4]]`                                            |

读取时 `orient` 要与实际结构一致，否则结果错位或报错。

## 写出

``` python
df.to_json("out.json", orient="records", force_ascii=False, indent=2)
```

| 参数                  | 说明                        |
| ------------------- | ------------------------- |
| `orient="records"`  | 最通用，易于被其他语言读取             |
| `force_ascii=False` | 保留中文，不转成 `\uXXXX`         |
| `indent`            | 缩进，便于阅读                   |
| `date_format="iso"` | 日期按 ISO 8601 输出（默认是毫秒时间戳） |
| `lines=True`        | 每行一个 JSON 对象（JSON Lines）  |

## JSON Lines（ndjson）

日志、大数据集常用 JSON Lines：每行一条独立的 JSON，可以流式处理。

``` python
df.to_json("out.jsonl", orient="records", lines=True, force_ascii=False)

df = pd.read_json("out.jsonl", lines=True)

# 分块处理大文件
for chunk in pd.read_json("big.jsonl", lines=True, chunksize=100_000):
    handle(chunk)
```

## 嵌套 JSON：json\_normalize

API 返回的数据常带有嵌套字典和列表：

``` python
import json
data = json.loads("""
[
  {"id": 1, "user": {"name": "Alice", "age": 25}, "tags": ["a", "b"]},
  {"id": 2, "user": {"name": "Bob",   "age": 30}, "tags": []}
]
""")

pd.json_normalize(data)
#    id user.name  user.age    tags
# 0   1     Alice        25  [a, b]
# 1   2       Bob        30      []
```

  - 嵌套字典会被展平成 `user.name` 这样的列名，可用 `sep="_"` 改分隔符；
  - 列表不会自动展平，需要用 `explode` 展开成多行；

### 展开列表中的记录

``` python
data = [
    {"order": 1, "items": [{"sku": "A", "qty": 2}, {"sku": "B", "qty": 1}]},
    {"order": 2, "items": [{"sku": "C", "qty": 5}]},
]
pd.json_normalize(data, record_path="items", meta="order")
#   sku  qty  order
# 0   A    2      1
# 1   B    1      1
# 2   C    5      2
```

`record_path` 指定要展开的列表路径，`meta` 指定要带上的上层字段。

### 把列表列展开成多行

``` python
df = pd.DataFrame({"id": [1, 2], "tags": [["a", "b"], []]})
df.explode("tags")
```

## 读取 API 数据

``` python
import requests
resp = requests.get("https://api.example.com/items", timeout=10)
resp.raise_for_status()
df = pd.json_normalize(resp.json()["data"])
```

## 常见问题

| 现象                          | 处理                                                           |
| --------------------------- | ------------------------------------------------------------ |
| `ValueError: Trailing data` | 实际是 JSON Lines，加 `lines=True`                                |
| 中文显示成 `中文`                  | 写出时 `force_ascii=False`                                      |
| 日期变成大整数                     | 读入后 `pd.to_datetime(s, unit="ms")`；写出时 `date_format="iso"`   |
| 嵌套列还是 dict                  | 用 `json_normalize` 展平；或 `df["col"].apply(pd.Series)`         |
| 数字列被读成字符串                   | `dtype` 参数或读后 `astype`，见 [dtype 与类型系统](0909_Pandas_dtype.md) |

## Reference

  - [pandas.read\_json](https://pandas.pydata.org/docs/reference/api/pandas.read_json.html)
  - [pandas.json\_normalize](https://pandas.pydata.org/docs/reference/api/pandas.json_normalize.html)
  - [JSON Lines](https://jsonlines.org/)
