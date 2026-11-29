-----

| Title     | Hardware Boot                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:39:34Z`                               |
| Updated @ | `2026-11-29T13:39:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/424) |

-----

# 启动流程

按下电源键到看见登录界面，中间发生了什么？**一次启动是一条由多级"引导程序"接力完成的链条**：每一级只负责把下一级加载起来并跳转过去，直到操作系统完全运行。了解这条链，才能理解
BIOS / UEFI 设置、启动慢、启动失败、安全启动、嵌入式 Linux
引导等问题。固件细节见《[UEFI](/0343_X_BIOS_UEFI)》《[BIOS](/0316_X_BIOS)》，设置见《[BIOS
常用设置](/0344_X_BIOS_Settings)》。

## 整体链条（x86 PC / 服务器）

``` mermaid
flowchart TB
    P["1 上电<br/>电源稳定，发出 Power Good，CPU 复位"] --> ME["2 安全处理器先行启动<br/>Intel ME / AMD PSP 校验并加载固件"]
    ME --> FW["3 固件 UEFI<br/>SEC → PEI（内存训练）→ DXE（驱动）→ BDS"]
    FW --> BL["4 引导加载程序<br/>GRUB / systemd-boot / Windows Boot Manager"]
    BL --> K["5 内核<br/>解压 · 初始化 CPU / 内存 / 设备 · 挂载 initramfs"]
    K --> I["6 用户空间初始化<br/>init / systemd 启动服务"]
    I --> L["7 登录界面 / 服务就绪"]
```

图中：

  - **步骤 1**：电源稳定后主板发出 **Power Good** 信号，CPU 离开复位状态，从固定的**复位向量**（x86 为
    `0xFFFFFFF0`，映射到 SPI 闪存里的固件）开始取指。
  - **步骤 2**：现代平台上，**独立的安全处理器**（Intel ME、AMD PSP）会**先于主 CPU**
    启动，负责校验固件签名（Boot Guard / Platform Secure
    Boot）。
  - **步骤 3**：UEFI 固件**初始化内存和硬件**，再选择启动设备，见下节。
  - **步骤 4\~6**：引导加载程序加载内核，内核初始化后挂载根文件系统，再由 `init` / `systemd` 启动各种服务。

## 固件阶段细分

| 阶段      | 工作                                                                | 耗时特点                                              |
| ------- | ----------------------------------------------------------------- | ------------------------------------------------- |
| **SEC** | CPU 在缓存里运行最早的代码（Cache-as-RAM），建立信任根                               | 很快                                                |
| **PEI** | **内存训练（Memory Training）**：校准 DRAM 的时序与信号，使内存可用；初始化最基本的芯片组         | **常占数秒**，高频、大容量、多条内存时更久                           |
| **DXE** | 加载大量驱动，初始化 PCIe、USB、存储、显示等，枚举设备，见《[PCIe 基础](/0342_Hardware_PCIe)》 | **服务器上设备多（RAID 卡、网卡、GPU 的 Option ROM），可能几十秒到几分钟** |
| **BDS** | 读取启动项，选择启动设备，或进入设置界面                                              | 很快                                                |

表中三列：「阶段」是名称，「工作」是做的事，「耗时特点」是时间占比。**服务器启动慢，主要慢在内存训练和设备初始化**，而不是操作系统。

## 内核阶段

| 步骤      | 说明                                                                                                                    |
| ------- | --------------------------------------------------------------------------------------------------------------------- |
| 解压内核    | 引导加载程序把压缩的内核镜像载入内存，自解压后跳转                                                                                             |
| 早期初始化   | 切换到 64 位长模式，建立页表，初始化中断、定时器、调度器，见《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》《[时钟与计时](/0427_Hardware_CPU_Timer)》 |
| 探测硬件    | 解析固件提供的 **ACPI 表**与设备树，识别 CPU 核心拓扑、NUMA、PCIe 设备，见《[NUMA](/0158_Hardware_NUMA)》                                        |
| 加载驱动    | 内置驱动与模块；用 **initramfs**（初始内存盘）里的驱动挂载根文件系统                                                                             |
| 挂载根文件系统 | 之后执行 `/sbin/init`（通常是 systemd）                                                                                        |

表中两列：「步骤」是内核启动的阶段，「说明」是内容。

## 用户空间启动

`systemd` 按依赖关系**并行**启动服务，并到达目标（`multi-user.target`、`graphical.target`）。

``` bash
systemd-analyze                              # 总耗时：firmware + loader + kernel + userspace
systemd-analyze blame | head                 # 哪些服务最慢
systemd-analyze critical-chain               # 关键路径
dmesg -T | less                              # 内核启动日志（带时间戳）
journalctl -b                                # 本次启动的完整日志
```

`systemd-analyze` 的输出会把总时间拆成 **firmware（固件）/ loader（引导程序）/ kernel /
userspace** 四段，**一眼看出慢在哪里**。

