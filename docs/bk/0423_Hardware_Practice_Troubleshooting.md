-----

| Title     | Hardware Practice Troubleshooting                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:32:41Z`                               |
| Updated @ | `2026-11-29T13:32:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/423) |

-----

# 性能问题排查清单

"程序比预期慢"是最常见也最难回答的问题，因为原因可能在**代码、编译、硬件配置、系统设置、散热供电**中的任何一层。本文把前面章节散落的"常见问题表"汇成一份**按症状走的排查清单**：先用几条命令快速判断大方向，再按对应分支深入。它不能代替具体分析，但能**避免在错误的方向上浪费时间**。整体流程见《[性能分析与基准](/0405_Hardware_Perf)》，工具见《[perf
使用实战](/0410_Hardware_PMUs_Perf)》。

## 总流程：先看哪里

``` mermaid
flowchart TB
    S["症状：程序比预期慢 / 不稳定"] --> A{"1 配置对吗？<br/>型号、核数、内存通道、PCIe 链路、BIOS 设置"}
    A -->|"不对"| A1["修正配置：开 XMP、插满通道、检查链路降速"]
    A -->|"对"| B{"2 资源在忙吗？<br/>USE：利用率 · 饱和 · 错误"}
    B -->|"CPU 满"| C["CPU 受限分支"]
    B -->|"CPU 不满但慢"| D{"在等什么？"}
    D -->|"内存带宽 / 延迟"| E["内存受限分支"]
    D -->|"磁盘 / 网络"| F["I/O 受限分支"]
    D -->|"锁 / 同步 / 调度"| G["并发与调度分支"]
    D -->|"GPU"| H["GPU 受限分支"]
    B -->|"忽快忽慢"| J["抖动分支：频率 · 温度 · 邻居 · 中断"]
    B -->|"有错误计数"| K["硬件故障分支：ECC · SMART · PCIe 错误"]
```

图中：

  - **第 1 步先核对配置**：很多"性能问题"其实是内存只插了一条、PCIe 降速、XMP 没开、BIOS
    设置不对，见《[硬件信息](/0400_Hardware_Info)》。
  - **第 2 步用 USE 方法**（Utilization 利用率、Saturation 饱和度、Errors
    错误）扫一遍所有资源，**找出真正忙的那个**。
  - 然后按症状进入对应的分支，每个分支下面有具体的命令和对应章节。

## 第一步：快速检查表（5 分钟）

``` bash
lscpu | grep -E "Model name|Socket|Core|Thread|MHz|NUMA"           # CPU 配置
sudo dmidecode -t memory | grep -E "Size|Speed|Configured"          # 内存条与实际频率
sudo lspci -vv | grep -E "LnkCap:|LnkSta:" | head -20               # PCIe 链路是否降速降宽
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor           # 调频策略
uptime; vmstat 1 5; iostat -x 1 3; sar -n DEV 1 3                   # 全局：负载、CPU、内存、磁盘、网络
sudo dmesg | grep -i -E "error|fail|mce|thermal|throttl|edac"       # 硬件与热相关消息
```

| 检查项     | 看什么                                           | 常见问题                                                            |
| ------- | --------------------------------------------- | --------------------------------------------------------------- |
| CPU 配置  | 型号、核数、线程数、NUMA 节点数                            | 超线程被关；核数少于预期，见《[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)》      |
| 内存配置    | 容量、**频率（Configured Speed）**、通道数               | 只插一条（单通道）、XMP / EXPO 未开，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》 |
| PCIe 链路 | `LnkSta` 与 `LnkCap` 是否一致                      | `downgraded`：GPU / NVMe 降速降宽，见《[PCIe 基础](/0342_Hardware_PCIe)》  |
| 调频策略    | governor 是 `performance` 还是 `powersave`       | 省电模式导致频率爬升慢，见《[电源管理](/0415_Hardware_CPU_PowerMgmt)》             |
| 全局负载    | `uptime` 负载、`vmstat` 的 `r`、`b`、`wa`、`si`/`so` | 运行队列长、等待 I/O、有 swap                                             |
| 硬件错误    | `dmesg` 里的 MCE、EDAC、thermal                   | ECC 错误、过热降频，见《[ECC 与 RAS](/0414_Hardware_Memory_ECC)》           |

表中三列：「检查项」是内容，「看什么」是关注点，「常见问题」是典型发现。

## USE 方法：逐个资源扫一遍

对每种资源问三个问题：**利用率多高？有没有排队（饱和）？有没有错误？**

