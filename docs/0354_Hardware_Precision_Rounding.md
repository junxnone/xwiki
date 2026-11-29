---
Title | Hardware Precision Rounding
-- | --
Created @ | `2026-11-29T11:23:40Z`
Updated @| `2026-11-29T11:23:40Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/354)

---
# 舍入误差与非规格化数

浮点数只能表示有限个数，其他实数要**舍入**到最近的可表示值，由此产生**舍入误差**。接近 0 的数还有一类特殊的编码——**非规格化数**，让数值能平滑地趋向 0。理解这两点，才能解释"为什么累加结果和预期差一点"和"为什么某些计算突然变慢"。

## 舍入模式

IEEE 754 定义了 5 种舍入模式，默认是**向最近偶数舍入**（round to nearest, ties to even）。

| 模式 | 规则 | 例子（舍入到整数） |
| -- | -- | -- |
| 向最近偶数（默认） | 取最近的可表示值；恰好在中间时取尾数为偶数的那个 | 2.5 → 2，3.5 → 4 |
| 向最近，远离零 | 恰好在中间时取绝对值较大的 | 2.5 → 3，-2.5 → -3 |
| 向零舍入（截断） | 直接丢弃多余位 | 2.7 → 2，-2.7 → -2 |
| 向 +∞ 舍入（向上） | 取不小于该值的最小可表示数 | 2.1 → 3，-2.9 → -2 |
| 向 −∞ 舍入（向下） | 取不大于该值的最大可表示数 | 2.9 → 2，-2.1 → -3 |

表中各列：「模式」是名称，「规则」是取舍标准，「例子」给出舍入到整数时的结果。默认模式让"恰好在中间"的情况向上、向下各占一半，**避免系统性偏差**。

## 误差的度量

一次舍入的相对误差有上界：

$$
\left|\frac{\text{fl}(x) - x}{x}\right| \le u = \frac{\varepsilon}{2} = 2^{-p-1}
$$

其中：

- $x$：真实的实数值
- $\text{fl}(x)$：$x$ 舍入后得到的浮点数
- $u$：单位舍入误差（unit roundoff），向最近舍入时是机器精度的一半
- $\varepsilon = 2^{-p}$：机器精度（machine epsilon），1 与下一个更大浮点数的间隔
- $p$：尾数位数（FP32 为 23，FP64 为 52，FP16 为 10，BF16 为 7，E4M3 为 3）

据此，浮点运算可以用"标准模型"描述：$\text{fl}(a \circ b) = (a \circ b)(1 + \delta)$，$|\delta| \le u$。

| 格式 | 尾数位 $p$ | 机器精度 $\varepsilon = 2^{-p}$ | 大致十进制有效位 |
| -- | -- | -- | -- |
| FP64 | 52 | $2.2 \times 10^{-16}$ | 15–16 |
| FP32 | 23 | $1.2 \times 10^{-7}$ | 7 |
| FP16 | 10 | $9.8 \times 10^{-4}$ | 3 |
| BF16 | 7 | $7.8 \times 10^{-3}$ | 2–3 |
| FP8 E4M3 | 3 | $0.125$ | 约 1 |

表中各列：「格式」是浮点类型，「尾数位」「机器精度」是精度的度量，「有效位」是换算成十进制的大致位数。位数越少，单次舍入的相对误差越大。

## 误差如何累积

| 现象 | 说明 | 缓解办法 |
| -- | -- | -- |
| 大数吃小数 | 求和时 $10^8 + 1 - 10^8$ 在 FP32 中得到 0，小数被舍掉 | 先加小的，或用高精度累加器 |
| 灾难性抵消 | 两个相近的数相减，有效位大量丢失，相对误差被放大 | 改写公式，避免相减，如用 $\dfrac{1}{\sqrt{x+1}+\sqrt{x}}$ 代替 $\sqrt{x+1}-\sqrt{x}$ |
| 结合律不成立 | $(a+b)+c \neq a+(b+c)$，**并行求和的顺序不同，结果也会略有差异** | 固定归约顺序，或接受容差 |
| 长累加漂移 | 逐个累加 $n$ 个数，误差上界约与 $n$ 成正比 | 成对求和（误差约 $\log n$）、Kahan 补偿求和 |

表中三列：「现象」是常见情形，「说明」解释原因，「缓解办法」是常见对策。

**Kahan 补偿求和**用一个额外变量记录每次丢掉的低位，再补回下一次加法：

```python
def kahan_sum(xs):
    s = 0.0
    c = 0.0            # 补偿：累积被舍掉的低位
    for x in xs:
        y = x - c
        t = s + y
        c = (t - s) - y
        s = t
    return s
