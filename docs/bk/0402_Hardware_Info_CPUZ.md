-----

| Title     | Hardware Info CPUZ                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:10:18Z`                               |
| Updated @ | `2026-11-29T12:10:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/402) |

-----

# CPU-Z 与 HWiNFO

**CPU-Z** 与 **HWiNFO** 是 Windows 平台上最常用的两款**硬件信息与传感器监控工具**：CPU-Z
小巧，专注于**静态规格**（处理器、缓存、主板、内存条参数）；HWiNFO
功能更全，提供详细的**实时传感器数据**（频率、温度、电压、功耗、限制原因）和日志记录。在
Linux 上对应的命令行工具见《[lscpu 与
lspci](/0401_Hardware_Info_Lscpu)》《[turbostat](/0399_Hardware_PMUs_Turbostat)》。整体介绍见《[硬件信息](/0400_Hardware_Info)》。

## 两款工具的定位

| 对比项   | CPU-Z                | HWiNFO                                  |
| ----- | -------------------- | --------------------------------------- |
| 主要用途  | 查看硬件**规格**           | 查看规格 + **实时监控** + 记录                    |
| 界面    | 小窗口，几个选项卡            | 摘要窗口 + 传感器窗口，信息非常多                      |
| 传感器监控 | 很少                   | **非常全面**：每核频率、温度、电压、功耗、风扇、电源状态          |
| 日志记录  | 无                    | 支持 CSV 日志、报警、共享内存供其他程序读取                |
| 内存条信息 | SPD 页面详细（时序、型号、频率表）  | 同样有，并显示实际运行参数                           |
| 附带功能  | 简单的 CPU 跑分与稳定性测试     | 无跑分，侧重监控                                |
| 同类工具  | GPU-Z（显卡）、CPU-Z 的移动版 | HWMonitor（同厂商简化版）、AIDA64、Core Temp、OCCT |

表中三列：「对比项」是维度，后两列是两款工具的对比。**CPU-Z 适合快速核对配置，HWiNFO
适合排查性能与温度问题**，两者经常一起使用。

## CPU-Z 各选项卡

| 选项卡                | 内容                                                                     | 怎么用                                                                                                                    |
| ------------------ | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **CPU**            | 型号、代号（Code Name）、工艺、核心数、线程数、当前核心频率与倍频、指令集（SSE、AVX2、AVX-512、AMX 等）、缓存容量 | 确认处理器型号与支持的指令集，见《[Intel CPU 代号与产品线](/0365_Hardware_CPU_Intel_Codename)》《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》 |
| **Caches**         | 各级缓存的大小、相联度、行大小                                                        | 与《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》对照                                                               |
| **Mainboard**      | 主板厂商、型号、芯片组、BIOS 版本与日期、PCIe 图形接口版本与链路速率                                | 核对主板与 BIOS，见《[查看 BIOS 版本](/0235_Windows_BIOSInfo)》；显卡链路在此处触发 `Render Test` 后可看到真实速率                                    |
| **Memory**         | 内存类型（DDR4 / DDR5）、容量、**通道数（Channels）**、**DRAM 频率**、时序                  | **确认是否双通道、是否开启 XMP**，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》                                                           |
| **SPD**            | 每个插槽内存条的型号、容量、频率表（JEDEC / XMP / EXPO）、时序、厂商                            | 查看内存条本身支持的规格                                                                                                           |
| **Graphics**       | 显卡型号、显存大小与类型                                                           | 核对显卡                                                                                                                   |
| **Bench / Stress** | 单线程与多线程 CPU 跑分、稳定性压力测试                                                 | 粗略比较性能，或检查超频稳定性                                                                                                        |

表中三列：「选项卡」是页面名称，「内容」是显示的信息，「怎么用」是常见用途。

### 两个常用检查

  - **是不是双通道**：Memory 选项卡的 `Channel #` 显示 `Dual`，说明启用了双通道；显示 `Single`
    说明只有一个通道在工作，带宽减半。
  - **内存是否运行在标称频率**：Memory 选项卡里 `DRAM Frequency` 是真实时钟，**数据速率 = 它的 2
    倍**（DDR 双倍数据速率）。例如显示 `2400 MHz` 表示 DDR5-4800，若内存条标称 DDR5-6000
    却显示 2400 MHz，说明没有在 BIOS 里开启 XMP / EXPO，见《[BIOS
    常用设置](/0344_X_BIOS_Settings)》。

$$ R = 2 \\times f\_{\\text{DRAM}} $$

其中 $R$ 是内存数据速率（MT/s），$f\_{\\text{DRAM}}$ 是 CPU-Z 显示的 DRAM
频率（MHz），详见《[DDR 与通道](/0372_Hardware_Memory_DDR)》。

## HWiNFO 的使用

### 两种启动模式

| 模式               | 说明                                |
| ---------------- | --------------------------------- |
| **Summary-only** | 只显示摘要窗口：CPU、主板、内存、显卡、磁盘的概览，不启动传感器 |
| **Sensors-only** | 只打开传感器窗口，实时监控，适合长时间记录             |
| 两者同时             | 启动时勾选两项即可                         |

表中两列：「模式」是启动选项，「说明」是内容。

### 传感器窗口中最有价值的数据

