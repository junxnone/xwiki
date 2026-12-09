-----

| Title     | Hardware Appendix Resources                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:53:59Z`                               |
| Updated @ | `2026-12-09T11:01:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/777) |

-----

# 资料导航：书籍课程 论文与厂商文档

本文汇总学习硬件的**推荐书籍与课程**、**关键论文**和**厂商文档入口**。链接与书目以官方页面为准。学习路径见《[系统分层](/0717_Hardware_System_Layers)》。

## 推荐书籍与课程

| 方向          | 书籍                                                                                        | 说明          |
| ----------- | ----------------------------------------------------------------------------------------- | ----------- |
| **计算机体系结构** | Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*（CAQA）              | 体系结构经典，量化方法 |
| **入门**      | Patterson & Hennessy, *Computer Organization and Design*（RISC-V 版）                        | 软硬件接口       |
| **系统视角**    | Bryant & O'Hallaron, *Computer Systems: A Programmer's Perspective*（CSAPP）                | 程序员视角的硬件与系统 |
| **内存**      | Drepper, *What Every Programmer Should Know About Memory*；Jacob 等, *Memory Systems*       | 缓存与 DRAM    |
| **微架构与指令**  | Agner Fog 的优化手册与指令表                                                                       | x86 微架构实测   |
| **性能工程**    | Brendan Gregg, *Systems Performance*；Gregg, *BPF Performance Tools*                       | 观测与分析方法     |
| **并行与 GPU** | Kirk & Hwu, *Programming Massively Parallel Processors*；NVIDIA CUDA C++ Programming Guide | GPU 编程与架构   |
| **并发与内存模型** | McKenney, *Is Parallel Programming Hard…*                                                 | RCU、内存序     |
| **数据中心**    | Barroso 等, *The Datacenter as a Computer*                                                 | 仓库级计算       |
| **芯片设计**    | Weste & Harris, *CMOS VLSI Design*                                                        | 电路与芯片基础     |
| **存储**      | *Operating Systems: Three Easy Pieces*（OSTEP）持久化部分                                        | 磁盘与文件系统     |

表中三列：「方向」「书籍」「说明」。**课程**：

| 课程                                             | 内容           |
| ---------------------------------------------- | ------------ |
| MIT 6.004                                      | 计算结构         |
| MIT 6.172                                      | 软件性能工程       |
| CMU 18-447 与 ETH Onur Mutlu 的体系结构课（YouTube 公开） | 体系结构、DRAM、安全 |
| Berkeley CS152 / CS61C                         | 体系结构 / 机器结构  |
| Stanford CS149                                 | 并行计算         |
| CS336 / Stanford CS229s 等                      | LLM 系统相关     |
| NVIDIA DLI 与 GTC 讲座                            | GPU 编程与优化    |
| Coursera / edX 上的体系结构课程                        | 入门           |

表中两列：「课程」「内容」。**学习建议**：先 CSAPP 建立整体，再读 CAQA
的关键章节；读书同时做《[实验](/0773_Hardware_Lab_Cache)》，用实测验证书中的数字。

## 关键论文清单

| 主题                 | 论文                                                                        | 价值                                                                                        |
| ------------------ | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **性能模型**           | Williams 等, *Roofline: An Insightful Visual Performance Model*, CACM 2009 | 算术强度与屋顶线，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》                                   |
| **尾延迟**            | Dean & Barroso, *The Tail at Scale*, 2013                                 | 扇出与尾延迟                                                                                    |
| **推测执行安全**         | Kocher 等, *Spectre Attacks*；Lipp 等, *Meltdown*                            | 见《[CPU 侧信道](/0767_Hardware_Security_SideChannel)》                                         |
| **Rowhammer**      | Kim 等, *Flipping Bits in Memory Without Accessing Them*, ISCA 2014        | DRAM 可靠性与安全                                                                               |
| **缓存一致性**          | Sorin, Hill, Wood, *A Primer on Memory Consistency and Cache Coherence*   | 一致性与内存模型                                                                                  |
| **TPU**            | Jouppi 等, *In-Datacenter Performance Analysis of a TPU*, ISCA 2017        | AI 加速器设计                                                                                  |
| **Transformer 加速** | Dao 等, *FlashAttention*, 2022                                             | IO 感知算法，见《[GPU 软件](/0742_Hardware_GPU_Software)》                                          |
| **LLM 推理**         | Kwon 等, *PagedAttention*, SOSP 2023                                       | KV Cache 管理，见《[推理服务](/0764_Hardware_AI_Inference_Serving)》                                |
| **规模与算力**          | Kaplan 等, *Scaling Laws*；Hoffmann 等, *Chinchilla*                         | 算力与数据配比                                                                                   |
| **并行训练**           | Shoeybi 等, *Megatron-LM*；Rajbhandari 等, *ZeRO*                            | 见《[训练并行](/0763_Hardware_AI_Training_Parallel)》《[训练显存](/0762_Hardware_AI_Training_Memory)》 |
| **数据中心**           | Barroso, Hölzle, *The Case for Energy-Proportional Computing*, 2007       | 能效比例性                                                                                     |
| **存储**             | Rosenblum & Ousterhout, *Log-Structured File System*；Gray 等               | 日志结构与 SSD 的影响                                                                             |
| **RISC 与 RISC-V**  | Patterson & Ditzel 的 RISC 论文；Asanović 等的 RISC-V 报告                        | 指令集演进，见《[RISC-V](/0726_Hardware_CPU_ISA_RISCV)》                                           |
| **网络**             | Alizadeh 等, *DCTCP*；Zhu 等, *DCQCN*                                        | 数据中心拥塞控制，见《[网络高级](/0753_Hardware_Network_Advanced)》                                       |

