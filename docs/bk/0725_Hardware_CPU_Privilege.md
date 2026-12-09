-----

| Title     | Hardware CPU Privilege                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:47:37Z`                               |
| Updated @ | `2026-12-09T10:55:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/725) |

-----

# 特权级 上下文切换 MMU 与 IOMMU

操作系统要隔离进程、保护内核、管理设备，依赖 CPU
提供的一组硬件机制：**特权级**区分内核与用户代码，**中断与异常**把控制权交给内核，**MMU**
把虚拟地址翻译为物理地址，**IOMMU** 对设备做同样的事。本文讲这四项及其开销。内存映射基础见《[虚拟内存与
TLB](/0374_Hardware_Memory_VirtualMemory)》。

## 中断 异常与特权级

**特权级**（protection ring）：x86 有 Ring 0 到 Ring 3（实际只用 0 与 3）；Arm 有 EL0 到
EL3（用户、内核、虚拟机监控、安全监控）；RISC-V 有 U、S、M（以及 H 扩展）模式。高特权级可以执行特权指令（修改页表、访问
I/O、关中断）。

| 事件                | 来源           | 例子                      | 处理                                                                                 |
| ----------------- | ------------ | ----------------------- | ---------------------------------------------------------------------------------- |
| **中断（interrupt）** | 外部**异步**     | 设备完成、定时器                | 保存现场进入内核处理程序，见《[总线 中断与 DMA](/0717_Hardware_System_Layers)》                         |
| **异常（exception）** | 指令执行**同步**产生 | 缺页、除零、非法指令、断点           | 分三类：**故障**（fault，可恢复，返回重新执行，如缺页）、**陷阱**（trap，执行后返回下一条，如系统调用、断点）、**中止**（abort，不可恢复） |
| 系统调用              | 用户主动         | `syscall`、`svc`、`ecall` | 属于陷阱，切换特权级                                                                         |

表中三列：「事件」是类型，「来源」是触发方式，「处理」是行为。x86 用 **IDT（中断描述符表）**把向量号映射到处理程序，Arm
用**向量表**；处理时硬件自动保存部分上下文并切换到内核栈。**中断屏蔽**（`cli`/`sti`）与**优先级**（APIC
的 TPR）决定能否被打断。**NMI**（不可屏蔽中断）用于硬件错误与性能监控采样。

## 系统调用与上下文切换开销

**系统调用开销**：用户态进入内核的硬件指令（`syscall`/`sysret`）本身约几十到一百余个周期；加上**保存与恢复寄存器**、**内核入口代码**，在存在
Meltdown 缓解（KPTI，内核与用户使用分离页表）的系统上，每次需要切换页表并可能清除 TLB（用 PCID
缓解），总体常在百纳秒量级（具体取决于 CPU
与内核配置）。减少系统调用的办法：**批处理**（`readv/writev`、`io_uring`，见《[SPDK
与
io\_uring](/0734_Hardware_Storage_Advanced)》）、**vDSO**（`gettimeofday`/`clock_gettime`
不进内核）、用户态协议栈（DPDK，见《[DPDK](/0696_Network_DPDK)》）。

**上下文切换**：切换线程或进程时要保存与恢复寄存器、栈指针、（跨进程时）页表基址；开销不仅在切换指令，更在**缓存与 TLB 变冷**：

| 开销来源          | 说明                                                              |
| ------------- | --------------------------------------------------------------- |
| 寄存器与 FPU/向量状态 | AVX-512 状态很大，内核延迟保存（lazy）或用 XSAVE 优化                            |
| 页表切换          | 写 CR3；无 PCID 时需刷新 TLB                                           |
| 缓存污染          | 新任务的工作集不在 L1/L2，需要重新装载                                          |
| 调度器自身         | 选择下一个任务的计算、锁                                                    |
| 间接开销          | 切换频繁导致的缓存抖动，远大于直接开销，测量方法见《[观察降频与实验](/0774_Hardware_Lab_System)》 |

表中两列：「开销来源」「说明」。线程切换比进程切换便宜（共享地址空间，不用换页表）。**降低切换**：减少线程数（线程池、协程）、绑核、减少锁争用，调度器行为见《[调度与中断亲和](/0730_Hardware_CPU_Scheduling)》。

## MMU 与页表遍历硬件

\*\*MMU（内存管理单元）\*\*负责虚拟地址到物理地址的翻译与权限检查。x86-64 的四级页表（PML4、PDPT、PD、PT）把 48
位虚拟地址（或 57 位五级）分段索引：

