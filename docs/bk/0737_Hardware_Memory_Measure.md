-----

| Title     | Hardware Memory Measure                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:49:05Z`                               |
| Updated @ | `2026-12-09T10:56:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/737) |

-----

# 内存测量：错误测试与带宽延迟方法

内存是否稳定、有多快，都需要**实测**：错误测试发现坏条与不稳定的时序，带宽延迟测量给出可比较的数字。本文讲 memtest
与错误注入，带宽与延迟的测量方法。参考《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》《[STREAM
带宽测试](/0407_Hardware_Perf_STREAM)》《[内存 ECC 与
RAS](/0414_Hardware_Memory_ECC)》。

## 内存错误注入与测试 memtest

**为什么要测**：新机验收、更换内存、开 XMP 超频、疑似随机崩溃（蓝屏、段错误、数据损坏）都应做内存测试。

| 工具                               | 说明                                                                                            |
| -------------------------------- | --------------------------------------------------------------------------------------------- |
| **MemTest86 / MemTest86+**       | 从启动介质运行，**不受操作系统影响**，访问几乎全部物理内存；支持 UEFI；可检测地址线、数据线与存储单元故障；MemTest86 有 PXE 与报告功能，MemTest86+ 开源 |
| **memtester**（Linux 用户态）         | 在运行系统里锁定一块内存测试，**覆盖不到内核与已占用区域**                                                               |
| `stress-ng --vm`、`stressapptest` | 压力测试，混合内存与 CPU 负载，更容易暴露**时序与电压余量**问题；Google 的 stressapptest 用于验收                              |
| **Prime95 Blend / Large FFT**    | 同时压 CPU 与内存控制器，常用于超频稳定性                                                                       |
| 内核 `memtest=` 参数                 | 启动时测试                                                                                         |
| **HCI MemTest、TestMem5**         | Windows 下的测试，配合超频使用                                                                           |

表中两列：「工具」「说明」。**常用测试模式**：Walking ones（逐位 1 移动，查地址线与数据线短路与开路）、Moving
inversions（写入图案再取反，查粘连故障）、Random pattern、Block move、**Modulo-20**、**Row
hammer
测试**（见《[RowHammer](/0732_Hardware_Memory_DRAM)》）。**判读**：**任何一个错误**都意味着**内存条、插槽、主板或内存控制器**有问题或配置越过了稳定边界；一轮全通过**不代表没有问题**，间歇性错误需要长时间（数小时到数天）与多轮；记录错误的地址可定位到哪条内存、哪个
rank。**排查步骤**：单条测试，换插槽，降频与放宽时序，关闭 XMP，升高适度电压（超频场景），检查 BIOS
与固件版本，见《[内存条训练](/0732_Hardware_Memory_DRAM)》。

**错误注入**：验证 RAS 与软件容错路径。

| 方式                                           | 说明                                                                                                                                                    |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 软件注入（Linux）                                  | `/sys/kernel/debug/apei/einj/`（APEI EINJ 接口，**需要固件支持**），可以注入内存纠正/未纠正错误，测试 MCE 与 EDAC 处理，见《[CPU 可靠性](/0728_Hardware_CPU_RAS)》；`mce-inject` 工具注入模拟的机器检查 |
| `madvise(MADV_HWPOISON)`、`MADV_SOFT_OFFLINE` | 对指定页触发硬/软离线，测试进程对内存错误的响应                                                                                                                              |
| 硬件注入                                         | 厂商工具或 BMC 提供，服务器验证                                                                                                                                    |
| 比特翻转的实验                                      | 用 RowHammer 一类的访问模式在测试平台上诱发（**仅限授权测试环境**）                                                                                                             |
| 容错应用测试                                       | 应用层用故障注入框架（Chaos 工程）模拟内存压力、OOM                                                                                                                        |

表中两列：「方式」「说明」。**用途**：确认 ECC
能纠正单比特、记录并上报；确认不可纠正错误时系统行为符合预期（不静默损坏数据）；验证监控告警链路（`rasdaemon`
→ 告警），见《[rasdaemon 与 MCE 日志](/0748_Hardware_Tools_Measurement)》。

## 内存带宽与延迟的测量方法

**两个独立指标**：**带宽**（单位时间搬运多少数据）与**延迟**（一次访问要多久）。它们受访问模式影响极大，所以测量要**精确控制访问模式**。

**带宽测量**：

