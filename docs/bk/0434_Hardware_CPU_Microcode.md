-----

| Title     | Hardware CPU Microcode                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:47:35Z`                               |
| Updated @ | `2026-11-29T13:47:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/434) |

-----

# 微码与固件更新

**微码（Microcode）** 是 CPU 内部的一层"固件"：现代 x86 处理器把复杂的 x86
指令翻译成内部的**微操作（uop）**，**这层翻译逻辑里有一部分是可以被修补的**。厂商可以发布微码更新来**修复
CPU 的 bug（勘误）、加入安全缓解措施、调整行为**，而不需要更换硬件。理解微码以及其他固件（BIOS /
UEFI、BMC、设备固件）的更新机制，对**稳定性、安全和性能**都很重要。相关：安全漏洞见《[CPU
安全与侧信道](/0418_Hardware_CPU_Security)》，BIOS
见《[UEFI](/0343_X_BIOS_UEFI)》《[BIOS 常用设置](/0344_X_BIOS_Settings)》。

## 微码是什么

``` mermaid
flowchart TB
    ISA["x86 指令（CISC，复杂）"] --> DEC["译码器"]
    DEC -->|"简单指令：硬连线译码"| UOP["微操作 uop 序列"]
    DEC -->|"复杂指令、特殊操作：查微码 ROM"| UC["微码序列器<br/>微码 ROM + 可更新的补丁 RAM"]
    UC --> UOP
    UOP --> EXE["乱序执行引擎"]
    PATCH["微码更新（补丁）<br/>BIOS 或操作系统在启动时加载"] -.覆盖.-> UC
```

图中：

  - 大多数常见指令由译码器**直接翻译**成
    uop；**复杂的指令（如字符串操作、某些系统指令）和异常处理由微码序列提供**，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》中的
    MSROM。
  - CPU 内有**固化的微码 ROM**，还有一块**可以加载补丁的
    RAM**。**微码更新就是把补丁加载进去，覆盖或修正某些微码序列**，也可以改变某些控制行为（如开关某个推测优化）。
  - **断电后补丁丢失**，所以**每次开机都要重新加载**：由 BIOS 在启动时加载，或由操作系统在内核启动早期加载。

## 微码能做什么、不能做什么

| 能做                                                                                             | 不能做                     |
| ---------------------------------------------------------------------------------------------- | ----------------------- |
| 修复**勘误（Errata）**：某些指令序列下的错误行为、挂死、数据错误                                                          | 不能增加新的硬件功能或新的执行单元       |
| 提供**安全缓解**：增加或启用新的控制位、屏障行为（IBRS、IBPB、`VERW` 清缓冲等），见《[CPU 安全与侧信道](/0418_Hardware_CPU_Security)》 | 不能修复所有硬件问题（有些漏洞要等新一代硅片） |
| 调整某些**性能 / 功耗参数**、禁用有问题的特性（如 Intel TSX、某些指令的推测）                                                | 不能改变物理频率上限等由硅片决定的特性     |
| 修改**少数复杂指令**的实现                                                                                | 不能改变简单指令的硬连线逻辑          |

表中两列：「能做」「不能做」是边界。**微码更新可能改变性能**：安全缓解通常会带来一定开销。

## 微码版本与识别

每个 CPU 都有**签名（Family-Model-Stepping）**，微码文件按这个签名对应：

``` bash
# 当前微码版本
grep -m1 microcode /proc/cpuinfo                        # microcode : 0x12b
lscpu | grep -i -E "model name|stepping|microcode"
sudo dmesg | grep -i microcode                          # 内核加载微码时的日志
# 例：microcode: Updated early from: 0x0000012a, date = 2023-09-12
#     microcode: Microcode Update Driver: v2.2.
```

| 项目                                        | 说明                                                                                                                                      |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `microcode` 版本号                           | 十六进制，如 `0x12b`；**越大一般越新**，不同 CPU 型号的编号不可比较                                                                                              |
| `dmesg` 的 `Updated early from ... to ...` | 说明内核已经在**早期**应用了更新                                                                                                                      |
| CPU 签名                                    | `cpuid` 的 Family / Model / Stepping，用来匹配微码文件，见《[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)》《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》 |

