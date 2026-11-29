-----

| Title     | Hardware CPU Virtualization                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:32:21Z`                               |
| Updated @ | `2026-11-29T13:32:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/417) |

-----

# 虚拟化硬件支持

**虚拟化**让一台物理机同时运行多个相互隔离的"虚拟机"，是云计算的基础。早期的虚拟化完全靠软件模拟，慢而复杂；现代 CPU
和芯片组提供了**专门的硬件支持**——CPU 虚拟化（Intel VT-x、AMD-V）、内存虚拟化（EPT /
NPT）、I/O 虚拟化（VT-d /
IOMMU、SR-IOV），使虚拟机性能接近物理机。理解这些，才能解释"虚拟机里为什么有时慢""设备怎么直通给虚拟机""BIOS
里的 VT-x / VT-d 是干什么的"。BIOS 里的开关见《[BIOS
常用设置](/0344_X_BIOS_Settings)》，页表基础见《[虚拟内存与
TLB](/0374_Hardware_Memory_VirtualMemory)》。

## 基本概念

| 术语                         | 含义                                                                                                                                                   |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **宿主机（Host）**              | 物理机及其上运行的 Hypervisor / 宿主操作系统                                                                                                                        |
| **客户机（Guest）**             | 在虚拟机里运行的操作系统                                                                                                                                         |
| **Hypervisor（虚拟机监视器，VMM）** | 创建、调度、隔离虚拟机的软件。**Type 1**（裸机型）直接运行在硬件上（Xen、VMware ESXi、Hyper-V）；**Type 2**（托管型）运行在宿主操作系统上（VirtualBox、VMware Workstation）；**KVM** 把 Linux 内核变成 Type 1 |
| **vCPU**                   | 虚拟机看到的虚拟处理器，由 Hypervisor 调度到物理核心上                                                                                                                    |
| **VM Exit / VM Entry**     | 客户机执行敏感操作时**陷入 Hypervisor**（退出）与恢复运行（进入）                                                                                                             |

表中两列：「术语」是名称，「含义」是解释。

## CPU 虚拟化：VT-x 与 AMD-V

### 要解决的问题

客户机操作系统以为自己运行在最高特权级（ring 0），但**不能让它真的控制硬件**，否则会破坏隔离。传统做法是"陷入再模拟"，但 x86
有些敏感指令**不会自动陷入**，软件虚拟化只能靠二进制翻译，效率低。

### 硬件方案：根模式与非根模式

``` mermaid
flowchart TB
    subgraph ROOT["根模式（VMX root）"]
        HV["Hypervisor<br/>完全控制硬件"]
    end
    subgraph NR["非根模式（VMX non-root）"]
        G["客户机 ring 0 / ring 3<br/>看似拥有最高权限，实际受限"]
    end
    HV -->|"VM Entry（VMLAUNCH / VMRESUME）"| G
    G -->|"VM Exit：执行敏感指令、中断、缺页等"| HV
    HV <-->|"读写 VMCS"| VMCS["VMCS（虚拟机控制结构）<br/>保存客户机 / 宿主状态与退出条件"]
```

图中：

  - CPU 增加了两种模式：**根模式**（Hypervisor 运行）和**非根模式**（客户机运行）。客户机在非根模式下仍有 ring
    0\~3 四个特权级，**感觉自己是"真"的操作系统**。
  - 客户机执行敏感操作（访问特定寄存器、`I/O` 指令、外部中断、缺页等）会触发 **VM Exit**，CPU
    自动保存客户机状态并**跳回 Hypervisor** 处理，处理完用 **VM
    Entry** 恢复客户机。
  - **VMCS（Intel）/ VMCB（AMD）** 是内存里的一块控制结构，保存客户机与宿主机状态，并配置"哪些事件会引起 VM
    Exit"。
  - **VM Exit 有代价**：每次约几百到几千个周期，**减少 VM Exit 次数是虚拟化性能优化的核心**。

| 厂商     | 技术                         | CPU 标志 |
| ------ | -------------------------- | ------ |
| Intel  | VT-x（VMX）                  | `vmx`  |
| AMD    | AMD-V（SVM）                 | `svm`  |
| Arm    | EL2（虚拟化扩展）                 | \-     |
| RISC-V | H 扩展（Hypervisor Extension） | \-     |

