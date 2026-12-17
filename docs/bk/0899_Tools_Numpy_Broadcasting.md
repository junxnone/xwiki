-----

| Title     | Tools Numpy Broadcasting                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:27Z`                               |
| Updated @ | `2026-12-17T09:57:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/899) |

-----

# 广播

广播（Broadcasting）是 NumPy
对**不同形状数组做逐元素运算**的规则：较小的数组会被「虚拟地」扩展到与较大的数组一致，而不真正复制数据。它让标量与数组、行向量与矩阵之间的运算可以直接写成
`a + b`。

## 直观例子

``` python
import numpy as np

a = np.array([[1, 2, 3],
              [4, 5, 6]])       # (2, 3)

a + 10                          # 标量广播到 (2, 3)
a + np.array([10, 20, 30])      # (3,) 广播到每一行
a * np.array([[1], [10]])       # (2,1) 广播到每一列
```

## 广播规则

比较两个数组的 shape，**从最后一维向前**逐维对齐，每一维必须满足下列之一：

1.  两者长度相等；
2.  其中一个长度为 **1**（会被拉伸到另一个的长度）；
3.  其中一个维度不存在（shape 较短的数组在**左侧补 1**）。

否则报 `ValueError: operands could not be broadcast together`。

| A.shape   | B.shape | 结果        | 说明             |
| --------- | ------- | --------- | -------------- |
| (2, 3)    | (3,)    | (2, 3)    | B 补成 (1, 3)    |
| (2, 3)    | (2, 1)  | (2, 3)    | B 的列拉伸         |
| (4, 1)    | (1, 5)  | (4, 5)    | 两边都拉伸（外积形态）    |
| (2, 3)    | (2,)    | 错误        | 末维 3 ≠ 2       |
| (3, 1, 4) | (5, 1)  | (3, 5, 4) | B 补成 (1, 5, 1) |

## 常见应用

### 数据标准化

按列减均值、除标准差：

``` python
X = np.random.rand(100, 4)
Z = (X - X.mean(axis=0)) / X.std(axis=0)    # (100,4) 与 (4,)
```

按行标准化需要保持维度，否则形状对不上：

``` python
X - X.mean(axis=1, keepdims=True)           # (100,4) 与 (100,1)
```

### 外积与距离矩阵

``` python
x = np.array([1, 2, 3])
y = np.array([10, 20])
x[:, None] * y[None, :]          # (3,1)*(1,2) -> (3,2)

P = np.random.rand(5, 2)
D = np.sqrt(((P[:, None, :] - P[None, :, :]) ** 2).sum(axis=-1))   # (5,5) 两两距离
```

用 `None`（即 `np.newaxis`）插入长度为 1 的轴来对齐形状，见 [shape 与
reshape](0896_Tools_Numpy_Reshape.md)。

## 注意

  - **不真正复制数据**，所以内存开销小；但中间结果（如上面的 `(5,5,2)`）可能很大。
  - 就地运算 `a += b` 要求结果形状与 `a` 一致，不能因广播而改变 `a` 的形状。
  - 一维 `(n,)` 与列向量 `(n,1)` 混用会意外广播成 `(n,n)`，是常见的 bug 来源。

## 与 pandas 的区别

pandas 运算先按**索引标签对齐**再计算，而不是只看形状，见 [Series](0184_Pandas_Series.md)；转成
`.to_numpy()` 后才遵循广播规则。

## Reference

  - [Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)
