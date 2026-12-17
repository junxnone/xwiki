-----

| Title     | Pandas Issues CopyOnWrite                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:08:10Z`                               |
| Updated @ | `2026-12-17T10:08:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/937) |

-----

# 链式赋值与 Copy-on-Write

pandas 里「改了却没生效」或「改了不该改的」的 bug，多半来自**链式赋值**（chained
assignment）：对一次索引的**结果**再赋值，而这个结果可能是视图也可能是拷贝。Copy-on-Write（CoW，写时复制）是
pandas 给出的根本解决方案。现象与警告信息见
[SettingWithCopyWarning](0185_Pandas_Issues_SettingWithCopyWarning.md)，NumPy
层的视图与拷贝区别见 [视图与拷贝](0904_Tools_Numpy_ViewCopy.md)。

## 什么是链式赋值

``` python
import pandas as pd

df = pd.DataFrame({"a": [1, 2, 3], "b": [10, 20, 30]})

df[df["a"] > 1]["b"] = 0        # 链式：先 df[...]，再 ["b"] = 0
df["b"][df["a"] > 1] = 0        # 也是链式：先 df["b"]，再 [mask] = 0
```

这两句分成两步：第一步取子集（可能是**拷贝**），第二步对这个临时对象赋值。如果第一步得到的是拷贝，修改的就是临时对象，**原表不变**，还会触发
`SettingWithCopyWarning`。

## 正确写法

用一次 `loc` 同时指定行和列：

``` python
df.loc[df["a"] > 1, "b"] = 0
```

`loc[行, 列] = 值` 是**单次**操作，直接写到 `df` 本身。更多 `loc` 的用法见 [loc 与
iloc](0917_Pandas_UseCase_loc_iloc.md)。

需要在子集上继续加工、又不想影响原表，显式拷贝：

``` python
sub = df[df["a"] > 1].copy()
sub["b"] = 0
```

## 为什么以前行为不确定

pandas 取子集时是返回视图还是拷贝，取决于内部的内存布局和索引方式（连续切片通常是视图，布尔 /
列表索引通常是拷贝），用户无法从代码一眼看出。结果就是同样写法有时能改、有时不能改，`SettingWithCopyWarning`
只是尽力而为的启发式提示。

## Copy-on-Write

CoW 的规则很简单：**任何通过索引或方法得到的新 DataFrame /
Series，行为上都像一个独立的拷贝；修改它不会影响原对象，反之亦然。**
实现上并不立即拷贝，而是共享数据，直到某一方要**写入**时才真正复制。

``` python
pd.options.mode.copy_on_write = True      # pandas 2.x 中显式开启（3.0 起默认启用）

df = pd.DataFrame({"a": [1, 2, 3]})
s = df["a"]
s.iloc[0] = 100
df                                         # 不变：s 修改时才复制，df 不受影响
```

带来的变化：

| 项目                        | 没有 CoW          | 有 CoW                                     |
| ------------------------- | --------------- | ----------------------------------------- |
| `s = df["a"]; s[0] = ...` | 可能改到 `df`       | 不会改 `df`                                  |
| `df[mask]["b"] = 0`       | 可能生效，也可能不生效，并警告 | 一律**不生效**，并给出 `ChainedAssignmentError` 警告 |
| `SettingWithCopyWarning`  | 存在              | 取消，由 CoW 取代                               |
| 防御性 `.copy()`             | 常常需要            | 大部分不再需要                                   |
| 视图的就地修改                   | 可能影响原表          | 不会                                        |

**关键点**：开启 CoW 后，链式赋值**永远不会修改原表**——不再是「有时可以」，而是「一律不行」。所以必须改成 `loc`。

## 迁移检查

在 pandas 2.x 中提前打开 CoW，能把潜在问题暴露出来：

``` python
pd.options.mode.copy_on_write = "warn"     # 2.2：只发警告，不改变行为
pd.options.mode.copy_on_write = True       # 完全启用
```

排查清单：

1.  搜索代码中的 ` df[...][...] =  ` 与 ` df.loc[...][...] =  ` 写法，改成单次 `loc`；
2.  搜索 `inplace=True`：对子集调用 `inplace` 方法（如 `df["a"].fillna(0,
    inplace=True)`）在 CoW 下不会改变原表，改成 `df["a"] = df["a"].fillna(0)`，见
    [fillna 与 dropna](0927_Pandas_UseCase_fillna_dropna.md)；
3.  把「依赖视图共享」的写法（修改切片以期影响原表）改成显式赋值；
4.  需要写入底层 NumPy 数组时：`df.to_numpy()` 在 CoW 下返回**只读**数组，需要修改就 `.copy()`。

## inplace 的变化

``` python
df["a"].fillna(0, inplace=True)        # 链式 inplace，CoW 下无效
df["a"] = df["a"].fillna(0)            # 推荐
df.fillna({"a": 0}, inplace=True)      # 对整个 df 的 inplace 仍有效，但不推荐
```

官方倾向于逐步淘汰 `inplace`：它几乎不节省内存，却让链式调用和 CoW 的行为更复杂。

## 性能

CoW
通常**更省内存、更快**：许多操作（`df.reset_index()`、`df.rename()`、取列）以前需要防御性拷贝，现在只共享数据，直到写入。因此可以放心地写不带
`.copy()` 的方法链。

## 与 NumPy 的差别

NumPy 的切片是**视图**，修改切片会影响原数组；pandas 开启 CoW 后则是「看起来总是拷贝」。把 `Series`
转成数组再改时要小心：

``` python
arr = df["a"].to_numpy()
arr[0] = 999          # CoW 下该数组只读，会报错；需要先 arr = arr.copy()
```

## 总结

| 要做的事           | 推荐写法                            |
| -------------- | ------------------------------- |
| 条件赋值           | `df.loc[mask, col] = value`     |
| 取子集后独立修改       | `sub = df[mask].copy()`         |
| 填充缺失           | `df[col] = df[col].fillna(...)` |
| 迁移到 pandas 3.0 | 先 `copy_on_write = "warn"` 排查   |

## Reference

  - [Copy-on-Write
    (CoW)](https://pandas.pydata.org/docs/user_guide/copy_on_write.html)
  - [Returning a view versus a
    copy](https://pandas.pydata.org/docs/user_guide/indexing.html#returning-a-view-versus-a-copy)
  - [Pandas 常见问题](0262_Pandas_Issues.md)
