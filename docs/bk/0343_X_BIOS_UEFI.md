-----

| Title     | X BIOS UEFI                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:15:25Z`                               |
| Updated @ | `2026-11-29T11:15:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/343) |

-----

# UEFI

UEFI（Unified Extensible Firmware Interface，统一可扩展固件接口）是现代电脑的固件标准，取代了传统
BIOS。它和 BIOS、EFI 的区别与历史见《[BIOS](/0316_X_BIOS)》，本文关注 **UEFI
固件内部的启动阶段、分区与启动文件、Secure Boot
以及常用的查看和管理方式**。

## UEFI 在启动链中的位置

``` mermaid
flowchart LR
    PWR[上电] --> FW[UEFI 固件<br/>存放在 SPI 闪存]
    FW --> BM[UEFI Boot Manager<br/>读取启动项]
    BM --> ESP[ESP 分区<br/>EFI 目录下的 .efi 文件]
    ESP --> BL[引导加载程序<br/>GRUB / bootmgfw / systemd-boot]
    BL --> OS[操作系统内核]
```

图中：

  - **UEFI 固件**：存放在主板的 SPI 闪存中，上电后第一个运行，负责初始化硬件。
  - **Boot Manager**：UEFI 内置的启动管理器，按 `BootOrder` 变量依次尝试启动项。
  - **ESP**（EFI System Partition）：一块 FAT 格式的分区，里面存放各系统的 `.efi` 引导程序。
  - **引导加载程序**：由 UEFI 直接加载的 `.efi` 程序，如 Windows 的 `bootmgfw.efi`、Linux 的
    GRUB 或 systemd-boot，再由它加载内核。
  - 阅读顺序从左到右：固件先初始化硬件，再交给启动管理器，最终把控制权交给操作系统。

## 固件内部的启动阶段（PI）

UEFI 规范只定义了固件与操作系统/引导程序之间的接口；**固件内部如何初始化硬件由 PI（Platform
Initialization）规范规定**，分为几个阶段。

``` mermaid
flowchart LR
    SEC[SEC<br/>安全验证阶段] --> PEI[PEI<br/>预 EFI 初始化]
    PEI --> DXE[DXE<br/>驱动执行环境]
    DXE --> BDS[BDS<br/>启动设备选择]
    BDS --> TSL[TSL<br/>瞬态系统加载]
    TSL --> RT[RT<br/>运行时服务]
```

图中：

  - **SEC**：CPU 刚上电，在缓存里（Cache-as-RAM）运行最早的代码，建立信任根，然后交给 PEI。
  - **PEI**：初始化内存控制器等最小硬件，使内存可用，并把平台信息传递给下一阶段（HOB）。
  - **DXE**：加载大量驱动，初始化 PCIe、USB、存储、显示等，并发布 Boot Services 和 Runtime
    Services。
  - **BDS**：读取启动项，选择启动设备，或进入固件设置界面。
  - **TSL**：引导加载程序或 UEFI 应用开始运行，此时仍可使用 Boot Services。
  - **RT**：操作系统调用 `ExitBootServices()` 后，Boot Services 消失，只保留 Runtime
    Services（读写 UEFI 变量、时间、复位等）。

## 关键概念

| 概念               | 说明                                                          |
| ---------------- | ----------------------------------------------------------- |
| ESP              | EFI 系统分区，FAT32，类型 GUID 为 EFI System；存放各系统的 `.efi` 程序        |
| GPT              | UEFI 推荐的分区表，突破 MBR 的 2 TB 与 4 个主分区限制                        |
| `.efi` 文件        | 采用 PE/COFF 格式的可执行程序，如 `\EFI\BOOT\BOOTX64.EFI` 是 x64 的默认引导文件 |
| UEFI 变量          | 存放在 NVRAM 的键值对，如 `BootOrder`、`Boot0001`、`SecureBoot`        |
| Boot Services    | 启动阶段可用的服务（内存分配、协议、事件），退出启动后不可用                              |
| Runtime Services | 操作系统运行期仍可用的服务（变量、时间、复位）                                     |
| CSM              | Compatibility Support Module，兼容传统 BIOS 启动，新平台逐渐移除           |
| UEFI Shell       | 固件自带的命令行环境，可运行 `.efi` 工具、编辑启动项                              |

表中两列：「概念」是术语，「说明」是它在 UEFI 体系中的角色。

## Secure Boot

Secure Boot 通过**签名校验**保证只有受信任的引导程序和驱动才能运行，防止引导型恶意软件。

``` mermaid
flowchart TB
    PK[PK<br/>平台密钥] -->|授权| KEK[KEK<br/>密钥交换密钥]
    KEK -->|授权更新| DB[db<br/>允许签名/哈希]
    KEK -->|授权更新| DBX[dbx<br/>禁止签名/哈希]
    DB -->|校验通过才加载| EFI[.efi 引导程序 / 驱动]
    DBX -->|命中则拒绝| EFI
```

图中：

  - **PK**：平台密钥，由主板或整机厂商持有，掌控整个信任体系，一般只有一把。
  - **KEK**：密钥交换密钥，被 PK 授权，用来更新下面两个数据库。
  - **db**：允许列表，存放受信任的证书或哈希（例如微软的 UEFI CA）。
  - **dbx**：撤销列表，存放被撤销的证书或哈希，用于封禁已知有问题的引导程序。
  - 加载 `.efi` 文件时，固件用 db 校验其签名，如果在 dbx 中命中则拒绝；校验失败就不会启动。

常见影响：Windows 11 要求开启 Secure Boot；在 Linux 上使用第三方内核模块（如部分显卡驱动）时，可能需要签名或
MOK（Machine Owner Key）登记。

## 常用命令

### Linux

``` bash
# 是否以 UEFI 方式启动（存在该目录即为 UEFI）
ls /sys/firmware/efi

# 查看和管理启动项
sudo efibootmgr -v

# 查看 Secure Boot 状态
mokutil --sb-state

# 查看 ESP 挂载点
findmnt /boot/efi
```

### Windows

``` bat
:: 系统信息中查看 "BIOS 模式" 与 "安全启动状态"
msinfo32

:: 查看启动项
bcdedit /enum firmware
```

在 `msinfo32` 中，**BIOS 模式** 显示 `UEFI` 表示以 UEFI 启动，显示 `传统` 表示 CSM/传统 BIOS
启动。

## 常见问题

| 现象               | 原因                    | 处理                                  |
| ---------------- | --------------------- | ----------------------------------- |
| 装完系统找不到启动项       | ESP 里没有 `.efi` 或启动项丢失 | 用 `efibootmgr` 重建，或修复引导             |
| 无法安装 Linux/第三方系统 | Secure Boot 拒绝未签名引导程序 | 使用已签名的发行版引导，或在 BIOS 中关闭 Secure Boot |
| 系统盘改为 UEFI 后不启动  | 磁盘是 MBR 而非 GPT        | 转换为 GPT 并建立 ESP                     |
| 无法进入固件设置         | 启用了快速启动               | 通过系统的"高级启动"进入固件设置                   |

表中三列：「现象」是看到的问题，「原因」是根源，「处理」是常见做法。启动相关的 BIOS 选项见《[BIOS
常用设置](/0344_X_BIOS_Settings)》。

## Reference

  - [UEFI Specification](https://uefi.org/specifications)
  - [UEFI - Wikipedia](https://en.wikipedia.org/wiki/UEFI)
  - [Unified Extensible Firmware Interface -
    ArchWiki](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface)
  - [EDK II - TianoCore](https://www.tianocore.org/)
