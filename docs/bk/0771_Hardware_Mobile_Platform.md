-----

| Title     | Hardware Mobile Platform                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:53:17Z`                               |
| Updated @ | `2026-12-09T11:00:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/771) |

-----

# 移动平台：笔记本 EC 手机 SoC 与嵌入式 BSP

移动与嵌入式平台的核心约束是**功耗与电池**。本文讲笔记本的嵌入式控制器与电池管理、现代睡眠状态、手机 SoC 的大小核、嵌入式 SoC
启动与 BSP。固件基础见《[固件与
ACPI](/0718_Hardware_Firmware_ACPI)》《[板级电源与时钟](/0719_Hardware_Board_PowerClock)》。

## 笔记本 EC 与电池管理

\*\*EC（Embedded
Controller）\*\*是主板上的小型微控制器，系统关机时仍通电，负责：键盘与触控板扫描、电池与充电管理、风扇与温度监控、电源键与盖子检测、热键与背光、**ACPI
事件**与唤醒。

| 功能                      | 说明                                                                            |
| ----------------------- | ----------------------------------------------------------------------------- |
| **电池管理（Smart Battery）** | 通过 SMBus 与电池内的**电量计芯片**通信，读电压、电流、温度、剩余容量、循环次数                                 |
| **充电控制**                | 恒流再恒压（CC/CV）、温度与电压保护；\*\*充电上限（养护模式）\*\*延长寿命；USB PD 协商功率                       |
| **热管理**                 | 读多个温度传感器，调风扇曲线，必要时通知 OS 降频，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》 |
| **与 ACPI 的接口**          | EC 通过**ACPI 方法与 GPE 事件**与 OS 交互（`_Qxx` 查询方法），EC 固件错误常导致睡眠唤醒或电量显示异常            |

表中两列：「功能」「说明」。**电量估算**：电量计通过**库仑计数与电压模型**估算
SOC，容量衰减（SOH）会使旧电池的电量跳变；**Linux
查看**：`/sys/class/power_supply/`、`upower
-d`、`powertop`；**Windows**：`powercfg /batteryreport`。EC
固件通常由厂商封闭维护，开源方案有 **Chrome OS EC**。

## ACPI 睡眠状态 S0ix 与 Modern Standby

| 状态                        | 含义                            | 特点                                                     |
| ------------------------- | ----------------------------- | ------------------------------------------------------ |
| **S0（工作）**                | 全部运行                          | 空闲时可进 C 状态                                             |
| **S3（挂起到内存）**             | 内存自刷新，其余断电                    | 功耗极低（毫瓦级），**恢复较慢**，依赖固件与驱动正确恢复                         |
| **S4（休眠）**                | 内存写入磁盘后断电                     | 零功耗，恢复最慢                                               |
| **S5（软关机）**               | 关机                            | —                                                      |
| **S0ix / Modern Standby** | **系统仍处于 S0**，但各设备与 SoC 进入深度空闲 | 类手机的**即时唤醒**，保持网络连接与后台任务，功耗介于 S0 与 S3 之间，**对设备驱动要求极高** |

表中三列：「状态」「含义」「特点」。**S0ix 要点**：需要**所有设备**（含 NVMe、WiFi、USB
控制器）都支持低功耗状态（D3、L1.2）才能让 SoC 到达最深的 **Package
C10 / SLP\_S0**；任何一个设备卡住就会**耗电（睡眠掉电）**。**排查**：Windows `powercfg
/sleepstudy`、`powercfg /energy`；Linux `cat
/sys/kernel/debug/pmc_core/slp_s0_residency_usec`、`/sys/power/mem_sleep`（`s2idle`
即 S0ix，`deep` 为 S3）。许多新机型**只提供 S0ix**，故驱动兼容性很重要。

## 手机 SoC 与大小核

手机 SoC 把 CPU、GPU、NPU、ISP、基带、DSP、内存控制器集成于一颗芯片。**CPU 通常为 big.LITTLE /
DynamIQ 异构**：

| 核类型                           | 特点         | 用途              |
| ----------------------------- | ---------- | --------------- |
| **超大核/大核（Prime/Performance）** | 宽发射、高频、高功耗 | 短时爆发：应用启动、游戏、拍照 |
| **中核**                        | 折中         | 持续中等负载          |
| **小核（Efficiency）**            | 窄、低频、极省电   | 后台、待机、轻负载       |

表中三列：「核类型」「特点」「用途」。**调度**：OS 的\*\*能耗感知调度（EAS，Linux；Android 的
uclamp）\*\*依据能量模型把任务放到「刚好够用」的核，高优先级前台任务上大核。**共享 L3 与 DSU
簇**管理频率域。**散热限制**：手机无风扇，**持续性能由热设计功耗约束**（几瓦），爆发后快速降频；跑分与持续性能差距大。见《[CPU
调度](/0730_Hardware_CPU_Scheduling)》《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》。**其他**：统一内存带宽低（LPDDR5X），NPU
能效高，**ISP** 负责影像处理，基带与调制解调器独立功耗。

## 嵌入式 SoC 启动与 BSP

**典型 Arm SoC 启动链**：

``` mermaid
flowchart LR
    ROM["Boot ROM：芯片内固化代码"] --> SPL["SPL / FSBL：初始化 DRAM"]
    SPL --> ATF["ARM Trusted Firmware：EL3 安全世界"]
    ATF --> UBOOT["U-Boot：加载内核、设备树"]
    UBOOT --> KERNEL["Linux 内核与根文件系统"]
```

图中：**Boot ROM** 从 eMMC、SD、SPI NOR、USB
等**按引脚或熔丝配置**的介质加载下一级；**SPL**（U-Boot
的精简阶段）因 SRAM 很小，先初始化 DRAM；**TF-A** 提供安全监控（PSCI 电源管理）；**U-Boot**
读取**设备树（DTB）**与内核。**安全启动**：每级验证下一级签名，根公钥哈希写入**熔丝**，见《[硬件信任根](/0768_Hardware_Security_Trust)》。

**BSP（Board Support Package）**：为某块板子提供的软件包，包含：

| 组成             | 内容                                    |
| -------------- | ------------------------------------- |
| **引导加载器**      | U-Boot 及其板级配置、DRAM 参数                 |
| **设备树**        | 描述外设地址、中断、时钟、引脚复用，Linux 靠它识别硬件        |
| **内核与驱动**      | 厂商内核分支、外设驱动（显示、摄像头、无线）                |
| **根文件系统与构建系统** | **Yocto/OpenEmbedded、Buildroot** 生成镜像 |
| **烧录与升级**      | 烧写工具（USB/UART）、OTA A/B 分区             |

表中两列：「组成」「内容」。**实践建议**：先用**串口（UART）控制台**看启动日志；DRAM
训练参数错误是新板最常见的启动失败；**尽量上游化**（主线内核与
U-Boot），减少厂商分支的维护负担；设备树的引脚复用和电源时序错误会导致外设不工作，见《[设备驱动模型](/0772_Hardware_OS_Driver)》。

## 相关文章

  - 外设接口见《[外设接口](/0770_Hardware_Peripheral_Interface)》；固件基础见《[固件与
    ACPI](/0718_Hardware_Firmware_ACPI)》。

## Reference

  - ACPI 规范，Low Power S0 Idle 章节
  - [Linux Device
    Tree](https://docs.kernel.org/devicetree/index.html)；[U-Boot](https://docs.u-boot.org/)
  - [ARM Trusted Firmware-A](https://trustedfirmware-a.readthedocs.io/)
  - [Chromium
    EC](https://chromium.googlesource.com/chromiumos/platform/ec/)
