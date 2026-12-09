-----

| Title     | Hardware Firmware ACPI                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:46:43Z`                               |
| Updated @ | `2026-12-09T10:54:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/718) |

-----

# ACPI 设备树与安全启动

固件除了「把机器点亮」，还要向操作系统**描述硬件**（有哪些设备、怎样管电源），并保证**启动的代码可信**。本文讲三件事：ACPI
与设备树怎样描述硬件，Secure Boot 怎样用签名校验启动链，coreboot
等开源固件的定位。启动过程总览见《[启动流程](/0424_Hardware_Boot)》，UEFI
见《[UEFI](/0343_X_BIOS_UEFI)》。

## ACPI 与设备树

操作系统不能靠猜来发现硬件。两种主流的**硬件描述机制**：

| 机制                   | 常见平台                   | 形式                                      |
| -------------------- | ---------------------- | --------------------------------------- |
| **ACPI**             | x86 服务器与 PC，部分 Arm 服务器 | 固件提供一组二进制**表**与 **AML 字节码**（由内核里的解释器执行） |
| **设备树（Device Tree）** | 嵌入式 Arm、RISC-V         | 描述硬件的树形数据，编译成 `.dtb` 二进制，由引导程序传给内核      |

表中三列：「机制」是名称，「常见平台」是主要使用者，「形式」是数据的承载方式。

**ACPI 的主要内容**：

| 表           | 作用                                                     |
| ----------- | ------------------------------------------------------ |
| RSDP / XSDT | 入口，指向其他表                                               |
| MADT        | 中断控制器与 CPU 核心列表（APIC 拓扑）                               |
| FADT        | 电源管理的固定寄存器与睡眠状态入口                                      |
| DSDT / SSDT | 设备与方法的定义（AML），含电源状态、热区、设备的资源与 `_STA`、`_CRS`、`_PS0` 等方法 |
| SRAT / SLIT | NUMA 拓扑与距离，见《[NUMA](/0158_Hardware_NUMA)》              |
| HMAT        | 异构内存属性（延迟、带宽），见《[CXL](/0422_Hardware_Memory_CXL)》      |
| MCFG        | PCIe 配置空间的内存映射基址                                       |
| DMAR / IVRS | IOMMU 的描述，见《[IOMMU](/0725_Hardware_CPU_Privilege)》     |

表中两列：「表」是缩写，「作用」是承载的信息。ACPI 同时定义了**睡眠状态**（S0 到 S5）与**设备/CPU 电源状态**（D、C、P
状态，见《[功耗管理](/0415_Hardware_CPU_PowerMgmt)》），所以电源管理的很多行为由固件的 AML
决定。排查问题可用 `acpidump` 导出、`iasl -d` 反编译，在 Linux 的
`/sys/firmware/acpi/` 也能看到。

**设备树**：节点描述 CPU、内存、总线与外设，属性如
`compatible`（用来匹配驱动）、`reg`（地址与大小）、`interrupts`、`clocks`。内核启动时解析设备树并按
`compatible` 匹配驱动。设备树与 ACPI 的哲学差异：设备树是**静态数据**，ACPI
含**可执行代码**（更灵活，也更复杂、更易出固件缺陷）。

## Secure Boot 与固件签名

**Secure Boot** 是 UEFI 规范里的一项机制：固件只加载**签名可信**的启动组件，防止引导型恶意代码。

``` mermaid
flowchart LR
    ROT["固件信任根"] --> FW["UEFI 固件"]
    FW -->|"验证签名"| SHIM["引导加载器 shim"]
    SHIM -->|"验证签名"| GRUB["GRUB"]
    GRUB -->|"验证签名"| KERN["内核"]
    KERN -->|"验证签名"| MOD["内核模块"]
```

图中从固件到内核逐级验证，每一级用上一级信任的公钥验证下一级的签名，形成**信任链**。UEFI 变量里保存几类密钥库：

| 数据库              | 作用                    |
| ---------------- | --------------------- |
| PK（Platform Key） | 平台所有者的根密钥，控制可修改其他库的权限 |
| KEK              | 密钥交换密钥，授权更新 db 与 dbx  |
| db               | 允许的签名者证书或映像哈希         |
| dbx              | 吊销列表，禁止已知有漏洞的映像       |

表中两列：「数据库」是名称，「作用」是用途。Linux 发行版常用微软签名的 **shim**
作为第一级，再用发行版自己的密钥验证后续组件；用户自编译内核或驱动时需要**自己签名并登记
MOK**（Machine Owner Key）。常见问题：启用 Secure Boot
后第三方内核模块（如某些显卡驱动）无法加载，需签名；`dbx`
更新不及时会遗留已知漏洞的引导程序。与度量启动、TPM 的配合见《[TPM
与可信启动](/0768_Hardware_Security_Trust)》。

## coreboot 与开源固件

**coreboot** 是一个**最小化**的开源固件框架：只做硬件初始化（内存训练、PCIe 枚举等）然后把控制权交给
**payload**，payload 可以是 UEFI 实现（如 EDK II）、SeaBIOS、LinuxBoot、GRUB 等。

| 对比项  | 厂商 UEFI/BIOS | coreboot + payload                           |
| ---- | ------------ | -------------------------------------------- |
| 源码   | 通常闭源         | 开源，可审计                                       |
| 启动速度 | 取决于实现        | 通常更快，功能裁剪灵活                                  |
| 硬件支持 | 全面           | 依赖对具体主板的移植，部分平台需要二进制 blob（如 Intel FSP、内存初始化） |
| 典型应用 | PC、服务器       | Chromebook、部分服务器与开发板                         |

表中三列：「对比项」是维度，另两列为两种方案。相关项目：**LinuxBoot** 把 Linux 作为固件的一部分，**Open
Compute** 社区推动开放固件，**OpenBMC** 是 BMC 的开源固件（《[BMC
与带外管理](/0445_Hardware_Management_BMC)》）。选用开源固件的价值是可审计与可定制，但要接受硬件支持范围与维护成本。

## 相关文章

  - 更广义的固件与硬件安全见《[硬件信任根与固件安全](/0768_Hardware_Security_Trust)》。

## Reference

  - [ACPI Specification](https://uefi.org/specifications)
  - [Devicetree
    Specification](https://www.devicetree.org/specifications/)
  - [coreboot](https://www.coreboot.org/)
  - [UEFI Secure Boot - Linux Kernel
    documentation](https://docs.kernel.org/admin-guide/module-signing.html)
