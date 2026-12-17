-----

| Title     | Pandas UseCase drop\_duplicates                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:07:51Z`                               |
| Updated @ | `2026-12-17T10:07:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/928) |

-----

# 去重 drop\_duplicates

重复记录会让统计结果偏大（重复计数、重复求和）、让合并产生「行爆炸」。去重分两步：先**识别**（`duplicated`），再决定**如何保留**（`drop_duplicates`）。

## 示例数据

``` python
import pandas as pd

df = pd.DataFrame({
    "id":   [1, 2, 2, 3, 3],
    "name": ["a", "b", "b", "c", "c2"],
    "date": ["2024-01-01", "2024-01-02", "2024-01-02", "2024-01-03", "2024-01-04"],
})
```

## 识别重复

``` python
df.duplicated()                       # 布尔序列：从第二次出现起标记 True
df.duplicated().sum()                 # 重复行个数
df.duplicated(subset=["id"])          # 只按 id 判断
df.duplicated(subset=["id"], keep=False)   # 把所有重复项（含第一次出现）都标出来
df[df.duplicated(subset=["id"], keep=False)].sort_values("id")   # 查看重复的全貌
```

`keep` 参数含义：

| keep          | 标记为重复的行       |
| ------------- | ------------- |
| `"first"`（默认） | 除第一次出现外的所有行   |
| `"last"`      | 除最后一次出现外的所有行  |
| `False`       | 所有重复的行（包括第一次） |

**在删除之前先 `keep=False` 看一遍**，确认重复的是同一条记录，还是仅仅 key 相同而其他字段不同。

## 删除重复

``` python
df.drop_duplicates()                              # 整行完全相同才去重
df.drop_duplicates(subset=["id"])                 # 按 id 去重，保留第一条
df.drop_duplicates(subset=["id"], keep="last")    # 保留最后一条
df.drop_duplicates(subset=["id", "name"], ignore_index=True)
```

| 参数             | 说明                                     |
| -------------- | -------------------------------------- |
| `subset`       | 用哪些列判断重复；不指定则用所有列                      |
| `keep`         | 保留哪一条：`first` / `last` / `False`（全部删除） |
| `ignore_index` | 去重后重新编号                                |

## 保留「最新 / 最优」的一条

默认的 `keep` 只能按行出现顺序保留，业务上通常要「保留日期最新的」或「保留分数最高的」：

``` python
# 先排序，再去重
latest = (df.sort_values("date")
            .drop_duplicates(subset=["id"], keep="last"))

# 或者用 groupby 取每组的最大值所在行
idx = df.groupby("id")["date"].idxmax()
df.loc[idx]
```

排序见 [排序](0186_Pandas_UseCase_sort.md)。

## 重复的「看起来不同」

真实数据中常见：肉眼相同，程序判断为不同。去重前先**规范化**：

``` python
df["name_clean"] = (df["name"].str.strip()        # 首尾空白
                              .str.lower()        # 大小写
                              .str.replace(r"\s+", " ", regex=True))   # 连续空格
df.drop_duplicates(subset=["name_clean"])
```

字符串清洗见 [str 向量化字符串](0922_Pandas_UseCase_str.md)；浮点数比较有精度问题，先 `round`
再去重。

## 重复键的合并

统计各 key 出现次数，快速发现问题：

``` python
df["id"].value_counts().loc[lambda s: s > 1]
df["id"].is_unique                 # 是否唯一
```

计数函数见
[value\_counts](0916_Pandas_UseCase_value_counts.md)。做合并前先确认键是否唯一，否则会产生笛卡尔积式的行爆炸，见
[merge 与 join 类型](0932_Pandas_UseCase_MergeJoin.md)。

## 近似重复

完全相同的去重很简单；「拼写不同的同一实体」（如「北京」「北京市」「Beijing」）需要映射表或模糊匹配：

``` python
mapping = {"北京市": "北京", "Beijing": "北京"}
df["city"] = df["city"].replace(mapping)
```

大规模模糊匹配可借助 `rapidfuzz` 等库，先分块（按首字母、地区）再比较，避免 O(N²)。

## 注意

  - 去重前后记录行数，写入日志：`n0 = len(df); ...; print(n0 - len(df))`；
  - 先确定「什么算重复」（业务主键是哪几列），再动手；
  - 对索引去重用 `df[~df.index.duplicated()]`，见 [set\_index 与
    reset\_index](0919_Pandas_UseCase_set_index.md)。

## Reference

  - [DataFrame.drop\_duplicates](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop_duplicates.html)
  - [DataFrame.duplicated](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.duplicated.html)
