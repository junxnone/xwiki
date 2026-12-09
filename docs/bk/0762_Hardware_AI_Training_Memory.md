-----

| Title     | Hardware AI Training Memory                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:52:13Z`                               |
| Updated @ | `2026-12-09T10:59:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/762) |

-----

# 训练显存：构成 混合精度与激活重计算

训练大模型的第一道关卡通常是**显存**。本文讲三件事：显存都被什么占用（参数、梯度、优化器状态、激活），混合精度训练与硬件支持，激活重计算（以算力换显存）。前置见《[显存与带宽](/0391_Hardware_GPU_Memory)》《[FP16
与
BF16](/0351_Hardware_Precision_FP16BF16)》《[FP8](/0352_Hardware_Precision_FP8)》。

## 训练显存构成 参数 梯度 优化器 激活

训练一个 $\\Psi$ 个参数的模型，用 **Adam 优化器与混合精度**（FP16/BF16 计算、FP32
主权重）时，**模型状态**占用（每个参数的字节数）：

| 项                            | 精度        | 字节/参数  |
| ---------------------------- | --------- | ------ |
| 参数（计算用）                      | BF16/FP16 | 2      |
| 梯度                           | BF16/FP16 | 2      |
| **FP32 主权重（master weights）** | FP32      | 4      |
| Adam 一阶动量 $m$                | FP32      | 4      |
| Adam 二阶动量 $v$                | FP32      | 4      |
| **合计**                       | —         | **16** |

表中三列：「项」「精度」「字节/参数」。所以**仅模型状态约需 $16\\Psi$ 字节**：70 亿参数约 112
GB，**远大于单卡显存**，这是需要并行与分片的原因（ZeRO、FSDP，见《[并行策略与互连需求](/0763_Hardware_AI_Training_Parallel)》）。纯
BF16 训练（不用 FP32 主权重）、8 位优化器（8-bit Adam）、Adafactor、Lion 等可减小。

**激活（activations）**：反向传播需要前向各层的中间结果，其大小**随批量与序列长度增长**。Transformer
每层激活的粗略估计（不含重计算，FP16，来自 Megatron-LM 的分析）：

$$ \\text{Activation per layer} \\approx s,b,h\\left(34 +
5,\\frac{a,s}{h}\\right) \\ \\text{字节} $$

其中：$s$ 为序列长度，$b$ 为微批量大小，$h$ 为隐藏维度，$a$ 为注意力头数；括号里 34
项来自线性层与归一化等的输入输出，$5as/h$
项是注意力分数矩阵（$\\propto
s^2$）相关项。**序列越长，注意力项越占主导**，FlashAttention
不物化该矩阵，大幅降低此项，见《[FlashAttention](/0742_Hardware_GPU_Software)》。其他占用：

| 项                | 说明                                                                      |
| ---------------- | ----------------------------------------------------------------------- |
| **临时缓冲与工作区**     | cuBLAS/cuDNN 工作区、通信缓冲（NCCL）                                             |
| **CUDA 上下文**     | 每进程约数百 MB                                                               |
| **显存碎片与分配器开销**   | PyTorch 缓存分配器的预留；`expandable_segments`、`torch.cuda.memory_summary()` 查看 |
| **输入数据与 logits** | 词表大时 logits（$b \\cdot s \\cdot V$）很大，可用分块交叉熵                            |

表中两列：「项」「说明」。**估算与测量**：先用公式估算再用
`torch.cuda.max_memory_allocated()`、`nsys`
的显存时间线、`torch.cuda.memory._record_memory_history()`
验证；**常见瓶颈判断**：参数少而序列长 → 激活主导；参数多而序列短 → 模型状态主导。

## 混合精度训练与硬件支持

**混合精度**：前向与反向用**低精度**（FP16/BF16/FP8）算，用 **FP32 保存主权重与累加**，兼顾速度与稳定性。

| 格式                      | 动态范围                           | 是否需要损失缩放             | 说明                                                                                                                     |
| ----------------------- | ------------------------------ | -------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| FP16（5 位指数、10 位尾数）      | 小（约 $6\\times10^{-5}$ 到 65504） | **需要**（Loss Scaling） | 梯度易**下溢**为 0；动态缩放：放大损失使梯度落入表示范围，溢出（出现 Inf/NaN）就降低缩放并跳过该步，反向后再缩小；`torch.cuda.amp.GradScaler`                            |
| **BF16**（8 位指数、7 位尾数）   | **同 FP32**                     | **通常不需要**            | 精度更低但范围大，训练更稳，**大模型首选**；需要硬件支持（Ampere 及以后、TPU、Intel AMX、AMD MI 系列），见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》 |
| **TF32**（NVIDIA，19 位表示） | 同 FP32 的范围                     | 不需要                  | Ampere 起的 Tensor Core 格式：FP32 输入内部用 10 位尾数乘，**无需改代码**即可加速 FP32 矩阵乘（`torch.backends.cuda.matmul.allow_tf32`）            |
| **FP8**（E4M3、E5M2）      | E5M2 范围大，E4M3 精度高              | 需要**逐张量缩放**          | Hopper 起；**Transformer Engine** 自动选择格式与缩放（前向 E4M3，反向梯度 E5M2），累加用 FP32/FP16，见《[FP8](/0352_Hardware_Precision_FP8)》      |
| FP4、MX 格式               | 块缩放                            | 块缩放                  | 前沿，见《[FP4 与结构化稀疏](/0745_Hardware_GPU_LLM_Architecture)》                                                                |

