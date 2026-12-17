-----

| Title     | Pandas UseCase loc\_iloc                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:03:58Z`                               |
| Updated @ | `2026-12-17T10:03:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/917) |

-----

# loc 与 iloc

`loc` 和 `iloc` 是 pandas 选取数据的两个主要入口：**`loc` 按标签，`iloc`
按位置**。分清两者可以避免大多数「取错行」的
bug。具体的行、列、单元格用例见
[列操作](0198_Pandas_UseCase_columns.md)、[行操作](0199_Pandas_UseCase_row.md)、[单元格操作](0200_Pandas_UseCase_xy.md)。

## 对比

|      | `loc`           | `iloc`                     |
| ---- | --------------- | -------------------------- |
| 依据   | 索引标签、列名         | 整数位置（从 0 开始）               |
| 切片   | **包含**结束标签      | **不包含**结束位置（同 Python）      |
| 布尔数组 | 支持（Series / 数组） | 只支持布尔**数组**，不支持带索引的 Series |
| 典型用途 | 业务含义明确的选取       | 取第 N 行、前 N 行               |

## 示例数据

``` python
import pandas as pd

df = pd.DataFrame(
    {"name": ["a", "b", "c", "d"], "age": [20, 30, 40, 50], "city": ["BJ", "SH", "BJ", "GZ"]},
    index=[10, 11, 12, 13],
)
```

## loc

``` python
df.loc[10]                       # 标签为 10 的行 -> Series
df.loc[[10, 12]]                 # 多行
df.loc[10:12]                    # 标签切片，包含 12 -> 三行
df.loc[10, "name"]               # 单元格
df.loc[10:12, ["name", "age"]]   # 行切片 + 列列表
df.loc[:, "age":"city"]          # 列切片，同样包含两端
df.loc[df["age"] > 25]           # 布尔条件
df.loc[df["age"] > 25, "name"]   # 条件 + 选列
```

## iloc

``` python
df.iloc[0]                       # 第 1 行
df.iloc[[0, 2]]                  # 第 1、3 行
df.iloc[0:2]                     # 位置 0、1，不含 2
df.iloc[0, 1]                    # 第 1 行第 2 列
df.iloc[:, [0, 2]]               # 第 1、3 列
df.iloc[-1]                      # 最后一行
df.iloc[::2]                     # 隔行
```

位置索引与 [NumPy 索引与切片](0897_Tools_Numpy_Indexing.md) 的规则一致。

## 用 loc 赋值

``` python
df.loc[df["age"] > 25, "city"] = "XX"        # 条件赋值
df.loc[10, "age"] = 21                       # 单元格
df.loc[14] = ["e", 60, "SZ"]                 # 新增一行（索引 14 不存在时）
df.loc[:, "flag"] = 0                        # 新增列
```

**一次性用 `loc[行, 列]` 赋值**，不要写成链式的 `df[df.age > 25]["city"] =
...`：后者在临时拷贝上赋值，原表不变，并触发
[SettingWithCopyWarning](0185_Pandas_Issues_SettingWithCopyWarning.md)。

## 整数索引的陷阱

当索引本身就是整数时，两者含义不同，很容易混：

``` python
df.loc[1]        # 找标签为 1 的行 -> KeyError（索引是 10~13）
df.iloc[1]       # 第 2 行，即标签 11
```

过滤后的 DataFrame 索引会变得不连续（如 `[3, 7, 9]`），此时想「取第一行」只能用 `iloc[0]`，`loc[0]`
会报错。需要重新编号时 `reset_index(drop=True)`，见 [set\_index 与
reset\_index](0919_Pandas_UseCase_set_index.md)。

## 基于条件取位置

``` python
import numpy as np
pos = np.flatnonzero(df["age"] > 25)     # 位置数组
df.iloc[pos]
```

`iloc` 接受布尔**数组**：`df.iloc[(df["age"] > 25).to_numpy()]`，传带索引的布尔 Series
会报错。

## 选取返回的类型

| 写法                   | 返回                    |
| -------------------- | --------------------- |
| `df.loc[10]`         | Series（一行）            |
| `df.loc[[10]]`       | DataFrame（一行，用列表保持二维） |
| `df.loc[:, "age"]`   | Series                |
| `df.loc[:, ["age"]]` | DataFrame             |

## 相关

  - 快速取单个标量：`df.at[10, "age"]`、`df.iat[0, 1]`，比 `loc` / `iloc` 更快；
  - 用表达式筛选行见 [query](0918_Pandas_UseCase_query.md)；
  - 条件筛选的更多写法见 [条件筛选](0201_Pandas_UseCase_condition.md)。

## Reference

  - [Indexing and selecting
    data](https://pandas.pydata.org/docs/user_guide/indexing.html)
  - [DataFrame.loc](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.loc.html)
