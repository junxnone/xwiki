---
Title | Hardware Chip Manufacturing
-- | --
Created @ | `2026-12-09T10:51:38Z`
Updated @| `2026-12-09T10:59:00Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/757)

---
# 制程与封装：FinFET GAA Chiplet 摩尔定律与背面供电

芯片的性能与成本，一半由**架构**决定，一半由**制造与封装**决定。本文讲四项：制程节点与晶体管结构（FinFET、GAA），Chiplet 与先进封装，摩尔定律与 Dennard 缩放，供电（含背面供电）。设计流程见《[芯片设计](/0756_Hardware_Chip_Design)》。

## 制程节点与晶体管 FinFET GAA

**制程节点**（如「7 nm」「3 nm」）如今是**营销代号**，不再对应任何实际的栅长或金属间距，**不同厂商的同名节点不可直接比较**，应看**晶体管密度**（MTr/mm²）、性能与功耗的实测。晶体管结构演进：

| 结构 | 说明 | 时期 |
| -- | -- | -- |
| **平面 MOSFET** | 栅在沟道上方，单面控制 | 至约 28 nm |
| **FinFET（鳍式）** | 沟道做成立起的**鳍**，栅从**三面**包裹，改善对沟道的控制、降低漏电 | 约 22/16 nm（Intel 2012）至 5/3 nm 前后 |
| **GAA（Gate-All-Around）** | 沟道为**横向堆叠的纳米片/纳米线**，栅从**四面完全环绕**；Samsung 称 **MBCFET**，Intel 称 **RibbonFET**，TSMC 的 N2 采用纳米片 | 约 3 nm（Samsung）与 2 nm 及以下 |
| **CFET（互补 FET）** | n 型与 p 型晶体管**垂直堆叠**，进一步缩小面积 | 研究与路线图 |

表中三列：「结构」「说明」「时期」。**为什么要改结构**：沟道越短，栅对沟道的控制越弱，**短沟道效应与漏电**增加；多面包裹的栅提高**静电控制**，允许更低电压。**其他关键技术**：**EUV（极紫外）光刻**（波长 13.5 nm，用于最小线宽的层，**High-NA EUV** 更高分辨率）、多重曝光、应变硅、High-k 金属栅、自对准接触、**互连的电阻电容（RC）延迟**成为瓶颈（铜线、钌/钴、通孔）。**主要厂商**：TSMC、Samsung Foundry、Intel Foundry、GlobalFoundries、SMIC（节点能力与可用设备受限制影响）。读规格时：把节点作为**粗略代际**，更看**同代产品的频率/功耗数据**。

## Chiplet 与先进封装

**Chiplet（小芯片）**：把一个大芯片拆成**多个小裸片（die）**，在封装内用高速互连组合。动机：

| 动因 | 说明 |
| -- | -- |
| **良率与成本** | 小裸片良率高（见《[芯片设计](/0756_Hardware_Chip_Design)》泊松模型），拼多个比一个大裸片便宜 |
| **异质工艺** | 计算裸片用最先进节点，I/O 与模拟用成熟节点，**分开优化** |
| **复用与产品线** | 同一裸片组合出不同规格（核数、缓存），缩短开发周期（AMD EPYC 的 CCD + IOD，见《[Intel 与 AMD 微架构演进](/0727_Hardware_CPU_Evolution)》） |
| **突破光罩极限** | 单个光罩曝光区约 26×33 mm² 的限制（约 858 mm²），Blackwell 等用两颗最大裸片拼接 |

表中两列：「动因」「说明」。**封装技术**：

| 技术 | 类型 | 特点 |
| -- | -- | -- |
| **有机基板上的多芯片（MCM）** | 2D | 成本低，互连带宽与能效较低 |
| **硅中介层（Interposer，TSMC CoWoS）** | 2.5D | 裸片并排放在硅中介层上，**高密度布线**，用于 GPU 与 HBM 的连接，见《[HBM](/0376_Hardware_Memory_HBM)》 |
| **硅桥（Intel EMIB、TSMC CoWoS-L/LSI、InFO）** | 2.5D | 只在需要的地方嵌入小硅桥，成本低于整片中介层 |
| **Foveros（Intel）、SoIC（TSMC）、X-Cube（Samsung）** | **3D 堆叠**：裸片上下**面对面键合**，**TSV（硅通孔）**与混合键合（微米级到亚微米级凸点间距） | 极高互连密度与低功耗，如 3D V-Cache，见《[3D V-Cache](/0733_Hardware_Memory_Types)》 |
| **扇出型封装（FOWLP）** | 2D/2.5D | 手机 SoC 常用 |

表中三列：「技术」「类型」「特点」。**互连标准**：**UCIe（Universal Chiplet Interconnect Express）**——裸片间互连的开放标准，使不同厂商的 chiplet 互通；**BoW、AIB** 等。**挑战**：**散热**（3D 堆叠的热阻）、**测试**（已知良好裸片 KGD）、**供电**、**封装产能**（CoWoS 曾是 AI GPU 的产能瓶颈）、**互连延迟与带宽**（裸片间链路仍比片内慢，造成 NUMA 效应，见《[NUMA](/0158_Hardware_NUMA)》）。

## 摩尔定律与 Dennard 缩放

**摩尔定律**（1965，1975 修订）：芯片上晶体管数量**每约两年翻一番**。它是经济与工程的**趋势**，不是物理定律。**Dennard 缩放**（1974）：晶体管尺寸缩小 $k$ 倍，电压与电流也缩小 $k$ 倍，则**功率密度保持不变**，同时频率提高 $k$ 倍：

$$ P = \alpha C V^2 f, \quad \text{缩放后：}\ C' = C/k,\ V' = V/k,\ f' = kf \Rightarrow \frac{P'}{A'} = \frac{P}{A} $$

其中：$P$ 为动态功耗，$\alpha$ 为翻转率，$C$ 为负载电容，$V$ 为电压，$f$ 为频率，$A$ 为面积；缩放后单个晶体管功耗减为 $1/k^2$，面积也减为 $1/k^2$，所以功率密度不变。

| 时代 | 现象 |
| -- | -- |
| 约 1975 到 2005 | 两者同时成立：**每代更多晶体管、更高频率、功耗不变**，软件「免费」变快 |
| 约 2005 起 | **Dennard 缩放失效**：电压因**漏电与阈值电压**无法继续降低，功率密度上升，**频率停在 3 到 5 GHz**，进入**多核**时代 |
| **暗硅（dark silicon）** | 能集成的晶体管多于**同时能供电与散热**的数量，必须把部分单元关闭或降频 |
| 之后 | 晶体管密度仍在增长，但**单位晶体管成本下降放缓**，靠 **专用加速器**、**chiplet**、**3D 集成**、**架构创新**获得性能 |

表中两列：「时代」「现象」。**对软件的含义**：靠主频白吃红利的时代结束，要**并行化**（见《[CPI IPC 与 Amdahl 定律](/0731_Hardware_CPU_Perf_Model)》）、**利用 SIMD 与加速器**、**优化数据移动**（能耗主要花在搬数据，见《[存算一体](/0744_Hardware_Accelerator_Advanced)》）。**「摩尔定律已死」的争论**：密度的增长在继续但放缓，成本不再随之降，关键看**每美元性能与每瓦性能**。**相关定律**：**Koomey 定律**（每焦耳计算量增长，近年放缓）、**Wirth 定律**（软件变慢抵消硬件）。

## 供电 背面供电

芯片供电的挑战：电流巨大（现代 CPU/GPU 电流可达数百安培）、电压低（约 0.7 到 1.2 V），**电源网络上的电阻压降（IR drop）**与**瞬态电流变化引起的电压波动（di/dt 噪声）**会让电压低于所需而**降频或出错**。

| 环节 | 说明 |
| -- | -- |
| **VRM（电压调节模块）** | 主板上把 12 V（或 48 V）降到核心电压，多相并联，见《[板级供电](/0425_Hardware_Board_Power)》 |
| **封装与片内供电网络** | 封装的电源层、去耦电容、**片内电容与电压调节器**；Intel 的 **FIVR**（全集成电压调节器）曾在 CPU 内集成；**IVR/DLVR** 在近代产品中重新出现 |
| **48 V 配电** | 数据中心把更高电压送到板边，**减小电流与线损**，见《[机架与供电](/0759_Hardware_Datacenter_Infra)》 |
| **传统前端供电（front-side）** | 电源线与**信号线共用芯片正面的金属层**，竞争布线资源并产生 IR drop |
| **背面供电网络（Backside Power Delivery）** | 把**电源线移到晶圆背面**，用**纳米级 TSV** 连到晶体管；**信号线**独占正面金属层 |

表中两列：「环节」「说明」。**背面供电的好处**：释放正面的布线资源（提高**单元密度**与**利用率**）、**降低 IR drop**（更短、更粗的电源路径）、改善信号完整性；代价是工艺复杂（晶圆减薄、背面加工、晶圆键合）、**散热**（热从背面带走变难，因为背面有金属层）。产业化：**Intel PowerVia**（Intel 18A 节点）、TSMC 的 **Super Power Rail**（A16 节点）、Samsung 的相关方案（均在量产爬坡阶段，具体以厂商公布为准）。

## 相关文章

- 前沿见《[前沿：光互连 量子 神经形态](/0758_Hardware_Chip_Frontier)》；数据中心供电见《[机架与供电 PDU](/0759_Hardware_Datacenter_Infra)》。

## Reference

- [IRDS: International Roadmap for Devices and Systems](https://irds.ieee.org/)
- [UCIe Consortium](https://www.uciexpress.org/)
- Dennard et al., *Design of ion-implanted MOSFET's with very small physical dimensions*, 1974
- [WikiChip: Semiconductor process nodes](https://en.wikichip.org/)