表中三列：「厂商」是平台，「技术」是名称，「CPU 标志」是在 `/proc/cpuinfo` 里的标志。

## 内存虚拟化：EPT 与 NPT

客户机有自己的页表（客户机虚拟地址 → **客户机物理地址**），但客户机物理地址并不是真实物理地址，还要再映射到**宿主机物理地址**。早期靠
Hypervisor 维护"影子页表"，每次客户机改页表都要陷入，开销大。

硬件方案是**二级地址翻译**：**Intel EPT（Extended Page Tables）、AMD NPT（Nested Page
Tables）**：

$$ \\text{GVA} \\xrightarrow{\\text{客户机页表}} \\text{GPA}
\\xrightarrow{\\text{EPT / NPT}} \\text{HPA} $$

其中：

  - $\\text{GVA}$：Guest Virtual Address，客户机虚拟地址（程序用的地址）
  - $\\text{GPA}$：Guest Physical Address，客户机物理地址（客户机操作系统以为的物理地址）
  - $\\text{HPA}$：Host Physical Address，宿主机物理地址（真实内存）
  - 两次翻译分别由**客户机页表**和 **EPT / NPT** 完成，**都由硬件自动完成**，客户机修改自己的页表不需要陷入
    Hypervisor

代价是**页表遍历变长**：客户机用 4 级页表，每一级的访问地址（GPA）本身都要经过 EPT 的 4 级翻译，最坏情况下一次 TLB
缺失需要：

$$ (4 + 1) \\times (4 + 1) - 1 = 24 \\ \\text{次内存访问} $$

其中：

  - 第一个 $(4+1)$：客户机 4 级页表，加最终的数据地址，共 5 个"客户机物理地址"需要翻译
  - 第二个 $(4+1)$：每个 GPA 经 4 级 EPT 翻译，再加访问目标本身，共 5 次访问
  - 减 1：最后一次是真正访问数据本身，不计入"翻译开销"

对比非虚拟化的 4 次页表访问，**虚拟机里 TLB 缺失的代价大得多**，因此：

| 优化                             | 作用                                                                   |
| ------------------------------ | -------------------------------------------------------------------- |
| **大页**（2 MB / 1 GB）            | 减少页表层级与 TLB 缺失，**对虚拟机收益更明显**，见《[大页](/0375_Hardware_Memory_HugePage)》 |
| **VPID（Virtual Processor ID）** | TLB 项带有虚拟处理器标识，VM Entry / Exit 不需要冲刷整个 TLB                           |
| **页表缓存**                       | 处理器缓存 EPT 的中间级，加速遍历                                                  |

表中两列：「优化」是手段，「作用」是效果。

## I/O 虚拟化：VT-d、IOMMU 与 SR-IOV

### 设备访问的三种方式

| 方式                    | 做法                                  | 性能        | 特点                       |
| --------------------- | ----------------------------------- | --------- | ------------------------ |
| **全模拟**               | Hypervisor 用软件模拟一块标准网卡 / 磁盘         | 低         | 兼容性好，无需客户机驱动             |
| **半虚拟化（virtio）**      | 客户机使用专门的 virtio 驱动与 Hypervisor 高效通信 | 中到高       | **最常用**，需要客户机装 virtio 驱动 |
| **设备直通（Passthrough）** | 把物理设备**直接分配给某个虚拟机**                 | **接近物理机** | 需要 IOMMU 支持，设备被独占        |

表中四列：「方式」是类型，「做法」是实现，「性能」是相对水平，「特点」是取舍。

### IOMMU（Intel VT-d / AMD-Vi）

设备（网卡、GPU、NVMe）通过 **DMA**
直接读写内存，**如果没有保护，直通给虚拟机的设备可以访问任意物理内存**，破坏隔离。**IOMMU**
位于设备与内存之间，类似 CPU 的 MMU：

``` mermaid
flowchart LR
    DEV["设备<br/>发出 DMA 请求（使用 IOVA）"] --> IOMMU["IOMMU（VT-d / AMD-Vi）<br/>地址转换 + 权限检查"]
    IOMMU --> MEM["物理内存<br/>仅限分配给该虚拟机的页"]
    IOMMU -.->|"非法地址：阻止并报错"| ERR["DMA 故障"]
```

