-----

| Title     | Pandas UseCase apply                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:07Z`                               |
| Updated @ | `2026-12-17T10:04:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/921) |

-----

# apply map applymap

pandas
里有三个「对每个元素套函数」的方法，名字相似但作用范围不同：`Series.map`、`Series.apply`、`DataFrame.apply`，以及逐元素的
`DataFrame.map`（旧名 `applymap`）。它们灵活，但**比向量化慢得多**，先确认没有内置方法可用，见
[向量化代替循环](0906_Tools_Numpy_Vectorize.md)。

## 选择指南

| 方法                            | 作用对象 | 函数收到                        | 典型用途                      |
| ----------------------------- | ---- | --------------------------- | ------------------------- |
| `Series.map(arg)`             | 一列   | 单个值                         | 映射 / 替换 / 查表              |
| `Series.apply(func)`          | 一列   | 单个值                         | 逐值计算（与 `map` 接近）          |
| `DataFrame.apply(func, axis)` | 整个表  | 一整列（`axis=0`）或一整行（`axis=1`） | 按行 / 按列聚合或计算              |
| `DataFrame.map(func)`         | 整个表  | 单个值                         | 对所有单元格同样处理                |
| `DataFrame.applymap(func)`    | 同上   | 单个值                         | `map` 的旧名称，pandas 2.1 起弃用 |

## Series.map

``` python
import pandas as pd

s = pd.Series(["BJ", "SH", "GZ", "BJ"])

s.map({"BJ": "北京", "SH": "上海"})        # 字典映射，未匹配的变 NaN
s.map(str.lower)                            # 函数
s.map("City: {}".format)                    # 格式化字符串
s.map(lookup_series)                        # 用另一个 Series 的索引做查表
```

字典映射没覆盖的值会变成 NaN；想保留原值：

``` python
mapping = {"BJ": "北京", "SH": "上海"}
s.map(lambda x: mapping.get(x, x))
# 或者
s.replace(mapping)
```

## Series.apply

``` python
pd.Series([1, 2, 3]).apply(lambda x: x ** 2)
s.apply(len)
```

`Series.apply` 与 `map` 对单列几乎等价；区别是 `apply` 还能传额外参数 `args` /
`**kwargs`，并且当函数返回 Series 时能展开成 DataFrame。仅是逐值计算时，用 `map` 更直接。

## DataFrame.apply

``` python
df = pd.DataFrame({"a": [1, 2, 3], "b": [10, 20, 30]})

df.apply(sum)                    # axis=0（默认）：对每一列调用，得到每列结果
df.apply(lambda col: col.max() - col.min())

df.apply(lambda row: row["a"] + row["b"], axis=1)    # axis=1：对每一行调用
```

`axis` 的方向与 [聚合与 axis](0901_Tools_Numpy_Aggregation.md) 一致：`axis=0`
沿行方向处理（每次拿到一整列），`axis=1` 沿列方向处理（每次拿到一整行）。

### 返回多个值

函数返回 Series 时，结果是 DataFrame：

``` python
df.apply(lambda r: pd.Series({"sum": r["a"] + r["b"], "diff": r["b"] - r["a"]}), axis=1)
```

也可以用 `result_type="expand"` 展开列表 / 元组。

## DataFrame.map（原 applymap）

对每个单元格应用同一个函数：

``` python
df.map(lambda x: f"{x:.1f}")          # pandas 2.1+
df.applymap(lambda x: f"{x:.1f}")     # 旧版本，2.1 起发出 FutureWarning
```

## 优先用向量化

`apply(axis=1)` 对每一行调用一次 Python 函数，非常慢。下面是常见改写：

| 慢（逐行 apply）                                   | 快（向量化）                                                     |
| --------------------------------------------- | ---------------------------------------------------------- |
| `df.apply(lambda r: r["a"] + r["b"], axis=1)` | `df["a"] + df["b"]`                                        |
| `s.apply(lambda x: x if x > 0 else 0)`        | `s.clip(lower=0)` 或 `np.where`                             |
| `s.apply(lambda x: x.upper())`                | `s.str.upper()`，见 [str 向量化字符串](0922_Pandas_UseCase_str.md) |
| `s.apply(lambda x: "高" if x > 60 else "低")`   | `np.where(s > 60, "高", "低")`                               |
| 分段映射                                          | `pd.cut`，见 [分箱 cut qcut](0924_Pandas_UseCase_cut_qcut.md)  |
| `s.apply(pd.to_datetime)`                     | `pd.to_datetime(s)`                                        |

实在需要自定义逻辑时再用 `apply`，数据量大时考虑 `numba` 或先转为 NumPy 数组处理。

## 传参与进度

``` python
def add(x, n):
    return x + n

s.apply(add, args=(10,))
s.apply(add, n=10)
```

使用 `tqdm` 的 `progress_apply` 可以显示进度条（先 `tqdm.pandas()`）。

## 常见问题

| 现象                                                      | 原因                                       |
| ------------------------------------------------------- | ---------------------------------------- |
| 结果全是 NaN                                                | `map` 字典没有覆盖到值；或函数没有 `return`            |
| `apply` 很慢                                              | 逐行 `axis=1` 的 Python 调用开销，改向量化           |
| 在 `apply` 里修改了原表                                        | `apply` 传入的是视图/拷贝不确定，**不要在函数里修改入参**，返回新值 |
| `FutureWarning: DataFrame.applymap has been deprecated` | 改用 `DataFrame.map`                       |

## Reference

  - [Series.map](https://pandas.pydata.org/docs/reference/api/pandas.Series.map.html)
  - [DataFrame.apply](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.apply.html)
  - [DataFrame.map](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.map.html)
