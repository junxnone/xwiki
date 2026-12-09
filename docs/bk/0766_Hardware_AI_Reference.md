-----

| Title     | Hardware AI Reference                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:52:41Z`                               |
| Updated @ | `2026-12-09T11:00:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/766) |

-----

# AI 硬件参考：模型算力带宽需求估算与选型案例

选 AI
硬件前先要**估算需求**：模型要多少显存、多少算力、多少带宽。本文给出一套可手算的估算公式与示例表（**数值为估算方法的演示，需用实测校准**），再用三个案例走一遍选型。前置见《[训练显存](/0762_Hardware_AI_Training_Memory)》《[推理服务](/0764_Hardware_AI_Inference_Serving)》《[推理效率](/0765_Hardware_AI_Inference_Efficiency)》《[Roofline
模型](/0406_Hardware_Perf_Roofline)》。

## 典型模型的算力与带宽需求估算表

**基本公式**（稠密 Transformer，参数量 $\\Psi$，序列长度 $L$）：

| 量                    | 估算                                                                                                                                                                              |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 推理权重显存               | $\\Psi \\times$ 每参数字节（FP16/BF16 为 2，FP8/INT8 为 1，INT4 约 0.5 加缩放开销）                                                                                                              |
| 每 token 前向计算量        | 约 $2\\Psi$ FLOPs（每参数一次乘加）；注意力的额外项约 $4 \\cdot n\_{\\text{layers}} \\cdot L \\cdot h$                                                                                             |
| 训练每 token 计算量        | 约 $6\\Psi$ FLOPs（前向 2 + 反向 4）；开激活重计算约 $8\\Psi$                                                                                                                                  |
| 训练总计算量               | $\\approx 6 \\Psi D$（$D$ 为训练 token 数）                                                                                                                                           |
| 训练时间                 | $\\dfrac{6 \\Psi D}{N\_{\\text{GPU}} \\times \\text{峰值 FLOPs} \\times \\text{MFU}}$                                                                                             |
| Decode 每 token 的最短时间 | $\\dfrac{\\text{权重字节} + \\text{KV 字节}}{\\text{显存带宽}}$                                                                                                                           |
| KV Cache             | $2 \\cdot n\_{\\text{layers}} \\cdot n\_{\\text{kv\_heads}} \\cdot d\_{\\text{head}} \\cdot L \\cdot \\text{字节} \\cdot B$，见《[KV Cache 管理](/0764_Hardware_AI_Inference_Serving)》 |

表中两列：「量」「估算」。**演示表**（假设 FP16 推理权重；8 卡的整机带宽以每卡约 3 TB/s 为例；数值取整，仅示意）：

| 模型（参数量）                            | 权重显存（FP16） | 权重显存（INT4 约） | 训练计算量（$6\\Psi D$，$D$=1 万亿 token） | 单请求 Decode 带宽下限（权重全读一遍，3 TB/s 单卡等效）           |
| ---------------------------------- | ---------- | ------------ | -------------------------------- | --------------------------------------------- |
| 7B                                 | 14 GB      | 约 4 GB       | $4.2 \\times 10^{22}$ FLOPs      | 约 4.7 ms/token（单卡放得下）                         |
| 13B                                | 26 GB      | 约 7 GB       | $7.8 \\times 10^{22}$            | 约 8.7 ms/token                                |
| 70B                                | 140 GB     | 约 38 GB      | $4.2 \\times 10^{23}$            | 需 TP≥2，8 卡并行约 5.8 ms/token（每卡读 17.5 GB）       |
| 405B                               | 810 GB     | 约 220 GB     | $2.4 \\times 10^{24}$            | 需 8 卡 FP8（约 405 GB）起，约 17 ms/token（每卡约 50 GB） |
| MoE 示例（总 8×7B≈47B，每 token 激活约 13B） | 94 GB      | 约 25 GB      | 按**激活参数**算计算量                    | **要常驻全部专家权重**，但每 token 只读激活的专家：带宽按激活量，显存按总量   |

表中五列：「模型」「权重显存（FP16）」「INT4」「训练计算量」「Decode 带宽下限」。**训练算力示例**：$4.2 \\times
10^{23}$ FLOPs（70B、1T token）用 1024 张 GPU、峰值约 $10^{15}$ FLOPs（BF16
稠密量级）、MFU 40% 估算：$\\dfrac{4.2 \\times 10^{23}}{1024 \\times
10^{15} \\times 0.4} \\approx 1.0 \\times 10^{6}$ 秒，约 12
天。**修正项**：**GQA/MQA** 减小 KV；**MoE**
的计算按激活参数、显存按总参数；**长上下文**使注意力计算
$\\propto L^2$ 与 KV $\\propto L$
占主导；**量化**同时减显存与带宽。**用法**：算出需求后，对照硬件规格（显存容量、显存带宽、各精度峰值、互连带宽，见《[规格表单位外形与术语](/0720_Hardware_Spec_Reading)》），再用**实测**校准（框架开销、内核效率通常达不到峰值的
50% 到 80%）。

## 推理硬件选型案例

**案例一：企业内部 7B 到 13B 对话模型，并发约 50，延迟敏感**