| 数据                                                    | 含义                | 用来判断什么                                                                       |
| ----------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------- |
| Core Clocks                                           | 每个核心的实时频率         | 是否跑到睿频，P-Core / E-Core 是否均衡，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》      |
| Core Temperatures、CPU Package Temperature             | 核心与封装温度           | 是否过热、距离 Tjmax 还有多少                                                           |
| CPU Package Power                                     | 处理器封装功耗           | 对照 PL1 / PL2，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》                          |
| **Power Limit Exceeded / Thermal Throttling**（性能限制原因） | 记录是否触发功耗墙、温度、电流限制 | **解释"为什么频率上不去"**                                                             |
| Core VIDs / Voltage                                   | 请求电压              | 超频与稳定性                                                                       |
| Effective Clock vs Bus Clock                          | 有效频率（考虑睡眠）与总线时钟   | 区分 `Avg_MHz` 与 `Bzy_MHz` 类似的概念，见《[turbostat](/0399_Hardware_PMUs_Turbostat)》 |
| GPU 温度、核心 / 显存频率、功耗、使用率                               | 显卡实时状态            | 配合《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》的 Windows 版本使用                |
| 硬盘温度、SMART                                            | 存储健康              | 提前发现故障，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》                         |
| 风扇转速、主板温度、VRM 温度                                      | 散热与供电状态           | 排查降频的物理原因                                                                    |

表中三列：「数据」是传感器项目，「含义」是说明，「用来判断什么」是用途。

### 记录日志做对比

1.  打开 Sensors 窗口；
2.  点击窗口底部的**记录（Log to file）** 图标，选择 CSV 文件；
3.  运行要测试的程序（游戏、渲染、编译、基准测试）；
4.  停止记录，用 Excel 或脚本绘制 **频率、温度、功耗随时间变化**的曲线。

典型的发现：

  - 性能随时间下降：**温度上升 → 降频**，或**功耗墙（PL1）生效**，见《[主频
    睿频与功耗](/0358_Hardware_CPU_Frequency)》。
  - 多次测试结果差异大：对比日志里的**起始温度、频率**。
  - 同一软件在不同电源模式下的差异：对比 PL1 / PL2 与频率。

## 其他常用的 Windows 工具

| 工具                     | 用途                                                                                                        |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| GPU-Z                  | 显卡详细规格与传感器，包含 PCIe 链路速率、显存类型与位宽、Resizable BAR 状态，见《[Resizable BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》 |
| HWMonitor              | HWiNFO 同类的简化监控工具                                                                                          |
| Core Temp              | 轻量的 CPU 温度监控                                                                                              |
| CrystalDiskInfo        | 硬盘 / SSD 的 SMART 与健康状态                                                                                    |
| Intel XTU / PTAT       | Intel 的调频、功耗与监控工具，见《[PTAT](/0328_Hardware_PTAT)》                                                          |
| Coreinfo（Sysinternals） | 命令行显示 CPU 的核心、缓存、NUMA 拓扑，对应 Linux 的 `lscpu -e`                                                            |
| 任务管理器                  | 快速查看 CPU / 内存 / GPU / NPU 利用率，见《[NPU](/0367_Hardware_CPU_Intel_NPU)》                                      |

表中两列：「工具」是名称，「用途」是功能。

## 注意事项

| 事项               | 说明                                   |
| ---------------- | ------------------------------------ |
| 需要管理员权限          | 读取传感器要加载内核驱动，需要以管理员运行                |
| 只从官方渠道下载         | 这类工具常被仿冒，应使用官网下载                     |
| 不同传感器读数可能不同      | 同一温度，不同软件显示可能差几度，以多个来源交叉验证           |
| 传感器轮询本身有开销       | 采样间隔过短会略微影响性能测试，通常 1\~2 秒即可          |
| 与反作弊软件冲突         | 部分游戏的反作弊会阻止传感器驱动，测试前先关闭              |
| 虚拟机里读数不准         | 虚拟机不暴露真实传感器，需要在物理机上使用                |
| 显示的最大温度、频率只是历史极值 | 区分"当前值 / 最小值 / 最大值 / 平均值"，不要把最大值当当前值 |

表中两列：「事项」是注意点，「说明」是原因与建议。

## 典型使用流程：性能没有达到预期

1.  **CPU-Z → CPU / Caches**：确认处理器型号、指令集、缓存正常识别。
2.  **CPU-Z → Memory**：确认**双通道**、频率是否开启了 XMP / EXPO，见《[DDR
    与通道](/0372_Hardware_Memory_DDR)》。
3.  **CPU-Z → Mainboard**：确认 BIOS 版本、PCIe 链路速率（对显卡点 `?` 触发渲染测试查看）。
4.  **HWiNFO Sensors**：跑负载，观察**频率、温度、功耗以及性能限制原因**。
5.  根据结果调整：改 BIOS 设置（见《[BIOS 常用设置](/0344_X_BIOS_Settings)》）、改善散热、调整电源模式。

## Reference

  - [CPU-Z - CPUID](https://www.cpuid.com/softwares/cpu-z.html)
  - [HWiNFO - 官方网站](https://www.hwinfo.com/)
  - [GPU-Z - TechPowerUp](https://www.techpowerup.com/gpuz/)
  - [Coreinfo -
    Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/coreinfo)
