-----

| Title     | Hardware Info Lscpu                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:10:16Z`                               |
| Updated @ | `2026-11-29T12:10:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/401) |

-----

# lscpu 与 lspci

**`lscpu`** 显示 CPU 的架构、核心拓扑、缓存、指令集等信息；**`lspci`** 列出系统中所有 **PCI / PCIe
设备**（显卡、网卡、NVMe 盘、USB 控制器等）及其链路状态。这两个命令是 Linux
下了解一台机器的硬件配置、排查性能问题时**最先使用的工具**。总览见《[硬件信息](/0400_Hardware_Info)》。

## lscpu

### 基本输出与字段解读

``` bash
lscpu
```

示例（节选）：

    Architecture:             x86_64
    CPU op-mode(s):           32-bit, 64-bit
    Byte Order:               Little Endian
    CPU(s):                   32
    On-line CPU(s) list:      0-31
    Vendor ID:                GenuineIntel
    Model name:               13th Gen Intel(R) Core(TM) i9-13900K
    CPU family:               6
    Model:                    183
    Thread(s) per core:       2
    Core(s) per socket:       24
    Socket(s):                1
    CPU max MHz:              5800.0000
    CPU min MHz:              800.0000
    L1d:                      896 KiB (24 instances)
    L2:                       32 MiB (12 instances)
    L3:                       36 MiB (1 instance)
    NUMA node(s):             1
    Flags:                    fpu vme ... sse4_2 avx avx2 fma ... avx_vnni ...
    Vulnerabilities:          ...

| 字段                                  | 含义               | 怎么用                                                                                         |
| ----------------------------------- | ---------------- | ------------------------------------------------------------------------------------------- |
| `Architecture`                      | 指令集架构            | `x86_64`、`aarch64`，见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》                               |
| `Byte Order`                        | 字节序              | 通常 Little Endian，见《[字节序](/0348_Hardware_Data_Endian)》                                       |
| `CPU(s)`                            | **逻辑 CPU 总数**    | \= Socket × 每 Socket 核心数 × 每核线程数（Hybrid 时不同，见下）                                             |
| `Thread(s) per core`                | 每核硬件线程数          | 2 表示开启超线程，见《[超线程](/0295_Hardware_CPU_HT)》                                                   |
| `Core(s) per socket`                | 每个 Socket 的物理核心数 | Hybrid 处理器里是 P-Core + E-Core 之和                                                             |
| `Socket(s)`                         | 物理 CPU 个数        | 多路服务器大于 1                                                                                   |
| `Model name`                        | 型号               | 到 Intel ARK 查规格，见《[Intel CPU 代号与产品线](/0365_Hardware_CPU_Intel_Codename)》                    |
| `CPU family` / `Model` / `Stepping` | 标识码              | 用于对应微架构、微码和已知问题                                                                             |
| `CPU max MHz` / `min MHz`           | 最大 / 最小频率        | 最大值通常是最高睿频，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》                                      |
| `L1d` / `L1i` / `L2` / `L3`         | 各级缓存**总**容量与实例数  | 括号里 `instances` 表示实例数，除以实例数得到每个缓存的大小，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》 |
| `NUMA node(s)`                      | NUMA 节点数         | 大于 1 要注意内存放置，见《[NUMA](/0158_Hardware_NUMA)》                                                 |
| `Flags`                             | **CPU 支持的特性标志**  | 检查 `avx2`、`avx512f`、`amx_tile`、`avx_vnni` 等，见下                                              |
| `Vulnerabilities`                   | 对已知 CPU 漏洞的缓解状态  | 评估缓解措施对性能的影响                                                                                |

表中三列：「字段」是输出里的项目，「含义」是说明，「怎么用」是读数时的要点。

### 常用选项

