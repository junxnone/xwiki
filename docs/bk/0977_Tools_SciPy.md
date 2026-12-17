-----

| Title     | Tools SciPy                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:25:09Z`                               |
| Updated @ | `2026-12-17T10:25:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/977) |

-----

# SciPy

SciPy 是建立在 NumPy 之上的**科学计算库**，覆盖统计、优化、插值、积分、信号处理、稀疏矩阵、空间算法等。pandas
负责表格数据的整理，NumPy 负责数组，SciPy 提供「拿数组去做数学」的各类算法。它是通往机器学习的重要一环，见
[scikit-learn](0978_Tools_Sklearn.md)。

## 安装与模块

``` bash
pip install scipy
```

| 子包                  | 内容                        | 典型函数                                                                      |
| ------------------- | ------------------------- | ------------------------------------------------------------------------- |
| `scipy.stats`       | 概率分布、假设检验、相关性             | `norm`、`ttest_ind`、`pearsonr`，详见 [SciPy stats](0950_Tools_SciPy_stats.md) |
| `scipy.optimize`    | 求最小值、曲线拟合、求根              | `minimize`、`curve_fit`、`root`、`linprog`                                   |
| `scipy.interpolate` | 插值                        | `interp1d`、`CubicSpline`、`griddata`                                       |
| `scipy.integrate`   | 数值积分、常微分方程                | `quad`、`solve_ivp`                                                        |
| `scipy.linalg`      | 线性代数（比 `numpy.linalg` 更全） | `lu`、`expm`、`solve_triangular`                                            |
| `scipy.sparse`      | 稀疏矩阵                      | `csr_matrix`、`sparse.linalg.spsolve`                                      |
| `scipy.signal`      | 信号处理                      | `butter`、`filtfilt`、`find_peaks`、`fft`                                    |
| `scipy.fft`         | 快速傅里叶变换                   | `fft`、`rfft`                                                              |
| `scipy.spatial`     | 空间数据                      | `KDTree`、`distance`、`ConvexHull`                                          |
| `scipy.ndimage`     | N 维图像处理                   | `gaussian_filter`、`label`                                                 |
| `scipy.cluster`     | 聚类                        | `kmeans`、层次聚类 `hierarchy`                                                 |
| `scipy.special`     | 特殊函数                      | `gamma`、`erf`、`comb`                                                      |

数组与线性代数的基础见 [ndarray 与 dtype](0894_Tools_Numpy_ndarray.md)、[线性代数
linalg](0902_Tools_Numpy_Linalg.md)。

## 优化 optimize

### 最小化函数

``` python
from scipy.optimize import minimize
import numpy as np

def f(x):
    return (x[0] - 1) ** 2 + (x[1] - 2.5) ** 2

res = minimize(f, x0=[0, 0], method="BFGS")
res.x            # 最优解 ≈ [1, 2.5]
res.fun          # 最优值
res.success
```

支持约束与边界：`bounds=[(0, None), (0, None)]`、`constraints=[{"type": "ineq",
"fun": lambda x: ...}]`。

### 曲线拟合

``` python
from scipy.optimize import curve_fit

def model(x, a, b):
    return a * np.exp(b * x)

popt, pcov = curve_fit(model, x_data, y_data, p0=[1, 0.1])
perr = np.sqrt(np.diag(pcov))          # 参数的标准误
```

其中：`popt` 为拟合得到的最优参数；`pcov` 为参数的协方差矩阵，对角线开方即参数的标准误。

### 线性规划

``` python
from scipy.optimize import linprog
res = linprog(c=[-1, -2], A_ub=[[1, 1]], b_ub=[4], bounds=[(0, 3), (0, 3)])
```

## 插值 interpolate

``` python
from scipy.interpolate import interp1d, CubicSpline

f = interp1d(x, y, kind="linear")                  # 线性
cs = CubicSpline(x, y)                             # 三次样条
cs(np.linspace(x.min(), x.max(), 200))
```

与 pandas 的 `Series.interpolate()` 互补：缺失值填充见 [fillna 与
dropna](0927_Pandas_UseCase_fillna_dropna.md)，需要更多插值方法（样条、PCHIP）时，pandas
的 `method="spline"` 内部也调用 SciPy。

## 积分与微分方程

