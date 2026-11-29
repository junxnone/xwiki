-----

| Title     | Hardware Info                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:10:13Z`                               |
| Updated @ | `2026-11-29T12:10:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/400) |

-----

# 硬件信息

排查性能问题、确认兼容性、提交 bug 报告、采购选型时，都需要先**弄清楚一台机器到底是什么配置**：CPU
型号和核心数、内存频率与通道、主板和 BIOS 版本、PCIe
设备、硬盘、显卡……本文整理在 Linux、Windows、macOS
上查看各类硬件信息的方法，具体的详细用法见《[lscpu
与 lspci](/0401_Hardware_Info_Lscpu)》《[CPU-Z 与
HWiNFO](/0402_Hardware_Info_CPUZ)》。

## 信息从哪里来

``` mermaid
flowchart TB
    HW["硬件"] --> CPUID["CPUID 指令<br/>CPU 型号、特性、缓存"]
    HW --> SMBIOS["SMBIOS / DMI 表<br/>固件提供：主板、BIOS、内存条、序列号"]
    HW --> ACPI["ACPI 表<br/>电源、设备、拓扑（NUMA、核心）"]
    HW --> PCI["PCI / PCIe 配置空间<br/>设备 ID、链路速率"]
    HW --> SENS["传感器 / MSR / 总线<br/>温度、电压、功耗、风扇"]
    CPUID --> OS["操作系统内核"]
    SMBIOS --> OS
    ACPI --> OS
    PCI --> OS
    SENS --> OS
    OS --> TOOL["各类工具<br/>lscpu · lspci · dmidecode · msinfo32 · CPU-Z"]
```

图中：

  - **CPUID**：处理器自己报告型号、指令集和缓存，见《[CPU 特性检测
    cpuid](/0388_Hardware_SIMD_CPUID)》。
  - **SMBIOS /
    DMI**：**固件**在内存里留下的一组表，记录主板、BIOS、内存条、机箱等信息，`dmidecode`、`wmic`、`Get-CimInstance`
    读的就是它，见《[查看 BIOS 版本](/0235_Windows_BIOSInfo)》。
  - **ACPI**：描述电源管理、设备和拓扑，如 NUMA 节点、核心与缓存的关系。
  - **PCI / PCIe 配置空间**：每个 PCIe 设备都有一块配置空间，包含厂商 ID、设备 ID
    以及当前链路速率，见《[PCIe 基础](/0342_Hardware_PCIe)》。
  - **传感器 / MSR**：温度、电压、功耗、风扇转速，由主板芯片、CPU 内部寄存器提供，见《[RAPL
    功耗](/0398_Hardware_PMUs_RAPL)》。
  - 各类工具本质上都是在读这几个来源，再按人类可读的格式展示。

## 按信息类型查看

| 想了解               | Linux                                                     | Windows                                          | macOS                                                                |
| ----------------- | --------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------- |
| CPU（型号、核数、频率、指令集） | `lscpu`、`/proc/cpuinfo`                                   | 任务管理器、`msinfo32`、CPU-Z                           | `sysctl -a \| grep machdep.cpu`、`system_profiler SPHardwareDataType` |
| 缓存与拓扑             | `lscpu -C`、`lstopo`、`/sys/devices/system/cpu`             | CPU-Z、Coreinfo                                   | `sysctl hw.cachelinesize hw.l2cachesize`                             |
| 内存（容量、频率、通道、型号）   | `sudo dmidecode -t memory`、`free -h`                      | 任务管理器、CPU-Z（SPD / Memory）、`wmic memorychip`（已弃用） | `system_profiler SPMemoryDataType`                                   |
| 主板与 BIOS          | `sudo dmidecode -t baseboard -t bios`                     | `msinfo32`、`Get-CimInstance Win32_BaseBoard`     | `system_profiler SPHardwareDataType`                                 |
| PCIe 设备、链路速率      | `lspci -nn`、`lspci -vv`                                   | 设备管理器、HWiNFO                                     | `system_profiler SPPCIDataType`                                      |
| 存储                | `lsblk`、`nvme list`、`smartctl -a`                         | 磁盘管理、CrystalDiskInfo                             | `diskutil list`、`system_profiler SPStorageDataType`                  |
| GPU               | `lspci \| grep -i vga`、`nvidia-smi`、`clinfo`、`vulkaninfo` | 任务管理器、`dxdiag`、GPU-Z                             | `system_profiler SPDisplaysDataType`                                 |
| USB 设备            | `lsusb -t`                                                | 设备管理器                                            | `system_profiler SPUSBDataType`                                      |
| 传感器（温度、电压、风扇）     | `sensors`（lm-sensors）                                     | HWiNFO、HWMonitor                                 | `powermetrics`（需 root）                                               |
| 综合报告              | `sudo lshw`、`inxi -Fxz`、`hwinfo`                          | `msinfo32`、`dxdiag`                              | `system_profiler`                                                    |

表中四列：「想了解」是信息类型，后三列是在各操作系统里的常用命令或工具。Linux 里也有综合性的 `lshw`、`inxi`、`hwinfo`
一条命令输出大部分信息。

