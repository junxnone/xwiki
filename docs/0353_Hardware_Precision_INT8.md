---
Title | Hardware Precision INT8
-- | --
Created @ | `2026-11-29T11:23:37Z`
Updated @| `2026-11-29T11:23:37Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/353)

---
# INT8 与量化

**量化（Quantization）**是把高精度的浮点数（FP32 / FP16）映射到低位宽整数（最常用 INT8）的技术。INT8 只有 256 个取值，但整数运算更快、更省电、占用的内存和带宽只有 FP32 的 1/4，因此广泛用于模型推理加速。

## 为什么 INT8 更快

| 方面 | 收益 |
| -- | -- |
| 存储 | 模型体积缩小为 FP32 的 1/4（FP16 的 1/2） |
| 带宽 | 同样的内存带宽能搬 4 倍的数据，对访存受限的算子帮助最大 |
| 计算 | SIMD 一条指令处理更多元素；专用指令（VNNI、DP4A、Tensor Core 的 INT8 模式）吞吐更高 |
| 功耗 | 整数乘加比浮点电路简单，能耗更低 |

表中两列：「方面」是收益维度，「收益」是具体表现。更宽的 SIMD 与 VNNI 指令见《[SIMD 概览](/0007_Hardware_SIMD)》。

## 线性量化的基本公式

最常用的是**线性（均匀）量化**：用一个缩放因子和一个零点把实数映射到整数。

$$
q = \text{clip}\!\left(\text{round}\!\left(\frac{x}{s}\right) + z,\; q_{\min},\; q_{\max}\right), \qquad
\hat{x} = s\,(q - z)
$$

其中：

- $x$：原始浮点值
- $q$：量化后的整数值，INT8 的范围是 $[-128, 127]$（有符号）或 $[0, 255]$（无符号）
- $s$：缩放因子（scale），表示一个整数步长对应多大的实数
- $z$：零点（zero point），使实数 0 能被精确表示
- $q_{\min}, q_{\max}$：目标整数的范围
- $\text{round}$：四舍五入（或向偶数舍入），$\text{clip}$：截断到范围内
- $\hat{x}$：反量化后的近似值，$x - \hat{x}$ 就是量化误差

## 对称与非对称量化

| 方式 | 缩放与零点 | 特点 |
| -- | -- | -- |
| 对称量化 | $s = \dfrac{\max\lvert x\rvert}{127}$，$z = 0$ | 计算简单，常用于权重；若数据分布偏向一侧会浪费一半范围 |
| 非对称量化 | $s = \dfrac{x_{\max} - x_{\min}}{255}$，$z = \text{round}\!\left(-\dfrac{x_{\min}}{s}\right)$ | 更充分利用 256 个取值，常用于激活（如 ReLU 之后全为非负） |

表中三列：「方式」是类型；「缩放与零点」给出常见取法，其中 $x_{\max}, x_{\min}$ 是被量化数据的上下界；「特点」说明取舍。

## 量化粒度

| 粒度 | 含义 | 精度 | 开销 |
| -- | -- | -- | -- |
| Per-tensor | 整个张量共用一个 $s$ | 较低 | 最小 |
| Per-channel | 每个输出通道一个 $s$ | 较高 | 小，权重量化常用 |
| Per-group / block | 每若干个元素（如 128）一个 $s$ | 高 | 稍大，大模型权重量化常用 |

表中三列：「粒度」是共享缩放因子的范围；「精度」是量化后的保真程度；「开销」是需要额外存储和处理的缩放因子数量。**粒度越细，量化误差越小，但元数据越多**。

## INT8 矩阵乘的计算过程

量化后，矩阵乘法在整数域完成，并用 INT32 累加防止溢出：

$$
y \approx s_x\, s_w \sum_{k} q_x[k]\; q_w[k]
$$

其中：

- $y$：输出的近似实数值
- $s_x$、$s_w$：输入激活与权重的缩放因子
- $q_x[k]$、$q_w[k]$：对应的 INT8 整数
- $\sum_k$：沿内积维度累加，用 **INT32 累加器**保存，避免 INT8 乘积和累加溢出

得到的 INT32 结果再乘以 $s_x s_w$ 还原为浮点，或经**重量化（requantize）**转回 INT8 传给下一层。

## 量化方法

```mermaid
flowchart LR
    M[FP32 模型] --> PTQ[训练后量化 PTQ<br/>用校准数据确定 s 和 z]
    M --> QAT[量化感知训练 QAT<br/>训练时模拟量化误差]
    PTQ --> Q[INT8 模型]
    QAT --> Q
```

图中：

- **PTQ（Post-Training Quantization）**：不需要重新训练，用少量**校准数据**统计张量的取值范围，确定缩放因子，简单快速，精度损失视模型而定。
- **QAT（Quantization-Aware Training）**：训练中插入"伪量化"节点，让模型适应量化误差，精度通常最好，但需要训练资源。
- 两条路径最终都得到可以在 INT8 硬件上运行的模型。

校准时确定范围的常用方法：

| 方法 | 做法 |
| -- | -- |
| MinMax | 直接取最小、最大值，对离群值敏感 |
| 百分位 | 取如 99.99 分位数作为范围，丢弃极端离群值 |
| KL 散度 / 熵 | 选择让量化前后分布差异最小的截断阈值 |
| MSE | 选择使量化误差均方最小的范围 |

表中两列：「方法」是校准策略，「做法」是核心思路。

## 常见问题

- **离群值**：少数特别大的值会撑大范围，使其余值分辨率下降。大语言模型中尤其明显，催生了 SmoothQuant、逐组量化等方法。
- **敏感层**：首尾层、注意力的 Softmax、LayerNorm 等对精度敏感，常保留 FP16/FP32（混合精度）。
- **溢出与饱和**：整数运算要关注累加器宽度，避免 INT8×INT8 累加到 INT8 时溢出。
- **精度评估**：必须在目标任务上验证准确率，而不是只看量化误差。

## 和其他格式的对比

| 格式 | 分布 | 特点 |
| -- | -- | -- |
| INT8 | 均匀 | 硬件支持广，适合推理；需要缩放与校准 |
| FP8 | 对数（浮点） | 适合长尾分布、训练，见《[FP8](/0352_Hardware_Precision_FP8)》 |
| FP16 / BF16 | 浮点 | 简单，无需校准，见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》 |
| INT4 / 低比特 | 均匀 | 大模型权重压缩，需要更细粒度和更精细的方法 |

表中三列：「格式」是类型，「分布」描述可表示数值的间隔，「特点」是适用场景。

## 在 OpenVINO 等工具中的使用

- OpenVINO 通过 NNCF 完成 PTQ / QAT，生成 INT8 模型，参见 [NNCF](https://junxnone.github.io/aiwiki/#/0451_Tools_OV_NNCF) 与 [量化](https://junxnone.github.io/aiwiki/#/0312_MO_Quantization)。
- 量化后的精度、速度提升需要实测，不同硬件对 INT8 的支持程度差异很大。

## Reference

- [Quantization - Hugging Face Optimum 文档](https://huggingface.co/docs/optimum/concept_guides/quantization)
- [Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference (Jacob et al., 2018)](https://arxiv.org/abs/1712.05877)
- [SmoothQuant (Xiao et al., 2022)](https://arxiv.org/abs/2211.10438)

