-----

| Title     | Hardware Precision FP16BF16                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:23:32Z`                               |
| Updated @ | `2026-11-29T11:23:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/351) |

-----

# FP16 与 BF16

深度学习训练和推理为了节省**显存、带宽和算力**，广泛使用 16 位浮点数。常见的有两种：\*\*FP16（半精度）\*\*和
**BF16（Brain Floating Point）**，它们都是 16 位，但把位数分配给指数和尾数的方式不同。

## 位布局对比

``` mermaid
flowchart TB
    subgraph FP32["FP32 · 32 位"]
        a1["S 1"] --- a2["E 8"] --- a3["M 23"]
    end
    subgraph FP16["FP16 · 16 位"]
        b1["S 1"] --- b2["E 5"] --- b3["M 10"]
    end
    subgraph BF16["BF16 · 16 位"]
        c1["S 1"] --- c2["E 8"] --- c3["M 7"]
    end
```

图中：

  - S、E、M 分别是符号位、指数位和尾数位，数字是对应的位数。
  - **FP16** 的指数只有 5 位，尾数 10 位：精度比 BF16 高，但数值范围小。
  - **BF16** 保留了与 FP32 相同的 8 位指数，尾数只有 7 位：数值范围与 FP32 一样大，但精度更低。
  - BF16 可以看作"把 FP32 的低 16 位直接截掉"，所以 FP32 与 BF16 之间的转换非常廉价。

## 参数对比

| 格式   | 符号 | 指数 | 尾数 | bias | 最大有限值                  | 最小规格化正数                              | 机器精度 $\\varepsilon$                  |
| ---- | -- | -- | -- | ---- | ---------------------- | ------------------------------------ | ------------------------------------ |
| FP32 | 1  | 8  | 23 | 127  | 约 $3.40\\times10^{38}$ | $\\approx 1.18\\times10^{-38}$       | $2^{-23}\\approx 1.19\\times10^{-7}$ |
| FP16 | 1  | 5  | 10 | 15   | 65504                  | $2^{-14}\\approx 6.10\\times10^{-5}$ | $2^{-10}\\approx 9.77\\times10^{-4}$ |
| BF16 | 1  | 8  | 7  | 127  | 约 $3.39\\times10^{38}$ | $\\approx 1.18\\times10^{-38}$       | $2^{-7}\\approx 7.81\\times10^{-3}$  |

表中各列：「符号/指数/尾数」是位宽；「bias」是指数偏移；「最大有限值」「最小规格化正数」决定动态范围；「机器精度」是相对精度，值越小精度越高。

数值的计算方式与 FP32 完全相同：

$$ v = (-1)^{S} \\times \\left(1 + \\frac{M}{2^{p}}\\right) \\times
2^{,E - \\text{bias}} $$

其中：

  - $v$：浮点数的值
  - $S$：符号位
  - $M$：尾数字段的整数值，$p$ 是尾数位数（FP16 为 10，BF16 为 7）
  - $E$：指数字段的整数值，$\\text{bias}$ 为偏移（FP16 为 15，BF16 为 127）

详细解释见《[IEEE 754 FP32 FP64](/0350_Hardware_Precision_IEEE754)》。

## 动态范围与精度的取舍

  - **FP16**：最大值只有 **65504**，训练时梯度或激活很容易**上溢**；梯度很小时又会**下溢**成 0。
  - **BF16**：范围与 FP32 相同，几乎不会溢出，因此**训练更稳定**，不需要损失缩放；但只有约 2–3
    位十进制有效数字，精度粗。

<!-- end list -->

``` python
import torch
x = torch.tensor(70000.0)
print(x.half())       # inf          (FP16 上溢)
print(x.bfloat16())   # 70144.       (BF16 不溢出，但精度有损)
```

示例中 70000 超过 FP16 的最大值 65504 变成 `inf`；BF16 能表示，但被舍入成相邻可表示的数 70144。

## 损失缩放（Loss Scaling）

FP16 训练中，梯度的绝对值常常很小，落到 FP16 的下溢区域变成 0。**损失缩放**先把损失乘以一个放大因子，反向传播后再把梯度除回去：

$$ \\hat{g} = \\frac{1}{s},\\nabla\_\\theta\\bigl(s \\cdot
L(\\theta)\\bigr) $$

其中：

  - $L(\\theta)$：原始损失函数，$\\theta$ 是模型参数
  - $s$：缩放因子（常见 1024 或动态调整），使小梯度落入 FP16 可表示范围
  - $\\nabla\_\\theta$：对参数求梯度
  - $\\hat{g}$：还原后的梯度，数学上与不缩放时相同

BF16 的指数范围与 FP32 一致，通常**不需要**损失缩放。

## 混合精度训练

纯 16 位训练精度不够，常用**混合精度**：

| 内容                       | 精度          | 原因                  |
| ------------------------ | ----------- | ------------------- |
| 前向与反向计算（矩阵乘、卷积）          | FP16 / BF16 | 快，省显存，硬件有专用单元       |
| 权重的"主副本"（master weights） | FP32        | 更新量很小，需要保留精度        |
| 损失、归一化、Softmax 的累加       | FP32        | 对精度敏感，容易溢出或误差累积     |
| 矩阵乘的累加器                  | FP32        | 避免长求和的误差，硬件内部通常就是这样 |

表中三列：「内容」是计算环节，「精度」是推荐使用的格式，「原因」说明理由。PyTorch 中对应的功能是 AMP（Automatic Mixed
Precision）。

## 硬件支持

| 平台           | 支持情况                                                            |
| ------------ | --------------------------------------------------------------- |
| NVIDIA GPU   | Volta 起支持 FP16 Tensor Core；Ampere 起支持 BF16                      |
| Intel CPU    | AVX-512 BF16、AMX（Sapphire Rapids 及以后）支持 BF16；部分平台支持 AVX512-FP16 |
| Intel GPU    | Xe 架构的 XMX 引擎支持 FP16/BF16                                       |
| ARM / 手机 NPU | 多数支持 FP16；较新的内核支持 BF16                                          |

表中两列：「平台」是硬件，「支持情况」是它对 16 位格式的原生支持范围。不同代际差异很大，使用前需要查阅具体型号。

## 如何选择

| 场景              | 建议                                                                                     |
| --------------- | -------------------------------------------------------------------------------------- |
| 训练大模型           | 优先 BF16，稳定、无需损失缩放                                                                      |
| 老硬件（不支持 BF16）训练 | FP16 + 损失缩放                                                                            |
| 推理              | FP16 或 BF16 均可，FP16 精度更高，BF16 范围更大；以模型实测精度为准                                           |
| 需要更高压缩          | 再往下考虑《[FP8](/0352_Hardware_Precision_FP8)》或《[INT8 与量化](/0353_Hardware_Precision_INT8)》 |

表中三列：「场景」是使用情境，「建议」是推荐格式。

## Reference

  - [Half-precision floating-point format -
    Wikipedia](https://en.wikipedia.org/wiki/Half-precision_floating-point_format)
  - [bfloat16 floating-point format -
    Wikipedia](https://en.wikipedia.org/wiki/Bfloat16_floating-point_format)
  - [Mixed Precision Training (Micikevicius et
    al., 2017)](https://arxiv.org/abs/1710.03740)
  - [A Study of BFLOAT16 for Deep Learning
    Training](https://arxiv.org/abs/1905.12322)
