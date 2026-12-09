-----

| Title     | Hardware Precision Advanced                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:47:21Z`                               |
| Updated @ | `2026-12-09T10:55:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/723) |

-----

# 进阶数值：十进制浮点 Posit Kahan 与浮点异常

IEEE 754
二进制浮点覆盖了绝大多数计算，但它有局限：十进制小数不能精确表示，求和会累积误差，极小数的处理会拖慢速度。本文介绍四类进阶主题：十进制浮点与
BCD，Posit 与块浮点，随机舍入与 Kahan 求和，浮点异常与 FTZ/DAZ。基础见《[IEEE 754 FP32
FP64](/0350_Hardware_Precision_IEEE754)》与《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》。

## 十进制浮点与 BCD

二进制浮点不能精确表示 0.1，所以 `0.1 + 0.2 != 0.3`。金融、计费等场景要求**十进制结果精确**。

| 方案                      | 做法                                        | 例子                                               |
| ----------------------- | ----------------------------------------- | ------------------------------------------------ |
| 整数缩放                    | 用整数存「分」，约定小数位                             | 常见做法，简单可靠，注意溢出                                   |
| **BCD**（二进制编码十进制）       | 每个十进制位用 4 位二进制表示                          | 老式计算器、部分大型机与嵌入式，x86 有 `AAA` 等调整指令（64 位模式已废弃）     |
| **IEEE 754-2008 十进制浮点** | decimal32、decimal64、decimal128，用十进制指数与有效数 | IBM POWER 与 z 系列有硬件支持，Intel 平台多为软件库              |
| 高精度十进制库                 | 任意精度                                      | Python `decimal`、Java `BigDecimal`、C\# `decimal` |

表中三列：「方案」是名称，「做法」是原理，「例子」是实现。十进制浮点硬件稀少，**软件实现比二进制浮点慢一到两个数量级**，所以只在必须精确十进制舍入时使用。

## Posit 与块浮点

**Posit（Type III Unum）**：用「符号、regime、指数、尾数」，其中 **regime** 是变长的游程编码，使**接近
1 的数精度高、很大很小的数精度低**（锥形精度）。优点：同位宽下动态范围与精度折中更好，无 NaN
的多种表示、只有一个零与一个无穷（NaR）。局限：硬件支持几乎没有，生态小，主要在研究与
FPGA 原型中。

**块浮点（Block Floating Point）**：一组数共享一个指数，各自只存尾数。

| 格式                     | 共享指数的粒度                               | 说明                                                   |
| ---------------------- | ------------------------------------- | ---------------------------------------------------- |
| 经典块浮点                  | 整个数组或块                                | DSP 里的传统做法                                           |
| **MX（Microscaling）**   | 32 个元素共享一个 8 位指数，元素为 FP8/FP6/FP4/INT8 | 面向 AI，见《[MX 与低比特格式](/0428_Hardware_Precision_MX)》    |
| NVFP4                  | 16 个元素共享 FP8 缩放，外加张量级缩放               | 见《[FP4 与结构化稀疏](/0745_Hardware_GPU_LLM_Architecture)》 |
| Google bfloat 与 TPU 内部 | 类似的共享缩放                               | 见《[TPU 与 XLA](/0744_Hardware_Accelerator_Advanced)》  |

表中三列：「格式」是名称，「共享指数的粒度」是共享范围，「说明」是特点。块浮点的好处：存储与带宽接近整数，同时保留一定动态范围，硬件乘加单元可以做成整数乘法加块级指数处理，面积与功耗小。

## 随机舍入与 Kahan 求和

**舍入模式**：IEEE 默认「就近舍入到偶数」。**随机舍入（stochastic
rounding）**按到两侧距离的比例随机向上或向下取整，使**期望无偏**：

$$ \\operatorname{SR}(x) = \\begin{cases} \\lceil x \\rceil\_\\epsilon &
\\text{概率 } \\dfrac{x - \\lfloor x \\rfloor\_\\epsilon}{\\epsilon} \\
\\lfloor x \\rfloor\_\\epsilon & \\text{其余} \\end{cases} $$

