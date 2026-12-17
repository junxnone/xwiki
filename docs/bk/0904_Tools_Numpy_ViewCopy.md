-----

| Title     | Tools Numpy ViewCopy                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:36Z`                               |
| Updated @ | `2026-12-17T09:57:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/904) |

-----

# 视图与拷贝

NumPy
中有些操作返回**视图（view）**——与原数组共享同一块内存；有些返回**拷贝（copy）**——数据独立。搞不清二者，常常出现「改了
A，B 也变了」或「明明赋值了却没生效」的问题。pandas 中的
[SettingWithCopyWarning](0185_Pandas_Issues_SettingWithCopyWarning.md)
本质上是同一个问题。

## 概念

``` python
import numpy as np

a = np.arange(6)
v = a[1:4]          # 视图
v[0] = 99
a                   # [ 0 99  2  3  4  5]   原数组被修改

c = a[1:4].copy()   # 拷贝
c[0] = -1
a                   # 不受影响
```

视图只是对同一块数据换了一套「看法」（shape、strides、偏移），见 [内存布局与
strides](0905_Tools_Numpy_Strides.md)。

## 哪些返回视图，哪些返回拷贝

| 操作                              | 结果         |
| ------------------------------- | ---------- |
| 基本切片 `a[1:4]`、`a[:, 0]`         | 视图         |
| `reshape`（可行时）、`ravel`          | 视图（不可行时拷贝） |
| 转置 `.T`、`swapaxes`、`np.newaxis` | 视图         |
| `a.view()`、`np.broadcast_to`    | 视图         |
| 布尔索引 `a[a > 0]`                 | 拷贝         |
| 花式索引 `a[[0, 2]]`                | 拷贝         |
| `flatten`、`astype`、`copy`       | 拷贝         |
| `np.concatenate`、`np.stack`     | 拷贝（新数组）    |

高级索引见 [布尔索引与花式索引](0898_Tools_Numpy_AdvancedIndexing.md)，基本切片见
[索引与切片](0897_Tools_Numpy_Indexing.md)。

## 如何判断

``` python
v.base is a            # True：v 是 a 的视图
c.base is None         # True：c 拥有自己的数据
np.shares_memory(a, v) # True
np.may_share_memory(a, c)
v.flags["OWNDATA"]     # False 表示不拥有数据
```

## 典型陷阱

### 1\. 切片修改影响原数组

``` python
def normalize(x):
    x -= x.mean()      # 就地修改，会改变调用者的数组
    return x
```

不想改变入参，就先 `x = x.copy()` 或写成 `x = x - x.mean()`。

### 2\. 链式赋值失效

``` python
a[a > 0][0] = 100      # 无效：a[a>0] 是拷贝，修改的是临时对象
a[np.flatnonzero(a > 0)[0]] = 100    # 正确：一次性赋值
```

### 3\. 视图持有大数组

``` python
small = big[:10]       # 视图，会让整个 big 一直无法释放
small = big[:10].copy()  # 只保留需要的部分
```

### 4\. 赋值不是拷贝

``` python
b = a                  # 两个名字指向同一个对象
b[0] = 1               # a 同样改变
```

## 用于性能

  - 视图零拷贝，处理大数组时尽量用视图（切片、reshape、转置）组织数据；
  - 只有在必须保证独立性、或需要连续内存时才 `.copy()` / `np.ascontiguousarray`。

## pandas 中的情形

pandas 在不同版本里对视图/拷贝的行为不统一，才有了 Copy-on-Write 机制：启用后，任何 DataFrame/Series
的修改都不会影响其他对象，更像「总是拷贝」，但实际上延迟到写入时才拷贝。

## Reference

  - [Copies and
    views](https://numpy.org/doc/stable/user/basics.copies.html)