```

## 非规格化数

规格化数有隐含的前导 1，所以最小的规格化数 $2^{1-\text{bias}}$ 与 0 之间会有一个**空隙**。为了让数值逐渐下溢到 0，IEEE 754 引入**非规格化数（subnormal / denormal）**：指数字段全 0 且尾数非 0 时，没有隐含的前导 1。

$$
v = (-1)^{S} \times \frac{M}{2^{p}} \times 2^{\,1 - \text{bias}}
$$

其中：

- $S$：符号位
- $M$：尾数字段的整数值，非 0
- $p$：尾数位数
- $\text{bias}$：指数偏移；非规格化数固定使用指数 $1 - \text{bias}$，与最小规格化数的指数相同

| 格式 | 最小规格化正数 | 最小非规格化正数 |
| -- | -- | -- |
| FP32 | $2^{-126} \approx 1.18 \times 10^{-38}$ | $2^{-149} \approx 1.4 \times 10^{-45}$ |
| FP64 | $2^{-1022} \approx 2.23 \times 10^{-308}$ | $2^{-1074} \approx 4.9 \times 10^{-324}$ |
| FP16 | $2^{-14} \approx 6.1 \times 10^{-5}$ | $2^{-24} \approx 6.0 \times 10^{-8}$ |

表中三列：「格式」是浮点类型，后两列给出规格化与非规格化的下限。非规格化数让**相邻数之间的间隔在 0 附近保持恒定**，避免"相邻两个不同的数相减得到 0"，这叫**渐进下溢（gradual underflow）**。

## 非规格化数的性能代价

- 许多 CPU 对非规格化数的运算**走微码或慢速路径，慢几十到上百倍**，在信号处理、音频、递归滤波等逐渐衰减到 0 的场景中会突然拖慢程序。
- 常见处理方式是开启 **FTZ（Flush To Zero）** 与 **DAZ（Denormals Are Zero）**：把非规格化的结果或输入当作 0。

```c
#include <xmmintrin.h>
#include <pmmintrin.h>

// x86 SSE：开启 FTZ 与 DAZ，牺牲极小数的精度换取速度
_MM_SET_FLUSH_ZERO_MODE(_MM_FLUSH_ZERO_ON);
_MM_SET_DENORMALS_ZERO_MODE(_MM_DENORMALS_ZERO_ON);
```

- 编译器选项如 `-ffast-math`（GCC/Clang）、`/fp:fast`（MSVC）、Intel 编译器的 `-ftz` 也会影响此行为，但同时放宽了其他 IEEE 语义，使用要谨慎。
- 深度学习框架中，低精度格式（FP16、BF16、FP8）的非规格化行为由硬件和库决定，有些实现直接冲零。

## 实用建议

- 比较浮点数用**相对 + 绝对容差**，不要直接 `==`。
- 累加大量数据时使用成对求和或高精度累加器。
- 并行归约结果与串行有微小差异属于正常，需要**可复现**时要固定归约顺序。
- 低精度训练和推理时，关注**累加器的精度**和**范围**（溢出、下溢）。
- 性能分析时如果出现不明原因的减速，检查是否有大量非规格化数。

## 相关文章

- 浮点格式的位布局见《[IEEE 754 FP32 FP64](/0350_Hardware_Precision_IEEE754)》。
- 低精度格式见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》《[FP8](/0352_Hardware_Precision_FP8)》。
- 量化误差见《[INT8 与量化](/0353_Hardware_Precision_INT8)》。
- 数值精度总览见《[数值精度](/0281_Hardware_Precision)》。

## Reference

- [Rounding - Wikipedia](https://en.wikipedia.org/wiki/Rounding)
- [Subnormal number - Wikipedia](https://en.wikipedia.org/wiki/Subnormal_number)
- [Kahan summation algorithm - Wikipedia](https://en.wikipedia.org/wiki/Kahan_summation_algorithm)
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)

