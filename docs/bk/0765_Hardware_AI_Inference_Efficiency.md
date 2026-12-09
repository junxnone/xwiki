-----

| Title     | Hardware AI Inference Efficiency                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:52:34Z`                               |
| Updated @ | `2026-12-09T10:59:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/765) |

-----

# 推理效率：投机解码 量化硬件支持 端侧约束与每 token 成本

在 Decode
受带宽限制的前提下，提升推理效率有四条路线：**投机解码**用算力换带宽，**量化**直接减少字节数，**端侧**要在紧约束下取舍，**每
token
能耗与成本**让优化可衡量。本文逐一讲。前置见《[推理服务](/0764_Hardware_AI_Inference_Serving)》《[INT8
与量化](/0353_Hardware_Precision_INT8)》。

## 投机解码的硬件视角

**思想**：Decode 每步读一次全部权重却只产生 1 个 token，**带宽被浪费**。**投机解码（speculative
decoding）**用一个**便宜的草稿**一次提出 $k$ 个候选 token，再让**大模型一次前向并行验证** $k$
个位置（验证是一次小规模
Prefill，权重只读一遍），**接受正确的前缀**，错误处回退。因为验证并行处理多个
token，**相同的权重读取换来多个 token**。期望每步接受的 token 数（接受率 $\\alpha$，每个候选独立）：

$$ \\mathbb{E}\[\\text{接受数}\] = \\frac{1 - \\alpha^{k+1}}{1 - \\alpha}
$$

其中：$\\alpha$ 为单个草稿 token 被大模型接受的概率，$k$ 为草稿长度；$\\alpha = 0.8$、$k = 4$ 时约
3.4 个 token/步。输出分布与原模型**严格一致**（拒绝采样保证）。

| 变体                         | 草稿来源                                  |
| -------------------------- | ------------------------------------- |
| 小模型草稿                      | 同系列的小模型（如 7B 为 70B 起草）                |
| **Medusa、EAGLE、Hydra**     | 在大模型上加**额外的预测头**，不需要单独模型，EAGLE 用特征级草稿 |
| **n-gram / Prompt lookup** | 从提示词中查找重复片段，**零额外模型**，适合摘要与代码编辑       |
| **树状验证**                   | 草稿形成候选树，一次验证多条分支                      |
| **自投机（self-speculative）**  | 跳层或早退出的子网络当草稿                         |

表中两列：「变体」「草稿来源」。**硬件视角**：

| 方面           | 说明                                                                |
| ------------ | ----------------------------------------------------------------- |
| **利用空闲算力**   | Decode 小批量时算力大量闲置，验证 $k$ 个 token 几乎免费（仍受带宽限制，时间与单 token 接近）       |
| **大批量时收益下降** | 批量大时 Decode 已接近算力受限，额外验证成本不再「免费」，**投机解码主要改善小批量的延迟**，高吞吐服务收益有限甚至为负 |
| **草稿开销**     | 草稿模型本身要占显存、算力与带宽，接受率低时得不偿失                                        |
| **KV 与显存**   | 需要保存草稿的 KV；树验证需要特殊注意力掩码                                           |
| **调参**       | $k$ 随接受率自适应（动态投机）                                                 |

表中两列：「方面」「说明」。**评估**：**加速比 = 平均接受数 / (1 + 草稿相对成本)**；在目标负载上实测接受率，见《[LLM
推理基准](/0449_Hardware_Perf_LLMBench)》。

## 量化的硬件支持矩阵

量化减少**权重与 KV 的字节数**，对带宽受限的 Decode
是最直接的加速。硬件能**直接用**哪些低精度，决定量化方案是否能转化为速度：

