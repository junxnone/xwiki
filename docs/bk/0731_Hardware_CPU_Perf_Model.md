-----

| Title     | Hardware CPU Perf Model                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:48:20Z`                               |
| Updated @ | `2026-12-09T10:56:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/731) |

-----

# 虚拟化性能与 CPI IPC Amdahl 定律

判断「一个程序为什么慢」需要一套量化模型：**CPI/IPC** 描述单核效率，**Amdahl
定律**描述并行扩展上限；而在虚拟化环境里，**vCPU
并不总能拿到物理核**，会出现 steal
time。本文讲这两个主题。性能计数器见《[PMU](/0243_Hardware_PMUs)》，虚拟化基础见《[CPU
虚拟化](/0417_Hardware_CPU_Virtualization)》。

## 虚拟化下的 vCPU 与 steal time

虚拟机的 **vCPU** 是 Hypervisor 调度的线程。客户机看到的「CPU 时间」可能被宿主机**偷走**：vCPU
想运行，但物理核被别的 vCPU 或宿主任务占用。

| 指标                | 含义                    | 来源                                                                       |
| ----------------- | --------------------- | ------------------------------------------------------------------------ |
| **steal time**    | vCPU 就绪但没有物理核可用的时间占比  | `top` 的 `st`、`/proc/stat`、`vmstat` 的 `st`；需要半虚拟化时钟（kvm-clock、PV steal）支持 |
| CPU ready（VMware） | vCPU 等待调度的时间          | vSphere 性能图                                                              |
| 过量分配（overcommit）  | 所有 VM 的 vCPU 数超过物理线程数 | 提高利用率，但增加竞争                                                              |

表中三列：「指标」「含义」「来源」。**影响与优化**：

| 问题                | 说明                        | 手段                                                    |
| ----------------- | ------------------------- | ----------------------------------------------------- |
| steal 高           | 邻居干扰或过量分配                 | 减少超配、独占核、绑定 vCPU 到物理核（pinning）、升级实例类型                 |
| **vCPU 拓扑与 NUMA** | 客户机不知道真实拓扑，调度与内存局部性变差     | 向客户机暴露正确的虚拟拓扑（socket、核、线程、NUMA 节点），把 vCPU 与内存绑到同一物理节点 |
| **锁持有者抢占**        | 持锁的 vCPU 被换下，其他 vCPU 自旋空转 | 半虚拟化自旋锁（PV spinlock）、PLE（暂停循环退出）                      |
| 中断与 I/O 开销        | VM Exit 开销                | 虚拟中断（APICv/AVIC）、**SR-IOV 与 VFIO 直通**、virtio 优化       |
| 嵌套页表              | 两层地址翻译，TLB 缺失更贵           | 在宿主与客户机都用大页，见《[大页](/0375_Hardware_Memory_HugePage)》   |
| 时钟与定时器            | 虚拟化时钟精度与抖动                | 稳定的 TSC、`kvm-clock`                                   |

表中三列：「问题」「说明」「手段」。运维层面的调优清单见《[虚拟化性能调优 vCPU
绑定与大页](/0754_Hardware_Practice_Operations)》，**云上虚拟化**的类型差异见《[云上实例类型与裸金属](/0755_Hardware_Practice_Deployment)》。

## CPI IPC 与 Amdahl 定律的硬件视角

**CPI（每指令周期数）与 IPC（每周期指令数）**：

$$ T = \\frac{N\_{\\text{inst}} \\times \\text{CPI}}{f} =
\\frac{N\_{\\text{inst}}}{\\text{IPC} \\times f} $$

其中：$T$ 为程序执行时间，$N\_{\\text{inst}}$ 为指令数，CPI 为平均每条指令所需周期，$f$
为时钟频率，$\\text{IPC}=1/\\text{CPI}$。要缩短
$T$，只有三条路：**减少指令数**（算法与编译优化、向量化）、**降低
CPI**（减少停顿：缓存缺失、分支预测错误、依赖链）、**提高频率**（受功耗与散热限制，见《[主频
睿频与功耗](/0358_Hardware_CPU_Frequency)》）。

| 数值                          | 读法                       |
| --------------------------- | ------------------------ |
| IPC 接近核心的发射宽度上限（如 4 到 6 量级） | 计算密集且前后端都畅通              |
| IPC 在 1 以下                  | 访存受限或分支预测错误等停顿严重         |
| 极低 IPC（如 0.2）               | 典型的**内存延迟受限**（指针追逐、随机访问） |

表中两列：「数值」「读法」。用 `perf stat` 得到 `instructions` 与 `cycles` 即可算 IPC；进一步用
\*\*TMA（自顶向下微架构分析）\*\*把停顿归因到前端、后端、错误预测、退休，见《[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)》与《[perf
实战](/0410_Hardware_PMUs_Perf)》。**注意**：IPC 只在指令数相同时可比；SIMD 使每条指令做更多工作，IPC
下降不代表变慢；超线程下两个线程共享核心，每线程 IPC 下降而总吞吐上升。

**Amdahl 定律**：设程序中可并行的比例为 $p$，使用 $N$ 个处理单元，加速比上限：

$$ S(N) = \\frac{1}{(1-p) + \\dfrac{p}{N}} $$

其中：$S$ 为加速比，$p$ 为可并行部分占串行执行时间的比例，$N$ 为处理单元数。当 $N \\to \\infty$，$S \\to
1/(1-p)$：串行部分决定天花板。例如 $p = 0.95$ 时，上限只有 20 倍，用 64 核约 15.4 倍。

| 现实因素             | 如何体现                                                                                                              |
| ---------------- | ----------------------------------------------------------------------------------------------------------------- |
| 串行部分             | 初始化、锁、串行 I/O、归约的最后几步                                                                                              |
| 并行开销             | 同步、通信、负载不均，使有效 $p$ 低于理论值                                                                                          |
| **内存带宽**         | 核数增加到一定程度，带宽成为共享瓶颈，加速比饱和，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》与《[测量带宽随线程数的曲线](/0774_Hardware_Lab_System)》 |
| **Gustafson 定律** | 若随处理器增加而**放大问题规模**，可并行部分扩大，加速比 $S = (1-p) + pN$，更符合大规模计算的实践                                                       |
| 功耗墙              | 多核满载时频率下降，每核性能降低                                                                                                  |
| 硬件视角             | 缓存、互连、NUMA 都使「增加核」的收益次线性                                                                                          |

表中两列：「现实因素」「如何体现」。使用建议：先**测量**串行比例（对不同线程数计时再拟合）；对访存受限的程序，增加核数不如减少数据移动或提高局部性，参考《[Roofline
模型](/0406_Hardware_Perf_Roofline)》；对尾延迟敏感的服务，关注**最慢的那个并行任务**（尾部放大效应），见《[排队论与尾延迟](/0775_Hardware_Lab_Method)》。

## 相关文章

  - 调度与隔离见《[调度 中断亲和
    实时性与核隔离](/0730_Hardware_CPU_Scheduling)》；微架构细节见《[微架构核心机制](/0724_Hardware_CPU_Microarch_Core)》。

## Reference

  - Amdahl, *Validity of the single processor approach to achieving
    large scale computing capabilities*, 1967
  - [Brendan Gregg: CPU Utilization is
    Wrong](https://www.brendangregg.com/blog/2017-05-09/cpu-utilization-is-wrong.html)
  - [KVM steal time - kernel
    documentation](https://docs.kernel.org/virt/kvm/x86/msr.html)
  - Yasin, *A Top-Down Method for Performance Analysis and Counters
    Architecture*, ISPASS 2014