``` python
from scipy.integrate import quad, solve_ivp

val, err = quad(lambda x: np.exp(-x ** 2), -np.inf, np.inf)      # ≈ sqrt(pi)

def rhs(t, y):                                                    # dy/dt = -0.5 y
    return -0.5 * y

sol = solve_ivp(rhs, t_span=(0, 10), y0=[2], t_eval=np.linspace(0, 10, 50))
```

## 稀疏矩阵

大多数元素为 0 的矩阵，用稀疏格式节省内存、加速计算：

``` python
from scipy import sparse

A = sparse.random(10_000, 10_000, density=0.001, format="csr")
A.nnz                       # 非零元素个数
A @ np.ones(10_000)         # 矩阵向量乘
```

| 格式            | 特点             |
| ------------- | -------------- |
| `coo`         | 构造方便（行、列、值三元组） |
| `csr`         | 行切片、矩阵乘法快（最常用） |
| `csc`         | 列切片快           |
| `lil` / `dok` | 逐元素修改方便，计算慢    |

推荐系统的用户 × 物品矩阵、文本的词频矩阵（scikit-learn 的 `TfidfVectorizer` 输出）都是稀疏矩阵。

## 信号处理

``` python
from scipy.signal import butter, filtfilt, find_peaks
from scipy.fft import rfft, rfftfreq

b, a = butter(N=4, Wn=0.1)                 # 4 阶低通滤波器
smooth = filtfilt(b, a, noisy)            # 零相位滤波

peaks, props = find_peaks(y, height=0.5, distance=20)

spec = np.abs(rfft(y))
freq = rfftfreq(len(y), d=1 / fs)
```

对时间序列的简单平滑，用 pandas 的 [rolling 与
expanding](0945_Pandas_TimeSeries_rolling.md) 即可；需要频域滤波、峰值检测时用 SciPy。

## 空间与聚类

``` python
from scipy.spatial import KDTree, distance

tree = KDTree(points)
dist, idx = tree.query(query_points, k=3)               # 最近的 3 个邻居

distance.cdist(A, B, metric="euclidean")                # 两两距离矩阵（广播的替代）
```

两两距离用广播实现的版本见 [广播](0899_Tools_Numpy_Broadcasting.md)，`cdist` 更省内存、更快。

## 与 pandas 结合

SciPy 函数接受数组，传 pandas 的 Series 即可，结果多是 NumPy 数组或对象，需要时再包回 pandas：

``` python
from scipy import stats
z = pd.Series(stats.zscore(df["x"], nan_policy="omit"), index=df.index)
```

## 与相邻库的分工

| 需求                  | 库                                                                           |
| ------------------- | --------------------------------------------------------------------------- |
| 基础数组、线性代数           | NumPy                                                                       |
| 表格数据、分组、时间序列        | pandas                                                                      |
| 统计检验、优化、插值、信号       | **SciPy**                                                                   |
| 回归 / 统计建模，带完整报告     | statsmodels                                                                 |
| 机器学习（分类、聚类、降维、模型评估） | [scikit-learn](0978_Tools_Sklearn.md)（内部大量使用 SciPy）                         |
| 深度学习                | PyTorch，见 [PyTorch](https://junxnone.github.io/aiwiki/#/0168_Tools_Pytorch) |

## 学习路线

1.  先掌握 NumPy 数组与 pandas 数据整理；
2.  统计检验（[SciPy stats](0950_Tools_SciPy_stats.md)）：A/B 测试、相关性、分布拟合；
3.  优化与拟合（`optimize`）：参数估计、曲线拟合；
4.  按需学习：信号、稀疏、空间、图像；
5.  进入机器学习：scikit-learn。

## 常见问题

| 现象                                      | 处理                              |
| --------------------------------------- | ------------------------------- |
| `ImportError: cannot import name 'xxx'` | SciPy 版本变化较快，函数被移动 / 弃用，查对应版本文档 |
| 优化不收敛（`success=False`）                  | 换初值、换方法、给梯度、缩放变量到相近量级           |
| 结果与 MATLAB / Excel 略有差异                 | 默认参数、算法、边界条件不同，核对文档             |
| 内存不足                                    | 大矩阵用稀疏格式；两两距离用 `cdist` 分块       |
| 拟合结果对初值敏感                               | 提供合理的 `p0`，加参数 `bounds`         |

## Reference

  - [SciPy Documentation](https://docs.scipy.org/doc/scipy/)
  - [SciPy Lecture Notes](https://scipy-lectures.org/)
  - [SciPy
    tutorial](https://docs.scipy.org/doc/scipy/tutorial/index.html)
