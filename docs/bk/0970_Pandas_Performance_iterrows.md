-----

| Title     | Pandas Performance iterrows                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:24:54Z`                               |
| Updated @ | `2026-12-17T10:24:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/970) |

-----

# 向量化与避免 iterrows

pandas 慢，绝大多数时候不是 pandas 本身慢，而是**用 Python
循环逐行处理**。`iterrows`、`apply(axis=1)`、`for i in
range(len(df))` 都会触发解释器的逐行开销，比向量化操作慢 **1\~3 个数量级**。通用的向量化思想见
[向量化代替循环](0906_Tools_Numpy_Vectorize.md)，本文聚焦 pandas
的具体改写。

## 为什么 iterrows 慢

`iterrows()` 对每一行**构造一个新的 Series 对象**（包含索引、dtype
推断），并且把整行的类型统一提升（整数、浮点、字符串混合会变
`object`）。大表上这是巨大的开销。

``` python
import pandas as pd
import numpy as np

df = pd.DataFrame({"a": np.random.rand(100_000), "b": np.random.rand(100_000)})

# 慢：逐行
out = []
for _, row in df.iterrows():
    out.append(row["a"] + row["b"])
df["c"] = out

# 快：向量化
df["c"] = df["a"] + df["b"]
```

在 Jupyter 中用 `%timeit` 对比（见 [Notebook
基本操作](0887_Tools_Jupyter_Notebook_Basics.md)），差距通常是百倍以上。

## 速度阶梯（由慢到快）

| 方式                         | 相对速度             | 说明                      |
| -------------------------- | ---------------- | ----------------------- |
| `iterrows()`               | 1×（最慢）           | 每行建 Series              |
| `apply(f, axis=1)`         | 约 1\~2×          | 仍是逐行 Python 调用          |
| `itertuples()`             | 约 10\~50×        | 不建 Series，返回 namedtuple |
| `zip(df.a, df.b)` / 列表推导   | 约 50\~100×       | 直接遍历底层数组                |
| `Series.map` / `apply`（逐值） | 约 20×            | 单列逐值                    |
| **向量化（列运算 / 内置方法）**        | **约 100\~1000×** | 在 C 层循环                 |
| NumPy / `numba`            | 同上或更快            | 复杂逻辑                    |

## 常见改写

### 算术与比较

``` python
df["total"] = df["price"] * df["qty"]
df["is_big"] = df["total"] > 1000
```

### 条件分支

``` python
# 慢
df["grade"] = df.apply(lambda r: "A" if r["score"] >= 90 else "B" if r["score"] >= 60 else "C", axis=1)

# 快：np.select / np.where / pd.cut
df["grade"] = np.select([df["score"] >= 90, df["score"] >= 60], ["A", "B"], default="C")
df["grade"] = pd.cut(df["score"], [-np.inf, 60, 90, np.inf], labels=["C", "B", "A"], right=False)
```

分段也见 [分箱 cut qcut](0924_Pandas_UseCase_cut_qcut.md)。

### 字符串

``` python
df["name"].str.upper()                  # 而不是 apply(lambda s: s.upper())
df["domain"] = df["email"].str.split("@").str[1]
```

见 [str 向量化字符串](0922_Pandas_UseCase_str.md)。

### 查表映射

``` python
df["city_name"] = df["city_id"].map(city_dict)          # 而不是逐行查字典
df = df.merge(city_table, on="city_id", how="left")     # 大映射表用 merge，见 merge 与 join 类型
```

### 依赖前一行的计算

``` python
df["prev"] = df["x"].shift(1)
df["diff"] = df["x"].diff()
df["cum"] = df["x"].cumsum()
df["ma"] = df["x"].rolling(7).mean()
```

见 [shift 与差分](0946_Pandas_TimeSeries_shift_diff.md)、[rolling 与
expanding](0945_Pandas_TimeSeries_rolling.md)。

### 分组内计算

``` python
df["share"] = df["sales"] / df.groupby("city")["sales"].transform("sum")      # 而不是对每个分组 for 循环
```

见 [transform 与 filter](0940_Pandas_UseCase_transform_filter.md)。

### 两两比较、距离

用广播代替双重循环，见 [广播](0899_Tools_Numpy_Broadcasting.md)。

## 不得不逐行时

### itertuples

``` python
for row in df.itertuples(index=False):
    process(row.a, row.b)               # 用属性访问，比 row["a"] 快
```

### zip 列

``` python
for a, b in zip(df["a"], df["b"]):
    ...
result = [f(a, b) for a, b in zip(df["a"], df["b"])]
```

### 转成 NumPy 再加速

``` python
a = df["a"].to_numpy()
b = df["b"].to_numpy()

from numba import njit

@njit
def f(a, b):
    out = np.empty_like(a)
    for i in range(len(a)):         # numba 把循环编译成机器码
        out[i] = a[i] * b[i] if a[i] > 0.5 else 0.0
    return out

df["c"] = f(a, b)
```

有依赖的递推（如状态机、路径依赖）难以向量化时，`numba` 是首选。

## 不要在循环里修改 DataFrame

``` python
# 极慢：每次 loc 赋值 / concat 都可能触发拷贝
for i in range(len(df)):
    df.loc[i, "c"] = df.loc[i, "a"] * 2

# 先收集再一次性生成
rows = [{"id": i, "v": i * 2} for i in range(100_000)]
df2 = pd.DataFrame(rows)
```

  - 逐行 `df = pd.concat([df, new_row])` 是 O(N²)，先把行放进 list，最后拼一次，见
    [concat](0931_Pandas_UseCase_concat.md)；
  - 逐个单元格赋值慢，且容易触发 [链式赋值与
    Copy-on-Write](0937_Pandas_Issues_CopyOnWrite.md) 相关警告。

## 先测量再优化

``` python
%timeit df["a"] + df["b"]
%prun -l 10 slow_function(df)                 # 查看耗时分布
```

``` python
import time
t0 = time.perf_counter()
...
print(f"{time.perf_counter() - t0:.2f}s")
```

只优化**真正的瓶颈**。数据只有几千行时，写清晰的代码比榨取性能更重要。

## 检查清单

1.  能否直接用列运算？
2.  内置方法（`str.`、`dt.`、`map`、`cut`、`np.where`）能否替代 `apply`？
3.  能否用 `merge` / `groupby` / `transform` 代替循环？
4.  是否必须逐行？是则 `itertuples` / `zip`，必要时 `numba`；
5.  数据是否太大？见 [分块读取 chunksize](0972_Pandas_Performance_chunksize.md) 与
    [category 类型节省内存](0971_Pandas_Performance_category.md)。

## Reference

  - [Enhancing
    performance](https://pandas.pydata.org/docs/user_guide/enhancingperf.html)
  - [numba](https://numba.pydata.org/)
