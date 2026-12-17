-----

| Title     | Pandas UseCase set\_index                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:03Z`                               |
| Updated @ | `2026-12-17T10:04:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/919) |

-----

# set\_index 与 reset\_index

索引（Index）是 DataFrame 的行标签。`set_index` 把某一列提升为索引，`reset_index`
把索引还原成普通列。二者配合用于对齐、查找、分组和时间序列处理。索引的基础操作见 [Index
操作](0202_Pandas_UseCase_Index.md)。

## 示例数据

``` python
import pandas as pd

df = pd.DataFrame({
    "id": [101, 102, 103],
    "name": ["a", "b", "c"],
    "score": [90, 85, 70],
})
```

## set\_index

``` python
df2 = df.set_index("id")
#      name  score
# id
# 101     a     90
# 102     b     85
# 103     c     70

df2.loc[102]                 # 直接按 id 取行，见 loc 与 iloc
```

| 参数                      | 说明                        |
| ----------------------- | ------------------------- |
| `keys`                  | 列名或列名列表（多列 → MultiIndex）  |
| `drop=True`             | 默认把该列从数据中移除；`False` 则保留一份 |
| `append=True`           | 在现有索引基础上追加，而不是替换          |
| `inplace=True`          | 原地修改（不推荐，不利于链式写法）         |
| `verify_integrity=True` | 检查索引是否有重复，有则报错            |

``` python
df.set_index("id", drop=False)               # id 既是索引又是列
df.set_index(["id", "name"])                 # 两列组成 MultiIndex
df.set_index(pd.to_datetime(["2024-01-01", "2024-01-02", "2024-01-03"]))   # 直接用数组
```

## reset\_index

``` python
df2.reset_index()                  # 索引变回 id 列，行索引变 0..n-1
df2.reset_index(drop=True)         # 丢弃索引，不保留成列
```

`drop=True` 的典型用途：**过滤、排序、拼接后索引变得不连续**，重新编号：

``` python
filtered = df[df["score"] > 80]         # 索引：0, 1
sorted_df = df.sort_values("score")     # 索引：2, 1, 0
sorted_df.reset_index(drop=True)        # 索引：0, 1, 2
```

不加 `drop=True` 时，旧索引会成为名为 `index` 的新列，这是新手常见的「多出一列 index」的原因。

## 索引的用途

| 用途        | 说明                                                                               |
| --------- | -------------------------------------------------------------------------------- |
| 快速查找      | `df.loc[key]`，在索引上是哈希 / 二分查找                                                     |
| 自动对齐      | 两个 Series / DataFrame 运算时按索引对齐，而不是按位置                                            |
| 时间序列      | `DatetimeIndex` 支持按日期切片、`resample`、`rolling`                                     |
| 分组 / 透视结果 | `groupby`、`pivot_table` 的结果通常以分组键为索引                                             |
| 合并        | `merge` 可用 `left_index=True`，`join` 默认按索引连接，见 [合并](0205_Pandas_UseCase_Merge.md) |

自动对齐的例子：

``` python
a = pd.Series([1, 2, 3], index=["x", "y", "z"])
b = pd.Series([10, 20, 30], index=["z", "y", "x"])
a + b       # x:31, y:22, z:13，按标签对齐
```

## 重命名与修改索引

``` python
df2.index.name = "student_id"
df2.rename_axis("sid")                   # 修改索引名
df2.rename(index={101: 1001})            # 修改标签值
df2.index = df2.index.astype(str)        # 修改类型
df2.sort_index()                         # 按索引排序
df2.reindex([101, 103, 999])             # 按新标签重排，不存在的补 NaN
```

## 索引重复的问题

索引**允许重复**，但会带来麻烦：`loc[key]` 返回多行，`reindex` 会报错。排查与处理：

``` python
df2.index.is_unique                       # 是否唯一
df2[df2.index.duplicated(keep=False)]     # 看哪些重复
df2 = df2[~df2.index.duplicated(keep="first")]   # 保留第一条
```

读取时需要唯一索引，可以 `set_index("id", verify_integrity=True)` 提前报错。

## 是否一定要设置索引

不一定。很多操作用列也能完成（`df[df["id"] == 102]`）。以下情况适合设置索引：

  - 要频繁按某个键查找；
  - 做时间序列分析；
  - 需要借助索引对齐来做运算；
  - 用 MultiIndex 表示层级数据，见
    [MultiIndex](0920_Pandas_UseCase_MultiIndex.md)。

不需要时保持默认的 `RangeIndex`，更不容易出错。

## Reference

  - [DataFrame.set\_index](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.set_index.html)
  - [DataFrame.reset\_index](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.reset_index.html)