图中：

  - 设备发出 DMA 请求时使用 **IOVA（I/O 虚拟地址）**，IOMMU
    把它转换成物理地址，并检查该设备**是否有权限**访问这块内存。
  - 这样，**直通给虚拟机 A 的设备，只能访问虚拟机 A 的内存**，不会越界；非法访问被阻止，产生 DMA 故障。
  - IOMMU 还提供**中断重映射**（防止恶意设备发送伪造的中断）和使客户机物理地址对设备"透明"。
  - 在 Linux 里通过 **VFIO** 把设备交给用户态 / 虚拟机，见下文。

### SR-IOV：把一个设备"切成多个"

**SR-IOV（Single Root I/O Virtualization）** 让**一个物理 PCIe
设备（如网卡）虚拟出多个轻量的"虚拟功能（VF）"**，每个 VF
可以直通给一个虚拟机：

| 概念                        | 含义                                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------ |
| **PF（Physical Function）** | 完整的物理功能，由宿主机管理，能配置 VF                                                                            |
| **VF（Virtual Function）**  | 轻量的虚拟功能，有独立的 PCIe 配置空间和队列，**直通给虚拟机**                                                             |
| 好处                        | 多个虚拟机**共享**一块物理设备，同时又**绕过 Hypervisor 软件路径**，获得接近物理的性能                                            |
| 常见用途                      | 高性能网卡（虚拟交换、NFV）、NVMe、GPU（部分厂商的 vGPU / SR-IOV 实现，见《[GPU 虚拟化](/0439_Hardware_GPU_Virtualization)》） |

表中两列：「概念」是名称，「含义」是说明。设备本身与主板必须支持 SR-IOV，PCIe 基础见《[PCIe
基础](/0342_Hardware_PCIe)》。

## 嵌套虚拟化与机密计算

| 技术                               | 说明                                                                                                                              |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **嵌套虚拟化**                        | 在虚拟机里再运行虚拟机（比如云主机里跑 KVM / Docker Desktop）；需要宿主机开启 `nested` 并支持，**性能损失明显**                                                       |
| **机密计算（Confidential Computing）** | **保护虚拟机内存不被宿主机 / Hypervisor 读取**：Intel **TDX**、AMD **SEV-SNP**、Arm **CCA**；内存由硬件加密，见《[CPU 安全与侧信道](/0418_Hardware_CPU_Security)》 |

表中两列：「技术」是名称，「说明」是内容。

## 虚拟化对性能的影响

| 环节   | 开销来源                            | 缓解                                                                               |
| ---- | ------------------------------- | -------------------------------------------------------------------------------- |
| CPU  | VM Exit、vCPU 调度（vCPU 数多于物理核时排队） | 避免过度超分；vCPU 绑定物理核（pinning）；减少 VM Exit（用 virtio、APICv）                            |
| 内存   | 二级页表使 TLB 缺失代价上升                | 使用大页、`hugetlbfs`，见《[大页](/0375_Hardware_Memory_HugePage)》                         |
| NUMA | 虚拟机的 vCPU 和内存被放在不同的物理节点         | 配置 **vNUMA**，让虚拟机的拓扑与物理拓扑匹配；绑定 vCPU 与内存到同一节点，见《[NUMA](/0158_Hardware_NUMA)》      |
| I/O  | 软件模拟或半虚拟化的拷贝与中断                 | virtio + vhost、SR-IOV、设备直通、`io_uring`，见《[I/O 栈](/0419_Hardware_Storage_IOStack)》 |
| 中断   | 外部中断引起 VM Exit                  | APICv / posted interrupts 等硬件加速                                                  |
| 时钟   | 虚拟机内计时（TSC）与调度抖动                | 使用稳定的 `invariant TSC`，见《[时钟与计时](/0427_Hardware_CPU_Timer)》                       |
| 噪声邻居 | 共享缓存 / 内存带宽                     | 缓存分区（RDT / CAT），见《[缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)》                |