| 选项                 | 作用                                       | 示例                              |
| ------------------ | ---------------------------------------- | ------------------------------- |
| `-e`（`--extended`） | 每个逻辑 CPU 一行：CPU、核心、Socket、NUMA 节点、缓存共享情况 | `lscpu -e`                      |
| `-C`（`--caches`）   | 按缓存级别列出大小、相联度、行大小                        | `lscpu -C`                      |
| `-p`（`--parse`）    | 机器可读格式，方便脚本解析                            | `lscpu -p=CPU,CORE,SOCKET,NODE` |
| `-J`（`--json`）     | JSON 输出                                  | `lscpu -J`                      |
| `-x`（`--hex`）      | 以十六进制位掩码显示 CPU 集合                        | 用于配合 `taskset`                  |

表中三列：「选项」是写法，「作用」是功能，「示例」是用法。

### 看懂 `lscpu -e`

    CPU NODE SOCKET CORE L1d:L1i:L2:L3 ONLINE    MAXMHZ    MINMHZ
      0    0      0    0 0:0:0:0          yes 5800.0000  800.0000
      1    0      0    0 0:0:0:0          yes 5800.0000  800.0000
      2    0      0    1 4:4:1:0          yes 5800.0000  800.0000
     ...
     16    0      0    8 8:8:2:0          yes 4300.0000  800.0000

  - 同一个 `CORE` 编号的两个 `CPU`（如 0 和 1）是**超线程兄弟**。
  - `L1d:L1i:L2:L3` 的数字表示各级缓存的**实例编号**，**数字相同表示共享同一个缓存**，可看出哪些核心共享
    L2、L3。
  - `MAXMHZ` 不同（如 5800 与 4300）说明是 **Hybrid 架构里的 P-Core 与
    E-Core**，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》。

### 检查指令集支持

``` bash
lscpu | grep -o -w -E 'avx|avx2|fma|avx512[a-z_0-9]*|amx[a-z_0-9]*|avx_vnni' | sort -u
grep -o -w -E 'avx2|avx512f' /proc/cpuinfo | sort -u
```

