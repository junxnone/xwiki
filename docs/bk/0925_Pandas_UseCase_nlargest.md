-----

| Title     | Pandas UseCase nlargest                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:15Z`                               |
| Updated @ | `2026-12-17T10:04:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/925) |

-----

# nlargest 与 nsmallest

`nlargest(n, columns)` 和 `nsmallest(n, columns)` 直接取出某列**最大 / 最小的 n
行**，等价于「排序后取前 n 行」但更高效、写法更短。完整排序见
[排序](0186_Pandas_UseCase_sort.md)。

## 基本用法

``` python
import pandas as pd

df = pd.DataFrame({
    "name": ["a", "b", "c", "d", "e"],
    "score": [88, 95, 70, 95, 60],
    "age": [20, 21, 22, 23, 24],
})

df.nlargest(3, "score")
#   name  score  age
# 1    b     95   21
# 3    d     95   23
# 0    a     88   20

df.nsmallest(2, "score")
#   name  score  age
# 4    e     60   24
# 2    c     70   22
```

Series 也可以直接用：

``` python
df["score"].nlargest(3)
df["score"].nsmallest(3)
```

## 对比 sort\_values + head

``` python
df.sort_values("score", ascending=False).head(3)
```

|        | `nlargest`            | `sort_values().head()` |
| ------ | --------------------- | ---------------------- |
| 复杂度    | 约 O(N log n)，只维护前 n 个 | O(N log N)，全量排序        |
| 大表取少量  | 更快                    | 慢                      |
| 代码     | 更短                    | 稍长                     |
| n 接近 N | 优势消失                  | 更通用                    |

数据量大、只要前几名时优先 `nlargest`。

## 多列排序依据

``` python
df.nlargest(3, ["score", "age"])          # 先按 score，score 相同再按 age（都降序）
df.nsmallest(3, ["score", "age"])
```

注意多列时**所有列使用同一个方向**；要一列升序一列降序，得用 `sort_values`：

``` python
df.sort_values(["score", "age"], ascending=[False, True]).head(3)
```

## 并列值：keep 参数

当第 n 名有并列时，由 `keep` 决定如何处理：

| keep          | 行为                    |
| ------------- | --------------------- |
| `"first"`（默认） | 按原顺序保留先出现的，**恰好 n 行** |
| `"last"`      | 保留后出现的，恰好 n 行         |
| `"all"`       | 保留所有并列，可能多于 n 行       |

``` python
df.nlargest(2, "score", keep="first")     # b、d 并列 95，各取一个 -> 恰好 2 行
df.nlargest(1, "score", keep="all")       # b、d 都保留 -> 2 行
```

## 分组取 Top N

每个分组里的前 n 名是极常见的需求：

``` python
df = pd.DataFrame({
    "city": ["BJ", "BJ", "BJ", "SH", "SH"],
    "sales": [10, 30, 20, 50, 40],
})

# 方式一：groupby + head
df.sort_values("sales", ascending=False).groupby("city").head(2)

# 方式二：groupby.apply + nlargest
df.groupby("city", group_keys=False).apply(lambda g: g.nlargest(2, "sales"))

# 方式三：对 Series 分组
df.groupby("city")["sales"].nlargest(2)
```

方式一不需要 `apply`，通常最快。要得到每组的名次，用 [rank](0926_Pandas_UseCase_rank.md)。

## 取最大值所在位置

只要一个最大 / 最小值对应的行时：

``` python
df.loc[df["score"].idxmax()]      # 最大值所在行（并列时取第一个）
df.loc[df["score"].idxmin()]
```

## 限制

  - 只支持**数值型和日期型**列，字符串列会报 `TypeError`；
  - 缺失值（NaN）会被忽略，不会出现在结果里；
  - 结果保留原始索引，需要重新编号时 `reset_index(drop=True)`，见 [set\_index 与
    reset\_index](0919_Pandas_UseCase_set_index.md)。

## NumPy 对应

``` python
import numpy as np
a = np.array([3, 1, 4, 1, 5, 9, 2, 6])
np.sort(a)[-3:][::-1]                  # 前三大
np.argpartition(a, -3)[-3:]            # 前三大的位置（不保证有序，更快）
```

NumPy 的排序与位置函数见 [布尔索引与花式索引](0898_Tools_Numpy_AdvancedIndexing.md)。

## Reference

  - [DataFrame.nlargest](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.nlargest.html)
  - [DataFrame.nsmallest](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.nsmallest.html)
