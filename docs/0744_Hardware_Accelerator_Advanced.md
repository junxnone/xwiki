---
Title | Hardware Accelerator Advanced
-- | --
Created @ | `2026-12-09T10:50:03Z`
Updated @| `2026-12-09T10:57:36Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/744)

---
# 加速器进阶：TPU NPU FPGA 存算一体与晶圆级

通用 CPU 与 GPU 之外，针对特定工作负载的专用加速器架构各不相同。本文在《[专用加速器概览 TPU NPU FPGA](/0441_Hardware_Accelerator)》的基础上深入五个方向：TPU 与 XLA，端侧 NPU 的架构与编译，FPGA 与 HLS，存算一体，晶圆级与数据流芯片。

## TPU 与 XLA

**TPU（Tensor Processing Unit）**是 Google 为神经网络设计的 ASIC。核心是**脉动阵列（systolic array）**：大规模的乘加单元网格，数据在相邻单元间有节奏地流动，权重驻留（weight stationary），减少对片外存储的访问。

| 组成 | 说明 |
| -- | -- |
| **MXU（矩阵乘单元）** | 128×128 量级的脉动阵列（各代不同），BF16 输入、FP32 累加 |
| VPU | 向量单元，做激活、归一化等逐元素运算 |
| **标量单元与指令** | 控制流与地址计算 |
| **HBM 与片上存储** | 高带宽显存与统一缓冲（VMEM）；**由编译器显式管理**片上存储，没有传统缓存 |
| **ICI（芯片间互连）** | 专用高速互连，**3D 环面（torus）**拓扑，可组成**Pod**（数千芯片），光路交换（OCS）动态重配拓扑 |
| **SparseCore** | 加速嵌入查找（推荐模型） |

表中两列：「组成」「说明」。**XLA（Accelerated Linear Algebra）**是编译器：接收 HLO（高层优化 IR），做**算子融合、布局分配、内存规划、并行化（分片）**，生成目标代码。JAX 与 TensorFlow（及 PyTorch/XLA）通过 XLA 使用 TPU，也可以生成 GPU/CPU 代码。关键概念：**静态形状**（动态形状需要分桶与填充）、**SPMD 分片**（用 `jit` 与分片注解，GSPMD 自动传播并插入集合通信）、**融合**让中间结果留在片上。与 GPU 的差异：TPU 靠**编译期的确定性调度**取得高利用率，灵活性（任意控制流、不规则访问）较弱，因此对**形状与算子集合**更挑剔。深度学习编译器的整体比较见《[深度学习编译器 TVM XLA MLIR](/0750_Hardware_Lib_Compiler)》。

## 端侧 NPU 架构与编译

**NPU** 在手机、PC 与嵌入式 SoC 中，目标是**低功耗地执行推理**，见《[NPU](/0367_Hardware_CPU_Intel_NPU)》。

| 架构特征 | 说明 |
| -- | -- |
| **MAC 阵列** | 大量 INT8（或 INT4/FP16）乘加单元，以 **TOPS** 标称算力（通常是 INT8 稠密） |
| **片上 SRAM** | 较大的本地存储（MB 量级）以减少访问 DRAM；**数据流/权重驻留**策略 |
| **专用算子单元** | 激活、池化、归一化、量化与反量化、DMA 引擎 |
| **共享系统内存** | 与 CPU/GPU 共享 DRAM，带宽有限，所以**内存带宽往往是瓶颈**，大模型推理尤其如此，见《[端侧与边缘推理的内存与功耗约束](/0765_Hardware_AI_Inference_Efficiency)》 |
| 异构协同 | 与 CPU、GPU 配合；不支持的算子回退到 CPU/GPU |

表中两列：「架构特征」「说明」。**编译流程**：模型（ONNX、TFLite、PyTorch）→ **图优化**（算子融合、常量折叠、布局转换）→ **量化**（训练后或量化感知，校准）→ **算子映射**（把算子映射到 NPU 支持的指令；不支持的切分到其他核）→ **调度与内存规划**（分块、双缓冲、DMA 与计算重叠）→ 生成**二进制命令流**；使用厂商 SDK（Qualcomm QNN/SNPE、MediaTek NeuroPilot、Apple Core ML 与 ANE、华为 CANN、Intel OpenVINO 与 NPU 插件、Arm Ethos 与 Vela 编译器）。**实践要点**：看**算子覆盖率**（回退会掉性能）、**量化精度**、**静态形状**、**首次加载的编译时间**（可缓存）、功耗与温度限制。OpenCV DNN 的 NPU 后端见 OpenCV RoadMap「其他加速后端」一节。

## FPGA 入门与 HLS

**FPGA**（现场可编程门阵列）：由**查找表（LUT）**、**触发器**、**块 RAM（BRAM/URAM）**、**DSP 切片**与**可编程互连**构成，可被配置成任意数字电路。

| 特性 | 说明 |
| -- | -- |
| 优势 | **低且确定的延迟**（硬件流水线，无操作系统抖动）、可定制数据通路与位宽、功耗效率高于通用处理器、可现场升级、适合**流式处理与网络包处理** |
| 劣势 | 开发难（需要硬件思维）、**编译（综合、布局布线）耗时数小时**、峰值算力低于同代 GPU/ASIC、频率较低（数百 MHz） |
| 代表 | AMD/Xilinx（Versal、Alveo）、Intel/Altera（Agilex、Stratix）、Lattice、Microchip |

表中两列：「特性」「说明」。**HLS（高层次综合）**：用 C/C++ 描述算法，工具（Vitis HLS、Intel HLS、oneAPI 的 FPGA 流程）综合成硬件：

| 关键概念 | 说明 |
| -- | -- |
| `#pragma HLS PIPELINE II=1` | 流水线，目标是**启动间隔（II）**为 1 个周期，每周期启动一次迭代 |
| `UNROLL`、`ARRAY_PARTITION` | 展开循环、把数组分到多个 BRAM 以并行访问 |
| `DATAFLOW` | 任务级流水线，函数间用 FIFO 流式连接 |
| 数据类型 | 任意位宽整数与定点（`ap_int<N>`、`ap_fixed<W,I>`），按需选择位宽以节省资源 |
| 接口 | AXI4 主从、AXI-Stream，对接 DDR 与主机 |
| 开发流程 | C 仿真 → HLS 综合与 C/RTL 协同仿真 → 打包 IP → 系统集成 → 比特流 → 板上验证 |