表中三列：「主题」「论文」「价值」。**会议与期刊**：体系结构顶会 **ISCA、MICRO、HPCA、ASPLOS**；系统
**OSDI、SOSP、EuroSys、NSDI**；存储 **FAST**；芯片与电路 **ISSCC、Hot
Chips**（产品架构披露）；综合 **IEEE
Micro、CACM**。**阅读方法**：先读摘要、图与结论，再读方法，带着「这个结论在我的硬件上成立吗」去实测。

## 厂商文档导航 Intel AMD NVIDIA ARM

| 厂商                       | 重点文档                                                                                      | 入口                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Intel**                | **SDM（软件开发者手册）**、**优化参考手册**、Intrinsics Guide、**性能监控事件参考**、勘误（Specification Update）        | [Intel Developer Zone](https://www.intel.com/content/www/us/en/developer/overview.html) |
| **AMD**                  | **APM（架构程序员手册）**、软件优化指南、PPR（处理器编程参考）、勘误                                                   | [AMD Developer](https://www.amd.com/en/developer.html)                                  |
| **NVIDIA**               | CUDA Programming Guide、PTX ISA、Nsight 文档、架构白皮书（Hopper、Blackwell）、**Best Practices Guide** | [NVIDIA Developer](https://developer.nvidia.com/)                                       |
| **ARM**                  | **Arm ARM（架构参考手册）**、各核 TRM（技术参考手册）与优化指南、Neoverse 文档                                       | [Arm Developer](https://developer.arm.com/)                                             |
| **RISC-V**               | 特权与非特权规格、各扩展规范                                                                            | [RISC-V International](https://riscv.org/specifications/)                               |
| **JEDEC**                | DDR/LPDDR/HBM 标准                                                                          | [JEDEC](https://www.jedec.org/)                                                         |
| **PCI-SIG / NVMe / CXL** | PCIe、NVMe、CXL 规范                                                                          | 官网（多数需会员或登记下载）                                                                          |
| **UEFI / ACPI**          | 固件与电源接口规范                                                                                 | [uefi.org](https://uefi.org/specifications)                                             |

表中三列：「厂商」「重点文档」「入口」。**使用提示**：

  - **以官方文档为准**，博客与二手资料可能过时；注意文档的**版本与适用代际**；
  - 查**指令延迟与吞吐**用 uops.info、Agner Fog 的表；查**微架构细节**可读 Chips and
    Cheese、WikiChip、AnandTech 档案；
  - 勘误（errata）里记录了**真实硬件的缺陷**，排查诡异问题时先查；
  - 开源硬件与文档：RISC-V、OpenTitan、Chipyard，见《[芯片设计](/0756_Hardware_Chip_Design)》；
  - 数据手册（datasheet）的阅读方法见《[规格表单位外形与术语](/0720_Hardware_Spec_Reading)》《[读规格表](/0720_Hardware_Spec_Reading)》。

## 相关文章

  - 速查表见《[速查附录](/0776_Hardware_Appendix_Cheatsheet)》；选型见《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## Reference

  - [Hot Chips 会议](https://hotchips.org/)
  - [uops.info](https://uops.info/)；[Agner
    Fog](https://www.agner.org/optimize/)
  - [WikiChip](https://en.wikichip.org/)；[Chips and
    Cheese](https://chipsandcheese.com/)
