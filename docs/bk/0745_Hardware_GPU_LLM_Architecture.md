-----

| Title     | Hardware GPU LLM Architecture                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:50:10Z`                               |
| Updated @ | `2026-12-09T10:57:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/745) |

-----

# 大模型与 GPU：FP4 结构化稀疏与 Hopper Blackwell

大模型对算力、显存、带宽的需求推动 GPU 的三条路线：**更低的数据精度**（FP8 → FP4）、**更高效的稀疏**（结构化
2:4）、**新一代架构**（Hopper、Blackwell）。本文讲这三条。前置见《[FP8](/0352_Hardware_Precision_FP8)》《[MX
与低比特格式](/0428_Hardware_Precision_MX)》《[Tensor
Core](/0420_Hardware_GPU_NVIDIA_TensorCore)》《[GPU
微架构](/0740_Hardware_GPU_Microarch)》。具体产品参数以厂商发布为准，本文只给机制与量级判断。

## FP4 与 NVFP4 MXFP4

**FP4** 每个元素 4 位，常见编码 **E2M1**（1 符号位、2 指数位、1 尾数位），只能表示 16 个值（含正负零）：约
${0, 0.5, 1, 1.5, 2, 3, 4, 6}$ 及其负数。动态范围与精度都很有限，所以必须配合**缩放**。

| 格式                   | 元素       | 缩放因子                              | 块大小    |
| -------------------- | -------- | --------------------------------- | ------ |
| **MXFP4**（OCP MX 规范） | FP4 E2M1 | **E8M0**（8 位纯指数，2 的幂）每块一个         | 32 个元素 |
| **NVFP4**（NVIDIA）    | FP4 E2M1 | **FP8 E4M3** 每块一个，外加一个张量级 FP32 缩放 | 16 个元素 |
| MXFP6、MXFP8          | FP6、FP8  | E8M0                              | 32     |
| INT4（权重量化，GPTQ、AWQ）  | 4 位整数    | 分组缩放（常见组大小 64/128）                | 组内     |

表中四列：「格式」「元素」「缩放因子」「块大小」。**NVFP4 的优势**：块更小（16）使每块动态范围更贴合数据，缩放用有小数的 FP8
而非 2 的幂，**量化误差更小**；代价是缩放因子占用略多（每 16 个元素 1 个字节，约 0.5
位/元素的开销）。**块缩放量化**：

$$ \\hat{x}*i = s \\cdot q\_i, \\quad s = \\frac{\\max\_j
|x\_j|}{q*{\\max}}, \\quad q\_i =
\\operatorname{round}\\left(\\frac{x\_i}{s}\\right) $$

其中：$x\_i$ 为原值，$s$ 为块缩放因子，$q\_{\\max}$ 为 FP4 的最大可表示值（6），$q\_i$ 为量化后的 4
位值，$\\hat{x}\_i$ 为反量化值。硬件在 **Tensor Core 里直接用块缩放的 FP4
做乘累加**（缩放因子在累加时应用），不需要先反量化。**收益**：相对
FP8，**权重与激活的存储与带宽减半**、峰值吞吐约翻倍；**风险**：精度下降，需要**量化感知训练或后训练量化方法**（校准、Hadamard
旋转、逐层敏感度分析），激活中的**离群值**是难点；训练中使用 FP4 仍属前沿，常把归一化、注意力
softmax、输出层保持在高精度。支持：NVIDIA Blackwell 的
Tensor Core 原生支持 FP4/FP6；AMD CDNA4（MI350 系列）支持
MXFP4/FP6；各框架（TensorRT-LLM、vLLM）已在支持。数值格式的背景见《[Posit
与块浮点](/0723_Hardware_Precision_Advanced)》。

## 结构化稀疏 2:4

**稀疏**：神经网络权重中大量值接近 0，剪枝后可以跳过这些乘法。**非结构化稀疏**（任意位置为 0）难以在 GPU
上加速（不规则访问、索引开销），**结构化稀疏**对零的位置施加规律，硬件才能高效利用。

**2:4 结构化稀疏**（NVIDIA Ampere 起）：**每连续 4 个权重中至少 2 个为 0**（50% 稀疏）。存储只保留 2
个非零值加 **2 位索引**（指明各自在 4 个位置中的位置）：

| 方面   | 说明                                                                                                                                                         |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 压缩   | 权重存储约减半（加少量索引元数据）                                                                                                                                          |
| 计算   | **稀疏 Tensor Core** 用索引在硬件里选取激活中对应的元素，**一条指令完成原来两倍的有效计算**（理论吞吐 2×）                                                                                          |
| 精度   | 先训练稠密模型，再**剪枝为 2:4**（保留每 4 个里绝对值最大的 2 个），然后**微调**恢复精度；多数模型能在近乎无损的精度下完成                                                                                     |
| 工具   | NVIDIA 的 **ASP**（Automatic SP）、PyTorch 的 `torch.sparse.to_sparse_semi_structured`、`apex.contrib.sparsity`、TensorRT 的稀疏支持（`--sparsity=enable`）、cuSPARSELt 库 |
| 实际加速 | 理论 2×，实际受**非矩阵乘部分**与**内存带宽**影响，常见端到端 1.2 到 1.6× 量级（依模型而异）；规格表中带「稀疏」的算力即按 2× 计                                                                              |
| 局限   | 仅对矩阵乘（线性层、1×1 卷积）有效；需要微调的流程；与 FP4/FP8 的叠加会放大精度风险                                                                                                           |