| 要点     | 说明                                                                                                                                                                   |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 工具     | **STREAM**（copy、scale、add、triad 四个内核，见《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》）、Intel **MLC**（Memory Latency Checker，一次给出带宽矩阵与延迟）、`likwid-bench`、`membench`、`mbw` |
| 数据集大小  | **远大于最后一级缓存**（建议至少数倍到 4 倍 LLC，或几个 GB），否则测的是缓存                                                                                                                        |
| 线程数与绑定 | 带宽随线程数增长到饱和；用 `OMP_PROC_BIND`、`numactl` 绑定，**每个 NUMA 节点分别测**，再测跨节点                                                                                                   |
| 首触     | 并行初始化数据，使页分布在各线程所在节点，见《[内存管理进阶](/0736_Hardware_Memory_Management)》                                                                                                   |
| 非临时存储  | 写带宽与 NT store 有关，见《[内存类型](/0733_Hardware_Memory_Types)》                                                                                                              |
| 读写比例   | 全读、全写、2:1 读写混合的带宽不同（读写切换有总线开销）                                                                                                                                       |
| 理论值对照  | 通道数 × 传输率 × 8 字节，实测通常达到理论值的七到九成，见《[规格表单位外形与术语](/0720_Hardware_Spec_Reading)》                                                                                         |
| 大页与预取  | 开 THP 或 HugeTLB 减少 TLB 影响；预取器设置影响顺序带宽                                                                                                                                |

表中两列：「要点」「说明」。**延迟测量**：**指针追逐（pointer
chasing）**——构造一个**随机排列的环形链表**，每个节点存放下一个节点的地址，顺序跟随指针访问，使每次访问**依赖上一次的结果**，不能并行也无法预取，测得的才是真实延迟：

``` c
// 构造随机环：next[i] 指向一个随机的、未访问过的位置
for (size_t i = 0; i < n; i++) p = next[p];   // 计时 n 次访问，除以 n
```

| 要点             | 说明                                                                                     |
| -------------- | -------------------------------------------------------------------------------------- |
| 工作集扫描          | 从 4 KiB 增大到几 GiB，逐级得到 L1、L2、L3、DRAM 的延迟台阶，见《[测量缓存大小与延迟](/0773_Hardware_Lab_Cache)》     |
| 步长与随机          | 随机排列避免硬件预取；步长大于缓存行                                                                     |
| 大页             | 开大页可排除 TLB 缺失的影响，单独测 TLB 效应                                                            |
| NUMA           | 在不同节点间测远端延迟                                                                            |
| **加载下的延迟**     | MLC 的 loaded latency：同时跑带宽负载，看延迟随带宽利用率上升（排队效应），见《[排队论与尾延迟](/0775_Hardware_Lab_Method)》 |
| **内存级并行（MLP）** | 同时跟随多条独立链，可测出每核能同时挂起多少缺失，见《[微架构核心机制](/0724_Hardware_CPU_Microarch_Core)》的 MSHR         |
| 频率与电源          | 固定频率、关闭节能状态以保持稳定，见《[观察降频与实验](/0774_Hardware_Lab_System)》                               |

表中两列：「要点」「说明」。**结果解读**：把带宽与延迟结合起来，由 **Little 定律**可估算所需的并发度：**并发请求数 = 带宽
× 延迟 / 请求大小**，例如 100 GB/s、100 ns、64 B 缓存行，需要约 156 个在飞缺失，远超单核 MSHR
数量，所以要多核并行才能打满带宽。**常见陷阱**：编译器把空循环优化掉；数据太小落在缓存里；测量时被其他进程干扰；没有区分读与写；忽略首次访问的缺页开销，见《[微基准的常见陷阱](/0775_Hardware_Lab_Method)》。性能模型见《[Roofline
模型](/0406_Hardware_Perf_Roofline)》。

## 相关文章

  - DRAM 原理见《[DRAM 原理 内存控制器 训练与
    RowHammer](/0732_Hardware_Memory_DRAM)》；NUMA
    与页迁移见《[内存管理进阶](/0736_Hardware_Memory_Management)》。

## Reference

  - [MemTest86](https://www.memtest86.com/)；[MemTest86+](https://memtest.org/)
  - [STREAM benchmark (John D.
    McCalpin)](https://www.cs.virginia.edu/stream/)
  - [Intel Memory Latency
    Checker](https://www.intel.com/content/www/us/en/developer/articles/tool/intelr-memory-latency-checker.html)
  - [APEI EINJ - Kernel
    docs](https://docs.kernel.org/firmware-guide/acpi/apei/einj.html)