| 数据类型               | NVIDIA                                                           | AMD              | Intel                         | Arm / 移动                      |
| ------------------ | ---------------------------------------------------------------- | ---------------- | ----------------------------- | ----------------------------- |
| **FP16 / BF16**    | Volta/Turing 起 FP16，**Ampere 起 BF16**                            | MI100 起          | AMX（BF16）、AVX512-BF16；GPU XMX | NEON/SVE BF16、FP16            |
| **TF32**           | Ampere 起                                                         | —                | —                             | —                             |
| **INT8**           | Turing 起 Tensor Core，DP4A                                        | MI 系列            | **AMX、VNNI**；GPU XMX          | `SDOT/UDOT`（dotprod）、I8MM、NPU |
| **FP8**（E4M3/E5M2） | **Hopper、Ada、Blackwell**                                         | MI300（FP8），MI350 | Gaudi 2/3；较新 Xeon 部分支持（以型号为准） | 部分 NPU                        |
| **INT4 / FP4**     | Turing 的 INT4 Tensor Core（后续弱化）；**Blackwell 原生 FP4/MXFP4/NVFP4** | MI350 MXFP4      | 部分 NPU                        | NPU 常见 INT4                   |
| **稀疏 2:4**         | Ampere 起                                                         | MI300 起（结构化稀疏）   | —                             | —                             |
| **MX 格式**          | Blackwell                                                        | MI350            | 部分研究                          | —                             |

表中五列：「数据类型」与四个平台。**软件格式与硬件的映射（LLM 常见）**：

| 方法                          | 内容                  | 硬件映射                                                                                    |
| --------------------------- | ------------------- | --------------------------------------------------------------------------------------- |
| **W8A8（SmoothQuant）**       | 权重与激活 INT8          | 用 INT8 Tensor Core，**算力受限的 Prefill 与大批量受益**                                             |
| **W4A16（GPTQ、AWQ）**         | 权重 4 位，激活 FP16      | **权重存储减 4 倍**，Decode 带宽受益；内核在寄存器里把 INT4 **反量化**到 FP16 再乘（Marlin 等优化 kernel），Prefill 受益小 |
| **FP8 W8A8**                | Hopper/Blackwell 原生 | 精度好、实现简单，硬件直接计算                                                                         |
| **FP4（NVFP4/MXFP4）**        | 块缩放 4 位             | Blackwell 原生，见《[FP4 与结构化稀疏](/0745_Hardware_GPU_LLM_Architecture)》                       |
| **GGUF（Q4\_K、Q5\_K、Q8\_0）** | llama.cpp 的块量化格式    | CPU/GPU/Apple 通用，端侧常用                                                                   |
| **KV Cache 量化**             | FP8/INT8            | 减小 KV 带宽与容量，见《[KV Cache 管理](/0764_Hardware_AI_Inference_Serving)》                       |

表中三列：「方法」「内容」「硬件映射」。**关键判断**：**权重量化主要加速
Decode（带宽）**；**激活也量化（W8A8、FP8）才能加速
Prefill（算力）**；**精度验证**必须用任务指标（困惑度、下游评测）；**硬件不支持的格式**（如在 Ampere 上用
FP8）只能做**存储压缩加软件反量化**，计算仍用高精度，收益有限。

## 端侧与边缘推理的内存与功耗约束

端侧（手机、笔记本、嵌入式）与数据中心不同：

| 约束        | 说明                                                                                                                                                             |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **内存容量小** | 手机 8 到 16 GB、PC 16 到 64 GB，且**与系统和应用共享**；7B 模型 INT4 约 3.5 到 4 GB，13B 约 7 GB，需要留出 KV Cache 与系统占用                                                                |
| **内存带宽低** | LPDDR5X 约 60 到 130 GB/s（手机到高端 SoC，如 M 系列更高），**远低于 HBM 的数 TB/s**，Decode 的每 token 时间长：带宽 100 GB/s、4 GB 模型，上限约 25 token/s，见《[LPDDR](/0733_Hardware_Memory_Types)》 |
| **功耗与热**  | 手机持续功耗约几瓦，**热降频**限制持续性能，电池寿命，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》                                                                                |
| **异构计算**  | CPU、GPU、**NPU**，NPU 能效最高但算子与精度受限，见《[端侧 NPU 架构与编译](/0744_Hardware_Accelerator_Advanced)》                                                                        |
| **统一内存**  | Apple 与高通等 SoC 的 CPU/GPU/NPU 共享内存，免拷贝                                                                                                                          |
| **模型选择**  | 小模型（1B 到 8B）、蒸馏、**MoE 的激活参数少但总参数大（内存仍占用大）**                                                                                                                    |
| **技术**    | **低比特量化（INT4、混合精度）**、**KV 量化**、**滑动窗口**、**投机解码**（小批量延迟，见上）、\*\*模型分片与内存映射（mmap）\*\*使得模型从存储按需加载、**权重共享/层重用**                                                     |
| **框架**    | llama.cpp、MLX、MLC-LLM、ExecuTorch、ONNX Runtime GenAI、Core ML、Qualcomm AI Engine、OpenVINO，见《[编译器与推理引擎](/0750_Hardware_Lib_Compiler)》                             |

