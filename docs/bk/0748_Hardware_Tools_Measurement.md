-----

| Title     | Hardware Tools Measurement                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:50:33Z`                               |
| Updated @ | `2026-12-09T10:58:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/748) |

-----

# 观测与测量：rasdaemon 功率计 Windows 工具与温度

本文讲四类实用的测量手段：Linux 的**硬件错误日志**（rasdaemon、MCE），**整机功率**的测量，**Windows**
的性能工具，**温度**测量（传感器与红外热成像）。指标采集的集中化见《[观测进阶 pcm eBPF DCGM 与
Prometheus](/0747_Hardware_Tools_Observability)》。

## rasdaemon 与 MCE 日志

**rasdaemon** 是 Linux 的 RAS 守护进程，收集内核的硬件错误事件（通过 ftrace 的 `ras` 子系统），存入
SQLite 数据库，取代旧的 `mcelog`。

| 事件类别                              | 来源                                                           |
| --------------------------------- | ------------------------------------------------------------ |
| **MCE**                           | CPU 机器检查异常，见《[CPU 可靠性](/0728_Hardware_CPU_RAS)》              |
| **EDAC / `mc_event`**             | 内存控制器报告的纠正与未纠正错误，含 **DIMM 位置标签**（socket、通道、插槽、rank、bank、行、列） |
| **AER**                           | PCIe 高级错误报告，见《[PCIe 基础](/0342_Hardware_PCIe)》                |
| `extlog`、`non_standard_event`     | 固件上报的事件（APEI/GHES）                                           |
| `aer_event`、`arm_event`、`devlink` | 其他                                                           |

表中两列：「事件类别」「来源」。**常用命令**：`ras-mc-ctl
--status`、`--summary`（汇总）、`--errors`（错误列表）、`--layout`（内存拓扑，**把错误对应到具体
DIMM 槽**）、`--mainlog`；`journalctl -u rasdaemon`；`dmesg | grep -iE
'mce|edac|hardware error'`。**判读**：**纠正错误（CE）本身无害，但速率上升是预警**（同一 DIMM 持续出现
CE → 计划更换），未纠正错误（UE）要立即处理；确认 DIMM 位置标签正确（`--layout` 与 BMC/SEL 对照）；与 BMC
的系统事件日志（SEL）一起看，见《[BMC
与带外管理](/0445_Hardware_Management_BMC)》。把错误计数导入监控并设告警，见《[Prometheus
采集硬件指标](/0747_Hardware_Tools_Observability)》，并遵循《[预测性维护](/0760_Hardware_Datacenter_Reliability)》的流程。

## 整机功率计与测量方法

软件读取的功耗（RAPL、`nvidia-smi`）是**估算或部分域**，不含主板、风扇、PSU 损耗；要得到**墙上功耗**，需要外部测量。

| 手段                                                     | 位置       | 精度与特点                                                          |
| ------------------------------------------------------ | -------- | -------------------------------------------------------------- |
| **RAPL**（`perf stat -e power/energy-pkg/`、`turbostat`） | CPU 内部   | 封装、核心、DRAM 域，**不含**其他部件，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》 |
| `nvidia-smi` / `rocm-smi`                              | GPU 卡    | 板卡功耗（读自板上传感器），延迟与精度有限                                          |
| **PSU 的 PMBus / BMC 读数**                               | 电源内部     | 输入输出功率，服务器常用（`ipmitool sdr`、Redfish），精度一般（约 ±2% 到 5%）          |
| **智能 PDU（机架配电单元）**                                     | 机架       | 每个插座的功率与电量，见《[机架与供电 PDU](/0759_Hardware_Datacenter_Infra)》     |
| **插座式功率计**（电能表）                                        | 墙与设备之间   | 简单，采样率低（约 1 次/秒），适合稳态与整机能耗                                     |
| **高精度功率分析仪**（Yokogawa、Keysight、Zimmer）                 | 墙侧       | 准确，可测功率因数、谐波，采样快                                               |
| **直流端测量**（电流探头、分流电阻、DAQ、PCIe 插槽的 riser 测量卡）            | 12 V 与各路 | **分部件**（CPU、GPU、SSD）功耗，需要硬件改动                                  |
| 数据中心电表与 BMS                                            | 机房       | 汇总与 PUE 计算                                                     |

表中三列：「手段」「位置」「精度与特点」。**方法学**：

1.  **稳态测量**：负载运行足够久（散热稳定），平均 30 秒以上；
2.  **对齐时间戳**：功率与性能指标同时间采样，计算**每次推理或每 token 的能耗**（焦耳 = 功率 × 时间），见《[每
    token 能耗与成本模型](/0765_Hardware_AI_Inference_Efficiency)》；
3.  **扣除基线**：测空闲功耗并报告 **增量**；
4.  **控制变量**：固定频率或记录频率，关闭节能差异，室温一致；
5.  **PSU 效率**：墙上功率 = 直流负载 /
    效率，效率随负载变化（见《[电源机箱风道与时钟复位](/0719_Hardware_Board_PowerClock)》）；
6.  **瞬态**：GPU 与 CPU
    有毫秒级尖峰，普通功率计看不到，供电与保护设计要考虑，见《[板级供电](/0425_Hardware_Board_Power)》；
7.  **报告**：给出测量设备、采样率、不确定度；对照标准基准的功耗方法（SPECpower、MLPerf Power），见《[标准基准套件
    HPL SPEC MLPerf](/0448_Hardware_Perf_Suites)》。

## Windows 工具 perfmon WPA ETW