| 步骤 | 内容                                                                                                                                                          |
| -- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 需求 | 每请求平均上下文 2000 token，输出 300 token；TPOT ≤ 50 ms，TTFT ≤ 1 s                                                                                                    |
| 估算 | 13B FP8 权重约 13 GB；KV（假设 40 层、40 KV 头 128 维，FP16）每 token 约 0.8 MB，50 并发 × 2300 token ≈ 92 GB？（若无 GQA，此项过大）→ 选 **GQA 模型**或 KV 量化，估计每 token 约 0.2 MB，总计约 23 GB |
| 选型 | **单张 48 GB 或 80 GB 卡**即可（权重 + KV 约 36 GB 加余量），不必多卡张量并行                                                                                                      |
| 方案 | L40S/A100/H100 单卡，或 2 卡做副本（可用性）；用 vLLM，开启前缀缓存                                                                                                               |
| 理由 | 单卡避免 TP 通信，PCIe 卡成本低；带宽满足 TPOT                                                                                                                              |

**案例二：70B 模型，高吞吐批处理（离线）**

| 步骤 | 内容                                                                                                                         |
| -- | -------------------------------------------------------------------------------------------------------------------------- |
| 需求 | 每天处理数十亿 token，对单请求延迟不敏感，要**每 token 成本最低**                                                                                  |
| 估算 | 权重 FP8 约 70 GB；批量要大才能把 Decode 从带宽受限推向算力受限，KV 占显存大头                                                                         |
| 选型 | **8 卡 H100/H200 类**节点（NVLink 互连，TP=8 或 TP=4 × 2 副本）；\*\*HBM 容量大（H200 的 141 GB）\*\*使 KV 容量更多、批量更大；或 Blackwell 的 FP4 进一步降低成本 |
| 方案 | FP8 权重；连续批处理；大批量；**Prefill/Decode 分离**可选；PD 在高吞吐下提高利用率                                                                     |
| 评估 | 实测 tokens/s 与每百万 token 成本，见《[推理效率 每 token 成本](/0765_Hardware_AI_Inference_Efficiency)》                                     |

**案例三：端侧（笔记本或手机）运行 7B 助手**

| 步骤 | 内容                                                                                                                                  |
| -- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 需求 | 本地离线、隐私、首 token \< 3 秒、可用的生成速度（≥ 10 token/s）                                                                                        |
| 估算 | INT4 约 4 GB 权重；内存带宽 100 GB/s → 上限约 25 token/s，实际约一半；KV 在 4K 上下文约几百 MB                                                               |
| 选型 | 带 **NPU 的 SoC**（笔记本 Intel Core Ultra、AMD Ryzen AI、高通骁龙 X；手机旗舰芯片）或 **Apple M 系列统一内存**；**内存容量 ≥ 16 GB**（笔记本）、LPDDR5X 带宽越高越好           |
| 方案 | llama.cpp / MLX / OpenVINO GenAI；INT4（Q4\_K\_M 一类）；投机解码                                                                             |
| 注意 | **持续负载热降频**；电池；NPU 算子覆盖，见《[端侧 NPU 架构与编译](/0744_Hardware_Accelerator_Advanced)》《[推理效率 端侧约束](/0765_Hardware_AI_Inference_Efficiency)》 |

表中均为两列：「步骤」「内容」。**通用选型流程**：

1.  **定义负载**：模型、精度、上下文、并发、延迟与吞吐 SLO；
2.  **估算资源**：显存（权重 + KV + 工作区 + 余量 15% 到 20%）、带宽、算力；
3.  **按瓶颈选硬件**：带宽受限 → 高带宽显存（HBM）；算力受限 → 高 Tensor Core 吞吐；容量受限 → 大显存或多卡；
4.  **看互连**：TP 需要 NVLink 级带宽；PCIe 卡只适合 TP≤2 或无 TP，见《[多
    GPU](/0741_Hardware_GPU_MultiGPU)》；
5.  **候选 POC**：用真实模型与流量**实测**，见《[LLM
    推理基准](/0449_Hardware_Perf_LLMBench)》；
6.  **算 TCO**：含电力、机架、软件、人力，见《[TCO
    计算案例](/0761_Hardware_Datacenter_Cost)》；
7.  **生态与风险**：软件栈成熟度（CUDA vs 其他）、供货、**升级路径**，见《[Intel Gaudi
    与其他平台](/0746_Hardware_GPU_LLM_Platform)》；
8.  **留余量与演进**：模型会变大，留出显存与带宽余量。

更完整的选型清单见《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## 相关文章

  - 训练规模见《[训练并行](/0763_Hardware_AI_Training_Parallel)》；平台形态见《[HGX DGX
    形态](/0746_Hardware_GPU_LLM_Platform)》。

## Reference

  - Kaplan et al., *Scaling Laws for Neural Language Models*, 2020
  - Hoffmann et al., *Training Compute-Optimal Large Language
    Models（Chinchilla）*, 2022
  - [LLM Inference Performance
    Engineering](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices)
  - Kipply, [Transformer Inference
    Arithmetic](https://kipp.ly/transformer-inference-arithmetic/)