## 启动方式与分区

| 项目     | Legacy BIOS        | UEFI                                                |
| ------ | ------------------ | --------------------------------------------------- |
| 分区表    | MBR                | GPT                                                 |
| 引导位置   | 磁盘第一个扇区（MBR）里的引导代码 | **ESP 分区**里的 `.efi` 程序，见《[UEFI](/0343_X_BIOS_UEFI)》 |
| 引导程序选择 | 磁盘顺序               | UEFI 启动项（`BootOrder`），可以多系统共存                       |
| 安全     | 无校验                | **Secure Boot** 签名校验链                               |

表中三列：「项目」是方面，后两列是两种方式的对应内容。完整对比见《[BIOS](/0316_X_BIOS)》。

## 安全启动与可信启动

``` mermaid
flowchart LR
    R["硬件信任根<br/>固化在芯片里的公钥 / ROM"] --> F["校验 UEFI 固件签名"]
    F --> B["校验引导程序签名<br/>（Secure Boot）"]
    B --> K["校验内核与模块签名"]
    F -.度量.-> T["TPM：记录各阶段的哈希到 PCR"]
    B -.度量.-> T
    K -.度量.-> T
```

图中：

  - **Secure Boot（安全启动）**：每一级在加载下一级前**校验其数字签名**，签名不对则拒绝，防止被篡改的引导程序运行。
  - **度量启动（Measured Boot）**：每一级把下一级的**哈希值记录到 TPM 的 PCR
    寄存器**，之后可以向远端"证明"这台机器启动的软件是否可信（远程证明）。
  - 两者结合构成从硬件到内核的**信任链**，更多见《[CPU 安全与侧信道](/0418_Hardware_CPU_Security)》。

## 嵌入式与 Arm 平台的启动

没有 UEFI 的嵌入式设备通常是：

| 阶段                            | 说明                                  |
| ----------------------------- | ----------------------------------- |
| **Boot ROM**                  | 芯片内固化的第一级代码，从 eMMC / SD / SPI 加载下一级 |
| **SPL / TPL**                 | 很小的二级引导，**初始化 DRAM**，因为此时内存还不可用     |
| **U-Boot（或 ARM TF-A + UEFI）** | 完整的引导加载程序，提供命令行、网络启动、加载内核与设备树       |
| **内核 + 设备树（DTB）**             | 设备树描述硬件，替代 x86 的 ACPI               |
| **根文件系统**                     | initramfs 或挂载的存储                    |

表中两列：「阶段」是名称，「说明」是作用。服务器级 Arm 通常也使用 UEFI。

## 启动问题排查

| 现象                 | 可能位置                                    | 检查                                                             |
| ------------------ | --------------------------------------- | -------------------------------------------------------------- |
| 开机无显示、无自检声 / 灯     | 电源、内存、CPU 供电                            | 重新插拔内存、清除 CMOS、检查供电，见《[电源与供电](/0425_Hardware_Board_Power)》     |
| 停在固件界面 / 找不到启动设备   | 启动项丢失、ESP 损坏、分区表模式不匹配                   | 在 BIOS 里选择启动项；`efibootmgr` 修复，见《[UEFI](/0343_X_BIOS_UEFI)》     |
| 启动很慢，固件阶段占大头       | 内存训练、设备 Option ROM、网络启动超时               | 开启 Fast Boot；禁用不用的启动项（如 PXE）；检查内存配置                            |
| GRUB 报错 / 进入救援模式   | 引导程序或配置损坏                               | 用安装介质救援，重装 GRUB                                                |
| 内核 panic、挂载根文件系统失败 | initramfs 缺驱动、磁盘模式变化（AHCI / RAID / VMD） | 见《[VMD](/0319_X_BIOS_VMD)》《[BIOS 常用设置](/0344_X_BIOS_Settings)》 |
| 启动后设备缺失            | 驱动未加载、PCIe 链路训练失败                       | `dmesg`、`lspci`，见《[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)》  |
| 启动慢在 userspace     | 某个服务超时                                  | `systemd-analyze blame` / `critical-chain`                     |
| Secure Boot 拒绝启动   | 未签名的内核 / 驱动                             | 使用已签名版本，或登记 MOK，或关闭 Secure Boot                                |

表中三列：「现象」是症状，「可能位置」是所在阶段，「检查」是方法。Linux 的更多内核启动知识见 [Linux
RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap) 的"内核基础 →
启动流程"。

## Reference

  - [Booting process of Linux -
    Wikipedia](https://en.wikipedia.org/wiki/Booting_process_of_Linux)
  - [UEFI Boot Process -
    ArchWiki](https://wiki.archlinux.org/title/Arch_boot_process)
  - [Das U-Boot](https://u-boot.readthedocs.io/)
  - [systemd-analyze(1)](https://man7.org/linux/man-pages/man1/systemd-analyze.1.html)