表中四列：「格式」「动态范围」「是否需要损失缩放」「说明」。**数值安全**：对数值敏感的操作保持
FP32：**softmax、LayerNorm/RMSNorm 的统计量、损失函数、梯度累加、优化器更新**（框架的 autocast
白名单自动处理）；**规约求和用 FP32 累加**，见《[Posit 与块浮点 与 Kahan
求和](/0723_Hardware_Precision_Advanced)》。**硬件视角**：Tensor Core 的低精度吞吐是
FP32 的数倍到十数倍，见《[Tensor
Core](/0420_Hardware_GPU_NVIDIA_TensorCore)》，所以混合精度**既省显存又提速**；检查是否真正用上
Tensor Core（`nsys` 看 `tensor` 相关 kernel，Nsight Compute 的 Tensor Core
利用率，见《[GPU
开发工具](/0743_Hardware_GPU_DebugTools)》）。**训练稳定性问题**：loss
变 NaN → 检查学习率、缩放因子、BF16/FP32 对比、梯度裁剪；FP8 需要**逐层监控 amax**。

## 激活重计算与显存换算力

**激活重计算（activation checkpointing / gradient
checkpointing）**：前向时**只保存部分层的输入（检查点）**，其余激活丢弃；反向到这些层时**重新做一遍前向**得到激活。

| 方案                        | 激活显存                                                     | 额外计算                                                                                                    |
| ------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 不重计算                      | $O(L)$（$L$ 层数）                                           | 0                                                                                                       |
| **每层检查点（full recompute）** | 每层只存输入，约 $O(L)$ 但系数很小，峰值加一层完整激活                          | 约多一次前向（总训练时间增加约 **30% 到 40%**，因为反向是前向的约 2 倍，前向占总计算的约 1/3）                                               |
| **$\\sqrt{L}$ 检查点**       | $O(\\sqrt{L})$                                           | 约多一次前向                                                                                                  |
| **选择性重计算（selective）**     | 只重算**占显存大但计算便宜**的部分（如注意力的 softmax、dropout、GeLU），保存矩阵乘的输出 | 额外计算很少（几个百分点），显存节省大头；Megatron-LM、PyTorch 的 `torch.utils.checkpoint` 与 `selective activation checkpoint` |

表中三列：「方案」「激活显存」「额外计算」。**取舍**：显存 ↔
吞吐；省下的显存可用于**更大的批量或更长的序列**，反而可能提高整体吞吐。**配合的其他手段**：

| 手段                                         | 说明                                                                        |
| ------------------------------------------ | ------------------------------------------------------------------------- |
| **梯度累积**                                   | 多个小批量累加梯度再更新，用时间换显存                                                       |
| **激活卸载（offload）到 CPU 或 NVMe**              | 用 PCIe/NVLink-C2C 带宽换显存，要与计算重叠，见《[统一内存与页迁移](/0741_Hardware_GPU_MultiGPU)》 |
| **优化器与参数卸载**（ZeRO-Offload / ZeRO-Infinity） | 把优化器状态放到 CPU 内存或 SSD                                                      |
| **FlashAttention**                         | 避免物化注意力矩阵                                                                 |
| **序列并行、上下文并行**                             | 沿序列维度切分激活                                                                 |
| **量化优化器状态、低精度激活**                          | 8 位优化器、FP8 激活存储                                                           |
| **算子融合**                                   | 减少中间结果（`torch.compile`），见《[编译器与推理引擎](/0750_Hardware_Lib_Compiler)》        |

表中两列：「手段」「说明」。**选择顺序（经验）**：先用 **BF16 + FlashAttention +
融合**；再用**选择性重计算**；仍不够用**全量重计算**与 **ZeRO/FSDP
分片**；最后才考虑**卸载**（带宽与复杂度成本高）。

## 相关文章

  - 分布式并行见《[训练并行](/0763_Hardware_AI_Training_Parallel)》；显存相关调试见《[GPU
    开发工具 调试与错误排查](/0743_Hardware_GPU_DebugTools)》。

## Reference

  - Rajbhandari et al., *ZeRO: Memory Optimizations Toward Training
    Trillion Parameter Models*, SC 2020
  - Korthikanti et al., *Reducing Activation Recomputation in Large
    Transformer Models*, 2022
  - Micikevicius et al., *Mixed Precision Training*, ICLR 2018
  - [NVIDIA Transformer
    Engine](https://github.com/NVIDIA/TransformerEngine)
