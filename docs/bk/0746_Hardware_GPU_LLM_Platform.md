-----

| Title     | Hardware GPU LLM Platform                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:50:17Z`                               |
| Updated @ | `2026-12-09T10:57:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/746) |

-----

# 大模型 GPU 平台：Gaudi Arc DVFS 降频与 HGX DGX

选 AI 硬件除了 NVIDIA 旗舰，还要认识其他厂商（Intel Gaudi 与 Arc）、理解 GPU
**为什么会降频**，以及服务器的**参考形态**（HGX、DGX）。本文讲这三点。前置见《[Intel
GPU 概览](/0005_Hardware_GPU_iGPU)》《[AMD
GPU](/0437_Hardware_GPU_AMD)》《[专用加速器概览](/0441_Hardware_Accelerator)》。产品参数变化快，以官方资料为准。

## Intel Gaudi 与 Arc 独显

| 产品线                                   | 定位                                    | 要点                                                                                                                                                                                                                                                         |
| ------------------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Intel Gaudi（来自 Habana）**            | 数据中心 AI **训练与推理加速器**（Gaudi 2、Gaudi 3） | \*\*矩阵乘引擎（MME）\*\*加可编程的 **TPC（张量处理核）**（VLIW SIMD 架构），片上 SRAM 与 HBM；**内置 RoCE 以太网端口**（Gaudi 2 有 24 个 100 GbE，Gaudi 3 有 24 个 200 GbE 量级），**用标准以太网做卡间与跨节点扩展**（不需要专有交换芯片）；软件栈 **SynapseAI / Gaudi 软件**，PyTorch 通过专用后端（`habana_frameworks`）、DeepSpeed 与 vLLM 适配 |
| **Intel Arc（A 系列、B 系列 Battlemage）**   | **消费级独立显卡**（Xe-HPG 架构）                | 游戏与内容创作；**XMX 矩阵引擎**可加速 AI（XeSS 超分），推理可用 **OpenVINO**、**oneAPI**、`IPEX-LLM`；显存容量较大（性价比）；驱动与生态近年快速改进，见《[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)》《[驱动](/0244_Hardware_GPU_iGPU_Drivers)》                                                                      |
| **Intel 数据中心 GPU Max（Ponte Vecchio）** | HPC 与 AI                              | 见《[数据中心 GPU](/0223_Hardware_GPU_iGPU_dGPU)》；后续路线以 Falcon Shores 与 Jaguar Shores 等规划为准                                                                                                                                                                      |
| **集成显卡与 NPU**                         | 轻薄本、端侧                                | 见《[Intel iGPU](/0317_Hardware_GPU_iGPU_iGPU)》《[NPU](/0367_Hardware_CPU_Intel_NPU)》                                                                                                                                                                         |

表中三列：「产品线」「定位」「要点」。**与 NVIDIA 比较时要看**：**软件生态**（CUDA 的库与社区远更成熟，Gaudi
需要模型适配与图编译，部分算子与自定义内核要用 TPC-C 重写）、**单卡算力与显存带宽**、**扩展方式**（以太网
vs NVLink）、**单位成本与供货**、**框架支持度**。**适用建议**：成本敏感、主要跑主流模型（Llama
一类）并愿意投入适配的场景可评估 Gaudi；开发与小规模推理、边缘与工作站可用 Arc；已有
CUDA 代码库的项目迁移成本是主要考虑，见《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## GPU 功耗 DVFS 与降频原因

GPU 的频率不是固定的，由 **DVFS（动态电压频率调节）**根据**功耗、温度、电流、负载**实时调整，目标是在限制内跑到最高。

| 降频原因（throttle reason）                 | 含义                         | 常见触发                                                   |
| ------------------------------------- | -------------------------- | ------------------------------------------------------ |
| **SW Power Cap**                      | 达到**功耗墙**（TDP/Power Limit） | 重负载下最常见，属**正常**行为                                      |
| **HW Slowdown / HW Thermal Slowdown** | **硬件**保护触发：温度过高            | 散热不良、风扇故障、风道问题，见《[板级散热](/0426_Hardware_Board_Thermal)》 |
| **SW Thermal Slowdown**               | 软件温度阈值（接近上限时的预降）           | 同上，较温和                                                 |
| **HW Power Brake Slowdown**           | 外部功率制动信号（电源/机箱触发）          | 电源欠压、服务器功率封顶                                           |
| **Sync Boost**                        | 多卡同步频率                     | 多 GPU 保持一致                                             |
| **Display Clock Setting**             | 显示相关的频率限制                  | 较少影响计算                                                 |
| **Idle**                              | 空闲降频                       | 无负载，正常                                                 |

表中三列：「降频原因」「含义」「常见触发」。**查看**：`nvidia-smi -q -d PERFORMANCE`（`Clocks
Event Reasons`，旧称 `Clocks Throttle Reasons`）、`nvidia-smi dmon -s
puc`（功耗、利用率、时钟）、`nvidia-smi
--query-gpu=clocks.sm,clocks.mem,power.draw,temperature.gpu,clocks_throttle_reasons.active
--format=csv -l 1`。**调优手段**：

