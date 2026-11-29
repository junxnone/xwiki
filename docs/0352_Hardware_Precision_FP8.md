---
Title | Hardware Precision FP8
-- | --
Created @ | `2026-11-29T11:23:35Z`
Updated @| `2026-11-29T11:23:35Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/352)

---
# FP8

FP8 是 8 位浮点格式，是大模型训练与推理为进一步降低**显存、带宽和计算成本**而引入的新格式。它的数值非常粗糙，因此需要配合**缩放因子**使用。目前最通行的是 OCP（Open Compute Project）定义的两种格式：**E4M3** 和 **E5M2**。

## 两种 FP8 格式

```mermaid
flowchart TB
    subgraph E4M3["E4M3 · 精度优先"]
        a1["S 1"] --- a2["E 4"] --- a3["M 3"]
    end
    subgraph E5M2["E5M2 · 范围优先"]
        b1["S 1"] --- b2["E 5"] --- b3["M 2"]
    end
```

图中：

- 名称里的 `E` 后面的数字是指数位数，`M` 后面的数字是尾数位数，另有 1 位符号位，共 8 位。
- **E4M3**：指数 4 位、尾数 3 位，**精度更高但范围更窄**。
- **E5M2**：指数 5 位、尾数 2 位，**范围更宽但精度更粗**，位布局与 FP16 的高 8 位相同，因此可以与 FP16 方便地互转。

## 参数对比

| 格式 | 指数位 | 尾数位 | bias | 最大有限值 | 最小规格化正数 | 最小非规格化正数 | 无穷大 | NaN |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| E4M3 | 4 | 3 | 7 | 448 | $2^{-6} \approx 0.0156$ | $2^{-9} \approx 0.00195$ | 无 | 有（仅 `S.1111.111` 一种） |
| E5M2 | 5 | 2 | 15 | 57344 | $2^{-14} \approx 6.1\times10^{-5}$ | $2^{-16} \approx 1.5\times10^{-5}$ | 有 | 有 |

表中各列：「指数位/尾数位」是位宽；「bias」是指数偏移；「最大有限值」「最小规格化正数」「最小非规格化正数」决定可表示的数值范围；「无穷大 / NaN」说明特殊值的支持。

E4M3 为了多换取一些数值范围，**没有表示无穷大的编码，并且只保留一个 NaN 编码**（全 1 的指数和全 1 的尾数），因此最大值 448 比常规 IEEE 风格推算出来的 240 大。E5M2 则遵循 IEEE 风格，保留无穷大和多种 NaN。

数值的计算方式与 IEEE 754 一致：

$$
v = (-1)^{S} \times \left(1 + \frac{M}{2^{p}}\right) \times 2^{\,E - \text{bias}}
$$

其中：

- $S$：符号位
- $M$：尾数字段的整数值，$p$ 是尾数位数（E4M3 为 3，E5M2 为 2）
- $E$：指数字段的整数值，$\text{bias}$ 是偏移（E4M3 为 7，E5M2 为 15）

详细解释见《[IEEE 754 FP32 FP64](/0350_Hardware_Precision_IEEE754)》。

## 能表示的数很少

8 位一共只有 256 个编码，E4M3 在 $[1, 2)$ 区间内只有 8 个数：

| 尾数字段 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 数值（指数为 0 时） | 1.000 | 1.125 | 1.250 | 1.375 | 1.500 | 1.625 | 1.750 | 1.875 |

表中第一行是 3 位尾数字段的取值，第二行是对应的值 $1 + M/8$。相邻值间隔 0.125，相对误差最大约 6%。

## 为什么必须缩放

FP8 的动态范围很窄（E4M3 约 $2^{-9} \sim 448$），而神经网络的张量分布各异。因此要为每个张量（或每个分块）引入**缩放因子**，把数据平移到 FP8 的有效范围：

$$
x_{\text{fp8}} = \text{cast}_{\text{fp8}}\!\left(\frac{x}{s}\right), \qquad
\hat{x} = s \cdot x_{\text{fp8}}, \qquad
s = \frac{\max|x|}{x_{\max}^{\text{fp8}}}
$$

其中：

- $x$：原始高精度值（FP32 / BF16）
- $s$：缩放因子（通常保存为 FP32）
- $x_{\max}^{\text{fp8}}$：目标 FP8 格式的最大值（E4M3 为 448，E5M2 为 57344）
- $\text{cast}_{\text{fp8}}$：舍入并转换成 FP8
- $x_{\text{fp8}}$：量化后的 FP8 值，$\hat{x}$ 是还原后的近似值

缩放因子的粒度可以是**每张量**（per-tensor）或**每块**（block-wise，如 MX 格式中每 32 个元素共享一个缩放）。

## E4M3 与 E5M2 怎么搭配

| 数据 | 推荐格式 | 原因 |
| -- | -- | -- |
| 前向的权重、激活 | E4M3 | 数值范围相对集中，需要更高精度 |
| 反向的梯度 | E5M2 | 梯度动态范围大，需要更宽的范围 |
| 推理 | 通常 E4M3 | 精度更重要 |

表中三列：「数据」是张量类别，「推荐格式」是常见选择，「原因」解释取舍。这是 NVIDIA Hopper 的 Transformer Engine 等训练框架的典型做法。

## 硬件支持

| 平台 | 支持情况 |
| -- | -- |
| NVIDIA | Hopper（H100）起 Tensor Core 支持 E4M3/E5M2；Blackwell 增加更低精度（FP4）与 MX 格式 |
| Intel Gaudi | Gaudi 2 / 3 支持 FP8 |
| AMD | MI300 系列支持 FP8 |
| Intel GPU | 部分 Xe 架构的 XMX 引擎支持 FP8，视代际而定 |

表中两列：「平台」是硬件，「支持情况」是它对 FP8 的原生支持。各厂商的 FP8 编码和舍入细节略有差异（例如 AMD 与 NVIDIA 的 E4M3 变体），使用时需要核对规格。

## 与其他低精度格式的关系

- 比它宽：《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》。
- 比它窄的整数格式：《[INT8 与量化](/0353_Hardware_Precision_INT8)》，INT8 是均匀分布，FP8 是对数分布，更适合长尾分布的数据。
- 使用 FP8 会带来更大的舍入误差，参见《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》。

## Reference

- [FP8 Formats for Deep Learning (Micikevicius et al., 2022)](https://arxiv.org/abs/2209.05433)
- [OCP 8-bit Floating Point Specification (OFP8)](https://www.opencompute.org/documents/ocp-8-bit-floating-point-specification-ofp8-revision-1-0-2023-12-01-pdf-1)
- [NVIDIA Transformer Engine](https://github.com/NVIDIA/TransformerEngine)

