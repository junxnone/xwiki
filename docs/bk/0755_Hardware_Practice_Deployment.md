-----

| Title     | Hardware Practice Deployment                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:51:23Z`                               |
| Updated @ | `2026-12-09T10:58:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/755) |

-----

# 部署实践：故障案例 嵌入式边缘与云上实例

三类实际部署场景：**故障案例库**（把排障经验结构化），**嵌入式与边缘**（Jetson、树莓派），**云上实例类型与裸金属**。本文各给方法与要点。排障基础见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》，选型见《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## 故障案例库

好的案例库让团队**不重复踩坑**。每个案例用统一模板：

| 字段    | 内容                                     |
| ----- | -------------------------------------- |
| 现象    | 用户可见的症状与时间线（性能下降、重启、报错、数据错误）           |
| 影响范围  | 机型、批次、固件版本、负载类型                        |
| 观测证据  | 日志（`dmesg`、MCE、BMC SEL）、指标曲线、`perf` 结果 |
| 根因    | 最终定位的原因，区分**直接原因**与**根本原因**            |
| 缓解与修复 | 临时措施与长期修复                              |
| 检测方法  | 下次如何更早发现（告警规则）                         |
| 预防    | 流程或设计改进                                |

表中两列：「字段」「内容」。**典型案例**（概述，写入库时补细节）：

| 症状                                  | 常见根因                                       | 排查要点                                                                                            |
| ----------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| 同型号机器性能差 10% 到 30%                  | BIOS 电源策略不同、SMT/Turbo 设置、NUMA 拓扑、微码版本、散热降频 | 对比 `lscpu`、`turbostat`、BIOS 配置导出，见《[系统配置清单](/0451_Hardware_Practice_Config)》                    |
| 随机重启或蓝屏                             | 内存错误、电源、过热、驱动                              | MCE/EDAC/WHEA 日志，`memtest`，见《[内存测量](/0737_Hardware_Memory_Measure)》                             |
| 偶发数据损坏                              | 内存或 CPU 静默错误、磁盘固件缺陷                        | 校验和比对，见《[静默数据错误](/0760_Hardware_Datacenter_Reliability)》                                        |
| 网络偶发丢包与慢                            | 光模块脏污、线缆、PFC 风暴、MTU 不一致                    | `ethtool -S`、DOM，见《[光模块与线缆](/0753_Hardware_Network_Advanced)》                                   |
| GPU 掉卡（Xid 79、`fallen off the bus`） | 供电、过热、PCIe 链路、固件                           | 见《[GPU 开发工具 调试与错误排查](/0743_Hardware_GPU_DebugTools)》                                            |
| 训练整体变慢                              | 单个慢节点（降频、PCIe 降速、网卡降速）                     | 对每卡测基线，见《[训练稳定性](/0763_Hardware_AI_Training_Parallel)》                                          |
| 延迟抖动                                | SMI、C-state 唤醒、频率切换、邻居噪声                   | `hwlatdetect`，见《[调度 中断亲和 实时性](/0730_Hardware_CPU_Scheduling)》                                   |
| 启动慢或卡 POST                          | 内存训练、设备枚举超时、固件问题                           | 串口日志与 POST 码，见《[DRAM 原理 内存训练](/0732_Hardware_Memory_DRAM)》                                      |
| SSD 延迟尖刺                            | 垃圾回收、写满、过热降速                               | 见《[SSD FTL](/0436_Hardware_Storage_FTL)》《[SMART 与 nvme-cli](/0735_Hardware_Storage_Operations)》 |

表中三列：「症状」「常见根因」「排查要点」。**方法论**：先**缩小范围**（单机还是批量、软件还是硬件）、**换件对比（A/B
交换）**、**保留现场**（日志与状态）、**一次改一处**；根因分析用「5
Why」与时间线；事后**复盘不追责**，把检测与预防固化到监控与流程。

## 嵌入式与边缘 Jetson 树莓派

| 平台                                              | 特点                                                                                                                                                                                            |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NVIDIA Jetson**（Nano、Xavier、**Orin** 系列、Thor） | **Arm CPU + Ampere/Blackwell 系 GPU + DLA（深度学习加速器）** 的 SoC，**CPU 与 GPU 共享 LPDDR 内存（统一内存）**；JetPack SDK（CUDA、cuDNN、TensorRT）；功耗模式（`nvpmodel`，如 15 W、30 W、MAXN）与 `jetson_clocks`；`tegrastats` 监控 |
| **树莓派（Raspberry Pi）**                           | Arm Cortex-A 核，Pi 4/5，价格低、生态大；**无专用 AI 加速**（可加 **Hailo-8** 的 AI HAT、Coral USB 加速器）；PCIe（Pi 5）接 NVMe                                                                                           |
| **Intel 边缘**                                    | NUC、工控机；**OpenVINO** 利用 iGPU 与 NPU，见《[NPU](/0367_Hardware_CPU_Intel_NPU)》                                                                                                                     |
| **瑞芯微 RK3588 等**                                | Arm 八核 + NPU（6 TOPS 量级）                                                                                                                                                                       |
| **Google Coral、Hailo、Axelera**                  | 专用推理加速器模块                                                                                                                                                                                     |
| **MCU（STM32、ESP32、nRF）**                        | 极低功耗，TinyML（TFLite Micro）                                                                                                                                                                     |

表中两列：「平台」「特点」。**边缘部署的约束与要点**：

