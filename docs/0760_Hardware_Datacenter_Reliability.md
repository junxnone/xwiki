---
Title | Hardware Datacenter Reliability
-- | --
Created @ | `2026-12-09T10:51:59Z`
Updated @| `2026-12-09T10:59:19Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/760)

---
# 数据中心可靠性：MTBF 静默错误预测维护与能效碳排

规模放大后，罕见事件变成日常：十万块盘每天都有坏的。本文讲四项：**MTBF 与故障率**怎么算与怎么读，**静默数据错误**（最难发现的一类），**预测性维护**怎样提前发现，**能效与碳排放**的度量与优化。相关监控见《[观测进阶](/0747_Hardware_Tools_Observability)》，错误报告见《[CPU 可靠性](/0728_Hardware_CPU_RAS)》。

## MTBF 与故障率

**故障率** $\lambda$（单位时间的故障概率）与 **MTBF（平均无故障时间）**：

$$ \text{MTBF} = \frac{1}{\lambda}, \qquad R(t) = e^{-\lambda t}, \qquad \text{AFR} \approx \lambda \times 8766\ \text{h} $$

其中：$R(t)$ 为运行 $t$ 小时后仍无故障的概率（指数分布假设，故障率恒定），AFR 为**年化故障率**，一年按 8766 小时计。**注意含义**：MTBF 100 万小时**不等于**一块盘用 114 年；是**大量设备群体**的统计：AFR ≈ 0.88%。

| 概念 | 说明 |
| -- | -- |
| **浴盆曲线** | 早期失效（婴儿期，缺陷）→ 稳定期（随机故障）→ 老化期（磨损）；故障率不是常数；上线前**老化测试（burn-in）**剔除早期失效，见《[机队管理与固件合规](/0759_Hardware_Datacenter_Infra)》 |
| **MTTR** | 平均修复时间；**可用性** $A = \dfrac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$ |
| **系统级可靠性** | **串联**（任一故障则失效）：$R = \prod R_i$，部件越多越差；**并联冗余**（全部失效才失效）：$R = 1 - \prod (1 - R_i)$ |
| **实测数据** | 云厂商公开的盘故障统计（如 Backblaze 每季度发布）：AFR 因型号与批次差异大，通常 1% 到 3% 量级；Google 与 Schroeder 的研究显示**温度与使用强度的影响小于预期**，而**同批次相关故障**与**已纠正错误上升**与未来故障相关 |
| **故障域** | 盘、节点、机架、PDU、机房；冗余策略按域设计，见《[分布式存储硬件选型](/0735_Hardware_Storage_Operations)》 |
| **相关故障** | 同一批次固件缺陷、同一机架供电问题、同时升级——使「独立故障」假设失效 |
| **9 的个数** | 99.9%（年停机约 8.8 小时）、99.99%（约 53 分钟）、99.999%（约 5 分钟）；每多一个 9，成本大幅增加 |

表中两列：「概念」「说明」。**设计**：在**冗余成本**与**可用性目标**间折中；**优雅降级**；**故障注入演练**。

## 静默数据错误

**静默数据错误（SDC，Silent Data Corruption）**：计算或存储**返回了错误的结果，却没有任何错误信号**。来源：

| 来源 | 说明 |
| -- | -- |
| **CPU 计算错误（mercurial cores）** | 个别核心的缺陷（制造缺陷逃逸、老化、电压与温度边缘）在特定指令序列下**输出错误结果**；Google 与 Meta 公开报告在大规模机队中**每万台数台到数十台**出现；错误可能**间歇、与数据和频率相关**，且 **ECC 无法发现**（ECC 只保护存储，不保护运算） |
| **内存与缓存** | 多比特翻转越过 ECC 的纠错能力、**RowHammer**，见《[RowHammer](/0732_Hardware_Memory_DRAM)》 |
| **存储** | 固件缺陷、**丢失写**（报告成功但没写入）、**错位写**、**位腐烂**（长期存储衰变）；磁盘与 SSD 的端到端保护（T10 PI/DIF） |
| **网络** | 链路层 CRC 之外的错误，如交换机内部故障；TCP 校验和较弱 |
| **软件与固件** | 缺陷导致的数据损坏，需要与硬件原因区分 |

表中两列：「来源」「说明」。**检测与缓解**：

1. **端到端校验和**：应用、文件系统（ZFS、Btrfs 的校验和）、对象存储对数据**写入时计算、读取时验证**，见《[校验纠错 哈希与压缩编码](/0722_Hardware_Data_Integrity)》；
2. **冗余计算与交叉检查**：关键计算在不同核或不同机器上重复并比较（昂贵，用于关键路径）；
3. **定期测试**：机队上**周期性运行内置自检**（Intel **SDC 测试**、`in-field scan`，如 Intel **In-Field Scan/Array BIST**；各云厂商自研的压力测试套件）筛出异常核心；
4. **隔离与下线**：定位到具体核或机器后，把它**排除出调度**；
5. **降低边际**：不过度超频与降压、保持温度；
6. **应用设计**：幂等与可验证的计算、对账与审计；关键数据多副本且**独立校验**；
7. **上报与追踪**：异常（如校验和不匹配）按硬件位置归因，见《[故障案例库](/0755_Hardware_Practice_Deployment)》。

## 预测性维护

**目标**：在故障发生前**提前更换**，把意外停机变成计划维护。方法：

| 数据 | 信号 |
| -- | -- |
| **盘** | SMART 的重分配扇区、待处理扇区、**NVMe 的 `percentage_used`、`media_errors`**、温度、错误日志，见《[SMART 与 nvme-cli](/0735_Hardware_Storage_Operations)》；机器学习模型用 SMART 序列预测盘故障（预警时间有限、误报需要权衡） |
| **内存** | **已纠正错误速率**与位置（同一 DIMM、同一行/列反复出现是明显的预警），见《[rasdaemon 与 MCE 日志](/0748_Hardware_Tools_Measurement)》；页离线 |
| **CPU / 平台** | MCA 事件、温度、功耗异常、降频事件 |
| **GPU** | Xid 错误、ECC（SBE/DBE）、行重映射（row remapping）耗尽、NVLink 错误、温度与功耗，见《[DCGM 与 GPU 集群监控](/0747_Hardware_Tools_Observability)》《[GPU 开发工具 调试与错误排查](/0743_Hardware_GPU_DebugTools)》 |
| **光模块与线缆** | **DOM 光功率下降**、FEC 与 CRC 错误上升，见《[光模块与线缆](/0753_Hardware_Network_Advanced)》 |
| **风扇与电源** | 转速偏离、PSU 效率与温度、电容老化 |
| **环境** | 机房温湿度、振动 |

表中两列：「数据」「信号」。**流程**：采集（Prometheus 与 BMC）→ 规则或模型（阈值、趋势、异常检测）→ 告警与**工单**（含建议动作）→ 在**窗口内**排空与更换 → **反馈闭环**（评估预测的精确率与召回率，调整阈值）。**取舍**：过早更换浪费备件与人工；过晚发生故障；**成本模型**：预防更换成本 × 预警数 vs 故障损失 × 漏报数。**注意**：预测只对**有渐变前兆**的故障有效（磨损、退化），**突发故障**（电源、芯片瞬间失效）难以预测。

## 能效与碳排放

| 指标 | 说明 |
| -- | -- |
| **性能每瓦（perf/W）** | 同样任务的能耗，AI 用 **tokens/J**、**TFLOPS/W**，见《[每 token 能耗与成本模型](/0765_Hardware_AI_Inference_Efficiency)》 |
| **PUE** | 设施效率，见《[PUE 与制冷](/0759_Hardware_Datacenter_Infra)》 |
| **服务器负载与能耗** | 空闲时功耗仍占峰值的 **30% 到 60%**（能量比例性差），所以**提高利用率**（整合负载）比单纯降低功耗更有效 |
| **碳排放** | $\text{碳排} = \text{用电量} \times \text{电网碳强度（gCO}_2\text{/kWh）}$；范围 2（用电）与范围 3（设备制造的**隐含碳**，常占生命周期排放的相当部分，延长设备使用寿命能降低摊销） |
| **碳感知调度** | 把可延迟任务调度到**电网低碳时段或地区**（时间与空间转移）；可再生能源采购（PPA） |
| **硬件手段** | 能效更高的芯片（先进制程、专用加速器）、**功率封顶与 DVFS**，见《[功耗管理](/0415_Hardware_CPU_PowerMgmt)》、降低待机功耗、液冷提高热回收、**休眠闲置节点**、右-sizing 实例 |
| **度量与报告** | 用 RAPL、PDU 实测，见《[观测与测量](/0748_Hardware_Tools_Measurement)》；采用 **GHG Protocol** 与 **SCI（软件碳强度）**规范，**SPECpower** 与 **MLPerf Power** 提供标准化能效基准，见《[基准进阶](/0751_Hardware_Perf_Benchmarks)》 |
| **生命周期与回收** | 延长服役期、翻新部件再利用（内存、SSD、GPU 的二手市场）、合规回收，**数据擦除**见《[安全擦除与数据残留](/0769_Hardware_Security_Data)》 |

表中两列：「指标」「说明」。**优化优先级**：先**提高利用率与右-sizing**，再**选高能效硬件**，再优化**设施**（PUE）与**电力来源**；用数据驱动，避免「绿色洗白」，成本模型见《[TCO 计算案例](/0761_Hardware_Datacenter_Cost)》。

## 相关文章

- 数据中心基础设施见《[数据中心基础设施](/0759_Hardware_Datacenter_Infra)》；运维流程见《[运维工程](/0754_Hardware_Practice_Operations)》。

## Reference

- Schroeder & Gibson, *Disk failures in the real world*, FAST 2007
- Dixit et al., *Silent Data Corruptions at Scale*（Meta, 2021）；Hochschild et al., *Cores that don't count*（Google, HotOS 2021）
- [Backblaze Drive Stats](https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data)
- [Green Software Foundation: SCI](https://sci.greensoftware.foundation/)