表中两列：「项目」是名称，「说明」是内容。

## 两条更新途径

| 途径                 | 做法                                          | 特点                                                                                |
| ------------------ | ------------------------------------------- | --------------------------------------------------------------------------------- |
| **BIOS / UEFI 更新** | 主板厂商把微码**打包进新的 BIOS 固件**，更新 BIOS 后每次开机由固件加载 | **最早生效**（启动初期），**对所有操作系统有效**（包括 Windows、Linux、虚拟化 Hypervisor）；需要等主板厂商发布，可能滞后或不再提供 |
| **操作系统加载**         | 内核启动早期（initramfs 阶段）从**微码包**里读取并加载到 CPU     | **无需更新 BIOS**，更新快、可回滚；**早于大多数内核代码，但晚于固件**；每次开机重新加载                                |

表中三列：「途径」是方式，「做法」是过程，「特点」是优缺点。**两者可以叠加**：系统加载的版本比 BIOS 的新时，**以较新的为准**。

### Linux 上的操作系统微码更新

``` bash
# Debian / Ubuntu
sudo apt install intel-microcode            # Intel 处理器（在 non-free / 受限仓库）
sudo apt install amd64-microcode            # AMD 处理器
# RHEL / Fedora
sudo dnf install microcode_ctl linux-firmware
# Arch
sudo pacman -S intel-ucode                  # 或 amd-ucode，并在引导程序配置中加载 initrd

sudo update-initramfs -u                    # 重新生成 initramfs，包含新微码
sudo reboot
```

要点：

  - 微码以**固件文件**形式存放：Intel 在 `/lib/firmware/intel-ucode/`，AMD 在
    `/lib/firmware/amd-ucode/`；
  - **"早期加载"**：把微码塞进 **initramfs**（或单独的 early
    initrd），内核在**解压后极早的阶段**加载，这样**后续的
    CPU 初始化和安全缓解**能看到新微码；
  - 也可以**运行时（晚期）加载**：`echo 1 | sudo tee
    /sys/devices/system/cpu/microcode/reload`，但**不推荐**，因为某些微码更新会改变 CPU
    特性标志，系统已经按旧标志初始化，可能出现不一致；
  - **云虚拟机**里**无法更新微码**，由宿主机负责。

## 微码更新与性能

| 情形          | 影响                                                                                                                                                                    |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **安全缓解类更新** | 可能引入性能损失：例如 Intel 的 **Downfall（GDS）** 微码缓解会显著降低 `gather` 指令的性能（对依赖 AVX 向量 gather 的程序影响明显），见《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》；**MDS / TAA 缓解**增加特权级切换的开销 |
| 勘误修复        | 通常无性能影响，提高稳定性                                                                                                                                                         |
| 禁用特性        | 如 TSX 被禁用，依赖它的程序要回退到普通锁，见《[原子操作与锁](/0409_Hardware_CPU_Atomics)》                                                                                                       |
| 偶发的**回归**   | 新微码可能引入新问题，**重要生产环境要灰度验证**                                                                                                                                            |

表中两列：「情形」是类别，「影响」是后果。**基准测试时必须记录微码版本**，否则不同机器、不同时间的结果不可比，见《[性能分析与基准](/0405_Hardware_Perf)》《[性能问题排查清单](/0423_Hardware_Practice_Troubleshooting)》。

## 其他固件

微码只是众多固件之一，整台机器上有一批需要管理的固件：