表中两列：「约束」「说明」。**估算**：Decode 速度上限 ≈ 内存带宽 / (权重字节 + KV 字节)；Prefill
受算力约束，**首 token 延迟**随提示词长度增加；**功耗**：测量每 token
能耗，见《[观测与测量](/0748_Hardware_Tools_Measurement)》；**用户体验**：流式输出、后台限制、温度。

## 每 token 能耗与成本模型

**能耗**：

$$ E\_{\\text{token}} =
\\frac{P\_{\\text{avg}}}{R\_{\\text{throughput}}} \\quad
(\\text{焦耳/token} = \\text{瓦} \\div \\text{token/秒}) $$

其中：$P\_{\\text{avg}}$ 为服务期间的平均功率（含
GPU、CPU、内存、网络，墙上测量更完整，见《[观测与测量](/0748_Hardware_Tools_Measurement)》），$R\_{\\text{throughput}}$
为稳定的 token 吞吐（tokens/s）。**单位成本**：

$$ \\text{Cost}*{\\text{token}} = \\frac{C*{\\text{硬件摊销/小时}} +
C\_{\\text{电费/小时}} + C\_{\\text{运维/小时}}}{R\_{\\text{throughput}} \\times
3600 \\times U} $$

其中：$U$ 为**平均利用率**（实际有效服务时间占比）；硬件摊销按采购价与折旧年限计，见《[TCO
计算案例](/0761_Hardware_Datacenter_Cost)》。**估算示例（假设值）**：一台 8
卡服务器每小时综合成本 40 元、利用率 50%、总吞吐 20 000 tokens/s，则 $40 /
(20000 \\times 3600 \\times 0.5) \\approx 1.1 \\times 10^{-6}$
元/token，即约 **1.1 元/百万 token**。

| 因素          | 影响                                                      |
| ----------- | ------------------------------------------------------- |
| **批量与利用率**  | 批量越大每 token 摊到的固定成本越低；空闲时成本仍在，**利用率是第一杠杆**              |
| **量化与低精度**  | 同硬件吞吐翻倍则成本减半                                            |
| **输入输出比**   | Prefill 与 Decode 的单价不同（输出 token 更贵，常是输入的数倍）             |
| **上下文长度**   | KV Cache 占显存限制并发，长上下文每 token 成本上升                       |
| **硬件选择**    | 带宽/瓦与带宽/元高的更适合 Decode                                   |
| **电力与 PUE** | 电价与制冷，见《[PUE 与制冷](/0759_Hardware_Datacenter_Infra)》     |
| **调度与缓存**   | 前缀缓存减少重复 Prefill                                        |
| **SLO 约束**  | 严格的延迟目标要求**小批量**，成本上升；\*\*goodput（满足 SLO 的吞吐）\*\*才是有效产出 |

表中两列：「因素」「影响」。**优化流程**：先测**基线（tokens/s、P99
延迟、功耗）**，再逐项应用批量调优、量化、投机解码、缓存、PD
分离，每项**测收益**；报告同时给出**吞吐、延迟、能耗、成本**，避免只看单一指标；碳排放见《[能效与碳排放](/0760_Hardware_Datacenter_Reliability)》。

## 相关文章

  - 服务调度见《[推理服务](/0764_Hardware_AI_Inference_Serving)》；硬件需求估算见《[典型模型的算力与带宽需求估算表与选型案例](/0766_Hardware_AI_Reference)》。

## Reference

  - Leviathan et al., *Fast Inference from Transformers via Speculative
    Decoding*, ICML 2023
  - Lin et al., *AWQ: Activation-aware Weight Quantization*, MLSys
    2024；Frantar et al., *GPTQ*, ICLR 2023
  - [Medusa](https://github.com/FasterDecoding/Medusa)；[EAGLE](https://github.com/SafeAILab/EAGLE)
  - [llama.cpp](https://github.com/ggerganov/llama.cpp)