| 手段     | 说明                                                                                                    |
| ------ | ----------------------------------------------------------------------------------------------------- |
| 调整功率上限 | `nvidia-smi -pl <瓦>`（受卡的允许范围限制）；**降功耗往往只损失少量性能，能效（性能/瓦）更好**（功耗近似随 $fV^2$，频率下降一小部分可省较多电）               |
| 锁定频率   | `nvidia-smi -lgc <min>,<max>`（锁定 GPU 核心频率）、`-lmc`（显存），换取**稳定的性能**（基准测试与延迟敏感服务）                        |
| 改善散热   | 清灰、风道、风扇曲线、液冷，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》                                      |
| 电源与供电  | 保证 PSU 与电缆满足峰值，见《[电源机箱风道与时钟复位](/0719_Hardware_Board_PowerClock)》                                      |
| 工作负载   | 低利用率的 kernel 不会功耗封顶，计算密集 + 访存密集会                                                                      |
| 监控     | DCGM 采集 `DCGM_FI_DEV_CLOCK_THROTTLE_REASONS`，见《[DCGM 与 GPU 集群监控](/0747_Hardware_Tools_Observability)》 |

表中两列：「手段」「说明」。**识别问题**：**不同卡之间性能差异**（同型号相差 10%
以上）多半是**温度或功耗墙**的差异；**同一张卡长时间运行后变慢**是热累积；集群里**慢节点**常因某张卡降频，会拖慢同步训练，见《[训练稳定性
掉卡 慢节点与检查点](/0763_Hardware_AI_Training_Parallel)》。CPU
侧对应机制见《[功耗管理](/0415_Hardware_CPU_PowerMgmt)》。

## 参考服务器 HGX DGX 形态

| 形态                  | 说明                                                                                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **HGX**             | NVIDIA 的\*\*服务器 GPU 基板（baseboard）\*\*参考设计：8 个 SXM GPU 与 NVSwitch 芯片焊在一块基板上（HGX H100/H200/B200 8-GPU），OEM（Dell、HPE、Supermicro、浪潮等）基于它制造整机，选择 CPU、网卡、存储与机箱                 |
| **DGX**             | NVIDIA **自己设计的完整系统**：DGX H100/B200 是 8 GPU 加 2 颗 x86 CPU、多块 ConnectX 网卡（计算网络）、NVMe 存储，预装软件栈（DGX OS、驱动、容器）与支持服务；**DGX SuperPOD** 是多台 DGX 加 InfiniBand/NVLink 网络与存储的集群参考架构 |
| **MGX**             | 模块化的服务器参考架构，可配置 CPU/GPU/DPU 组合，面向多样的形态                                                                                                                                   |
| **GB200 NVL72**     | 机柜级系统：36 个 Grace CPU 与 72 个 Blackwell GPU 在一个液冷机柜里，NVLink 全互连                                                                                                            |
| **PCIe GPU 服务器**    | 使用 PCIe 形态的 GPU（H100 PCIe、L40S、RTX 系列），成本较低、扩展灵活，GPU 间互连靠 NVLink 桥（成对）或 PCIe，适合推理与较小训练                                                                                   |
| **AMD Instinct 平台** | OAM 形态的 MI300X 系列，8 GPU 的 UBB 基板，卡间用 Infinity Fabric，见《[AMD GPU](/0437_Hardware_GPU_AMD)》                                                                                |
| **OAM（OCP 加速器模块）**  | 开放的加速器模块规范，被 AMD、Intel Gaudi 与多家使用                                                                                                                                       |

表中两列：「形态」「说明」。**典型 8 GPU 节点的配置要点**：每个 GPU 配一块 **400 Gb/s（或 800 Gb/s）的
InfiniBand/RoCE 网卡**（用于节点间 AllReduce，通常 **GPU 与网卡在同一 PCIe 交换芯片下**以支持
GPUDirect RDMA）、额外的前端网卡、本地 NVMe 存储（数据缓存与检查点）、2 颗 CPU
与大容量内存（用于数据预处理与卸载）、**功耗 10 kW
以上**（需要对应的机架供电与制冷，见《[机架与供电
PDU](/0759_Hardware_Datacenter_Infra)》）。**选择要点**：训练多选 HGX/DGX
全互连节点；推理按模型大小选 PCIe 卡或 8 GPU
节点；看**网络配比**（节点间带宽是否足够）、**液冷要求**、**软件与支持服务**、**交期**。互连与拓扑细节见《[多
GPU](/0741_Hardware_GPU_MultiGPU)》，系统配置清单见《[系统配置清单](/0451_Hardware_Practice_Config)》。

## 相关文章

  - 新架构见《[大模型与
    GPU](/0745_Hardware_GPU_LLM_Architecture)》；集群监控见《[观测进阶](/0747_Hardware_Tools_Observability)》。

## Reference

  - [NVIDIA DGX
    Platform](https://www.nvidia.com/en-us/data-center/dgx-platform/)
  - [Intel Gaudi Documentation](https://docs.habana.ai/)
  - [nvidia-smi
    Documentation](https://developer.nvidia.com/nvidia-system-management-interface)
  - [OCP Open Accelerator Infrastructure](https://www.opencompute.org/)
