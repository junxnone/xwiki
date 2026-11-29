---
Title | Hardware Accelerator
-- | --
Created @ | `2026-11-29T15:32:35Z`
Updated @| `2026-11-29T15:32:35Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/441)

---
# 专用加速器概览

通用 CPU 能运行任何程序，但**效率有限**；GPU 在并行计算上高效得多，仍保留了大量的通用性。随着摩尔定律放缓、功耗墙出现，业界转向**领域专用架构（DSA，Domain-Specific Architecture）**：**针对特定类型的计算（矩阵乘、网络包处理、加密、视频编解码）定制硬件，用牺牲通用性换取一到两个数量级的能效与性能**。AI 的爆发让这类加速器成为数据中心的主角。本文梳理主要类型、核心思想（脉动阵列、数据流）和选择取舍。通用 CPU 与 GPU 的对比见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》。

## 为什么需要专用加速器

| 驱动力 | 说明 |
| -- | -- |
| **Dennard 缩放终结** | 晶体管变小后功耗密度不再保持不变，**不能再靠提高频率获得性能**，见《[CPU History](/0289_Hardware_CPU_History)》 |
| **能效瓶颈** | 同样的运算量，**数据搬运的能耗远大于计算本身**：一次 FP32 乘加约 1 pJ 量级，从 DRAM 读一个字约几百 pJ，所以**减少数据搬运比加快计算更重要** |
| **工作负载稳定** | 神经网络的核心是矩阵乘、卷积，**结构固定**，值得定制硬件 |
| **规模效应** | 云厂商部署数十万块，哪怕只提升 2 倍能效也很值 |

表中两列：「驱动力」是原因，「说明」是内容。

## 灵活性与效率的光谱

```mermaid
flowchart LR
    CPU["CPU<br/>最灵活 · 效率最低"] --> GPU["GPU<br/>并行通用"] --> FPGA["FPGA<br/>可重构硬件"] --> ASIC["ASIC / DSA<br/>专用 · 效率最高"]
```

图中：

- 从左到右，**灵活性（能运行什么）递减，单位功耗的算力（效率）递增**。
- CPU 什么都能跑；GPU 擅长数据并行；FPGA 可以重新烧写成不同的电路；**ASIC** 一旦流片就只做一类事情，**效率最高，但开发成本和风险也最高**。

| 类型 | 灵活性 | 能效 | 开发成本与周期 | 典型延迟特性 |
| -- | -- | -- | -- | -- |
| **CPU** | 最高 | 低 | 低（软件） | 单任务低延迟 |
| **GPU** | 高（可编程并行） | 中 | 中 | 高吞吐，延迟较高 |
| **FPGA** | 中（可重构） | 较高 | 中到高（硬件描述语言 / HLS） | **延迟确定、可极低** |
| **ASIC / DSA** | 低（固定功能） | **最高** | **很高**（流片费用上千万美元，周期以年计） | 确定、可极低 |

表中五列：「类型」是平台，其余是对比维度。

## 脉动阵列：矩阵加速器的核心结构

**脉动阵列（Systolic Array）** 由一个二维的**乘加单元（MAC）网格**组成，**数据像心脏搏动一样在相邻单元之间逐拍流动**，每个数据被取一次后在阵列里**重复使用多次**：

```mermaid
flowchart TB
    subgraph SA["脉动阵列（示意：3×3 个 MAC 单元）"]
        direction TB
        M00["MAC"] --> M01["MAC"] --> M02["MAC"]
        M10["MAC"] --> M11["MAC"] --> M12["MAC"]
        M20["MAC"] --> M21["MAC"] --> M22["MAC"]
        M00 --> M10 --> M20
        M01 --> M11 --> M21
        M02 --> M12 --> M22
    end
    W["权重 / 输入矩阵 A：从左边逐行送入，向右流动"] --> SA
    X["输入 / 矩阵 B：从上方逐列送入，向下流动"] --> SA
    SA --> OUT["累加结果：在单元内累积或沿一个方向输出"]