## 一条命令的综合信息

### Linux

``` bash
sudo lshw -short                          # 简要列出整机硬件树
inxi -Fxz                                 # 一屏看清 CPU、显卡、内存、磁盘、网络等（z 隐藏敏感信息）
sudo dmidecode -t system -t baseboard -t bios -t processor -t memory    # SMBIOS 信息
```

更多 Linux 下的硬件信息命令见 [Hardware Information
查看工具](https://junxnone.github.io/linux/#/0068_Tools_OS_HardwareInfo)。

### Windows

``` powershell
systeminfo                                                   # 系统与硬件摘要
Get-CimInstance Win32_Processor | Select Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed
Get-CimInstance Win32_PhysicalMemory | Select Manufacturer, Capacity, Speed, ConfiguredClockSpeed
Get-CimInstance Win32_BaseBoard | Select Manufacturer, Product
```

也可以用图形工具：`msinfo32`（系统信息）、`dxdiag`（DirectX 诊断，含显卡与显示信息）、任务管理器的"性能"页。

## 常见的"配置核对"检查清单

当一台机器的性能不符合预期时，可以按下表逐项核对：

| 检查项           | 怎么查                                   | 常见问题                                                                                                          |
| ------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| CPU 型号、核数、线程数 | `lscpu`                               | 超线程被关闭，或核数少于预期，见《[超线程](/0295_Hardware_CPU_HT)》                                                                |
| 实际运行频率        | `turbostat`、HWiNFO                    | 被功耗墙或温度限制，见《[turbostat](/0399_Hardware_PMUs_Turbostat)》                                                       |
| 内存频率与通道数      | `dmidecode -t memory`、CPU-Z           | 没开 XMP / EXPO，或只插了一条（单通道），见《[DDR 与通道](/0372_Hardware_Memory_DDR)》                                             |
| PCIe 链路速率与宽度  | `lspci -vv` 的 `LnkSta`                | 显卡或 SSD 降速、降宽，见《[PCIe 基础](/0342_Hardware_PCIe)》                                                               |
| 存储类型与健康       | `lsblk -d -o NAME,ROTA`、`smartctl`    | 以为是 SSD 实际是 HDD；SSD 接近寿命，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》                                        |
| BIOS 版本与设置    | `dmidecode -s bios-version`           | BIOS 太旧或设置被改，见《[BIOS 常用设置](/0344_X_BIOS_Settings)》                                                            |
| NUMA 与缓存拓扑    | `lscpu`、`numactl --hardware`、`lstopo` | 线程跨 NUMA 访存，见《[NUMA](/0158_Hardware_NUMA)》                                                                    |
| GPU 与驱动       | `nvidia-smi`、`clinfo`、`sycl-ls`       | 驱动版本不匹配、没识别到设备，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》《[Intel GPU 问题](/0154_Hardware_GPU_iGPU_Issues)》 |

表中三列：「检查项」是核对的内容，「怎么查」是命令或工具，「常见问题」是常发现的异常。

## 虚拟机与容器里的限制

  - **虚拟机**：看到的是**虚拟硬件**，CPU
    型号可能被屏蔽，频率、缓存、NUMA、传感器信息常不准确或缺失，要在**物理机**上做性能与硬件分析。
  - **容器**：`/proc/cpuinfo` 显示宿主机全部核心，**不反映 cgroup 的 CPU 限额**；程序应读取
    cgroup 限制（如 `/sys/fs/cgroup/cpu.max`）而不是 `nproc`/`lscpu`。
  - **云服务器**：厂商可能屏蔽 SMBIOS 或 MSR，部分工具无法读到真实型号。

## 提交问题时建议附带的信息

| 信息       | 命令                                     |
| -------- | -------------------------------------- |
| 处理器与指令集  | `lscpu`                                |
| 内存配置     | `sudo dmidecode -t memory`、`free -h`   |
| 主板与 BIOS | `sudo dmidecode -t baseboard -t bios`  |
| 内核与发行版   | `uname -a`、`cat /etc/os-release`       |
| PCIe 设备  | `lspci -nn`、对应设备的 `lspci -vv -s <BDF>` |
| 驱动与固件    | `lsmod`、`dmesg`、GPU 的驱动版本              |

表中两列：「信息」是类别，「命令」是获取方式。完整的信息可以让别人更快定位问题。

## 相关文章

  - 详细命令用法见《[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)》《[CPU-Z 与
    HWiNFO](/0402_Hardware_Info_CPUZ)》。
  - 性能与功耗监控见《[turbostat](/0399_Hardware_PMUs_Turbostat)》《[RAPL
    功耗](/0398_Hardware_PMUs_RAPL)》《[PTAT](/0328_Hardware_PTAT)》。

## Reference

  - [System Management BIOS (SMBIOS) -
    DMTF](https://www.dmtf.org/standards/smbios)
  - [dmidecode(8) - man
    page](https://man7.org/linux/man-pages/man8/dmidecode.8.html)
  - [inxi - GitHub](https://github.com/smxi/inxi)
  - [lshw - Hardware
    Lister](https://ezix.org/project/wiki/HardwareLiSter)
