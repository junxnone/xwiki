-----

| Title     | Hardware CPU RAS                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:47:59Z`                               |
| Updated @ | `2026-12-09T10:55:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/728) |

-----

# CPU 可靠性：MCA RAS 勘误与 PT LBR

服务器 CPU 需要在硬件出错时**检测、报告、尽可能恢复**，工程师则需要知道**CPU
本身有哪些已知缺陷**，并在出问题时**回溯程序执行轨迹**。本文讲三件事：MCA
与 RAS，CPU 勘误（Errata），Intel PT 与 LBR 的执行跟踪。内存侧的 ECC 见《[内存 ECC 与
RAS](/0414_Hardware_Memory_ECC)》，日志工具见《[rasdaemon 与 MCE
日志](/0748_Hardware_Tools_Measurement)》。

## MCA 与 RAS

**RAS** 即可靠性（Reliability）、可用性（Availability）、可维护性（Serviceability）。x86
的硬件错误报告机制是 **MCA（Machine Check Architecture）**：CPU
内部各单元（缓存、TLB、内存控制器、互连）都有**机器检查银行（MC
bank）**，出错时在银行的寄存器（`MCi_STATUS`、`MCi_ADDR`、`MCi_MISC`）里记录错误类型、地址与严重性。

| 错误分类             | 含义                   | 处理                                         |
| ---------------- | -------------------- | ------------------------------------------ |
| **已纠正错误（CE）**    | 硬件自动纠正（如 ECC 单比特错误）  | 通过 **CMCI**（已纠正机器检查中断）或轮询上报，只计数、记日志        |
| **未纠正可恢复（UCR）**  | 无法纠正，但错误**被隔离**，可能恢复 | 触发 **MCE**，内核可杀死使用该页的进程、**离线该内存页**、或让虚拟机处理 |
| **未纠正不可恢复**      | 数据已被污染并可能已传播         | 触发 MCE，内核通常直接 panic 以避免数据损坏                |
| **数据毒化（poison）** | 错误数据被标记，使用时才报错       | 延迟上报，可以只影响真正使用它的进程                         |

表中三列：「错误分类」「含义」「处理」。**Linux 的处理**：内核的 MCE 处理程序读取 MC bank；`mcelog` 或
**`rasdaemon`** 收集日志；**`EDAC`**
子系统报告内存与缓存的纠错事件；`/sys/devices/system/edac/`、`ras-mc-ctl
--summary` 可查看；**内存页离线**（soft offline / hard offline）避免反复触发；`mce=`
内核参数调整行为。**预测性维护**：同一位置的已纠正错误速率上升是硬件将失效的预警，见《[预测性维护](/0760_Hardware_Datacenter_Reliability)》。更多相关机制：**Patrol
scrub** 后台扫描纠错、**Demand scrub**、**内存镜像与备用（sparing）**、**PCIe
AER（高级错误报告）**、**Intel RAS 特性**（如 Intel Xeon 的 Memory
Poison、Machine Check Recovery）、**AMD 的 SMCA 与 RAS 特性**；Arm 对应 **RAS
Extension**。云厂商还需要处理**静默数据错误**，见《[静默数据错误](/0760_Hardware_Datacenter_Reliability)》。

## CPU 勘误 Errata

**勘误**是已发现但未修正的**芯片设计缺陷**。Intel 与 AMD 会在 **Specification
Update**（规格更新文档）里列出每个勘误的编号、现象、影响、**解决办法**（workaround）与状态（修复、不计划修复）。

| 勘误类型   | 例子                    | 通常的缓解                                      |
| ------ | --------------------- | ------------------------------------------ |
| 微码可修复  | 某指令组合下的错误结果、部分性能计数器不准 | 微码更新，见《[微码](/0434_Hardware_CPU_Microcode)》 |
| 需要软件绕开 | 某些指令序列、特定配置下          | 内核或编译器规避（如 GCC 与内核里的 workaround）           |
| 需要固件处理 | 电源状态与时序相关             | BIOS 更新                                    |
| 无法修复   | 硬件缺陷                  | 禁用相关功能（如事务内存 TSX 在若干产品上被禁用）、换新硬件           |

表中三列：「勘误类型」「例子」「通常的缓解」。工程师要做的：

1.  **发现疑似硬件问题时**，先查对应 CPU 的 **Specification Update**，搜索症状关键词；
2.  确认微码、BIOS 与内核版本（`/proc/cpuinfo` 的 `microcode`，`dmesg | grep -i
    microcode`）；
3.  查看内核对该 CPU 的 **workaround**（`arch/x86/kernel/cpu/` 里的
    `bugs.c`，`/sys/devices/system/cpu/vulnerabilities/`）；
4.  把现象最小化，**对比其他型号**，必要时向厂商提交；
5.  性能计数器的勘误尤其重要：某些事件在特定微架构上**计数不准**，分析时要核对，见《[PMU](/0243_Hardware_PMUs)》。

## Intel PT 与 LBR

**LBR（Last Branch Record）**：CPU
在**寄存器环**中记录最近若干次分支（源地址、目标地址、是否预测错误、周期信息）。深度有限（数十条），**开销极低**；常用于采样时得到调用链（`perf
record --call-graph lbr`）、精确定位分支预测错误、构建分支热点画像与 **AutoFDO / PGO**
的反馈数据。Arm 对应 **BRBE**。

**Intel PT（Processor
Trace）**：硬件把**完整的控制流**压缩编码输出到内存缓冲区：只记录**条件分支的跳转与否（TNT
包）、间接跳转与返回的目标（TIP 包）、时间戳（TSC/MTC/CYC）**等少量信息，离线结合程序二进制**重建**精确的指令执行序列。

| 对比   | LBR         | Intel PT                           |
| ---- | ----------- | ---------------------------------- |
| 记录内容 | 最近 N 次分支    | **全程**控制流                          |
| 数据量  | 极小          | 大（数百 MB/s 量级的原始数据，需过滤与采样）          |
| 开销   | 很低          | 程序约几个百分点到几十个百分点（取决于配置与带宽）；缓冲区写满会丢包 |
| 典型用途 | 采样、调用图、分支分析 | **事后重放**、精确的延迟分析、崩溃复盘、安全审计         |

表中三列：「对比」「LBR」「Intel PT」。使用方法：`perf record -e intel_pt//u ./app`，`perf
script --itrace=i100us` 解码，可用 `perf report`、`perf script` 的 `--itrace`
选项控制粒度；需要内核支持与具备 PT 的
CPU（`/sys/bus/event_source/devices/intel_pt`）；过滤用 **IP
filter**、**CR3 filter** 限制到目标进程与地址范围。**限制**：需要精确的**二进制与 JIT
代码镜像**才能解码（JIT 需要额外信息）；虚拟机里是否可用取决于 hypervisor；Arm 对应
**ETM/CoreSight**，RISC-V 有 Trace Encoder 规范。相关调试能力见《[硬件调试 JTAG 与
DCI](/0729_Hardware_CPU_Debug)》。

## 相关文章

  - 性能事件基础见《[PMU](/0243_Hardware_PMUs)》《[perf
    实战](/0410_Hardware_PMUs_Perf)》。

## Reference

  - *Intel 64 and IA-32 Architectures SDM*, Vol. 3, Chapter 15
    (Machine-Check Architecture) 与 Intel PT 章节
  - [Linux kernel: RAS](https://docs.kernel.org/admin-guide/ras.html)
  - [perf Intel PT - perf
    wiki](https://perf.wiki.kernel.org/index.php/Perf_tools_support_for_Intel_Processor_Trace)
  - Intel Processor Specification Updates
