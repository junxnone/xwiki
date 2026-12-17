-----

| Title     | Pandas UseCase explode                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:08:08Z`                               |
| Updated @ | `2026-12-17T10:08:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/936) |

-----

# explode

`explode` 把单元格里的**列表（或类列表）展开成多行**：一行里有 3 个元素，就变成 3
行，其他列的值复制。它是处理标签、多选项、JSON
数组字段的标准工具。

## 基本用法

``` python
import pandas as pd

df = pd.DataFrame({
    "id": [1, 2, 3],
    "tags": [["a", "b"], ["c"], []],
})

df.explode("tags")
#    id tags
# 0   1    a
# 0   1    b
# 1   2    c
# 2   3  NaN
```

  - 每个列表元素变成一行，其他列复制；
  - 空列表变成一行 NaN；
  - **索引会被复制**（0, 0, 1, 2），需要连续编号时 `ignore_index=True`；
  - 展开后列的 dtype 是 `object`，必要时再转换，见 [类型转换
    astype](0923_Pandas_UseCase_astype.md)。

<!-- end list -->

``` python
df.explode("tags", ignore_index=True)
df.explode("tags").dropna(subset=["tags"])        # 去掉空列表产生的 NaN
```

## 多列同时展开

pandas 1.3+ 支持传列表，要求各列在同一行里的**元素个数相同**：

``` python
d = pd.DataFrame({"id": [1], "a": [[1, 2]], "b": [["x", "y"]]})
d.explode(["a", "b"])
#    id  a  b
# 0   1  1  x
# 0   1  2  y
```

个数不一致会报 `ValueError: columns must have matching element counts`。

## 字符串 → 列表 → 多行

数据中常见「用分隔符拼在一起的多值字段」：

``` python
df = pd.DataFrame({"id": [1, 2], "tags": ["a,b,c", "d"]})

df.assign(tags=df["tags"].str.split(",")).explode("tags")
```

先 `str.split` 得到列表，再 `explode`，分割方法见 [str
向量化字符串](0922_Pandas_UseCase_str.md)；有首尾空格时再 `.str.strip()`。

## 展开后做统计

``` python
exploded = df.assign(tags=df["tags"].str.split(",")).explode("tags")

exploded["tags"].value_counts()                  # 每个标签出现次数，见 value_counts
exploded.groupby("tags")["id"].nunique()         # 每个标签涉及多少个 id
```

这是统计「多选题各选项被选次数」「文章标签热度」的典型流程，计数方法见
[value\_counts](0916_Pandas_UseCase_value_counts.md)。

## 还原：多行 → 列表

``` python
exploded.groupby("id")["tags"].agg(list)
exploded.groupby("id")["tags"].agg(",".join)      # 拼回字符串（需无 NaN）
```

## 展开嵌套 JSON 中的列表

接口返回的 JSON 里的数组字段：

``` python
data = [{"order": 1, "items": [{"sku": "A", "qty": 2}, {"sku": "B", "qty": 1}]}]

df = pd.DataFrame(data).explode("items", ignore_index=True)
df = pd.concat([df.drop(columns="items"), pd.json_normalize(df["items"])], axis=1)
#    order sku  qty
# 0      1   A    2
# 1      1   B    1
```

先 `explode` 把列表拆成行，再用 `json_normalize` 把字典展开成列，详见 [读写
JSON](0912_Pandas_UseCase_IO_JSON.md)；两步也可以直接用 `json_normalize(data,
record_path=..., meta=...)` 一步完成。

## 与哑变量的关系

要把「多值字段」变成 0/1 的多个列（one-hot），用 `str.get_dummies`：

``` python
df["tags"].str.get_dummies(sep=",")
#    a  b  c  d
# 0  1  1  1  0
# 1  0  0  0  1
```

| 需求                | 方法                     |
| ----------------- | ---------------------- |
| 统计每个值出现多少次，或按值做分组 | `explode`（长格式）         |
| 用于机器学习的特征矩阵       | `str.get_dummies`（宽格式） |

## 注意

  - 行数会膨胀：展开后的行数是各单元格元素个数之和；之后若对**其他数值列求和**，会被重复计算，应先去重或在展开前聚合；
  - 展开列如果是**字符串**而不是列表，`explode` 不会拆分，原样返回；
  - 元素是 `set` 或 `tuple` 时：`tuple` 可展开，`set` 在新版本也可，但无序，建议先转 `list`；
  - 展开后常需要去重，见 [去重
    drop\_duplicates](0928_Pandas_UseCase_drop_duplicates.md)。

## Reference

  - [DataFrame.explode](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.explode.html)
  - [Series.str.get\_dummies](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.get_dummies.html)
