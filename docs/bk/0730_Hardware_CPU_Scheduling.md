-----

| Title     | Hardware CPU Scheduling                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:48:13Z`                               |
| Updated @ | `2026-12-09T10:56:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/730) |

-----

# 调度 中断亲和 实时性与核隔离

延迟与吞吐很大程度上取决于**线程被放在哪个核上运行、中断被谁处理、有没有被别人打扰**。本文讲四项系统层面的调优：内核调度器与硬件拓扑感知，中断亲和与
IRQ
均衡，实时性（PREEMPT\_RT）与延迟抖动，核隔离（isolcpus、nohz\_full）。多核基础见《[多核与多路](/0363_Hardware_CPU_MultiCore)》，NUMA
见《[NUMA](/0158_Hardware_NUMA)》。

## 内核调度器与硬件拓扑感知

Linux 的 CFS（及后继 EEVDF）调度器按\*\*调度域（sched domain）\*\*层次做负载均衡：SMT 兄弟线程 →
同一核簇或共享 L2 → 同一 LLC（L3）→ 同一 NUMA 节点 → 整机。下层域内迁移代价小，调度器优先在下层平衡。

| 机制            | 说明                                                                                                          |
| ------------- | ----------------------------------------------------------------------------------------------------------- |
| 拓扑信息来源        | ACPI（SRAT、SLIT、MADT）与 CPUID，见《[ACPI 与设备树](/0718_Hardware_Firmware_ACPI)》                                    |
| 调度域           | `/sys/kernel/debug/sched/domains/`（需 debugfs），不同层级的均衡间隔与标志不同                                                |
| **Hybrid 感知** | 区分 P 核与 E 核，配合 **Thread Director** 与 ITMT 提示，见《[Thread Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》 |
| 容量感知调度        | Arm big.LITTLE 与 DynamIQ，每核有 **capacity**，任务放到合适容量的核                                                        |
| NUMA 感知       | 首触分配内存、`numa_balancing` 迁移，见《[内存管理](/0736_Hardware_Memory_Management)》                                      |
| 绑核与限制         | `taskset`、`sched_setaffinity`、cgroup 的 `cpuset`，见《[容器 cgroup 与硬件隔离](/0754_Hardware_Practice_Operations)》    |

表中两列：「机制」「说明」。观察工具：`lscpu -e`、`lstopo`（hwloc）看拓扑，`perf
sched`、`schedtool`、`/proc/<pid>/sched`、`trace-cmd`
看调度行为。**常见调优**：延迟敏感与吞吐任务分开放在不同核；让**相互共享数据的线程**放在同一
LLC 域；避免任务在 SMT 兄弟线程上抢同一物理核的执行端口（对性能敏感时每核只放一个线程，或关闭 SMT）。

## 中断亲和与 IRQ 均衡

设备中断默认可能落在任意核上，造成两种问题：**某个核被中断压垮**；**中断处理与消费数据的应用线程不在同一缓存域**，增加缓存缺失。

| 手段                                               | 说明                                                                                              |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `/proc/irq/<n>/smp_affinity`、`smp_affinity_list` | 设置某个中断允许的 CPU 掩码                                                                                |
| `/proc/interrupts`                               | 查看各中断在各核的计数                                                                                     |
| **irqbalance**                                   | 用户态守护进程，周期性地按负载与拓扑重新分配中断；对**延迟敏感**场景常被关闭并手工绑定                                                   |
| **多队列与 RSS**                                     | 网卡与 NVMe 用多队列，每个队列一个 MSI-X 中断，绑定到不同核；网卡用 RSS 哈希把流分到不同队列，见《[网卡 NIC](/0442_Hardware_Network_NIC)》 |
| **RPS / RFS / XPS**                              | 软件层面的接收包导向与发送队列映射                                                                               |
| 中断合并（coalescing）                                 | `ethtool -C` 调整，吞吐与延迟的折中                                                                        |
| NAPI 与忙轮询                                        | 高负载时从中断切到轮询，见《[DPDK 与 XDP](/0752_Hardware_Network_Stack)》                                       |

表中两列：「手段」「说明」。**实践原则**：把设备中断绑定到**与设备同一 NUMA
节点**的核；让**处理该队列数据的应用线程**与中断在同一核或同一
LLC 域；留出专用核给中断，其余核运行业务。系统调用与上下文切换背景见《[特权级 上下文切换 MMU 与
IOMMU](/0725_Hardware_CPU_Privilege)》。

## 实时性 PREEMPT\_RT 与延迟抖动

**实时**不等于快，而是**最坏延迟可预期**。抖动的来源：

| 来源                 | 缓解                                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| 内核不可抢占区间（长临界区、关中断） | **PREEMPT\_RT** 补丁（已主线化）把大部分自旋锁改为可睡眠的互斥量、中断线程化，使内核几乎全程可抢占                                              |
| 中断与软中断             | 中断线程化并设优先级；把无关中断挪走                                                                                     |
| 调度策略               | 用 `SCHED_FIFO`/`SCHED_RR`/`SCHED_DEADLINE` 实时策略；`chrt` 设置；注意优先级反转（用优先级继承互斥量）                           |
| 缺页                 | `mlockall` 锁定内存，预先触碰栈与堆                                                                                |
| 频率与电源状态切换          | 关闭深度 C-state、固定频率（`intel_pstate=disable`、performance governor），见《[功耗管理](/0415_Hardware_CPU_PowerMgmt)》 |
| **SMI（系统管理中断）**    | 固件的 SMM 代码**暂停所有核**，对 OS 不可见；用 `perf`/`hwlat` 检测，在 BIOS 里关闭相关特性                                        |
| 缓存与内存干扰            | 邻居的缓存与带宽竞争，用 **RDT CAT/MBA** 隔离，见《[内存类型与缓存带宽分配](/0733_Hardware_Memory_Types)》                          |
| 虚拟化                | vCPU 被抢占，见《[虚拟化与性能模型](/0731_Hardware_CPU_Perf_Model)》                                                  |

表中两列：「来源」「缓解」。**测量延迟**：`cyclictest`
测定时器唤醒延迟（报告最大值与分布），`hwlatdetect`、`rtla`（实时分析工具）、`osnoise`
tracer
找出固件或内核噪声；**不要只看平均值，要看最大值与高分位数**，见《[实验方法](/0775_Hardware_Lab_Method)》。

## 核隔离 isolcpus 与 nohz\_full

为实时或低延迟应用保留**不被内核打扰的专用核**：

| 内核参数                            | 作用                                                                                        |
| ------------------------------- | ----------------------------------------------------------------------------------------- |
| `isolcpus=`                     | 把指定核从通用调度域移出，普通任务不会被调度上去（新的写法是 `isolcpus=domain,managed_irq,...`，或用 cpuset 的 isolated 分区） |
| **`nohz_full=`**                | 在该核上只有**一个可运行任务**时停掉周期性调度时钟中断（tickless），减少抖动                                              |
| **`rcu_nocbs=`**                | 把 RCU 回调处理转移到其他核                                                                          |
| `irqaffinity=`                  | 设置默认的中断亲和，使中断避开隔离核                                                                        |
| `kthread_cpus` / `workqueue` 亲和 | 让内核线程与工作队列避开                                                                              |
| `nosoftlockup`、`tsc=reliable` 等 | 按需关闭看门狗与不必要的检测                                                                            |
| cgroup `cpuset` 分区              | 运行时动态隔离                                                                                   |

表中两列：「内核参数」「作用」。典型配置思路（以 16 核为例，示意）：核 0 到 1 留给系统与中断，核 2 到 15 隔离给业务；业务线程用
`taskset` 绑定；中断亲和避开隔离核；关闭 SMT 或只用每核的一个线程；固定频率。**验证**：隔离核上用 `perf
stat`、`/proc/interrupts`（局部定时器中断 LOC 应基本不增长）、`osnoise`
确认干扰降低。**代价**：隔离核只对「绑定的业务线程」有用，**系统可用资源减少**，需要容量规划，见《[容量规划与性能预算](/0754_Hardware_Practice_Operations)》。

## 相关文章

  - 总线与中断基础见《[系统层次与总线中断 DMA](/0717_Hardware_System_Layers)》；NUMA
    与内存见《[NUMA](/0158_Hardware_NUMA)》。

## Reference

  - [Linux Scheduler
    Domains](https://docs.kernel.org/scheduler/sched-domains.html)
  - [CPU isolation - Linux kernel
    documentation](https://docs.kernel.org/admin-guide/kernel-per-CPU-kthreads.html)
  - [Real-Time Linux
    Wiki](https://wiki.linuxfoundation.org/realtime/start)
  - [cyclictest](https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/cyclictest/start)
