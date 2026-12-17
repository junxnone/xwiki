-----

| Title     | Pandas UseCase melt                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:08:04Z`                               |
| Updated @ | `2026-12-17T10:08:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/934) |

-----

# melt

`melt` 把**宽表转成长表**：将多个列「熔化」成「变量名 + 值」两列。它是 [pivot 与
pivot\_table](0933_Pandas_UseCase_pivot.md) 的逆操作，常用于整理成 tidy 数据，以便
`groupby`、绘图和建模。

## 宽表 → 长表

``` python
import pandas as pd

wide = pd.DataFrame({
    "name": ["a", "b"],
    "math": [90, 80],
    "eng": [70, 85],
    "phy": [60, 75],
})

long = wide.melt(id_vars="name", var_name="subject", value_name="score")
#   name subject  score
# 0    a    math     90
# 1    b    math     80
# 2    a     eng     70
# 3    b     eng     85
# 4    a     phy     60
# 5    b     phy     75
```

| 参数             | 说明                           |
| -------------- | ---------------------------- |
| `id_vars`      | 保持不动的标识列                     |
| `value_vars`   | 要熔化的列；不指定则是除 `id_vars` 外的所有列 |
| `var_name`     | 存放原列名的新列名（默认 `variable`）     |
| `value_name`   | 存放值的新列名（默认 `value`）          |
| `ignore_index` | 是否重新编号（默认 True）              |

``` python
wide.melt(id_vars="name", value_vars=["math", "eng"])   # 只熔化两科
```

## 为什么要转成长表

宽表里「科目」是列名，难以按科目统一处理；长表里它是一个普通列，很多操作变得自然：

``` python
long.groupby("subject")["score"].mean()          # 每科平均分
long[long["score"] >= 80]                        # 统一筛选
long.sort_values("score", ascending=False)
```

绘图库（seaborn、plotly）也偏好长表：

``` python
import seaborn as sns
sns.barplot(data=long, x="name", y="score", hue="subject")
```

绘图见 [Pandas 可视化](0189_Pandas_Visualization.md)。

## 时间列展开为行

很多报表把月份放在列上（`2024-01`、`2024-02`…），melt 之后得到时间序列：

``` python
sales = pd.DataFrame({"city": ["BJ", "SH"], "2024-01": [10, 20], "2024-02": [15, 25]})
ts = sales.melt(id_vars="city", var_name="month", value_name="sales")
ts["month"] = pd.to_datetime(ts["month"])
```

转换日期见 [类型转换 astype](0923_Pandas_UseCase_astype.md)。

## 多层列名

列是 MultiIndex 时：

``` python
df.melt(col_level=0)                              # 用某一层
df.columns.names = ["metric", "city"]
df.melt(ignore_index=False)                       # 两层名字都会成为新列
```

## wide\_to\_long：规则列名

列名有统一的「前缀 + 编号」模式（`score1`、`score2`…）时，用 `wide_to_long` 更方便：

``` python
d = pd.DataFrame({"id": [1, 2], "score1": [5, 6], "score2": [7, 8]})
pd.wide_to_long(d, stubnames="score", i="id", j="round")
#          score
# id round
# 1  1         5
# 2  1         6
# 1  2         7
# 2  2         8
```

## 往返转换

``` python
long.pivot(index="name", columns="subject", values="score").reset_index()
```

注意 `pivot` 后列名会变成 `subject`，需要 `columns.name = None`。往返后行 /
列顺序可能与原表不同，数据本身一致。

## melt 与 stack

两者都能宽转长，区别：

|      | `melt`         | `stack`                           |
| ---- | -------------- | --------------------------------- |
| 作用对象 | 普通列            | 列索引的某一层                           |
| 结果   | 平坦的长表（普通列）     | 带 MultiIndex 的 Series / DataFrame |
| 标识列  | 用 `id_vars` 指定 | 依赖行索引                             |

`stack` 的说明见 [stack 与
unstack](0935_Pandas_UseCase_stack_unstack.md)。有明确的标识列时 `melt`
更直观。

## 常见问题

| 现象                | 处理                                    |
| ----------------- | ------------------------------------- |
| 结果行数 = 原行数 × 熔化列数 | 正常，行数会放大                              |
| 熔化后 `value` 列类型混乱 | 熔化的列应是同类含义、同类型；类型不同先转换                |
| 值中有大量 NaN         | `long.dropna(subset=["value"])`       |
| 原行序丢失             | 熔化前加一列行号 `df["row"] = range(len(df))` |

## Reference

  - [DataFrame.melt](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.melt.html)
  - [pandas.wide\_to\_long](https://pandas.pydata.org/docs/reference/api/pandas.wide_to_long.html)
  - [Tidy Data (Hadley
    Wickham)](https://vita.had.co.nz/papers/tidy-data.pdf)