| 资源              | 利用率                                                                 | 饱和度                                                              | 错误                           |
| --------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------- |
| **CPU**         | `mpstat -P ALL 1`（`%usr`+`%sys`），`top`                              | `vmstat` 的 `r` 超过核数；`perf sched` 延迟                              | MCE / `dmesg`                |
| **内存**          | `free -h`、`vmstat`                                                  | **swap 使用（`si`/`so` 非零）**、`dmesg` 里的 OOM；`/proc/pressure/memory` | EDAC `ce_count` / `ue_count` |
| **存储**          | `iostat -x` 的 `%util`、吞吐                                            | **`aqu-sz`、`await` 升高**；`/proc/pressure/io`                      | `smartctl`、`dmesg` I/O 错误    |
| **网络**          | `sar -n DEV`、`ip -s link`                                           | 丢包、`ss -s` 重传、队列溢出                                               | `ethtool -S` 的错误计数           |
| **GPU**         | `nvidia-smi` 的利用率与显存，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》 | 显存满、时钟降低                                                         | ECC、Xid 错误（`dmesg`）          |
| **PCIe 链路**     | `lspci -vv`                                                         | 链路降速                                                             | AER 错误（`dmesg`）              |
| **互联 / 网络（多机）** | `ibstat`、`nccl-tests`                                               | 拥塞                                                               | 链路错误计数                       |

表中四列：「资源」是对象，「利用率」「饱和度」「错误」是分别要查的三类信号。**饱和和错误常常比利用率更能说明问题**：CPU 利用率 70%
不一定有问题，但运行队列持续超过核数就有排队。

## 分支 A：CPU 受限（核心满载）

CPU 满载只是现象，要进一步弄清**核心在做有用功还是在空转等待**：

| 步骤     | 命令                                       | 观察                             | 下一步                                      |
| ------ | ---------------------------------------- | ------------------------------ | ---------------------------------------- |
| 看 IPC  | `perf stat -e cycles,instructions ./app` | IPC \< 1 说明在等待；IPC \> 2 说明算得很满 | 见下表                                      |
| 找热点    | `perf record -g` → `perf report` / 火焰图   | 占比最高的函数                        | 针对热点优化                                   |
| TMA 分类 | `perf stat -M TopdownL1`                 | 前端 / 后端 / 分支 / 正常退休            | 见《[前端与后端](/0361_Hardware_CPU_FrontBack)》 |
| 看频率    | `turbostat`                              | 实际频率是否低于预期                     | 功耗墙 / 降频，见下文分支 F                         |

| IPC 与 TMA 表现     | 含义           | 优先做                                                                                                         |
| ---------------- | ------------ | ----------------------------------------------------------------------------------------------------------- |
| IPC 高、Retiring 高 | 已经在高效执行      | 减少指令数：算法、**向量化**、低精度，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》 |
| 后端受限·内存          | 在等数据         | 转到**分支 B**                                                                                                  |
| 后端受限·核心          | 执行单元不够 / 依赖链 | 增加独立依赖链、换用更宽指令，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》《[执行端口](/0362_Hardware_CPU_Ports)》              |
| 错误推测高            | 分支预测失败多      | 排序 / 无分支写法，见《[分支预测](/0219_Hardware_CPU_BP)》                                                                 |
| 前端受限             | 取指译码不足       | 缩小代码体积、PGO、`-O2` 与内联的权衡                                                                                     |

表中三列：「IPC 与 TMA 表现」是观察，「含义」是解释，「优先做」是动作。

## 分支 B：内存受限

| 现象                 | 检查                                          | 原因与做法                                                                                                                              |
| ------------------ | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| LLC 缺失高、IPC 低      | `perf stat -e LLC-load-misses,cache-misses` | 工作集超出缓存 → **分块（tiling）**、改善局部性，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》《[Cache Line](/0369_Hardware_CPU_Cache_Line)》 |
| 带宽打满               | STREAM 测上限，PCM / `perf` 测实际带宽               | **算术强度低**，用 Roofline 判断；减少数据量、低精度、算子融合，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》   |
| 多线程扩展差，`lock` 指令热点 | `perf c2c`                                  | **伪共享 / 真共享**，见《[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)》《[原子操作与锁](/0409_Hardware_CPU_Atomics)》                            |
| 多路服务器上变慢           | `numastat`、`numactl -H`                     | **NUMA 远端访问**，见《[NUMA](/0158_Hardware_NUMA)》                                                                                       |
| TLB 缺失高            | `perf stat -e dTLB-load-misses`             | 使用**大页**，见《[大页](/0375_Hardware_Memory_HugePage)》《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》                                 |
| 随机访问慢              | 指针追逐、小对象                                    | **延迟受限**，提高内存级并行、改数据结构，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》                                                               |
| 内存频率低 / 单通道        | `dmidecode`、CPU-Z                           | 开 XMP、插满通道，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》                                                                                 |
| 出现 swap            | `vmstat` 的 `si`/`so`                        | 内存不足，增加内存或降低占用；`swappiness`                                                                                                        |