表中两列：「关键概念」「说明」。**AI 推理在 FPGA**：面向低延迟、批量为 1、定制位宽的场景（金融交易、网络内智能、工业）。**学习路径**：数字电路基础（见《[数字电路基础](/0756_Hardware_Chip_Design)》）→ Verilog/VHDL 或 HLS → 用 Vitis/Quartus 做小项目（LED、UART、FIR 滤波器、矩阵乘）→ 调优 II 与资源。

## 存算一体

**冯·诺依曼瓶颈**：数据在存储与计算单元之间搬运的能量与延迟远大于计算本身（片外 DRAM 访问的能耗可以是一次乘加的数百倍量级），见《[冯诺依曼结构](/0340_Hardware_VonNeumann)》。**存算一体（Compute-in-Memory，CIM / Processing-in-Memory，PIM）**把计算放在存储单元内部或旁边。

| 路线 | 做法 | 状态 |
| -- | -- | -- |
| **近存计算（PNM）** | 把计算单元放在 DRAM 的逻辑裸片或内存条上，靠近数据 | 已有产品：**三星 HBM-PIM、AiM（SK 海力士 Accelerator-in-Memory）**，**UPMEM** 的 DIMM 内置处理核 |
| **存内模拟计算** | 利用 **ReRAM、PCM、MRAM、闪存**的电阻/电导，在**交叉阵列**里通过欧姆定律与基尔霍夫定律一次完成矩阵向量乘（电压×电导=电流，电流求和） | 研究与早期产品，面临**器件非理想**（噪声、漂移、有限精度）、ADC/DAC 开销大 |
| **SRAM 数字/模拟 CIM** | 在 SRAM 阵列里做位级逻辑与乘加 | 若干 AI 芯片与学术原型 |
| **DRAM 内批量运算** | 利用 DRAM 的行激活做批量位运算（Ambit、RowClone 等研究） | 研究 |

表中三列：「路线」「做法」「状态」。**适用与挑战**：最适合**访存受限**、矩阵向量乘为主的推理（权重驻留在阵列）；挑战包括**精度与可靠性**（需要量化与噪声感知训练）、**编程模型与软件栈**缺失、**写入耐久性**（新型存储器件）、通用性。判断是否值得采用，需要看工作负载在《[Roofline 模型](/0406_Hardware_Perf_Roofline)》里是否远离算力峰值而贴近带宽斜线。

## 晶圆级与数据流芯片

| 方案 | 特点 |
| -- | -- |
| **Cerebras 晶圆级引擎（WSE）** | 把**整片晶圆**做成一颗芯片（数十万到近百万核、数十 GB 的片上 SRAM、极高的片上带宽，二维网格互连）；**权重放在片外的 MemoryX、以流式输入芯片**；优势是**不需要跨芯片通信**，片内带宽远高于 HBM 方案，推理延迟低；挑战是**良率与冗余设计**（以冗余核绕开缺陷）、供电与散热、成本 |
| **Groq LPU** | **确定性的数据流**架构：编译器静态调度每个时钟周期的数据移动，没有缓存与动态调度；片上大 SRAM（权重主要放 SRAM，多芯片拼接）；低延迟、可预测的 token 生成速度；单芯片容量小，大模型需要许多芯片 |
| **SambaNova RDU（可重构数据流单元）** | 可重构的数据流处理，三层存储（SRAM、HBM、DDR），按模型图映射 |
| **Graphcore IPU** | 大量小核与分布式片上 SRAM，BSP 编程模型，有硬件随机舍入；公司被 SoftBank 收购 |
| **Tenstorrent** | RISC-V 核与 NoC（片上网络）加数据搬运，基于开放生态 |
| **Tesla Dojo** | 训练瓦片（tile）架构，曾公开介绍 |

表中两列：「方案」「特点」。**共同的设计思想**：**用大容量片上 SRAM 与高带宽片上网络减少访问片外存储**，**让编译器静态调度数据流**，使利用率接近峰值。**取舍**：片上 SRAM 容量决定**能放下多大的模型**（大模型要多芯片或流式权重）；专用架构的**软件栈**与生态远不如 CUDA 成熟；在训练、推理、延迟、吞吐上各有擅长；选型要对照具体模型与服务目标，见《[推理硬件选型案例](/0766_Hardware_AI_Reference)》与《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## 相关文章

- GPU 方向的大模型硬件见《[大模型与 GPU：FP4 稀疏与新架构](/0745_Hardware_GPU_LLM_Architecture)》；芯片制造见《[制程与封装](/0757_Hardware_Chip_Manufacturing)》。

## Reference

- Jouppi et al., *In-Datacenter Performance Analysis of a Tensor Processing Unit*, ISCA 2017
- [OpenXLA](https://openxla.org/)
- [Vitis HLS User Guide](https://docs.amd.com/)
- Sze et al., *Efficient Processing of Deep Neural Networks*（Morgan & Claypool）
- [Cerebras Wafer-Scale Engine](https://cerebras.ai/chip/)

