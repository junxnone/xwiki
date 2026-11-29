-----

| Title     | Hardware GPU iGPU dGPU                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-03-17T08:27:43Z`                               |
| Updated @ | `2026-11-29T15:41:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/223) |

-----

# Data Center GPUs

**数据中心 GPU** 面向服务器，与消费级显卡的区别在于：**大容量高带宽显存（HBM/GDDR +
ECC）、多卡高速互连、被动散热/OAM 形态、虚拟化与长期可靠性设计**。本文整理
Intel 的数据中心 GPU（Flex 与 Max 系列），并说明数据中心 GPU 的共同特点与评估要点。对比 NVIDIA/AMD
见《[NVIDIA Tensor Core](/0420_Hardware_GPU_NVIDIA_TensorCore)》《[AMD
GPU](/0437_Hardware_GPU_AMD)》，选型见《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## 数据中心 GPU 的共同特点

| 特点            | 说明                                                                                      |
| ------------- | --------------------------------------------------------------------------------------- |
| **大显存 + 高带宽** | HBM（高带宽内存）提供远高于 GDDR 的带宽，见《[HBM](/0376_Hardware_Memory_HBM)》                            |
| **ECC 与可靠性**  | 显存与缓存带纠错，满足 7×24 运行，见《[内存 ECC](/0414_Hardware_Memory_ECC)》                              |
| **高速互连**      | 卡间专用链路（NVLink / Infinity Fabric / Xe Link），见《[GPU 互连](/0421_Hardware_GPU_Interconnect)》 |
| **服务器形态**     | **OAM**（开放加速器模块）或被动散热的 PCIe 卡，依赖机箱风道                                                    |
| **虚拟化与分区**    | SR-IOV、MIG 一类的硬件分区，见《[GPU 虚拟化](/0439_Hardware_GPU_Virtualization)》                      |
| **管理接口**      | 带外监测与功耗控制，见《[BMC](/0445_Hardware_Management_BMC)》                                       |
| **功耗**        | 单卡 75 W 到 700 W 以上，需要匹配供电与散热，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》         |

表中两列：「特点」，「说明」。

## Flex 系列

  - Flex 140 - `ATS-M75`
  - Flex 170 - `ATS-M150`

Flex 系列面向**云游戏、媒体转码、VDI（虚拟桌面）和轻量 AI 推理**，特点是强大的\*\*媒体引擎（含 AV1 编码）\*\*与
SR-IOV 虚拟化，功耗较低（Flex 140 为 75 W 量级，被动散热 PCIe
卡），媒体相关能力见《[媒体引擎](/0440_Hardware_GPU_MediaEngine)》。

![image](media/cdc871dace765fbb95c25bfe133c79860bc16721.png)

![image](media/3083e1351d5da99249833be89a2e380f40fcc076.png)

## Max 系列

Max 系列（代号 Ponte Vecchio）面向 **HPC 与 AI 训练/推理**，采用多 Tile 封装的 **Xe HPC**
架构，配 HBM2E 显存和 Xe Link 卡间互连。

| x                 | Max 1550 GPU (600W OAM) | Max 1350 GPU (450W OAM) | Max 1100 GPU (300W PCIe) |
| ----------------- | ----------------------- | ----------------------- | ------------------------ |
| Architecture      | Xe HPC                  | Xe HPC                  | Xe HPC                   |
| Xe Cores          | 128                     | 112                     | 56                       |
| Memory            | HBM2E 128 GB            | HBM2E 96 GB             | HBM2E 48 GB              |
| Cache             | L1 64 MBL2 408 MB       | L1 48 MBL2 216 MB       | L1 28 MBL2 108 MB        |
| Max TDP           | 600W                    | 450W                    | 300W                     |
| Form Factor       | OAM                     | OAM                     | PCIe AIC                 |
| Host Interconnect | PCIe Gen5               | PCIe Gen5               | PCIe Gen5                |
| Physical Ports    | Xe Link 53 GB/s16 ports | Xe Link 53 GB/s16 ports | Xe Link 53 GB/s6 ports   |

表中三列是 Max 系列三个型号，行依次是：架构、Xe 核心数、显存（类型与容量）、缓存、最大 TDP、外形（OAM 模块 / PCIe
插卡）、主机接口（PCIe Gen5）、卡间互连端口（Xe Link 每端口 53 GB/s 及端口数）。**核心数、显存容量与
TDP 随型号递增**，Max 1100 是 PCIe 形态、更易部署在普通服务器中，1550/1350 是 OAM，需要专用的 OAM
基板服务器。

## 评估数据中心 GPU 时看什么

1.  **显存容量与带宽**：能否装下模型，带宽决定带宽受限负载的速度，见《[LLM
    推理基准](/0449_Hardware_Perf_LLMBench)》；
2.  **目标数据类型的峰值算力**（FP64/FP32/BF16/FP8/INT8）及对应的矩阵单元；
3.  **互连**：多卡训练时卡间带宽与拓扑；
4.  **软件生态**：框架与算子支持情况，见《[GPU 计算库](/0446_Hardware_Lib_GPU)》；
5.  **功耗、形态与散热**：OAM/PCIe、TDP 与机箱兼容；
6.  **实测**：用自己的负载测试，见《[标准基准套件](/0448_Hardware_Perf_Suites)》。

## References

  - [Intel® Data Center GPU Flex
    Series](https://github.com/intel/media-delivery/blob/master/doc/benchmarks/intel-data-center-gpu-flex-series/intel-data-center-gpu-flex-series.rst#about-intel-data-center-gpu-flex-series)