表中三列：「环节」是方面，「开销来源」是原因，「缓解」是做法。

## 容器与虚拟机

| 对比项    | 虚拟机                                          | 容器（Docker 等）                       |
| ------ | -------------------------------------------- | ---------------------------------- |
| 隔离方式   | **硬件虚拟化**，每个 VM 有独立内核                        | 操作系统级隔离（命名空间 + cgroup），**共享宿主机内核** |
| 启动     | 秒\~分钟                                        | 毫秒\~秒                              |
| 开销     | 较大（独立内核、虚拟硬件）                                | 很小，接近原生                            |
| 隔离强度   | 强                                            | 较弱（共享内核）                           |
| 硬件依赖   | 需要 VT-x、EPT 等                                | 不需要                                |
| 兼容安全需求 | 轻量虚拟机（Kata Containers、Firecracker）用硬件虚拟化隔离容器 | \-                                 |

表中三列：「对比项」是维度，后两列是虚拟机与容器的特点。

## 在系统里检查与配置

``` bash
# CPU 是否支持（Intel: vmx，AMD: svm）
lscpu | grep -i virtualization
grep -E -o 'vmx|svm' /proc/cpuinfo | sort -u

# KVM 是否可用
ls -l /dev/kvm
sudo apt install cpu-checker && kvm-ok

# IOMMU 是否启用（需要 BIOS 开启 VT-d，内核参数 intel_iommu=on / amd_iommu=on）
dmesg | grep -i -E "iommu|dmar"
ls /sys/kernel/iommu_groups/                              # IOMMU 分组：同一组内的设备要一起直通

# SR-IOV：查看设备支持的 VF 数量并创建
lspci -vv -s <BDF> | grep -i -A5 "SR-IOV"
cat /sys/class/net/eth0/device/sriov_totalvfs
echo 4 | sudo tee /sys/class/net/eth0/device/sriov_numvfs

# 设备直通：把设备绑定给 vfio-pci
lspci -nnk -s <BDF>                                       # 查看当前驱动
```

BIOS / 固件里需要打开的选项（名称随厂商不同）：

| 选项                                              | 作用                                                                         |
| ----------------------------------------------- | -------------------------------------------------------------------------- |
| Intel Virtualization Technology（VT-x）/ SVM Mode | CPU 虚拟化，必须开启才能运行 KVM / Hyper-V / VirtualBox 的硬件加速                          |
| Intel VT-d / AMD IOMMU                          | I/O 虚拟化与 DMA 重映射，设备直通和 SR-IOV 必须                                           |
| SR-IOV Support                                  | 允许设备创建 VF                                                                  |
| Above 4G Decoding                               | 大 BAR 设备（GPU）直通所需，见《[Resizable BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》 |

表中两列：「选项」是名称，「作用」是功能。配置方法见《[BIOS
常用设置](/0344_X_BIOS_Settings)》，设备查看见《[lscpu 与
lspci](/0401_Hardware_Info_Lscpu)》。

## 在虚拟机里分析性能

  - **PMU 虚拟化**：需要宿主机开启（KVM 的 `-cpu
    host,pmu=on`）才能在客户机里用硬件计数器，否则只能用软件事件，见《[perf
    使用实战](/0410_Hardware_PMUs_Perf)》。
  - **看不到真实拓扑**：客户机里 `lscpu`
    显示的是虚拟拓扑，缓存、NUMA、传感器信息可能不准确，**硬件级性能分析最好在物理机上做**，见《[硬件信息](/0400_Hardware_Info)》。
  - **steal time**：`top` 里的 `st` 表示 vCPU 想运行但被宿主机抢占的时间，高说明**宿主机超分**。

## Reference

  - [Hardware-assisted virtualization -
    Wikipedia](https://en.wikipedia.org/wiki/Hardware-assisted_virtualization)
  - [x86 virtualization -
    Wikipedia](https://en.wikipedia.org/wiki/X86_virtualization)
  - [VFIO - Virtual Function I/O - Linux Kernel
    Documentation](https://docs.kernel.org/driver-api/vfio.html)
  - [KVM](https://www.linux-kvm.org/)
  - [PCI SIG: SR-IOV](https://pcisig.com/specifications/iov)
