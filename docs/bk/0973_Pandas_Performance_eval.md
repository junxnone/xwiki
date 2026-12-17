-----

| Title     | Pandas Performance eval                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:25:00Z`                               |
| Updated @ | `2026-12-17T10:25:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/973) |

-----

# eval 与 query

`pd.eval`、`DataFrame.eval` 和 `DataFrame.query` 把**字符串表达式**交给 pandas
的表达式引擎求值。引擎可以借助 **numexpr**
把多步算术合并成一次、分块、多线程的计算，避免产生大的中间数组，从而在**大数据的复合运算**上更快、更省内存。`query`
的筛选语法本身见 [query](0918_Pandas_UseCase_query.md)，本文聚焦它们的性能意义。

## 问题：中间结果

``` python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.rand(5_000_000, 4), columns=list("abcd"))

r = (df["a"] + df["b"]) * (df["c"] - df["d"])
```

这一行会依次创建：`a+b` 的临时数组（40 MB）→ `c-d` 的临时数组（40 MB）→ 最终乘积（40
MB）。每个临时数组都要遍历一次内存，大数据下**内存带宽成为瓶颈**。

## eval

``` python
r = df.eval("(a + b) * (c - d)")
```

借助 `numexpr`，整个表达式分块在缓存里一次算完，不产生完整大小的中间数组。

``` bash
pip install numexpr
```

没有安装 `numexpr` 时会退回 Python 引擎，效果与普通写法相当甚至更慢。

### 赋值新列

``` python
df.eval("e = (a + b) * (c - d)", inplace=True)         # 新增列
df = df.eval("e = a + b")                              # 返回新表
df = df.eval("""
    s = a + b
    p = a * b
    r = s / p
""")                                                    # 多行，按顺序计算
```

### 引用外部变量

``` python
threshold = 0.5
df.eval("a > @threshold")
```

## query

``` python
df.query("a > 0.5 and (b < 0.2 or c > 0.9)")
df.query("a + b > c")                          # 表达式也走 numexpr
```

`query` 是 `eval` 的**筛选版**：表达式返回布尔，直接用来选行。

## 效果

| 场景                                  | 效果                         |
| ----------------------------------- | -------------------------- |
| 大 DataFrame（百万行以上）+ 多个算术 / 比较的复合表达式 | 常见 1.5\~4 倍加速，内存峰值明显下降     |
| 小 DataFrame（几千到几万行）                 | **反而更慢**（解析字符串、初始化引擎有固定开销） |
| 单个简单运算（`df.a + df.b`）               | 无收益                        |
| 含有 Python 函数调用、`apply`、字符串方法的表达式    | 不受益，甚至不支持                  |

用 `%timeit` 验证，别凭感觉。数据量的临界点大约在 **10 万行以上**，见 [Notebook
基本操作](0887_Tools_Jupyter_Notebook_Basics.md)。

``` python
%timeit (df["a"] + df["b"]) * (df["c"] - df["d"])
%timeit df.eval("(a + b) * (c - d)")
```

## 支持的操作

| 类别   | 支持                                       |
| ---- | ---------------------------------------- |
| 算术   | `+ - * / ** % //`                        |
| 比较   | `< <= > >= == !=`，可链式 `0 < a < 1`        |
| 布尔   | `and or not`、`& \| ~`                    |
| 成员   | `in` / `not in`（`query`）                 |
| 数学函数 | `sin cos exp log sqrt abs` 等（numexpr 内置） |
| 局部变量 | `@var`                                   |

不支持：任意 Python 函数、`str.` 方法（需 `engine="python"`）、`lambda`、切片等。

## 使用 pandas 自身引擎

``` python
df.eval("a + b", engine="numexpr")     # 默认（已安装时）
df.eval("a + b", engine="python")      # 纯 Python，无加速，但能支持更多语法
```

## 与其他提速手段对比

| 手段                  | 适用                                                                            |
| ------------------- | ----------------------------------------------------------------------------- |
| 向量化（逐列运算）           | 首选，见 [向量化与避免 iterrows](0970_Pandas_Performance_iterrows.md)                   |
| `eval` / `query`    | 大表上的多步算术 / 比较，几乎不用改写逻辑                                                        |
| `numba` `@njit`     | 有循环依赖、复杂条件的数值逻辑                                                               |
| `NumPy` 的 `out=` 参数 | 手动避免临时数组，如 `np.add(a, b, out=buf)`                                            |
| 换引擎                 | [Polars](0974_Tools_Polars.md) / [DuckDB](0966_Programing_database_DuckDB.md) |

## query 的筛选性能

``` python
df[(df["a"] > 0.5) & (df["b"] < 0.2) & (df["c"] > 0.1)]       # 每个比较产生一个布尔数组，再做两次 &
df.query("a > 0.5 and b < 0.2 and c > 0.1")                     # numexpr 一次性算完
```

多条件、大表时 `query` 有优势；同时可读性好。更多筛选写法见
[条件筛选](0201_Pandas_UseCase_condition.md)。

## 注意

  - **列名需要是合法标识符**：带空格、点、中文以外的特殊字符要用反引号 `` `my col` ``；
  - `eval` / `query` 会执行字符串中的表达式，**不要把不可信的用户输入传给它**（虽然受限，但仍有风险）；
  - 表达式中的列名拼写错误，报 `UndefinedVariableError`，不如直接用列名在 IDE 里补全方便；
  - 对 `category`、`string`、可空类型（`Int64`）的支持有限，数值列最稳；
  - 结果与普通写法**数值上可能有极小差异**（浮点运算顺序不同）；
  - 复杂业务逻辑的可读性：多步用普通代码 + 注释，不要把整段逻辑塞进一个超长的字符串。

## 实践建议

1.  先写清楚、正确的向量化版本；
2.  在**真实规模**的数据上测速，确认确实是瓶颈；
3.  如果瓶颈是多步算术 / 比较，再试 `eval` / `query` 并对比；
4.  内存是主要问题时，同时考虑分块，见 [分块读取
    chunksize](0972_Pandas_Performance_chunksize.md)。

## Reference

  - [Expression evaluation via
    eval()](https://pandas.pydata.org/docs/user_guide/enhancingperf.html#expression-evaluation-via-eval)
  - [DataFrame.eval](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.eval.html)
  - [numexpr](https://numexpr.readthedocs.io/)
