---
Title | Hardware Datacenter Infra
-- | --
Created @ | `2026-12-09T10:51:52Z`
Updated @| `2026-12-09T10:59:13Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/759)

---
# 数据中心基础设施：机架供电 PUE 制冷与服务器形态

硬件最终落在机房里：**机架与供电**决定每柜能放多少算力，**制冷**决定能效，**服务器形态**决定密度与维护，**机队管理**决定上万台机器能否保持一致。本文讲这四项。单机层面见《[板级供电](/0425_Hardware_Board_Power)》《[板级散热](/0426_Hardware_Board_Thermal)》《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》。

## 机架与供电 PDU

| 概念 | 说明 |
| -- | -- |
| **机架（rack）** | 19 英寸标准，高度以 **U**（1U = 44.45 mm）计，常见 42U；**OCP Open Rack** 用 21 英寸宽、集中式母线供电 |
| **供电链路** | 市电 → 变压器 → **UPS**（不间断电源，含电池或飞轮）→ 配电柜 → **PDU（机架配电单元）** → 服务器 PSU；备用**柴油发电机** |
| **A/B 双路供电** | 服务器的双 PSU 分别接两路独立电源，任一路故障不中断，见《[电源机箱风道与时钟复位](/0719_Hardware_Board_PowerClock)》 |
| **PDU 类型** | 基础型、**监测型**（测总电流）、**智能型**（逐插座监测与远程开关）；单相 230 V 与**三相 400/415 V**（高功率机架用三相，**三相平衡**要关注） |
| **功率密度** | 传统机架约 5 到 10 kW；AI 机架 **30 到 130 kW 以上**（如 NVL72 级别），超出风冷能力，见《[PUE 与制冷](/0759_Hardware_Datacenter_Infra)》下一节 |
| **48 V / 母线供电** | 减小电流与损耗，OCP 与 AI 机架采用；**800 V 直流**是新方向 |
| **电流与断路器** | 机架总电流不超过断路器额定值的 **80%**（持续负载）；**启动浪涌（inrush）**错开上电 |
| **功率封顶（power capping）** | BMC 或机架管理限制服务器功耗，避免跳闸，见《[BMC 与带外管理](/0445_Hardware_Management_BMC)》 |

表中两列：「概念」「说明」。**容量规划**：机架的**可用功率**常比**空间**更早成为限制（"空间未满，功率已满"），见《[容量规划与性能预算](/0754_Hardware_Practice_Operations)》。

## PUE 与制冷 风冷与液冷

**PUE（Power Usage Effectiveness）**：

$$ \text{PUE} = \frac{\text{数据中心总能耗}}{\text{IT 设备能耗}} $$

其中：分子含 IT 设备、制冷、供配电损耗、照明等，分母只含服务器、存储、网络设备。PUE 越接近 1 越好（理想值 1.0）。老机房常 1.5 到 2.0；大型先进数据中心可到 1.1 到 1.2。**其他指标**：**WUE**（水使用效率）、**CUE**（碳使用效率）、**ERE**（含热回收）。

| 制冷方式 | 说明 |
| -- | -- |
| **风冷（空调 CRAC/CRAH、冷热通道隔离）** | 冷通道送冷风、热通道回风；**盲板封堵空位、封闭冷通道/热通道**避免回流，见《[机箱风道](/0719_Hardware_Board_PowerClock)》；极限约每机架几十 kW |
| **自然冷却（free cooling）** | 利用室外冷空气或水侧换热（冷却塔、干冷器），降低压缩机运行时间；与气候相关 |
| **后门热交换器（RDHx）** | 机架后门装冷水盘管，吸收热风中的热 |
| **冷板式液冷（direct-to-chip）** | 冷板贴在 CPU、GPU、内存上，**冷却液**带走大部分热量，剩余风冷；**AI 机架主流** |
| **浸没式液冷** | 服务器浸在**不导电的介质**（碳氢化合物或氟化液）中，**单相或两相**；最高密度，运维与兼容性要求高 |
| **热回收** | 把排出的热水用于供暖 |

表中两列：「制冷方式」「说明」。**液冷要点**：**冷却液分配单元（CDU）**、**一次侧与二次侧回路**、供水温度（可以更高，提高自然冷却占比）、**防漏与快接头**、冷却液兼容性与水质、**监测漏液**；对服务器设计要求**冷板与服务器的接口**（OCP 的标准化）。**温度与可靠性**：进风温度上限参照 **ASHRAE** 推荐范围（A1 到 A4 等级），提高设定温度可降低能耗，但服务器风扇功耗上升，存在最优点。能耗与热量关系：几乎所有电能最终变热，**1 kW 的 IT 负载需要散走 1 kW 的热**，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》。

## 服务器形态 1U 2U OAM

| 形态 | 说明 |
| -- | -- |
| **1U** | 薄，高密度；风扇小而转速高、噪声大；扩展卡与硬盘位少；适合计算与 Web |
| **2U** | 更多硬盘位、PCIe 扩展卡，风扇大效率高；通用与存储型 |
| **4U 及以上** | GPU 服务器、高密度存储（60 到 90 盘位） |
| **刀片（blade）** | 多台刀片共享机箱的供电、散热与网络，密度高但锁定供应商 |
| **高密度多节点（2U4N 等）** | 一个 2U 机箱内 4 个独立节点，共享电源与风扇 |
| **OCP 服务器** | 开放计算项目，**无外壳**、集中供电、工具免维护（tool-less），Open Rack 与 21 英寸 |
| **OAM / SXM 加速器服务器** | 8 个加速器的基板（见《[参考服务器 HGX DGX 形态](/0746_Hardware_GPU_LLM_Platform)》），4U 到 10U，**液冷**或强风冷 |
| **边缘与短深度服务器** | 电信机房，深度较浅 |
| **维护特性** | 热插拔盘位、冗余 PSU 与风扇、前部或顶部维护、线缆管理臂 |

表中两列：「形态」「说明」。**选型取舍**：密度、散热、扩展性、维护便利性、噪声（办公环境）、成本；**GPU 服务器的 PCIe 通道、供电与散热预算**必须逐项核算，见《[系统配置清单](/0451_Hardware_Practice_Config)》。

## 机队管理与固件合规

上万台服务器的运维靠**自动化与一致性**：

| 能力 | 说明 |
| -- | -- |
| **资产与配置管理（CMDB）** | 序列号、型号、位置（机架与 U 位）、固件版本、BIOS 设置、DIMM 与盘、网卡，机器的**期望状态** |
| **带外管理** | BMC（IPMI、**Redfish**、OpenBMC），统一远程开关机、日志、传感器，见《[BMC 与带外管理](/0445_Hardware_Management_BMC)》 |
| **配置漂移检测** | 周期性对比实际与期望（BIOS 设置、固件版本、微码），见《[系统配置清单](/0451_Hardware_Practice_Config)》 |
| **固件合规** | 基线版本、安全公告响应时间（SLA）、分批滚动升级与回滚，见《[固件升级与回滚流程](/0754_Hardware_Practice_Operations)》 |
| **自动化装机** | PXE/iPXE、Ironic、MAAS、Tinkerbell；镜像与配置 as code |
| **健康检查与老化** | 上线前压测（CPU、内存、盘、网卡、GPU，如 `stress-ng`、`dcgmi diag`），早期失效筛选，见《[内存测量](/0737_Hardware_Memory_Measure)》 |
| **故障处理流程** | 检测 → 隔离（摘流量）→ 诊断 → 维修/更换 → 验证 → 回归，见《[故障案例库](/0755_Hardware_Practice_Deployment)》 |
| **遥测与告警** | 见《[观测进阶](/0747_Hardware_Tools_Observability)》《[观测与测量](/0748_Hardware_Tools_Measurement)》 |
| **供应链与安全** | 固件签名验证、SBOM、已知漏洞跟踪，见《[硬件信任根](/0768_Hardware_Security_Trust)》 |

表中两列：「能力」「说明」。核心原则：**把每台机器当作可重建的「牲畜」而非独特的「宠物」**，用声明式配置与自动化保证一致。

## 相关文章

- 可靠性与成本见《[数据中心可靠性](/0760_Hardware_Datacenter_Reliability)》《[数据中心成本](/0761_Hardware_Datacenter_Cost)》。

## Reference

- [Open Compute Project](https://www.opencompute.org/)
- [ASHRAE TC 9.9 Thermal Guidelines](https://www.ashrae.org/technical-resources/bookstore/datacom-series)
- [The Green Grid: PUE](https://www.thegreengrid.org/)
- [DMTF Redfish](https://www.dmtf.org/standards/redfish)

