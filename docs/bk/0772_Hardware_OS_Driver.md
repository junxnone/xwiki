-----

| Title     | Hardware OS Driver                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:53:24Z`                               |
| Updated @ | `2026-12-09T11:00:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/772) |

-----

# 操作系统驱动：设备驱动模型 WHEA 与电源计划

操作系统通过**驱动**管理硬件。本文讲设备驱动模型（Linux 与 Windows），Windows 设备管理器与 **WHEA**
硬件错误架构，以及 Windows 电源计划与调度。固件接口见《[固件与
ACPI](/0718_Hardware_Firmware_ACPI)》。

## 设备驱动模型

**驱动**是 OS 与硬件之间的软件层：向上提供统一接口（块设备、网络设备、字符设备），向下操作寄存器、DMA 与中断。

| 要素          | Linux                                                                         | Windows                                            |
| ----------- | ----------------------------------------------------------------------------- | -------------------------------------------------- |
| **总线与设备发现** | 总线驱动（PCI、USB、platform）枚举设备，建立 `device`，按**ID 表**匹配 `driver`（设备树或 ACPI 描述平台设备） | **PnP 管理器**枚举，按硬件 ID 与 **INF** 文件匹配驱动              |
| **驱动结构**    | `probe/remove`、`file_operations`、`net_device_ops`；内核模块 `.ko`，可动态加载            | **WDM / WDF（KMDF、UMDF）**，**分层驱动栈**（总线驱动、功能驱动、过滤驱动） |
| **中断与 DMA** | `request_irq`、**线程化中断/软中断/tasklet**；DMA API 与 IOMMU                           | ISR 与 DPC，**MSI-X** 多队列；DMA 适配器对象                  |
| **电源管理**    | runtime PM、`suspend/resume` 回调，设备 **D0 到 D3** 状态                              | **Power IRP** 与 D 状态，选择性挂起                         |
| **用户态接口**   | `/dev`、`sysfs`、`ioctl`、netlink、`debugfs`                                      | 设备接口、IOCTL、WMI                                     |
| **用户态驱动**   | VFIO、UIO、libusb、**DPDK/SPDK**（绕过内核）                                           | **UMDF**，崩溃不影响内核                                   |

表中三列：「要素」「Linux」「Windows」。**为什么驱动出问题影响大**：驱动运行在**内核态**，空指针或死锁导致**蓝屏/内核
panic**；也是主要的**安全攻击面**（BYOVD：自带漏洞驱动）。**稳定性手段**：WHQL 签名与驱动验证器（Driver
Verifier）、Linux 的 KASAN 与 lockdep、**把驱动放到用户态**。**诊断**：Linux `lspci
-k`、`lsmod`、`dmesg`、`modinfo`；Windows `pnputil`、设备管理器、事件查看器。**IOMMU**
为驱动 DMA 做隔离，见《[系统分层](/0717_Hardware_System_Layers)》。

## Windows 设备管理器与 WHEA

**设备管理器**按设备树展示 PnP 设备、驱动版本、资源与状态（黄色感叹号表示**驱动加载失败**，错误码 10、28、43
等有固定含义）。常用：`devmgmt.msc`、`pnputil
/enum-devices`、`driverquery`，**详细信息**页可查硬件 ID、电源状态、父设备。

**WHEA（Windows Hardware Error Architecture）**统一收集**硬件错误**：

| 来源           | 错误类型                                                        |
| ------------ | ----------------------------------------------------------- |
| **CPU MCA**  | 机器检查异常：缓存与总线错误，见《[CPU RAS](/0728_Hardware_CPU_RAS)》         |
| **内存 ECC**   | 可纠正（CE）与不可纠正（UE）错误，见《[内存 DRAM](/0732_Hardware_Memory_DRAM)》 |
| **PCIe AER** | 链路与事务层错误，见《[系统分层](/0717_Hardware_System_Layers)》            |
| **平台与固件**    | 通过 ACPI **APEI** 表（HEST、BERT、EINJ、ERST）上报                   |

表中两列：「来源」「错误类型」。**处理流程**：硬件错误由固件或 CPU 上报，WHEA
驱动**记录到事件日志**，可纠正的只记录，不可纠正的触发**蓝屏
`WHEA_UNCORRECTABLE_ERROR`（0x124）**。**查看**：事件查看器中 **WHEA-Logger**（事件 ID
17、18、19、47 等），`Get-WinEvent -ProviderName
Microsoft-Windows-WHEA-Logger`；蓝屏转储用 WinDbg `!errrec` 解析。**判断**：偶发 CE
正常，**CE 率持续升高**要排查内存条、散热、超频或电压；超频不稳定常以 WHEA 事件 18 暴露。Linux 对应
**EDAC**、`mcelog/rasdaemon`、`dmesg` 中的 MCE。

## Windows 电源计划与调度

| 电源计划             | 行为                             |
| ---------------- | ------------------------------ |
| **平衡（Balanced）** | 按负载动态调频，默认                     |
| **节能**           | 限制最高频率、更积极降频与休眠                |
| **高性能**          | 最小处理器状态提高，减少调频延迟，**耗电多**       |
| **卓越性能**         | 面向工作站，进一步取消微管理的省电              |
| **电源模式滑块（现代）**   | 在最佳续航、平衡、最佳性能之间切换，驱动底层 **EPP** |

表中两列：「电源计划」「行为」。**关键参数**（`powercfg` 可查改）：**处理器最小/最大状态**（限制 P
状态范围）、**EPP（能效性能偏好）**（0 偏性能，100 偏节能，由 HWP
硬件解释，见《[板级电源与时钟](/0719_Hardware_Board_PowerClock)》）、**核心停放（Core
Parking）**（空闲核进入深度 C 状态以节能）、**提升模式（Turbo Boost
mode）**、**冷却策略（主动/被动）**。**命令**：`powercfg
/list`、`powercfg /query`、`powercfg /setacvalueindex`、`powercfg
/energy`、`powercfg /sleepstudy`。

**调度**：Windows 调度器采用**优先级与时间片**，在混合架构（Intel P/E 核）上依赖 **Intel Thread
Director** 的硬件反馈和**线程 QoS
等级**把前台线程放到性能核，**后台线程到能效核**（EcoQoS）；游戏模式提升前台优先级。**基准测试**时要固定电源计划与电源状态（接电、高性能），并记录，否则结果不可比，见《[降频与
Turbo
曲线](/0774_Hardware_Lab_System)》《[测量方法](/0775_Hardware_Lab_Method)》。Linux
对应 `cpupower`、`cpufreq` governor（`performance`、`powersave`、`schedutil`）与
`intel_pstate`。

## 相关文章

  - 移动平台电源见《[移动平台](/0771_Hardware_Mobile_Platform)》；调度基础见《[CPU
    调度](/0730_Hardware_CPU_Scheduling)》。

## Reference

  - Microsoft Learn: *Windows Hardware Error Architecture (WHEA)*
  - Microsoft Learn: *Power policy configuration and deployment in
    Windows*
  - [Linux Device Drivers, 3rd ed.](https://lwn.net/Kernel/LDD3/)
  - [Linux kernel: Driver
    model](https://docs.kernel.org/driver-api/driver-model/index.html)
