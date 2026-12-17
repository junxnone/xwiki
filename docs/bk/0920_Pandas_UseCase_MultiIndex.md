-----

| Title     | Pandas UseCase MultiIndex                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:05Z`                               |
| Updated @ | `2026-12-17T10:04:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/920) |

-----

# MultiIndex

MultiIndex（多级索引）让行或列拥有**多个层级**的标签，用来表示「地区 → 城市」「年份 → 季度」这类层级结构。它是
`groupby` 多键聚合、`pivot_table`、`stack/unstack` 结果的常见形态。单层索引的基础见
[set\_index 与 reset\_index](0919_Pandas_UseCase_set_index.md)。

## 创建

``` python
import pandas as pd

df = pd.DataFrame({
    "year": [2023, 2023, 2024, 2024],
    "city": ["BJ", "SH", "BJ", "SH"],
    "sales": [100, 80, 120, 90],
})

mi = df.set_index(["year", "city"])
#             sales
# year city
# 2023 BJ       100
#      SH        80
# 2024 BJ       120
#      SH        90
```

也可以直接构造：

``` python
pd.MultiIndex.from_tuples([(2023, "BJ"), (2023, "SH")], names=["year", "city"])
pd.MultiIndex.from_product([[2023, 2024], ["BJ", "SH"]], names=["year", "city"])   # 笛卡尔积
pd.MultiIndex.from_frame(df[["year", "city"]])
```

## 选取数据

``` python
mi.loc[2023]                       # 第一层 = 2023 -> 子表（city 作索引）
mi.loc[(2023, "BJ")]               # 精确到两层 -> Series
mi.loc[(2023, "BJ"), "sales"]      # 单值
mi.loc[[2023, 2024]]               # 第一层多值
mi.loc[(slice(None), "BJ"), :]     # 第一层全部，第二层 BJ
```

跨层选取更方便的写法：

``` python
mi.xs("BJ", level="city")                          # 按层级名选择，返回去掉该层的表
mi.xs("BJ", level="city", drop_level=False)        # 保留该层级
mi.query("city == 'BJ' and year > 2023")           # 索引层名可直接在 query 中使用
```

用 `query` 时层名等同于列名，见 [query](0918_Pandas_UseCase_query.md)。

### 切片需要排序

范围切片要求索引已按字典序排序，否则会报 `UnsortedIndexError`：

``` python
mi = mi.sort_index()
mi.loc[2023:2024]
mi.loc[(2023, "BJ"):(2024, "BJ")]
```

用 `mi.index.is_monotonic_increasing` 检查是否有序。

## 层级操作

``` python
mi.index.names                    # ['year', 'city']
mi.index.get_level_values("city")  # 取某一层的值
mi.index.levels                   # 每层的唯一值

mi.swaplevel("year", "city")      # 交换层级顺序
mi.reorder_levels(["city", "year"])
mi.sort_index(level="city")       # 按某层排序
mi.droplevel("year")              # 删除一层
mi.rename_axis(index={"year": "y"})
```

## 与列互转

``` python
mi.reset_index()                   # 所有层级还原为列
mi.reset_index(level="city")       # 只还原一层
```

## 聚合与展开

按某一层做聚合：

``` python
mi.groupby(level="year").sum()
```

把一层索引转成列名（长表 → 宽表），再转回去：

``` python
wide = mi["sales"].unstack("city")
#       BJ  SH
# year
# 2023  100  80
# 2024  120  90

wide.stack()                       # 宽表 → 长表
```

`unstack` / `stack` 的更多用法属于重塑范畴，通常与 `pivot_table` 配合。

## 列上的 MultiIndex

多级表头常出现在 `agg` 的多聚合结果和 Excel 读取中：

``` python
res = df.groupby("city").agg({"sales": ["sum", "mean"]})
# 列是 MultiIndex: (sales, sum) (sales, mean)

res.columns = ["_".join(c) for c in res.columns]      # 展平成单层
res["sales"]["sum"]                                   # 逐层取列
res[("sales", "sum")]                                 # 元组取列
```

读取多级表头的 Excel：`pd.read_excel(path, header=[0, 1])`，见 [读写
Excel](0911_Pandas_UseCase_IO_Excel.md)。

## 何时用，何时不用

| 适合                  | 不适合                                |
| ------------------- | ---------------------------------- |
| 层级天然存在，需要按层汇总       | 只是为了「看起来整齐」                        |
| `groupby` 多键结果的后续处理 | 需要频繁按单列筛选（用普通列更简单）                 |
| 配合 `unstack` 做透视    | 要导出到 csv / 交给别人使用（先 `reset_index`） |

多级索引的代码可读性较差，实践中常见做法是：分析过程中用，输出前 `reset_index()` 还原成平坦的表。

## 常见问题

| 现象                                                | 处理                                                      |
| ------------------------------------------------- | ------------------------------------------------------- |
| `UnsortedIndexError`                              | 先 `sort_index()`                                        |
| `KeyError`                                        | 元组层数不对，或某层的值不存在；用 `xs` 指定层名                             |
| `PerformanceWarning: indexing past lexsort depth` | 索引未排序导致，排序即可                                            |
| 列名变成元组                                            | `columns = ["_".join(map(str, c)) for c in df.columns]` |

## Reference

  - [MultiIndex / advanced
    indexing](https://pandas.pydata.org/docs/user_guide/advanced.html)
  - [pandas.MultiIndex](https://pandas.pydata.org/docs/reference/api/pandas.MultiIndex.html)
