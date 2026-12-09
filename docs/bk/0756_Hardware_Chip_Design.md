-----

| Title     | Hardware Chip Design                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:51:31Z`                               |
| Updated @ | `2026-12-09T10:58:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/756) |

-----

# 芯片设计：数字电路 RTL EDA 流片与 SoC 总线

软件工程师理解芯片的「来历」，能更好地读规格与判断限制。本文讲芯片设计的四个环节：**数字电路基础**，**RTL 与 EDA
流程**，**流片、良率与 Binning**，**SoC 与 AXI
总线**。制造与封装见《[制程与封装](/0757_Hardware_Chip_Manufacturing)》。

## 数字电路基础 门 触发器 时序

| 概念             | 说明                                                                           |
| -------------- | ---------------------------------------------------------------------------- |
| **逻辑门**        | AND、OR、NOT、NAND、NOR、XOR；CMOS 里 NAND 与 NOR 是基本单元，任何逻辑都可以由 NAND 搭出             |
| **组合逻辑**       | 输出只取决于当前输入（加法器、多路选择器、译码器）                                                    |
| **时序逻辑**       | 含**状态**，输出取决于输入与历史；核心是**触发器（flip-flop）**：在**时钟边沿**采样输入并保持                    |
| **寄存器与锁存器**    | 触发器的集合；锁存器对电平敏感                                                              |
| **有限状态机（FSM）** | 状态寄存器加次态逻辑与输出逻辑，控制器的基本形式                                                     |
| **时钟与同步设计**    | 整个设计由同一时钟节拍驱动，寄存器之间是组合逻辑                                                     |
| **存储单元**       | SRAM（6T，缓存与寄存器堆）、DRAM（1T1C，见《[DRAM 原理](/0732_Hardware_Memory_DRAM)》）、ROM、触发器 |

表中两列：「概念」「说明」。**时序约束**是性能的根本：从一个寄存器经组合逻辑到下一个寄存器，需要满足

$$ T\_{clk} \\ge t\_{clk\\to q} + t\_{logic} + t\_{setup} + t\_{skew} $$

其中：$T\_{clk}$ 为时钟周期，$t\_{clk\\to q}$ 为触发器时钟到输出的延迟，$t\_{logic}$
为组合逻辑最长路径（**关键路径**）延迟，$t\_{setup}$
为下一个触发器的建立时间，$t\_{skew}$
为时钟偏斜。最高频率由**最长路径**决定，所以要**流水线化**：把长路径切成多级，用更多触发器换取更短周期，见《[流水线](/0359_Hardware_CPU_Pipeline)》。另有\*\*保持时间（hold）**要求，违反会导致数据被错误采样。**亚稳态**：异步信号跨时钟域时可能让触发器输出不确定，用**同步器（两级触发器）\*\*与异步
FIFO 解决。**功耗**：动态功耗 $P \\approx \\alpha C V^2 f$（$\\alpha$
为翻转率），静态功耗来自漏电，见《[功耗管理](/0415_Hardware_CPU_PowerMgmt)》。

## RTL 与 EDA 流程

\*\*RTL（寄存器传输级）\*\*用硬件描述语言（**Verilog、SystemVerilog、VHDL**；新兴
**Chisel、Bluespec、SpinalHDL**）描述「寄存器之间的数据流与逻辑」。**典型流程**：

``` mermaid
flowchart LR
    SPEC["架构与规格"] --> RTL["RTL 设计"]
    RTL --> VER["功能验证：仿真、形式验证、UVM"]
    VER --> SYN["逻辑综合：RTL 到门级网表"]
    SYN --> DFT["可测试性设计 DFT：扫描链"]
    DFT --> PD["物理设计：布局规划、布局、时钟树、布线"]
    PD --> STA["静态时序分析 STA 与功耗分析"]
    STA --> SIGN["签核 Signoff：DRC、LVS、IR drop"]
    SIGN --> TAPE["流片 GDSII 交付晶圆厂"]
```

图中：从架构到交付 GDSII 版图的主要环节，**验证占设计工作量的一半以上**。

| 环节          | 工具与方法                                                                        |
| ----------- | ---------------------------------------------------------------------------- |
| 仿真          | VCS、Questa、Xcelium；开源 **Verilator**（周期精确，转 C++）、Icarus Verilog；**UVM** 验证方法学 |
| 形式验证        | 等价检查、属性检查（SVA 断言）                                                            |
| **综合**      | Synopsys Design Compiler、Cadence Genus；开源 **Yosys**；映射到工艺库的标准单元              |
| 布局布线（P\&R）  | Cadence Innovus、Synopsys ICC2；开源 **OpenROAD**                                |
| STA         | PrimeTime、Tempus：检查所有路径在多个工艺角（PVT：工艺、电压、温度）下满足建立与保持                          |
| **DFT**     | 扫描链、BIST（内建自测，如存储器 MBIST）、JTAG，见《[硬件调试 JTAG](/0729_Hardware_CPU_Debug)》      |
| 功耗          | 时钟门控、电源门控、多电压域、DVFS                                                          |
| **FPGA 原型** | 把 RTL 放进 FPGA 提前验证软件，见《[FPGA 入门与 HLS](/0744_Hardware_Accelerator_Advanced)》  |
| IP 复用       | 处理器核（Arm、**RISC-V**）、接口 IP（PCIe、DDR PHY）购买或自研                                |

表中两列：「环节」「工具与方法」。**对软件人的启示**：规格里的**频率、功耗、缓存大小**是设计时在**面积、功耗、时序**之间折中的结果；勘误（见《[CPU
可靠性](/0728_Hardware_CPU_RAS)》）多来自验证没覆盖到的场景。