| 约束          | 要点                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------ |
| **功耗与散热**   | 无风扇的被动散热，持续负载会**热降频**；设置功耗模式，监控温度，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》                                     |
| **内存**      | 容量小（几 GB 到几十 GB），CPU 与 GPU 共享；模型要**量化**（INT8/FP16）、控制批量与分辨率，见《[端侧与边缘推理的内存与功耗约束](/0765_Hardware_AI_Inference_Efficiency)》 |
| **存储**      | SD 卡易损坏、寿命有限，**生产环境用 eMMC 或 NVMe**，启用只读根文件系统与 `overlayfs`，减少写入                                                           |
| **启动与 BSP** | 厂商提供的板级支持包（内核、设备树、驱动），见《[移动与嵌入式平台](/0771_Hardware_Mobile_Platform)》                                                      |
| **电源**      | 瞬态电流足够的供电，掉电保护；欠压会随机故障                                                                                                   |
| **可靠性**     | 看门狗、自动恢复、远程 OTA 升级与回滚，见《[固件升级与回滚流程](/0754_Hardware_Practice_Operations)》                                                 |
| **网络与断连**   | 离线工作能力、数据缓存与同步                                                                                                           |
| **推理优化**    | 用平台原生引擎（Jetson 的 TensorRT、DLA；RK 的 RKNN；Hailo 的 Dataflow Compiler），见《[编译器与推理引擎](/0750_Hardware_Lib_Compiler)》            |
| **环境**      | 宽温、防尘、振动、EMC                                                                                                             |

表中两列：「约束」「要点」。**选型思路**：先定**算力需求（模型、帧率、延迟）**与**功耗预算**，再选平台；用目标模型在**真机**上实测（不要只看
TOPS，**内存带宽与软件栈成熟度**往往是决定因素）。

## 云上实例类型与裸金属

| 实例类别                           | 特点                                                                                                         | 适用                                              |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| **通用型**                        | 均衡的 CPU 与内存（如 1:4）                                                                                         | Web、中小数据库                                       |
| **计算优化**                       | 高主频、高 CPU 内存比                                                                                              | 批处理、游戏、编码                                       |
| **内存优化**                       | 高内存比（1:8 以上）、大内存机型                                                                                         | 内存数据库、分析                                        |
| **存储优化**                       | 本地 NVMe（**实例存储，易失**）、高 IOPS                                                                                | NoSQL、数据仓库                                      |
| **GPU / 加速器实例**                | 配 GPU（A100、H100 等）、AI 专用芯片（Trainium、Inferentia、TPU）                                                        | 训练与推理                                           |
| **突发型（T 系列）**                  | 基准性能加 **CPU 积分**，积分耗尽后被限速                                                                                  | 低平均负载，长期满载不合适                                   |
| **Arm 实例**（Graviton、Ampere、鲲鹏） | 价格性能比高                                                                                                     | 需要 Arm 版本软件                                     |
| **裸金属（bare metal）**            | **独占整台物理服务器**，无 Hypervisor 层（云厂商用 DPU/Nitro 卡管理网络与存储，见《[SmartNIC 与 DPU](/0753_Hardware_Network_Advanced)》） | 需要完整硬件访问（性能分析 PMU、嵌套虚拟化、特殊驱动、许可证按物理核、HPC、对抖动敏感） |

表中三列：「实例类别」「特点」「适用」。**选择与成本**：

1.  **vCPU 的含义**：通常是**一个硬件线程**（SMT 开启时 2 个 vCPU = 1
    物理核）；性能差异巨大，先**自己基准测试**；
2.  **同代不同型号**：CPU 代际、频率、Boost 行为影响性能，**同一实例族不同可用区可能底层不同**；
3.  **共享与独占**：共享租户有**噪声邻居**风险；**专用主机（dedicated host）**与**裸金属**消除；
4.  **网络与存储带宽**：实例有**独立的网络与云盘带宽上限**（随规格增长），常是隐形瓶颈；
5.  **本地盘易失**：实例停止或故障数据丢失，用于缓存与临时数据；
6.  **计费模式**：按需、预留（1 到 3 年）、**竞价/抢占实例**（便宜、可能被回收，适合容错任务）；
7.  **性能可见性**：裸金属允许 `perf` 访问完整 PMU，虚拟机里多数 PMU 受限（有些云提供 vPMU）；
8.  **NUMA 与大页**：大规格虚拟机仍有多 NUMA 节点，需要 NUMA
    感知，见《[NUMA](/0158_Hardware_NUMA)》；
9.  **GPU 互连**：多卡实例是否有 NVLink 与高速网络（EFA、InfiniBand），见《[多
    GPU](/0741_Hardware_GPU_MultiGPU)》；
10. **成本核算**：见《[TCO
    计算案例](/0761_Hardware_Datacenter_Cost)》；规划见《[容量规划与性能预算](/0754_Hardware_Practice_Operations)》。

## 相关文章

  - 虚拟化调优见《[运维工程](/0754_Hardware_Practice_Operations)》；GPU 实例的功耗见《[GPU
    功耗 DVFS 与降频原因](/0746_Hardware_GPU_LLM_Platform)》。

## Reference

  - [NVIDIA Jetson
    Documentation](https://developer.nvidia.com/embedded/jetson-developer-kits)
  - [Raspberry Pi
    Documentation](https://www.raspberrypi.com/documentation/)
  - [AWS Nitro System](https://aws.amazon.com/ec2/nitro/)
  - *Site Reliability Engineering*, Google（Postmortem Culture）
