-----

| Title     | Tools Numpy AdvancedIndexing                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:25Z`                               |
| Updated @ | `2026-12-17T09:57:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/898) |

-----

# 布尔索引与花式索引

基本切片只能取规则的区间。要「按条件取」或「按任意位置列表取」，就用**布尔索引**和**花式索引（fancy
indexing）**。它们统称**高级索引**，与
[基本切片](0897_Tools_Numpy_Indexing.md) 最大的区别是：**返回拷贝，不是视图**。

## 布尔索引

用与数组同形状的布尔数组做掩码，取出为 `True` 的元素：

``` python
import numpy as np

a = np.array([3, -1, 4, -5, 9])
mask = a > 0              # [ True False  True False  True]
a[mask]                   # [3 4 9]
a[a > 0]                  # 常见写法
```

### 组合条件

必须用位运算符 `&` `|` `~`，并给每个条件加括号：

``` python
a[(a > 0) & (a < 5)]      # [3 4]
a[(a < 0) | (a > 8)]      # [-1 -5 9]
a[~(a > 0)]               # [-1 -5]
```

> 写成 `a > 0 and a < 5` 会抛 `ValueError`，因为 `and` 无法对整个数组求单一布尔值。

### 按条件赋值

``` python
a[a < 0] = 0              # 负数置 0
np.where(a > 0, a, 0)     # 不修改原数组，返回新数组
np.where(a > 0)           # 只给条件时返回满足条件的下标
```

### 二维数组

``` python
b = np.arange(12).reshape(3, 4)
b[b % 2 == 0]             # 一维数组，所有偶数
b[b[:, 0] > 3]            # 按第 0 列的条件选行
```

Pandas 的 [条件筛选](0201_Pandas_UseCase_condition.md) 用的是同一套机制。

### 常用判定

``` python
(a > 0).any()             # 是否存在
(a > 0).all()             # 是否全部满足
(a > 0).sum()             # 满足条件的个数（True 当 1 计）
np.isnan(x)               # 缺失值掩码
```

## 花式索引

用**整数列表 / 数组**一次取多个位置：

``` python
a = np.array([10, 20, 30, 40, 50])
a[[0, 2, 4]]              # [10 30 50]
a[[-1, 0]]                # [50 10]    顺序可以任意、可重复
a[[1, 1, 3]]              # [20 20 40]
```

### 二维

``` python
b = np.arange(12).reshape(3, 4)
b[[0, 2]]                 # 取第 0、2 行
b[:, [0, 3]]              # 取第 0、3 列
b[[0, 1, 2], [1, 2, 3]]   # 配对取 (0,1) (1,2) (2,3) -> [1 6 11]
```

两个索引数组按**位置配对**，而不是取笛卡尔积。要取行列交叉的子矩阵用 `np.ix_`：

``` python
b[np.ix_([0, 2], [1, 3])]   # [[ 1  3] [ 9 11]]
```

### 排序与取最值位置

``` python
idx = np.argsort(a)            # 排序后的下标
a[idx]                         # 等价于 np.sort(a)
np.argmax(a), np.argmin(a)     # 最大 / 最小值的下标
```

对应 pandas 的 [排序](0186_Pandas_UseCase_sort.md)。

## 注意

| 点      | 说明                                        |
| ------ | ----------------------------------------- |
| 返回拷贝   | 修改结果不影响原数组；但 `a[mask] = v` 这种**赋值**会写回原数组 |
| 链式赋值无效 | `a[mask][0] = 1` 修改的是临时拷贝，原数组不变           |
| 掩码长度   | 布尔掩码必须与被索引的轴长度一致                          |

链式赋值的坑在 pandas 里表现为
[SettingWithCopyWarning](0185_Pandas_Issues_SettingWithCopyWarning.md)。

## Reference

  - [Advanced
    indexing](https://numpy.org/doc/stable/user/basics.indexing.html#advanced-indexing)