## 流片 良率与 Binning

**流片（tape-out）**：把最终版图（GDSII/OASIS）交付晶圆厂制造；先
**MPW（多项目晶圆）**或**工程批**验证，再量产。**掩模（mask）成本**随工艺先进度暴涨（先进节点一套掩模可达数千万美元以上），所以**一次成功率**很关键，需要充分的验证。

| 概念                  | 说明                                                                                                                                                            |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **良率（yield）**       | 晶圆上合格芯片的比例。**缺陷密度**为 $D\_0$（每平方厘米），芯片面积 $A$，泊松模型近似 $Y = e^{-D\_0 A}$，所以**大芯片良率急剧下降**，这是 **chiplet** 的动因，见《[Chiplet 与先进封装](/0757_Hardware_Chip_Manufacturing)》 |
| **参数良率与功能良率**       | 功能正确但频率或功耗不达标也算次品                                                                                                                                             |
| **Binning（分级）**     | 同一晶圆上的芯片因工艺波动性能不同，**按测试出的最高稳定频率与漏电分档**，卖成不同型号（如 i9 / i7 / i5 的一部分来自同一裸片）；**体质**（silicon lottery）解释同型号超频潜力差异                                                   |
| **熔断与冗余**           | **屏蔽缺陷的核心或缓存块**：6 核良品由 8 核裸片熔断两个核得到；SRAM 阵列有**冗余行列**（修复）；GPU 同样屏蔽部分 SM                                                                                        |
| **测试**              | 晶圆探针测试（CP）、封装后终测（FT），老化测试（burn-in）筛早期失效，**扫描链**与 BIST 提供覆盖                                                                                                    |
| **时钟与电压曲线**         | 每颗芯片的电压-频率曲线（**VF 曲线**）在出厂时标定，写入熔丝，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》                                                                                |
| **勘误与步进（stepping）** | 修复缺陷的新版本掩模（A0、B0、C0 等），见《[CPU 勘误](/0728_Hardware_CPU_RAS)》                                                                                                    |

表中两列：「概念」「说明」。同型号性能差异、能否稳定超频、同批次可靠性相关，都能从这里解释；数据中心强调的**静默数据错误**也与制造缺陷的逃逸有关，见《[静默数据错误](/0760_Hardware_Datacenter_Reliability)》。

## SoC 与总线 AXI

**SoC（片上系统）**把 CPU 核、GPU、NPU、内存控制器、各种外设接口集成在一颗芯片上，靠**片上互连**通信。

| 总线与互连                                         | 说明                                                                                                                            |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **AMBA（Arm）**：APB、AHB、**AXI**、ACE、CHI         | APB 低速外设寄存器；AHB 中速；**AXI** 高性能；**ACE/CHI** 带**缓存一致性**，CHI 用于大规模多核一致性互连                                                        |
| **AXI 的五个通道**                                 | **读地址（AR）、读数据（R）、写地址（AW）、写数据（W）、写响应（B）**，各通道**独立握手**（VALID/READY）                                                             |
| AXI 特点                                        | 读写通道分离、**突发传输（burst）**、**多个未完成事务（outstanding）**、**乱序响应（ID）**、字节选通；**AXI-Stream** 用于无地址的数据流                                    |
| **片上网络（NoC）**                                 | 大型 SoC 里用**报文交换**的 NoC 代替总线（Arm CMN、Arteris FlexNoC、AMD Infinity Fabric、Intel 的 Mesh）                                         |
| **缓存一致性互连**                                   | 多核与加速器共享数据，见《[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)》；**CXL**、**CCIX** 把一致性延伸到片外，见《[CXL](/0422_Hardware_Memory_CXL)》 |
| **开放总线**：**Wishbone**、**TileLink**（RISC-V 生态） | 开源 SoC（如 Rocket Chip）使用                                                                                                       |
| **外设**：UART、SPI、I2C、GPIO、DMA 控制器              | 通过 APB 桥接                                                                                                                     |
| **地址映射与中断**                                   | 存储器映射 I/O，外设寄存器在物理地址空间，见《[总线 中断与 DMA](/0717_Hardware_System_Layers)》                                                          |

表中两列：「总线与互连」「说明」。**设计与性能要点**：互连带宽与延迟决定核间与访存性能；**QoS**
保证实时外设（显示）的带宽；**时钟域与电源域**之间用桥与隔离；**安全**（Arm
TrustZone 的 AxPROT/NS 位，IOMMU/SMMU
隔离，见《[IOMMU](/0725_Hardware_CPU_Privilege)》）。**读规格时**：SoC
框图里要看清**内存控制器挂在哪个互连节点**、各主设备（CPU、GPU、NPU、显示）如何共享 DRAM
带宽，这解释了为什么移动 SoC 里 CPU 与 GPU
同时满载会互相拖累，见《[LPDDR](/0733_Hardware_Memory_Types)》。

## 相关文章

  - 制造与封装见《[制程与封装 Chiplet
    与供电](/0757_Hardware_Chip_Manufacturing)》；前沿方向见《[前沿：光互连
    量子 神经形态](/0758_Hardware_Chip_Frontier)》。

## Reference

  - Weste & Harris, *CMOS VLSI Design*
  - [Arm AMBA AXI Protocol
    Specification](https://developer.arm.com/documentation/ihi0022/latest/)
  - [OpenROAD](https://theopenroadproject.org/)；[Yosys](https://yosyshq.net/yosys/)
  - [Verilator](https://www.veripool.org/verilator/)