表中三列：「现象」是症状，「检查」是命令，「原因与做法」是处理。

## 分支 C：I/O 受限

| 现象                              | 检查                             | 原因与做法                                                                                                         |
| ------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `iostat` 的 `await` 高、`aqu-sz` 大 | `iostat -x 1`                  | 设备饱和或队列过深；换更快的设备、分散负载                                                                                         |
| 单线程顺序读写慢                        | `fio` 测上限                      | 队列深度 1；用 `io_uring` / 多线程提高并发，见《[I/O 栈](/0419_Hardware_Storage_IOStack)》《[NVMe](/0378_Hardware_Storage_NVMe)》 |
| `fsync` 延迟大                     | `strace -T`、`perf trace`       | 设备写延迟高；批量提交；企业级盘，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》                                                |
| NVMe 速度低于标称                     | `lspci -vv` 的 `LnkSta`         | PCIe 降速、通过 PCH 受 DMI 限制，见《[主板 芯片组与总线](/0341_Hardware_Board_Chipset)》                                          |
| SSD 越用越慢                        | `smartctl -a`、`nvme smart-log` | 寿命、写放大、SLC 缓存用尽，见《[SSD 内部：FTL 与垃圾回收](/0436_Hardware_Storage_FTL)》                                             |
| 网络吞吐低 / 延迟高                     | `iperf3`、`ethtool`、`ss -ti`    | 链路协商速率、MTU、丢包、中断集中，见《[网卡与网络](/0442_Hardware_Network_NIC)》                                                     |
| RAID 重建期间慢                      | `cat /proc/mdstat`             | 重建占用带宽，见《[RAID](/0379_Hardware_Storage_RAID)》                                                                 |

表中三列：「现象」「检查」「原因与做法」。

## 分支 D：并发与调度