| 固件                        | 位置                                | 更新方式                                                                  |
| ------------------------- | --------------------------------- | --------------------------------------------------------------------- |
| **BIOS / UEFI**           | 主板 SPI 闪存                         | 厂商工具 / `fwupd` / BIOS 里的更新功能，见《[查看 BIOS 版本](/0235_Windows_BIOSInfo)》  |
| **CPU 微码**                | CPU 内（RAM，开机加载）                   | BIOS 或 OS，如上                                                          |
| **Intel ME / AMD PSP 固件** | 平台安全处理器                           | 通常随 BIOS 更新，见《[启动流程](/0424_Hardware_Boot)》                            |
| **BMC 固件**                | 服务器管理控制器                          | 厂商工具 / Redfish，见《[BMC IPMI 与 Redfish](/0445_Hardware_Management_BMC)》 |
| **NVMe / SSD 固件**         | 磁盘                                | `nvme fw-download`、厂商工具，见《[NVMe](/0378_Hardware_Storage_NVMe)》        |
| **网卡 / RAID 卡 / HBA 固件**  | 各适配器                              | 厂商工具 / `fwupd`                                                        |
| **GPU VBIOS / 固件**        | 显卡                                | 厂商工具；GPU 固件还包含在驱动包里，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》    |
| **PCIe 设备固件**             | 各设备                               | 厂商                                                                    |
| **内核固件包**                 | `linux-firmware`（`/lib/firmware`） | 系统包管理器，驱动加载设备时下发给设备                                                   |

表中三列：「固件」是类别，「位置」是存放处，「更新方式」是手段。

### 统一的固件更新：fwupd 与 LVFS

**LVFS（Linux Vendor Firmware Service）** 是许多厂商（Dell、Lenovo、HP、Intel
等）发布固件的平台，**`fwupd`** 是 Linux 上的更新客户端：

``` bash
sudo fwupdmgr refresh                        # 获取最新的固件元数据
sudo fwupdmgr get-devices                    # 列出支持更新的设备
sudo fwupdmgr get-updates                    # 查看可用更新
sudo fwupdmgr update                         # 应用更新（部分会在重启时执行）
fwupdmgr security                            # 平台安全评估（Secure Boot、TPM、固件保护等）
```

## 更新的风险与最佳实践

| 风险           | 说明                       | 做法                                                               |
| ------------ | ------------------------ | ---------------------------------------------------------------- |
| **更新中断导致变砖** | BIOS / 设备固件刷写时断电会使设备无法启动 | **接好电源**，笔记本接适配器；使用厂商推荐的方法；服务器用 BMC 的冗余固件区                       |
| **更新后不兼容**   | 新 BIOS 重置设置、影响外设兼容性      | **更新前记录 BIOS 设置**，见《[BIOS 常用设置](/0344_X_BIOS_Settings)》；更新后重新核对  |
| **性能回归**     | 缓解措施带来的损耗                | 灰度发布、前后对比基准                                                      |
| **无法回滚**     | 部分固件有防回滚保护（为了安全）         | 更新前确认不可回滚的后果                                                     |
| **来源不明**     | 非官方固件可能含恶意代码             | **只用厂商官方渠道**；启用 Secure Boot 与固件签名校验，见《[UEFI](/0343_X_BIOS_UEFI)》 |
| **多机一致性**    | 机房里固件版本不一致，行为不同          | 统一版本、用配置管理工具批量部署与审计                                              |

表中三列：「风险」是问题，「说明」是原因，「做法」是对策。

## 在运维中的建议

1.  **把微码和固件版本纳入资产管理**：定期用脚本收集 `microcode`、BIOS 版本、BMC 版本。
2.  **订阅厂商的安全公告**：Intel / AMD 的安全公告（如 INTEL-SA-xxxxx）会列出受影响的 CPU
    与对应微码版本，见《[CPU
    安全与侧信道](/0418_Hardware_CPU_Security)》。
3.  **生产环境分批更新**：先测试机、再小比例上线，同时监控性能与错误日志。
4.  **基准测试时固定版本**：报告里写明微码、BIOS、内核、缓解状态，见《[性能分析与基准](/0405_Hardware_Perf)》。
5.  **查看缓解状态**：`lscpu` 的 `Vulnerabilities` 与
    `/sys/devices/system/cpu/vulnerabilities/*`，确认微码更新后状态变为
    `Mitigation`。

## Reference

  - [Microcode - Wikipedia](https://en.wikipedia.org/wiki/Microcode)
  - [The Linux kernel documentation: Microcode
    loading](https://docs.kernel.org/arch/x86/microcode.html)
  - [Intel Processor Microcode Updates -
    GitHub](https://github.com/intel/Intel-Linux-Processor-Microcode-Data-Files)
  - [fwupd - Firmware Update Daemon](https://fwupd.org/)
  - [Linux Vendor Firmware Service](https://fwupd.org/lvfs/)
