-----

| Title     | Tools Numpy Random                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:35Z`                               |
| Updated @ | `2026-12-17T09:57:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/903) |

-----

# 随机数 random

NumPy 的随机数模块有两套接口：旧的全局状态接口 `np.random.seed / rand / randn`，以及 1.17 起推荐的
**Generator** 接口 `np.random.default_rng()`。新代码应使用后者。

## Generator 基本用法

``` python
import numpy as np

rng = np.random.default_rng(seed=42)   # 固定种子，结果可复现

rng.random(3)                    # [0,1) 均匀分布
rng.random((2, 3))               # 指定形状
rng.integers(0, 10, size=5)      # [0,10) 随机整数
rng.normal(loc=0, scale=1, size=4)   # 正态分布
```

## 常用分布

| 方法                                   | 分布              |
| ------------------------------------ | --------------- |
| `random`                             | \[0, 1) 均匀      |
| `uniform(low, high)`                 | 区间均匀            |
| `integers(low, high)`                | 离散均匀整数（不含 high） |
| `normal(loc, scale)`                 | 正态              |
| `standard_normal`                    | 标准正态            |
| `binomial(n, p)`                     | 二项              |
| `poisson(lam)`                       | 泊松              |
| `exponential(scale)`                 | 指数              |
| `beta` / `gamma` / `chisquare` / `t` | 其他连续分布          |

正态分布的概率密度为：

$$ f(x) = \\frac{1}{\\sigma\\sqrt{2\\pi}}
\\exp\\left(-\\frac{(x-\\mu)^2}{2\\sigma^2}\\right) $$

其中：$\\mu$ 为均值，对应参数 `loc`；$\\sigma$ 为标准差，对应参数 `scale`；$x$ 为随机变量取值。

## 抽样与打乱

``` python
a = np.arange(10)
rng.choice(a, size=3)                    # 有放回抽样
rng.choice(a, size=3, replace=False)     # 无放回
rng.choice(a, size=3, p=[.5]+[.5/9]*9)   # 带权重
rng.shuffle(a)                           # 原地打乱
rng.permutation(10)                      # 返回打乱后的新数组
```

对 DataFrame 抽样可以直接用 pandas 的 `sample`，见
[抽样](0203_Pandas_UseCase_sampling.md)；它的 `random_state` 参数同样用来固定种子。

## 可复现性

  - 同一个种子，同一版本的 NumPy，产生相同序列。
  - 多个并行任务各自需要独立的随机流时，用 `SeedSequence.spawn`，不要共用同一个种子：

<!-- end list -->

``` python
ss = np.random.SeedSequence(12345)
rngs = [np.random.default_rng(s) for s in ss.spawn(4)]
```

  - 把 `rng` 作为函数参数传入，比依赖全局种子更容易测试和复现。

## 旧接口（了解即可）

``` python
np.random.seed(0)
np.random.rand(3)           # 均匀
np.random.randn(3)          # 标准正态
np.random.randint(0, 10, 5)
```

旧接口使用全局状态，在多模块、多线程场景下容易互相干扰；其算法
`RandomState`（MT19937）冻结以保证旧结果可复现，不再新增功能。

## 常见用途

  - 构造测试数据：`pd.DataFrame(rng.normal(size=(100, 3)),
    columns=list("abc"))`
  - 训练 / 测试集划分：先 `rng.permutation(n)` 得到下标再切分；
  - 蒙特卡洛模拟：大量采样后求均值估计期望。

## Reference

  - [Random
    Generator](https://numpy.org/doc/stable/reference/random/generator.html)
  - [NEP 19 – Random number generator
    policy](https://numpy.org/neps/nep-0019-rng-policy.html)