```

图中：

- 每个 **MAC 单元**做一次乘加，并把操作数**传给右边和下边的邻居**；
- 数据只需从存储取出**一次**，就在阵列里被**多个单元复用**，**大幅减少存储访问**（这是效率的来源）；
- 数据以流水线方式推进，**每拍都有 $N^2$ 个 MAC 同时工作**，$N \times N$ 的阵列每周期完成 $N^2$ 次乘加。

阵列的峰值算力：

$$
\text{Peak} = N_{\text{rows}} \times N_{\text{cols}} \times 2 \times f
$$

其中：

- $N_{\text{rows}} \times N_{\text{cols}}$：阵列中 MAC 单元数（如 TPU v1 为 $256 \times 256 = 65536$）
- $2$：每个 MAC 算一次乘法和一次加法
- $f$：时钟频率

例如 TPU v1：$65536 \times 2 \times 700\ \text{MHz} \approx 92$ TOPS（INT8），与公开的 92 TOPS 吻合。

### 数据流（Dataflow）

脉动阵列有多种数据复用方式，决定**哪部分数据留在阵列里不动**：

| 数据流 | 保持不动的数据 | 特点 |
| -- | -- | -- |
| **权重固定（Weight-Stationary）** | 权重预先载入各个 MAC | 权重复用最大，适合权重重用多的网络（如 TPU） |
| **输出固定（Output-Stationary）** | 部分和留在 MAC 里累加 | 减少部分和的读写 |
| **行固定（Row-Stationary）** | 每行的卷积在一行 PE 内完成 | Eyeriss 提出，平衡各类数据复用 |

表中三列：「数据流」是名称，「保持不动的数据」是驻留对象，「特点」是优势。**选择哪种数据流，取决于网络结构与存储层次的代价**，其目标都是**把最耗能的数据搬运降到最低**，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》。

## 主要类型与代表产品

### AI 训练 / 推理加速器

| 产品 | 厂商 | 架构要点 | 说明 |
| -- | -- | -- | -- |
| **TPU（Tensor Processing Unit）** | Google | **MXU 脉动阵列**、大容量 HBM、自研光互联 / ICI 芯片间互联、**向量单元与标量单元** | 从 v1（2015，仅推理）到 v4 / v5 / v6 / Ironwood，用于 Google 的搜索、翻译、Gemini 训练；通过 **XLA** 编译器与 JAX / TensorFlow 使用 |
| **Gaudi** | Intel（Habana） | **MME（矩阵引擎）+ TPC（向量处理器）**、HBM、**内置以太网（RoCE）** 做扩展 | Gaudi 2 / 3；通过 SynapseAI 软件栈 |
| **IPU** | Graphcore | **大量处理器核 + 片上 SRAM**（"处理器在内存里"），BSP 编程模型 | 面向稀疏、图神经网络 |
| **WSE（晶圆级引擎）** | Cerebras | **整片晶圆做成一颗芯片**，数十万核 + 数十 GB 片上 SRAM | 带宽与容量极高，针对大模型训练与推理 |
| **LPU** | Groq | **全部数据放 SRAM，编译期静态调度，确定性执行** | **延迟极低**、吞吐稳定，但需要很多芯片放下大模型 |
| **昇腾（Ascend）** | 华为 | **达芬奇架构**（立方体矩阵单元 + 向量 + 标量） | 国内生态 |
| **Tenstorrent、SambaNova、Etched** 等 | 创业公司 | 各自的数据流 / RISC-V + 加速 / Transformer 专用架构 | 各有侧重 |
| **GPU（NVIDIA、AMD）** | - | **通用并行 + Tensor Core**，见《[Tensor Core 与矩阵单元](/0420_Hardware_GPU_NVIDIA_TensorCore)》 | 作为对比，生态最成熟 |

表中四列：「产品」是名称，「厂商」是公司，「架构要点」是特点，「说明」是用途。具体规格会不断更新，**以官方为准**。

### 设备端 NPU

手机、笔记本里的 **NPU**（Apple ANE、Intel NPU、高通 Hexagon、AMD XDNA）：**低功耗、持续运行**的小模型推理，见《[NPU](/0367_Hardware_CPU_Intel_NPU)》《[Apple GPU](/0438_Hardware_GPU_Apple)》。

### FPGA

| 方面 | 说明 |
| -- | -- |
| 结构 | **可编程逻辑单元（LUT）+ DSP 块 + 片上 RAM（BRAM）+ 可重构互联**，用户用 **HDL（Verilog / VHDL）** 或 **HLS（高层次综合，用 C++ 描述）** 定义电路 |
| 优势 | **延迟确定且低**、可定制数据通路与位宽（如任意位宽的量化）、**可在不更换硬件的情况下升级逻辑**、功耗相对 GPU 较低 |
| 劣势 | 开发难（时序收敛、综合时间长）、**峰值算力低于同代 GPU / ASIC**、工具链复杂 |
| 厂商与工具 | AMD（Xilinx，Vitis）、Intel（Altera，Quartus / oneAPI）、Lattice |
| 典型应用 | 金融低延迟交易、网络包处理、视频处理、边缘 AI、芯片原型验证、云上 FPGA 实例 |

表中两列：「方面」「说明」。

### DPU / SmartNIC / IPU

**把网络、存储、安全等基础设施任务从 CPU 卸载到网卡上的专用处理器**：

| 产品 | 厂商 | 内容 |
| -- | -- | -- |
| **BlueField DPU** | NVIDIA | Arm 核 + 网络引擎 + 加密 / 压缩 / 存储卸载，运行独立的操作系统 |
| **IPU（Infrastructure Processing Unit）** | Intel | 基础设施卸载，有 FPGA / ASIC 版本 |
| **Pensando DPU** | AMD | P4 可编程数据面 |
| **Nitro** | AWS | 自研的虚拟化 / 网络 / 存储卸载卡，让**宿主机的全部 CPU 都能给客户** |

表中三列：「产品」「厂商」「内容」。见《[网卡与网络](/0442_Hardware_Network_NIC)》《[RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)》。

### 存内计算 / 近存计算（CIM / PIM）

**把计算单元放到内存里或旁边**，从根本上减少数据搬运：

- **近存计算（PNM）**：在 HBM 的逻辑底座上加计算（如三星 HBM-PIM、SK 海力士 AiM）；
- **存内计算（PIM / CIM）**：直接利用存储阵列做模拟或数字运算（如基于忆阻器、SRAM 的方案）；
- **仍处在研究与早期商用阶段**，对软件栈要求高。

## 软件栈：加速器最难的一环

硬件快不等于能用，**编译器与软件生态往往决定一款加速器的成败**：

```mermaid
flowchart TB
    FW["模型 / 框架：PyTorch · TensorFlow · JAX · ONNX"] --> IR["图级中间表示：StableHLO · ONNX · Torch FX"]
    IR --> COMP["编译器：XLA · MLIR · TVM · Glow · 厂商编译器<br/>算子融合 · 布局 · 切分 · 调度 · 量化"]
    COMP --> RT["运行时与驱动"]
    RT --> HW["加速器硬件"]