表中两列：「方面」「说明」。**规格阅读提醒**：宣传的 PFLOPS 常常写的是 **FP4 或 FP8 且带稀疏**的峰值，是**稠密
FP16
峰值的数倍**，对比不同产品或不同代际要**统一精度与是否含稀疏**，见《[规格表单位外形与术语](/0720_Hardware_Spec_Reading)》。

## Hopper 与 Blackwell 架构

| 项                | Hopper（H100/H200，2022 年）                                                                                  | Blackwell（B200/GB200，2024 年）                                             |
| ---------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| 制程               | TSMC 4N 定制                                                                                                | TSMC 4NP 定制，**双裸片**（两个光罩尺寸的裸片通过 10 TB/s 级的片间接口 NV-HBI 合成一颗 GPU）          |
| Tensor Core 数据类型 | FP64、TF32、BF16、FP16、**FP8**、INT8                                                                          | 增加 **FP4、FP6**，MX 与 NVFP4 微缩放；第二代 Transformer Engine                     |
| 显存               | HBM3（H100 约 80 GB，H200 为 HBM3e，约 141 GB）                                                                  | HBM3e，更大的容量与带宽（单卡约 180 到 192 GB 量级，带宽约 8 TB/s 量级，以具体型号为准）                |
| 互连               | **第四代 NVLink**（每 GPU 900 GB/s 量级）、NVSwitch                                                                | **第五代 NVLink**（每 GPU 约 1.8 TB/s 量级）；机柜级 **NVL72**：72 个 GPU 在一个 NVLink 域内 |
| 关键特性             | **Transformer Engine**、**TMA**（张量内存加速器）、**线程块集群与分布式共享内存**、**WGMMA** 异步矩阵指令、DPX 指令（动态规划加速）、机密计算（GPU 的 TEE） | **TMEM**（Tensor Memory）、更大的 MMA 指令、解压缩引擎、**RAS 引擎**（预测性诊断）、安全 AI（机密计算增强） |
| CPU 配对           | **Grace Hopper（GH200）**：Grace CPU 与 H100 通过 **NVLink-C2C**（900 GB/s，缓存一致）连接                               | **GB200**：1 个 Grace CPU 加 2 个 Blackwell GPU；**GB200 NVL72** 机柜           |
| 功耗               | 单卡约 700 W（SXM）                                                                                            | 单卡约 1000 W 级，需要**液冷**，见《[PUE 与制冷](/0759_Hardware_Datacenter_Infra)》      |

表中三列：「项」「Hopper」「Blackwell」。**这些变化的意义**：

1.  **带宽与容量**增长使**解码阶段**（带宽受限）受益，见《[Prefill 与 Decode
    的硬件特征](/0764_Hardware_AI_Inference_Serving)》；
2.  **低精度**使同样显存能放更大模型、同样带宽能出更多 token；
3.  **机柜级 NVLink 域**让**张量并行**与**专家并行**跨越更多 GPU，通信不再被 InfiniBand
    限制，见《[数据并行 张量并行 流水并行
    与互连需求](/0763_Hardware_AI_Training_Parallel)》；
4.  **功耗与散热**成为数据中心的首要约束；
5.  **异步化**（TMA、WGMMA、TMEM）要求软件（CUTLASS、Triton、FlashAttention-3）适配新指令，见《[GPU
    软件优化](/0742_Hardware_GPU_Software)》。

读取新架构信息的方法：看厂商的**架构白皮书**与**CUDA 编程指南的新特性章节**，关注**每个 SM
的资源（寄存器、共享内存）、Tensor Core
的数据类型矩阵、内存层次**，再对照《[Roofline
模型](/0406_Hardware_Perf_Roofline)》估算自己负载的瓶颈。其他厂商的对标产品见《[Intel Gaudi
与 Arc 独显、功耗与服务器形态](/0746_Hardware_GPU_LLM_Platform)》与《[AMD
GPU](/0437_Hardware_GPU_AMD)》。

## 相关文章

  - 低精度基础见《[INT8
    与量化](/0353_Hardware_Precision_INT8)》；推理量化的硬件支持见《[量化的硬件支持矩阵](/0765_Hardware_AI_Inference_Efficiency)》。

## Reference

  - [NVIDIA Hopper Architecture
    In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
  - [NVIDIA Blackwell
    Architecture](https://www.nvidia.com/en-us/data-center/technologies/blackwell-architecture/)
  - Mishra et al., *Accelerating Sparse Deep Neural Networks*, 2021（2:4
    稀疏）
  - [OCP Microscaling Formats (MX)
    Specification](https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf)