``` mermaid
flowchart LR
    VA["虚拟地址"] --> TLB{"TLB 命中?"}
    TLB -->|命中| PA["物理地址"]
    TLB -->|缺失| PW["页表遍历硬件 Page Walker"]
    PW --> L4["读 PML4 条目"] --> L3["读 PDPT 条目"] --> L2["读 PD 条目"] --> L1["读 PT 条目"] --> FILL["填入 TLB"] --> PA
```

图中：缺失 TLB 时，**硬件页表遍历器**（page walker）自动读多级页表，最多 4
次依赖的内存访问；遍历器有自己的**页结构缓存**（paging-structure
caches，缓存上层页表项）来缩短遍历。若 PTE 的 Present 位为 0 或权限不符，产生**缺页异常**交给内核处理。

| 概念                            | 说明                                                                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 权限位                           | 读写（R/W）、用户/内核（U/S）、不可执行（NX）、访问（A）与脏（D）位                                                                                |
| 大页                            | 2 MiB 与 1 GiB 页减少层数与 TLB 压力，见《[大页](/0375_Hardware_Memory_HugePage)》                                                    |
| PCID / ASID                   | 为 TLB 条目打上地址空间标识，切换进程不必清空 TLB                                                                                          |
| **嵌套页表**（EPT / NPT / Stage-2） | 虚拟化下客户机虚拟地址到客户机物理地址再到主机物理地址，二维遍历最坏需要 24 次内存访问（4 级乘 4 级加上额外），所以虚拟机更依赖大页，见《[CPU 虚拟化](/0417_Hardware_CPU_Virtualization)》 |
| 软件管理 TLB                      | 部分架构（如 MIPS，RISC-V 的某些实现）由软件处理 TLB 缺失                                                                                  |

表中两列：「概念」「说明」。TLB 缺失成本与访问模式紧密相关：大工作集的随机访问（如哈希表、图遍历）会频繁触发遍历，用大页是最直接的缓解。

## IOMMU

**IOMMU** 位于**设备与内存之间**，对设备发起的 DMA 做地址翻译与权限检查（Intel 称 VT-d，AMD 称
AMD-Vi，Arm 称 SMMU）。

| 作用          | 说明                                                                                                             |
| ----------- | -------------------------------------------------------------------------------------------------------------- |
| **隔离与安全**   | 限制设备只能访问分配给它的内存区域，防止恶意或故障设备（含热插拔的 Thunderbolt 设备）读写任意内存                                                        |
| **设备直通**    | 虚拟机直接拥有物理设备（SR-IOV VF、GPU 直通，见《[GPU 虚拟化](/0439_Hardware_GPU_Virtualization)》），设备用客户机地址发起 DMA，由 IOMMU 翻译到真实物理地址 |
| **地址重映射**   | 设备若只支持 32 位地址，可通过 IOMMU 访问高端内存，避免 bounce buffer 拷贝                                                             |
| **中断重映射**   | 限制设备可发的中断，防止中断伪造，支撑大规模 x2APIC                                                                                  |
| **IOVA 管理** | 内核的 DMA API 分配 IO 虚拟地址，维护 IOMMU 页表，有 IOTLB 缓存翻译                                                                |

表中两列：「作用」「说明」。**开销**：每次映射与解除映射要修改页表并（可能）使 IOTLB 失效，在高 IOPS 的 NVMe
与高速网卡上是可测量的开销，所以有**延迟失效（lazy）**、**持久映射**、直通模式（`iommu=pt`）等优化；Linux
用 `intel_iommu=on`、`amd_iommu=on` 开启，**VFIO** 框架把设备交给用户态或虚拟机。**ACPI
描述**：DMAR（Intel）与 IVRS（AMD）表，见《[ACPI
与设备树](/0718_Hardware_Firmware_ACPI)》。设备分组（IOMMU
group）决定直通的最小单位，与 PCIe ACS 能力有关，见《[PCIe
基础](/0342_Hardware_PCIe)》。

## 相关文章

  - 微架构核心机制见《[微架构核心机制](/0724_Hardware_CPU_Microarch_Core)》；机密计算见《[硬件调试与机密计算](/0729_Hardware_CPU_Debug)》。

## Reference

  - *Intel 64 and IA-32 Architectures Software Developer's Manual*, Vol.
    3 (System Programming)
  - [Intel Virtualization Technology for Directed I/O Architecture
    Specification](https://www.intel.com/content/www/us/en/content-details/774206/intel-virtualization-technology-for-directed-i-o-architecture-specification.html)
  - [Linux IOMMU
    Support](https://docs.kernel.org/userspace-api/iommu.html)
  - [VFIO - Kernel
    Documentation](https://docs.kernel.org/driver-api/vfio.html)