```

图中：

- 框架导出**计算图**，编译器把图**映射到加速器的存储层次与计算阵列上**（切分、融合、调度、量化），这部分极其复杂；
- 通用路线有 **XLA、MLIR（含 OpenXLA、IREE）、TVM**，各厂商有自己的编译器；
- **算子覆盖度、动态形状支持、调试与性能分析工具、第三方库**决定了迁移成本，CUDA 生态在这方面领先，见《[GPU 计算库](/0446_Hardware_Lib_GPU)》。

## 如何选择

| 考虑因素 | 说明 |
| -- | -- |
| **工作负载** | 稳定的大规模矩阵计算（训练大模型、推荐系统）→ TPU / GPU / Gaudi；超低延迟推理 → LPU / FPGA；设备端 → NPU；网络 / 存储卸载 → DPU |
| **生态与迁移成本** | 现有代码是否基于 CUDA？模型用到哪些自定义算子？ |
| **规模** | 小规模用现成的 GPU 最省事；超大规模自研 / 采购 ASIC 才划算（规模摊薄 NRE） |
| **功耗与散热** | 数据中心的功率预算，见《[功耗与散热预算](/0452_Hardware_Practice_PowerThermal)》 |
| **互联与扩展** | 多卡训练需要的互联带宽，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》《[芯片与处理器互联](/0444_Hardware_Board_Interconnect)》 |
| **可得性与成本** | 供货、价格、租用 vs 购买（云上 TPU / Gaudi / Trainium 实例） |
| **算法演进风险** | 模型结构变化快，**过度定制的硬件可能被淘汰**；GPU 的通用性是对冲 |

表中两列：「考虑因素」「说明」。更完整的选型框架见《[CPU GPU NPU 选型指南](/0450_Hardware_Practice_Selection)》。

## Reference

- [A Domain-Specific Architecture for Deep Neural Networks (Jouppi et al., CACM 2018)](https://cacm.acm.org/research/a-domain-specific-architecture-for-deep-neural-networks/)
- [In-Datacenter Performance Analysis of a Tensor Processing Unit (ISCA 2017)](https://arxiv.org/abs/1704.04760)
- [Systolic array - Wikipedia](https://en.wikipedia.org/wiki/Systolic_array)
- [Efficient Processing of Deep Neural Networks (Sze et al.)](https://arxiv.org/abs/1703.09039)
- [AI accelerator - Wikipedia](https://en.wikipedia.org/wiki/AI_accelerator)