其中：$\\epsilon$ 为目标格式在 $x$ 附近的最小间隔，$\\lfloor x
\\rfloor\_\\epsilon$、$\\lceil x \\rceil\_\\epsilon$
为相邻的两个可表示值。用途：低精度训练（FP8、BF16
累积小梯度时，就近舍入会让比间隔小的更新永远丢失，随机舍入能保留期望）。部分 AI 加速器（如 Graphcore
IPU、AWS Trainium）有硬件随机舍入。

**Kahan 补偿求和**：顺序求和时每步的舍入误差会累积，Kahan 算法额外维护一个**补偿项** $c$ 记录丢失的低位：

``` c
float sum = 0.0f, c = 0.0f;
for (int i = 0; i < n; i++) {
    float y = x[i] - c;      // 先扣除上一步丢失的部分
    float t = sum + y;       // 大数加小数，y 的低位被丢
    c = (t - sum) - y;       // 恢复被丢的部分
    sum = t;
}
```

误差界从 $O(n\\epsilon)$ 降到 $O(\\epsilon)$ 量级（与 $n$ 基本无关）。注意：**`-ffast-math`
会让编译器把补偿项化简掉**，导致算法失效；SIMD
与多线程的并行规约会改变加法顺序（见《[数值与精度](/0281_Hardware_Precision)》），可用**分块（pairwise）求和**（误差
$O(\\log n \\cdot \\epsilon)$，NumPy 的 `sum` 即采用）、多个累加器、或用更高精度累加器（FP32 累加
FP16 数据，Tensor Core 的做法）。

## 浮点异常 FTZ 与 DAZ

IEEE 754 定义五类异常：无效操作（如
0/0）、除零、上溢、下溢、不精确。默认只置状态位，不中断程序。\*\*非规格化数（denormal）\*\*出现在下溢区，表示比最小规格化数更小的值，让下溢「渐进」。

| 机制                      | 含义                                                                           | 影响                    |
| ----------------------- | ---------------------------------------------------------------------------- | --------------------- |
| FTZ（Flush To Zero）      | 结果为非规格化数时输出 0                                                                | 以精度换速度                |
| DAZ（Denormals Are Zero） | 输入的非规格化数当作 0                                                                 | 同上，避免输入端的慢路径          |
| x86                     | MXCSR 寄存器的 FTZ、DAZ 位；`_MM_SET_FLUSH_ZERO_MODE`、`_MM_SET_DENORMALS_ZERO_MODE` | 对 SSE/AVX 生效，x87 不受影响 |
| Arm                     | FPCR 的 FZ 位（部分实现是默认）                                                         | —                     |
| GPU                     | CUDA 编译选项 `-ftz=true`、`--use_fast_math`                                      | 性能与精度折中               |

表中三列：「机制」是名称，「含义」是行为，「影响」是效果。**为什么要关心**：在 x86
上，涉及非规格化数的运算常需要微码辅助，**单条指令可慢上百个周期**；音频
IIR 滤波衰减到接近 0、神经网络里的极小权重或梯度、物理仿真的衰减量，都可能意外地陷入慢路径。排查方法：用 `perf`
看微码辅助相关事件，或简单地在程序入口设置 FTZ/DAZ
对比时间。**代价**：可能改变数值结果（极小值变
0），对要求位精确或依赖渐进下溢的算法不适用，编译器的 `-ffast-math`
会隐式开启它，见《[编译选项与
-march](/0750_Hardware_Lib_Compiler)》。

## 相关文章

  - 精度总览见《[数值精度](/0281_Hardware_Precision)》；低精度格式见《[FP16 与
    BF16](/0351_Hardware_Precision_FP16BF16)》。

## Reference

  - [IEEE 754-2008 decimal floating
    point](https://en.wikipedia.org/wiki/Decimal_floating_point)
  - Gustafson & Yonemoto, *Beating Floating Point at its Own Game: Posit
    Arithmetic*
  - Higham, *The accuracy of floating point summation*, SIAM J. Sci.
    Comput. 1993
  - [OCP Microscaling Formats (MX)
    Specification](https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf)
