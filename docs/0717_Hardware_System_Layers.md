---
Title | Hardware System Layers
-- | --
Created @ | `2026-12-09T10:46:36Z`
Updated @| `2026-12-09T10:54:36Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/717)

---
# 系统层次与总线中断 DMA

理解一台计算机，先要知道它是**分层**的：每一层只向上一层暴露接口，隐藏自己的细节；其次要知道各个部件**如何通信**：CPU 怎样从设备拿数据、设备怎样主动通知 CPU、大块数据怎样不占用 CPU 就搬运完成。本文覆盖两个主题：计算机系统层次与抽象，总线、中断与 DMA。整体结构见《[冯诺依曼结构](/0340_Hardware_VonNeumann)》，板级连接见《[板级互连 PCIe I2C SPI](/0444_Hardware_Board_Interconnect)》。

## 计算机系统层次与抽象

| 层次 | 典型内容 | 向上提供的抽象 |
| -- | -- | -- |
| 应用 | 浏览器、数据库、训练框架 | 业务功能 |
| 语言与运行时 | C++ 标准库、Python 解释器、JVM | 对象、线程、垃圾回收 |
| 操作系统 | 内核、驱动、文件系统 | 进程、虚拟内存、文件、套接字 |
| 固件与虚拟化 | BIOS/UEFI、Hypervisor | 启动环境、虚拟机 |
| 指令集架构（ISA） | x86-64、Arm、RISC-V | 软件可见的指令与寄存器，见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》 |
| 微架构 | 流水线、缓存、乱序窗口 | 对软件透明的实现方式 |
| 电路与器件 | 逻辑门、晶体管、存储单元 | 逻辑运算 |

表中三列：「层次」是栈中的位置，「典型内容」是例子，「向上提供的抽象」是该层对上一层的承诺。**ISA 是软硬件的契约**：同一个 ISA 可以有不同微架构（速度与功耗不同），软件无需重写；但性能问题往往要穿透抽象，到微架构层找原因。

抽象带来的代价也要知道：虚拟内存让每个进程拥有独立地址空间，代价是地址翻译与缺页；系统调用让应用安全使用硬件，代价是特权级切换，见《[特权级与系统调用](/0725_Hardware_CPU_Privilege)》。性能优化的本质，常常是**跨层**：应用层的数据结构决定缓存命中，语言运行时决定内存分配模式，内核决定调度与中断。

## 总线

**总线**是多个部件共享的通信通道，包括地址、数据、控制信号。现代系统很少是单一共享总线，而是**点到点链路**加**交换结构**（PCIe、片上互连、Infinity Fabric 等），原因是共享总线上频率提高后信号完整性变差、同一时刻只能一对通信。

| 总线类别 | 例子 | 特点 |
| -- | -- | -- |
| 片上互连 | 环形总线、Mesh、AXI | 连接核心、缓存、内存控制器 |
| 内存总线 | DDR 通道 | 带宽高，直接连 CPU，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》 |
| 扩展总线 | PCIe、CXL | 点到点，多通道聚合，见《[PCIe 基础](/0342_Hardware_PCIe)》 |
| 低速总线 | I2C、SPI、LPC/eSPI | 连接传感器、固件、管理芯片 |

表中三列：「总线类别」是用途分类，「例子」是代表，「特点」是性能或用途特征。

## 中断

设备完成工作或出现事件时，需要通知 CPU。有两种方式：**轮询**（CPU 反复检查状态，浪费 CPU，但延迟可控）与**中断**（设备发信号，CPU 暂停当前工作去处理）。中断流程：

```mermaid
flowchart LR
    DEV["设备事件"] --> CTRL["中断控制器<br/>APIC / GIC"]
    CTRL --> CPU["目标 CPU 核心"]
    CPU --> ISR["保存现场并跳转到中断处理程序"]
    ISR --> RET["处理完成，恢复现场继续执行"]
```

图中：设备经中断控制器路由到某个核心，核心保存现场、执行中断处理程序（ISR），完成后返回。现代设备多使用 **MSI/MSI-X**：不用专用中断线，而是向特定地址写一个消息来触发中断，每个设备可有多个中断向量，便于把不同队列的中断分散到不同核心。内核通常把中断处理拆成「上半部」（快速确认）与「下半部」（softirq/线程化处理）。中断过多会占满 CPU，所以网卡有**中断合并**，高速场景下用**轮询**（见《[DPDK](/0696_Network_DPDK)》）。中断亲和与均衡见《[调度与中断亲和](/0730_Hardware_CPU_Scheduling)》。

## DMA

**DMA（Direct Memory Access）**让设备**直接读写内存**，不经过 CPU 逐字节搬运。流程：驱动在内存里准备**描述符**（缓冲区地址与长度），告诉设备；设备自己搬运数据；完成后发中断。

| 方面 | 说明 |
| -- | -- |
| 地址空间 | 设备使用的是**总线地址**或经 IOMMU 翻译后的地址，不是进程虚拟地址，见《[IOMMU](/0725_Hardware_CPU_Privilege)》 |
| 缓存一致性 | x86 上 DMA 通常与缓存一致；部分 Arm 平台需要软件显式同步（clean/invalidate） |
| 分散聚集 | 描述符链允许一次传输多个不连续的缓冲区（scatter-gather） |
| 环形队列 | 网卡与 NVMe 用提交队列、完成队列的环形缓冲，驱动与设备各持一端指针，见《[NVMe](/0378_Hardware_Storage_NVMe)》 |
| 带宽瓶颈 | DMA 受 PCIe 链路与内存带宽限制，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》 |

表中三列：「方面」是关注点，「说明」是机制或注意事项。**零拷贝**与 RDMA（《[RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)》）把 DMA 的思想推到网络，让远端内存也能被直接访问。

## 相关文章

- 启动时这些部件如何初始化见《[启动流程](/0424_Hardware_Boot)》；板级供电与时钟见《[电源与时钟复位](/0719_Hardware_Board_PowerClock)》。

## Reference

- [Direct memory access - Wikipedia](https://en.wikipedia.org/wiki/Direct_memory_access)
- [MSI-X - Linux Kernel Documentation](https://docs.kernel.org/PCI/msi-howto.html)
- *Computer Organization and Design*, Patterson & Hennessy