| 工具                                                                                  | 作用                                                                                                                                                                                                                                       |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **任务管理器 / 资源监视器**                                                                   | 快速查看 CPU、内存、磁盘、网络、GPU 使用                                                                                                                                                                                                                 |
| **性能监视器（perfmon）**                                                                  | **性能计数器**：`\Processor(_Total)\% Processor Time`、`\Memory\Available MBytes`、`\PhysicalDisk(*)\Avg. Disk sec/Read`、`\Processor Information(*)\% Processor Performance`（频率）、`\Hyper-V Hypervisor Logical Processor(*)\*`；可定时记录为数据收集器集（.blg） |
| **ETW（Event Tracing for Windows）**                                                  | 内核与应用的**事件追踪**基础设施（采样、上下文切换、磁盘 I/O、页错误等）                                                                                                                                                                                                 |
| **WPR / WPA（Windows Performance Recorder / Analyzer）**（Windows Performance Toolkit） | 用 WPR 录制 ETW，WPA 图形化分析：**CPU 采样与调用栈、上下文切换（谁等谁）、磁盘与文件 I/O、内存、GPU**；是定位 Windows 性能与卡顿的核心工具                                                                                                                                                 |
| **`xperf`、`tracelog`、`logman`**                                                     | 命令行录制                                                                                                                                                                                                                                    |
| **PerfView**                                                                        | .NET 与 ETW 分析                                                                                                                                                                                                                            |
| **Process Explorer / Process Monitor（Sysinternals）**                                | 进程详情、文件与注册表活动                                                                                                                                                                                                                            |
| **GPUView、PIX、Nsight、RenderDoc**                                                    | GPU 与图形分析                                                                                                                                                                                                                                |
| **事件查看器**                                                                           | 系统与硬件事件，含 **WHEA**（Windows Hardware Error Architecture）错误，见《[设备驱动与 WHEA](/0772_Hardware_OS_Driver)》                                                                                                                                      |
| **`powercfg /energy`、`powercfg /batteryreport`、`/sleepstudy`**                      | 电源效率、电池与睡眠诊断，见《[Windows 电源计划与调度](/0772_Hardware_OS_Driver)》                                                                                                                                                                              |
| **HWiNFO、CPU-Z**                                                                    | 硬件信息与传感器，见《[CPU-Z 与 HWiNFO](/0402_Hardware_Info_CPUZ)》                                                                                                                                                                                   |
| Intel 与 AMD 工具                                                                      | VTune、PTAT（见《[PTAT](/0328_Hardware_PTAT)》）、AMD uProf                                                                                                                                                                                     |

表中两列：「工具」「作用」。**WPA 典型分析**：卡顿时 **CPU Usage (Sampled)** 找热点函数，**CPU Usage
(Precise)** 的 **Waits** 看线程等待原因（谁释放了它），**Disk Usage** 看 I/O
延迟，**DPC/ISR** 看驱动中断处理耗时（高 DPC 导致音频爆音与卡顿，用 **LatencyMon** 快速诊断）。

## 温度 红外与热成像

| 方法                          | 说明                                                                                                                                                                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **片上传感器**                   | CPU 的 **DTS（数字热传感器）**，读数通常是\*\*距过热阈值的差值（TjMax − 读数）\*\*或绝对温度，Linux 的 `/sys/class/thermal`、`sensors`（lm-sensors）、`coretemp`；GPU 的 `nvidia-smi`，显存与热点（hotspot）温度；SSD 的 SMART 温度，见《[SMART 与 nvme-cli 健康监测](/0735_Hardware_Storage_Operations)》 |
| **主板传感器**（Super I/O、EC、BMC） | 进风、出风、VRM、芯片组温度，`ipmitool sdr type Temperature`                                                                                                                                                                                             |
| **热电偶**（K 型）与 **NTC 热敏电阻**  | 贴在被测点，配合数据采集器；精度好，适合**稳态绝对温度**与定点监测                                                                                                                                                                                                         |
| **红外测温枪**                   | 单点非接触，**依赖发射率**（金属反光表面读数偏低），精度有限                                                                                                                                                                                                            |
| **红外热像仪**                   | 二维温度分布，**发现热点、风道问题、元件异常发热**；注意发射率设置（可贴黑胶带或喷哑光涂层）、距离与视场、只看表面温度                                                                                                                                                                               |
| **热仿真**                     | 设计阶段的 CFD                                                                                                                                                                                                                                   |

表中两列：「方法」「说明」。**使用建议**：温度读数要结合**环境温度、风扇转速、功耗**一起看；比较不同方案时保持环境与负载一致；**降频的判据**是读数接近
`TjMax`（CPU）或 GPU 的热降频阈值，见《[功耗管理](/0415_Hardware_CPU_PowerMgmt)》与《[GPU
功耗 DVFS
与降频原因](/0746_Hardware_GPU_LLM_Platform)》；**风道排查**：热像仪看哪个部件异常热，对照风向；服务器机房关注\*\*进风与出风温差（ΔT）\*\*与冷热通道隔离，见《[PUE
与制冷](/0759_Hardware_Datacenter_Infra)》，实战见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》。

## 相关文章

  - 硬件信息工具见《[硬件信息](/0400_Hardware_Info)》；性能计数器见《[PMU](/0243_Hardware_PMUs)》。

## Reference

  - [rasdaemon](https://github.com/mchehab/rasdaemon)
  - [Windows Performance
    Toolkit](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/)
  - [lm-sensors](https://github.com/lm-sensors/lm-sensors)
  - [SPECpower\_ssj 2008](https://www.spec.org/power_ssj2008/)