标志的含义见《[AVX2 与
FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》《[VNNI](/0385_Hardware_SIMD_VNNI)》《[AMX](/0384_Hardware_SIMD_AMX)》，程序里的检测方法见《[CPU
特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》。

## lspci

### 基本用法

``` bash
lspci                      # 列出所有 PCI/PCIe 设备
lspci -nn                  # 同时显示 [厂商ID:设备ID]
lspci -tv                  # 树形显示拓扑
lspci -v                   # 详细信息（驱动、内存映射等）
lspci -vv -s 01:00.0       # 某个设备的完整信息（需要 root 才能看全）
lspci -k                   # 显示每个设备使用的内核驱动
```

示例：

    $ lspci -nn | grep -i -E "VGA|NVMe"
    01:00.0 VGA compatible controller [0300]: NVIDIA Corporation AD102 [GeForce RTX 4090] [10de:2684] (rev a1)
    02:00.0 Non-Volatile memory controller [0108]: Samsung Electronics Co Ltd NVMe SSD Controller [144d:a80c]

输出每行的格式：

| 部分                             | 含义                                                                  |
| ------------------------------ | ------------------------------------------------------------------- |
| `01:00.0`                      | **BDF**：`总线:设备.功能`，唯一标识一个 PCIe 功能，见《[PCIe 基础](/0342_Hardware_PCIe)》 |
| `VGA compatible controller`    | 设备类别（Class）                                                         |
| `[0300]`                       | 类别代码                                                                |
| `NVIDIA Corporation AD102 ...` | 厂商与设备名称（来自 pci.ids 数据库，运行 `update-pciids` 可更新）                      |
| `[10de:2684]`                  | **厂商 ID : 设备 ID**，常用于搜索与驱动匹配                                        |
| `(rev a1)`                     | 硬件版本号                                                               |

表中两列：「部分」是输出的一段，「含义」是说明。

### 看 PCIe 链路速率与宽度

排查 **GPU 或 NVMe 速度不达标**时最有用的信息在 `LnkCap` 与 `LnkSta`：

``` bash
sudo lspci -vv -s 01:00.0 | grep -E "LnkCap:|LnkSta:"
# LnkCap: Port #0, Speed 16GT/s, Width x16, ...
# LnkSta: Speed 16GT/s, Width x16
```

| 字段                         | 含义                                       |
| -------------------------- | ---------------------------------------- |
| `LnkCap`                   | 设备**能力**：支持的最大速率与宽度（如 16GT/s = Gen4，x16） |
| `LnkSta`                   | **当前状态**：实际协商出来的速率与宽度                    |
| `Speed 8GT/s (downgraded)` | 实际速率低于能力，**降速**                          |
| `Width x8 (downgraded)`    | 实际宽度低于能力，**降宽**                          |

速率与代际的对应：2.5 GT/s = Gen1，5 GT/s = Gen2，8 GT/s = Gen3，16 GT/s = Gen4，32
GT/s = Gen5，见《[PCIe 基础](/0342_Hardware_PCIe)》。出现 `downgraded` 的常见原因：

  - 插在了只有 x4 / x8 的插槽，或通道被其他设备分走；
  - 通过 PCH 的 DMI 连接，见《[主板 芯片组与总线](/0341_Hardware_Board_Chipset)》；
  - 某些设备**空闲时会降速省电**，需要在负载下再看一次 `LnkSta`；
  - 信号完整性问题、转接线、BIOS 设置，见《[BIOS 常用设置](/0344_X_BIOS_Settings)》。

### 判断设备的驱动与能力

``` bash
lspci -k -s 01:00.0
#   Kernel driver in use: nvidia
#   Kernel modules: nvidia_drm, nvidia
```

  - `Kernel driver in use` 为空，说明没有驱动绑定该设备；
  - 可以进一步看 `Capabilities` 里的 `MSI-X`、`Resizable BAR` 等，见《[Resizable
    BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》。

## 相关工具

| 工具                   | 用途                                                     |
| -------------------- | ------------------------------------------------------ |
| `lscpu`              | CPU 信息                                                 |
| `lspci`              | PCI / PCIe 设备                                          |
| `lsusb`              | USB 设备（`lsusb -t` 树形，可看速率）                             |
| `lsblk`              | 块设备与分区，`lsblk -d -o NAME,ROTA,SIZE,MODEL` 判断 HDD / SSD |
| `lsmem`              | 内存块信息                                                  |
| `lstopo`（hwloc）      | 图形化 / 文本展示 CPU、缓存、NUMA、PCIe 拓扑                         |
| `dmidecode`          | 固件 SMBIOS 表：主板、BIOS、内存条                                |
| `nvme list`          | NVMe 设备，见《[NVMe](/0378_Hardware_Storage_NVMe)》         |
| `numactl --hardware` | NUMA 节点、内存与距离，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》 |

表中两列：「工具」是命令，「用途」是功能。综合信息见《[硬件信息](/0400_Hardware_Info)》。

## 在脚本和容器中的注意事项

  - **输出格式随版本变化**：用 `lscpu -p` 或 `lscpu -J` 做解析，不要用 `grep` 匹配行文本。
  - **容器里** `lscpu` 显示的是宿主机的 CPU，不是容器配额；需要读取 cgroup 限制。
  - **虚拟机里**拓扑与缓存信息可能是虚拟的。
  - `lspci -vv` 的部分字段需要 root 才能看到。

## Reference

  - [lscpu(1) - Linux man
    page](https://man7.org/linux/man-pages/man1/lscpu.1.html)
  - [lspci(8) - Linux man
    page](https://man7.org/linux/man-pages/man8/lspci.8.html)
  - [The PCI ID Repository](https://pci-ids.ucw.cz/)
  - [Hardware Locality
    (hwloc)](https://www.open-mpi.org/projects/hwloc/)
  - [Linux
    硬件信息查看工具](https://junxnone.github.io/linux/#/0068_Tools_OS_HardwareInfo)
