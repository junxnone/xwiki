-----

| Title     | Tools Numpy Linalg                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:33Z`                               |
| Updated @ | `2026-12-17T09:57:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/902) |

-----

# 线性代数 linalg

NumPy 的线性代数功能集中在 `np.linalg` 以及矩阵乘法运算符 `@` 上，底层调用 BLAS / LAPACK（见
[BLAS](0179_X_BLAS.md)、[LAPACK](0180_X_LAPACK.md)），性能很高。

## 矩阵乘法

``` python
import numpy as np

A = np.array([[1, 2], [3, 4]])
B = np.array([[0, 1], [1, 0]])

A * B          # 逐元素乘（Hadamard 积），不是矩阵乘
A @ B          # 矩阵乘法
np.matmul(A, B)
np.dot(A, B)   # 二维时等价；更高维语义不同，推荐用 @
```

| 运算     | 函数                             |
| ------ | ------------------------------ |
| 点积（一维） | `np.dot(a, b)` / `a @ b`       |
| 外积     | `np.outer(a, b)`               |
| 张量缩并   | `np.tensordot`、`np.einsum`     |
| 矩阵幂    | `np.linalg.matrix_power(A, 3)` |
| 迹      | `np.trace(A)`                  |
| 转置     | `A.T`                          |

## 求解线性方程组

求解 $Ax = b$：

$$ x = A^{-1} b $$

其中：$A$ 为 $n \\times n$ 的系数矩阵；$b$ 为右端向量；$x$ 为待求解向量。

``` python
A = np.array([[3., 1.], [1., 2.]])
b = np.array([9., 8.])
x = np.linalg.solve(A, b)      # [2. 3.]
np.allclose(A @ x, b)          # True
```

**优先用 `solve`，而不是 `inv(A) @ b`**：前者数值更稳定、速度更快。

## 常用分解与量

| 函数                             | 作用                      |
| ------------------------------ | ----------------------- |
| `np.linalg.inv(A)`             | 逆矩阵                     |
| `np.linalg.det(A)`             | 行列式                     |
| `np.linalg.matrix_rank(A)`     | 秩                       |
| `np.linalg.norm(x, ord)`       | 范数                      |
| `np.linalg.eig(A)` / `eigh(A)` | 特征值与特征向量（`eigh` 用于对称矩阵） |
| `np.linalg.svd(A)`             | 奇异值分解                   |
| `np.linalg.qr(A)`              | QR 分解                   |
| `np.linalg.cholesky(A)`        | Cholesky 分解（正定矩阵）       |
| `np.linalg.lstsq(A, b)`        | 最小二乘                    |
| `np.linalg.pinv(A)`            | 伪逆                      |

## 特征值分解

特征值问题满足：

$$ A v = \\lambda v $$

其中：$A$ 为方阵；$v$ 为特征向量；$\\lambda$ 为对应的特征值。

``` python
S = np.array([[2., 0.], [0., 3.]])
w, V = np.linalg.eigh(S)     # w 为特征值，V 的每一列是特征向量
```

## 奇异值分解

任意矩阵都可分解为：

$$ A = U \\Sigma V^{T} $$

其中：$U$ 为左奇异向量组成的正交矩阵；$\\Sigma$ 为由奇异值构成的对角矩阵；$V^{T}$ 为右奇异向量矩阵的转置。

``` python
A = np.random.rand(5, 3)
U, s, Vt = np.linalg.svd(A, full_matrices=False)
A_hat = U @ np.diag(s) @ Vt
np.allclose(A, A_hat)        # True
```

SVD 是主成分分析（PCA）、低秩近似和推荐系统的基础。

## 最小二乘拟合

拟合直线 $y = kx + c$ 可以写成最小化 $\\lVert Xw - y \\rVert\_2^2$，其中：$X$ 为设计矩阵（每行是
$\[x\_i, 1\]$）；$w = \[k, c\]^T$ 为待求参数；$y$ 为观测值。

``` python
x = np.linspace(0, 1, 20)
y = 2 * x + 1 + 0.05 * np.random.randn(20)
X = np.c_[x, np.ones_like(x)]
w, *_ = np.linalg.lstsq(X, y, rcond=None)    # w ≈ [2, 1]
```

## 批量运算

`@`、`inv`、`det`、`solve` 等都支持高维数组，前面的维度视为批次：

``` python
M = np.random.rand(100, 3, 3)       # 100 个 3x3 矩阵
np.linalg.det(M).shape              # (100,)
```

## 数值稳定性

  - 用 `np.linalg.cond(A)` 查看条件数，过大说明矩阵接近奇异；
  - 比较浮点数用 `np.allclose`，不要用 `==`。

## Reference

  - [Linear algebra
    (numpy.linalg)](https://numpy.org/doc/stable/reference/routines.linalg.html)
