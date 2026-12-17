-----

| Title     | Pandas UseCase concat                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:07:57Z`                               |
| Updated @ | `2026-12-17T10:07:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/931) |

-----

# concat

`pd.concat` 把多个 DataFrame / Series
**沿某个轴堆叠**在一起：纵向拼接多个相同结构的表（追加行），或横向拼接多列。它不做「按键匹配」，那是
`merge` 的工作，见 [merge 与 join
类型](0932_Pandas_UseCase_MergeJoin.md)。基础合并用法见
[合并](0205_Pandas_UseCase_Merge.md)。

## 纵向拼接（追加行）

``` python
import pandas as pd

a = pd.DataFrame({"id": [1, 2], "v": [10, 20]})
b = pd.DataFrame({"id": [3, 4], "v": [30, 40]})

pd.concat([a, b])                       # 索引为 0,1,0,1，保留原索引
pd.concat([a, b], ignore_index=True)    # 重新编号 0..3
```

`pd.concat` 取代了已移除的 `DataFrame.append`，循环里不要逐次
concat（每次都拷贝，O(N²)），先收集到列表，最后一次拼接：

``` python
frames = [pd.read_csv(f) for f in files]
df = pd.concat(frames, ignore_index=True)
```

## 列不一致时

``` python
c = pd.DataFrame({"id": [5], "w": [50]})
pd.concat([a, c], ignore_index=True)
#    id     v     w
# 0   1  10.0   NaN
# 1   2  20.0   NaN
# 2   5   NaN  50.0
```

默认 `join="outer"`：保留所有列，缺失处补 NaN。`join="inner"` 只保留所有表**共有**的列：

``` python
pd.concat([a, c], join="inner", ignore_index=True)    # 只有 id
```

## 横向拼接

``` python
x = pd.DataFrame({"a": [1, 2]}, index=["r1", "r2"])
y = pd.DataFrame({"b": [3, 4]}, index=["r2", "r3"])

pd.concat([x, y], axis=1)
#       a    b
# r1  1.0  NaN
# r2  2.0  3.0
# r3  NaN  4.0
```

`axis=1` 按**索引标签**对齐，而不是按位置。对不齐的补 NaN；确定两个表行数一致、顺序一致时，才可以先
`reset_index(drop=True)` 再按位置拼。

## 用 keys 标记来源

``` python
pd.concat([a, b], keys=["train", "test"])
#          id   v
# train 0   1  10
#       1   2  20
# test  0   3  30
#       1   4  40
```

得到 MultiIndex，之后可用 `.loc["train"]` 取回，见
[MultiIndex](0920_Pandas_UseCase_MultiIndex.md)。想把来源变成一列：

``` python
df = pd.concat(frames, keys=names, names=["source"]).reset_index(level="source").reset_index(drop=True)
# 或者在拼接前给每个表加一列
frames = [pd.read_csv(f).assign(file=f) for f in files]
```

## 参数速查

| 参数                 | 说明                          |
| ------------------ | --------------------------- |
| `axis`             | 0 纵向（默认），1 横向               |
| `join`             | `outer`（默认，并集）/ `inner`（交集） |
| `ignore_index`     | 忽略原索引，重新编号                  |
| `keys`             | 为每个输入加一层标签                  |
| `verify_integrity` | 检查拼接后索引是否有重复，有则报错           |
| `sort`             | 列的顺序是否排序                    |

## 类型陷阱

拼接时同名列的 dtype 不一致，会被提升为更通用的类型：

``` python
pd.concat([pd.DataFrame({"x": [1]}), pd.DataFrame({"x": ["a"]})]).dtypes   # object
```

整数列遇到缺失会变浮点；`category` 列的类别不一致时退化为 `object`。拼接前统一类型，见 [dtype
与类型系统](0909_Pandas_dtype.md)。

## 与 NumPy 的对应

| pandas                      | NumPy                                          |
| --------------------------- | ---------------------------------------------- |
| `pd.concat([a, b])`         | `np.concatenate([a, b], axis=0)` / `np.vstack` |
| `pd.concat([a, b], axis=1)` | `np.concatenate([a, b], axis=1)` / `np.hstack` |

NumPy 要求形状严格匹配，不做标签对齐，见 [创建数组](0895_Tools_Numpy_CreateArray.md)。

## 常见用途

  - **合并分文件的数据**：按月份、按分区存放的 csv / Parquet；
  - **追加新数据**：把新增记录拼到历史表后面再去重，见 [去重
    drop\_duplicates](0928_Pandas_UseCase_drop_duplicates.md)；
  - **构造特征矩阵**：把多个特征块横向拼在一起；
  - **合并多个 Excel 工作表**：`pd.concat(pd.read_excel(f,
    sheet_name=None).values())`。

## 常见问题

| 现象                 | 处理                               |
| ------------------ | -------------------------------- |
| 拼接后索引重复，`loc` 返回多行 | `ignore_index=True`              |
| 列顺序乱了              | `sort=False`；拼完后 `df[cols]` 指定顺序 |
| 出现大量 NaN           | 列名不一致（大小写、空格），先规范列名              |
| 内存暴涨               | 逐个文件读完立即缩小 dtype 再拼接；或分块处理       |

## Reference

  - [pandas.concat](https://pandas.pydata.org/docs/reference/api/pandas.concat.html)
  - [Merge, join, concatenate and
    compare](https://pandas.pydata.org/docs/user_guide/merging.html)