| 现象               | 检查                                                | 原因与做法                                                                                                        |
| ---------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 线程数增加，性能反降       | `perf stat` 看 IPC、`perf lock`、`perf c2c`          | 锁争用 / 原子争用 / 伪共享；分片、减少共享，见《[原子操作与锁](/0409_Hardware_CPU_Atomics)》《[内存模型与内存序](/0408_Hardware_CPU_MemoryModel)》 |
| CPU 不满，但吞吐上不去    | `perf sched latency`、`pidstat -w`                 | **等待锁 / I/O / 调度**；off-CPU 分析                                                                                |
| 容器 / VM 里慢       | `top` 的 `st`（steal）、cgroup `cpu.stat` 的 throttled | 宿主机超分、cgroup 限额被限流，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》                                           |
| Hybrid CPU 上结果不稳 | `lscpu -e` 看 P / E 核                              | 线程被调度到 E-Core；绑核，见《[Thread Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》                              |
| 线程数设置不合理         | `nproc` vs 物理核数                                   | 超线程与超订，见《[超线程](/0295_Hardware_CPU_HT)》《[多核与多路](/0363_Hardware_CPU_MultiCore)》                                |

表中三列：「现象」「检查」「原因与做法」。

## 分支 E：GPU 受限

| 现象               | 检查                                   | 原因与做法                                                                                    |
| ---------------- | ------------------------------------ | ---------------------------------------------------------------------------------------- |
| GPU 利用率低         | `nvidia-smi dmon`、Nsight Systems 时间线 | CPU 喂不饱 GPU：数据加载慢、启动开销、同步；多流重叠，见《[GPU 优化实战](/0413_Hardware_GPU_Optimize)》                |
| GPU 利用率高但吞吐低     | Nsight Compute：SM 与 DRAM 吞吐          | 访存不合并 / 带宽受限；见《[显存与带宽](/0391_Hardware_GPU_Memory)》《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》 |
| 没有用上 Tensor Core | 内核名、Tensor Pipe 利用率                  | 数据类型、维度对齐，见《[Tensor Core 与矩阵单元](/0420_Hardware_GPU_NVIDIA_TensorCore)》                   |
| 显存不足             | `nvidia-smi`                         | 估算模型大小、量化、梯度检查点，见《[显存与带宽](/0391_Hardware_GPU_Memory)》                                    |
| 拷贝占比大            | 时间线上的 `memcpy`                       | 使用锁页内存、重叠、减少传输，见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》                              |
| 多卡扩展差            | `nvidia-smi topo -m`、`nccl-tests`    | 拓扑、通信占比，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》                                |
| GPU 时钟低          | `nvidia-smi -q -d PERFORMANCE`       | 功耗墙 / 过热降频，见分支 F                                                                         |

表中三列：「现象」「检查」「原因与做法」。

## 分支 F：抖动、降频与功耗

| 现象                     | 检查                                          | 原因与做法                                                                                                  |
| ---------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 性能随时间下降（先快后慢）          | `turbostat` 看 `Bzy_MHz`、`PkgTmp`、`PkgWatt`  | **PL1 功耗墙**或**过热降频**，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》《[电源管理](/0415_Hardware_CPU_PowerMgmt)》 |
| 运行 AVX-512 / AMX 后频率降低 | `turbostat`                                 | 重指令的频率偏移，见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》                                                  |
| 延迟偶尔出现尖峰               | `turbostat` 的 SMI、`cyclictest`、`perf sched` | SMI、深度 C-state 唤醒、频率爬升、定时器抖动；限制 C-state、绑核，见《[时钟与计时](/0427_Hardware_CPU_Timer)》                        |
| 同一程序不同次运行差异大           | 对比频率、温度、缓存状态                                | 环境未固定：温度、governor、NUMA 放置、页缓存；做**预热与多次重复**，见《[性能分析与基准](/0405_Hardware_Perf)》                           |
| 同机房不同机器差异              | 对比 BIOS 设置、微码、内核缓解                          | 配置漂移、安全缓解差异，见《[CPU 安全与侧信道](/0418_Hardware_CPU_Security)》《[微码与固件更新](/0434_Hardware_CPU_Microcode)》      |
| 虚拟机里不稳定                | `st` 时间、宿主机负载                               | 邻居干扰、缓存 / 带宽争用                                                                                         |

表中三列：「现象」「检查」「原因与做法」。

## 分支 G：硬件故障迹象

| 迹象                             | 检查                             | 处理                                                     |
| ------------------------------ | ------------------------------ | ------------------------------------------------------ |
| ECC `ce_count` 持续增长            | `edac-util -v`、`ras-mc-ctl`    | **预防性更换内存条**，见《[ECC 与 RAS](/0414_Hardware_Memory_ECC)》 |
| `ue_count` 非零、MCE              | `dmesg`、`mcelog`               | 隔离内存条，检查数据完整性                                          |
| SSD 的 `percentage_used` 高、坏块增加 | `smartctl -a`、`nvme smart-log` | 备份并更换                                                  |
| PCIe AER 错误、设备掉线               | `dmesg \| grep -i aer`         | 重插、检查转接线与供电，必要时降速                                      |
| GPU Xid 错误                     | `dmesg \| grep -i xid`         | 对照 NVIDIA 文档的 Xid 代码；过热、供电、显存故障                        |
| 反复过热降频                         | 风扇转速、进风温度                      | 清灰、换硅脂、改善风道，见《[散热与热设计](/0426_Hardware_Board_Thermal)》  |

表中三列：「迹象」「检查」「处理」。

## 排查时的纪律

1.  **先复现并量化**：写下"期望 X，实测 Y，条件 Z"，固定环境（频率、绑核、数据规模）。
2.  **一次只改一个变量**，每次改动后都重新测量。
3.  **记录所有配置**（CPU、内存、BIOS、内核、编译选项、库版本），否则结论无法复现，见《[硬件信息](/0400_Hardware_Info)》。
4.  **相信计数器而不是直觉**：用 `perf`、Roofline、TMA 验证猜测。
5.  **别忘了最简单的原因**：线程数、编译选项（`-O0` 还是 `-O3`）、Debug 构建、日志级别、电源模式。
6.  **对比基线**：与同类机器、上一版本、理论上限对比（STREAM / GEMM 测出的上限），见《[GEMM
    优化演进](/0412_Hardware_Practice_GEMM)》。

## 相关路线

  - 程序优化方法见 [程序性能优化
    RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)（方法论、剖析工具、内存与
    Cache、并行）。
  - 系统层面的观测与排错见 [Linux
    RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap) 的第 4
    章"性能与排错"。
  - 硬件原理见《[硬件 RoadMap](/0339_Hardware_RoadMap)》。

## Reference

  - [The USE Method - Brendan
    Gregg](https://www.brendangregg.com/usemethod.html)
  - [Linux Performance Analysis in 60,000 Milliseconds
    (Netflix)](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55)
  - [Systems Performance, 2nd Edition (Brendan
    Gregg)](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)
  - [Linux Performance
    (brendangregg.com)](https://www.brendangregg.com/linuxperf.html)
