---
Title | X BIOS Settings
-- | --
Created @ | `2026-11-29T11:15:27Z`
Updated @| `2026-11-29T11:15:27Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/344)

---
# BIOS 常用设置

BIOS（现多为 UEFI 固件）设置界面可以调整硬件的初始化方式、启动方式和性能策略。**不同厂商和主板的菜单名称、层级差别很大**，下面按功能整理最常用的选项，实际以自己主板的手册为准。固件本身的概念见《[BIOS](/0316_X_BIOS)》和《[UEFI](/0343_X_BIOS_UEFI)》。

## 进入 BIOS 设置

开机时反复按对应按键（也可以通过 Windows 的"高级启动"进入固件设置）：

| 厂商 / 设备类型 | 常见按键 |
| -- | -- |
| 多数台式机主板（华硕、技嘉、微星、华擎） | `Del` 或 `F2` |
| 联想 | `F2`、`Fn+F2`，部分机型有 Novo 键 |
| 惠普 | `Esc` 后选 `F10` |
| 戴尔 | `F2`，启动菜单为 `F12` |
| 华硕笔记本 | `F2` 或 `Esc` |
| 一次性启动菜单（选择 U 盘等） | 常见 `F12`、`F8`、`Esc` |

表中左列是设备厂商，右列是常见按键。启用了"快速启动"（Fast Boot）的电脑可能来不及响应按键，此时需要从系统里进入固件设置。

## 启动相关

| 选项 | 作用 | 建议 |
| -- | -- | -- |
| Boot Mode / UEFI / CSM（Legacy） | 选择以 UEFI 还是传统 BIOS 方式启动 | 新系统用 UEFI + GPT；装老系统才开 CSM |
| Secure Boot | 启动时校验引导程序签名 | Windows 11 要求开启；装 Linux/第三方系统遇到问题时可临时关闭 |
| Boot Priority / Boot Option | 启动设备顺序 | 把系统盘放第一位，装系统时临时调整 |
| Fast Boot | 跳过部分自检、加快启动 | 想要频繁进 BIOS 或用 USB 启动时先关闭 |
| Boot from USB / Network (PXE) | 允许 U 盘或网络启动 | 按需开启 |

表中三列：「选项」是常见菜单名，「作用」是它控制的行为，「建议」是常见的使用场景。

## 处理器与性能

| 选项 | 作用 | 影响 |
| -- | -- | -- |
| Intel Virtualization Technology (VT-x) | 硬件虚拟化 | 虚拟机、Docker 的 Hyper-V/KVM 加速需要开启 |
| Intel VT-d / IOMMU | I/O 虚拟化与 DMA 隔离 | 设备直通、部分安全功能需要 |
| Hyper-Threading | 超线程 | 关闭会减少逻辑核心数，部分场景下降低延迟波动 |
| Turbo Boost | 睿频加速 | 关闭可降低功耗与发热，但单核性能下降 |
| EIST / SpeedStep、C-States | 动态降频与深度休眠 | 开启更省电，关闭可降低延迟抖动 |
| Power Limit (PL1 / PL2) | 长时/短时功耗上限 | 影响持续性能与温度，常见于笔记本与迷你主机 |
| Performance / Hybrid 策略 | 大小核调度相关选项 | 影响 P-Core/E-Core 的使用 |

表中三列：「选项」是常见菜单名，「作用」是功能说明，「影响」是改动后的主要效果。涉及的概念可参见《[超线程](/0295_Hardware_CPU_HT)》《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》。

## 内存

| 选项 | 作用 | 说明 |
| -- | -- | -- |
| XMP / EXPO / DOCP | 载入内存条出厂超频配置 | 不开启时内存常按 JEDEC 默认频率运行，开启后达到标称频率 |
| Memory Frequency / Timings | 手动设置频率和时序 | 稳定性风险较大，需要测试 |
| Memory Remap / Above 4G | 内存地址空间重映射 | 配合大显存设备使用 |

表中三列：「选项」是常见菜单名，「作用」是功能，「说明」是使用要点。内存基础见《[Memory](/0004_Hardware_Memory)》。

## 存储与 PCIe

| 选项 | 作用 | 说明 |
| -- | -- | -- |
| SATA Mode：AHCI / RAID / IDE | SATA 控制器模式 | 一般选 AHCI；切换模式后已装好的 Windows 可能无法启动，需要先处理驱动 |
| VMD | Intel 卷管理设备，管理 NVMe 与 CPU 级 RAID | 开启后装系统需加载驱动，细节见《[VMD](/0319_X_BIOS_VMD)》 |
| Above 4G Decoding | 允许设备使用 4 GB 以上的地址空间 | 多块显卡、AI 加速卡、Resizable BAR 的前提 |
| Resizable BAR | 让 CPU 一次访问整块显存 | 见《[Resizable BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》 |
| PCIe Speed（Gen3/Gen4/Auto） | 手动指定 PCIe 代际 | 遇到链路不稳定时可降一代排查，见《[PCIe 基础](/0342_Hardware_PCIe)》 |

表中三列：「选项」是常见菜单名，「作用」是功能，「说明」是注意事项。

## 安全与电源管理

| 选项 | 作用 | 说明 |
| -- | -- | -- |
| TPM / fTPM / PTT | 平台可信模块 | Windows 11 要求开启；Intel 叫 PTT，AMD 叫 fTPM |
| Administrator / User Password | BIOS 设置密码 | 防止他人修改设置 |
| Wake on LAN | 通过网络唤醒 | 远程开机需要开启，同时要在系统网卡里允许 |
| Restore on AC Power Loss | 掉电恢复策略 | 选 Power On 可在来电后自动开机，服务器常用 |
| ErP / Deep Sleep | 超低待机功耗模式 | 开启后可能影响 USB 或网络唤醒 |

表中三列：「选项」是常见菜单名，「作用」是功能，「说明」是使用要点。

## 修改前后的建议

- **改动前记录原值**：用手机拍下原有设置，出问题可以快速还原。
- **一次只改一项**：便于定位是哪项导致问题。
- **超频类选项要谨慎**：不稳定可能导致蓝屏、数据损坏，必要时需要散热和电源支持。
- **恢复默认**：设置界面通常有 `Load Optimized Defaults`（F9），可一键还原。
- **无法开机时清除 CMOS**：断电后用主板上的跳线或短接排针，或取下纽扣电池几分钟，可把设置恢复为出厂默认。
- **更新 BIOS**：先查看当前版本，见《[查看 BIOS 版本](/0235_Windows_BIOSInfo)》；更新过程不要断电，务必使用主板厂商提供的固件。

## Reference

- [UEFI Specification](https://uefi.org/specifications)
- 各主板厂商官方手册（ASUS、Gigabyte、MSI、ASRock、Lenovo、Dell、HP）

