-----

| Title     | Hardware CPU Debug                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:48:06Z`                               |
| Updated @ | `2026-12-09T10:56:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/729) |

-----

# 硬件调试 JTAG DCI 与机密计算

板子点不亮、固件死机、内核早期崩溃时，系统本身没法打印日志，需要**硬件级调试接口**直接读写 CPU
内部状态。另一方面，云环境里要保护**使用中的数据**不被宿主机与云厂商窥探，催生了**机密计算**。本文讲
JTAG 与 DCI，以及 SGX、TDX、SEV 三类机密计算技术。

## 硬件调试 JTAG 与 DCI

**JTAG（IEEE 1149.1）**最初用于边界扫描测试，后成为调试标准接口：用 4 到 5 根线（TCK、TMS、TDI、TDO，可选
TRST）串联多个芯片，通过 TAP 状态机访问芯片的**调试与测试寄存器**。

| 能力     | 说明                                    |
| ------ | ------------------------------------- |
| 停止与单步  | 暂停 CPU、单步执行、读写寄存器与内存                  |
| 断点与观察点 | 硬件断点（有限数量）、数据访问观察点                    |
| 烧写     | 通过 JTAG 对闪存与固件编程（SPI 闪存常经由 CPU 或专用接口） |
| 边界扫描   | 检测板上焊接连通性                             |
| 多芯片链   | 多个设备串成一条链，用 IR 长度寻址                   |

表中两列：「能力」「说明」。**调试器与工具**：探针（J-Link、ULINK、OpenOCD 配合 FTDI 适配器、Lauterbach
TRACE32、Intel System Debugger）加上软件（GDB、OpenOCD）。Arm 平台常用 **SWD**（2 线）替代
JTAG，配合 **CoreSight** 提供多核调试与片上跟踪；RISC-V 有 **Debug Spec**，通过 DTM 暴露。

**x86 的 DCI（Direct Connect Interface）**：Intel 为 PC 与服务器提供的调试接口，可以**通过
USB 3.0 接口**（特定的调试线，DbC 即 USB debug class）对 CPU 做 JTAG
级调试，而不需要专用探针连接器；**Intel Trace Hub**
收集片上跟踪。对厂商**普通用户通常不开放**（需要授权与解锁）。**其他调试途径**：

| 途径               | 说明                                                                    |
| ---------------- | --------------------------------------------------------------------- |
| **串口控制台**（UART）  | 固件与内核早期日志，最常用，也最可靠                                                    |
| POST code 与诊断灯   | BIOS 阶段的进度码                                                           |
| 内核调试（kgdb、kdump） | 软件级，需要系统已启动                                                           |
| BMC 的串口重定向与 KVM  | 见《[BMC 与带外管理](/0445_Hardware_Management_BMC)》                         |
| 逻辑分析仪与示波器        | 观察总线与电源时序，见《[电源机箱风道与时钟复位](/0719_Hardware_Board_PowerClock)》           |
| 安全含义             | 调试接口是**攻击面**：量产设备应熔断或认证后才开启，见《[硬件信任根](/0768_Hardware_Security_Trust)》 |

表中两列：「途径」「说明」。

## 机密计算 SGX TDX SEV

**目标**：即使**操作系统、Hypervisor、云管理员甚至物理探测内存**也无法读取或篡改**正在使用中的数据**。技术上是在 CPU
内建立**受保护的执行环境（TEE）**，内存被加密与完整性保护，并支持**远程证明**（证明运行的代码与硬件确实可信）。

| 技术                                         | 厂商               | 保护粒度                            | 要点                                                                                              |
| ------------------------------------------ | ---------------- | ------------------------------- | ----------------------------------------------------------------------------------------------- |
| **SGX（Software Guard Extensions）**         | Intel            | 进程内的**飞地（enclave）**，应用中一小段代码与数据 | 受保护内存区域 EPC 容量有限（早期很小），**需要修改应用**拆分可信与不可信部分；多代存在侧信道攻击与缓解；在消费级 CPU 上已被移除，服务器上继续                  |
| **TDX（Trust Domain Extensions）**           | Intel            | **整个虚拟机**（信任域 TD）               | 在 VT-x 基础上，Hypervisor 被排除在 TCB 之外，内存用 MKTME 加密并有完整性保护；应用**无需修改**即可「抬升」运行；由 TDX Module（经签名的固件）管理 |
| **SEV / SEV-ES / SEV-SNP**                 | AMD              | **整个虚拟机**                       | 用内存控制器里的 AES 引擎加密每个 VM 的内存（每 VM 独立密钥）；**SEV-ES** 加密寄存器状态；**SEV-SNP** 再加入内存完整性（防重放、重映射）与更强的证明    |
| **CCA（Confidential Compute Architecture）** | Arm              | 「领域（Realm）」VM                   | Armv9 的机密计算架构，由 RMM（Realm Management Monitor）管理                                                 |
| 其他                                         | NVIDIA H100 机密计算 | GPU 内存与传输加密                     | 让 GPU 工作负载纳入 TEE，见《[Hopper 与 Blackwell 架构](/0745_Hardware_GPU_LLM_Architecture)》                |

表中四列：「技术」「厂商」「保护粒度」「要点」。**核心机制**：

``` mermaid
flowchart LR
    APP["应用 / 客户机 OS"] --> TEE["受保护执行环境 TEE"]
    TEE --> ENC["内存加密引擎：写入 DRAM 前加密"]
    TEE --> ATT["远程证明：硬件签名度量值"]
    HV["Hypervisor / 云管理员"] -.->|"无法读取明文"| TEE
    ATT --> VER["验证方确认代码与平台可信后才下发密钥与数据"]
```

图中：TEE 内的数据在离开 CPU 封装、写入 DRAM 前由**内存加密引擎**加密；**远程证明**让数据所有者验证 TEE
的**度量值**（代码哈希）与平台固件版本，通过后才把密钥交给它。

**代价与局限**：

| 方面   | 说明                                                                                              |
| ---- | ----------------------------------------------------------------------------------------------- |
| 性能   | 内存加密与完整性检查有开销（多为个位数到约十几个百分点，取决于工作负载与实现）；I/O 需要经过共享（非保护）内存的**反弹缓冲**（bounce buffer），网络与存储密集场景代价较高 |
| 信任边界 | 信任**CPU 厂商**（微码、固件与证明服务）；TCB 比传统方案小但不为零                                                         |
| 侧信道  | 访问模式、缓存时序、页错误等**侧信道不一定被覆盖**（SGX 历史上受到多次此类攻击），见《[缓存侧信道](/0767_Hardware_Security_SideChannel)》    |
| 兼容性  | 需要平台、固件、Hypervisor 与客户机内核都支持（Linux 对 TDX、SEV-SNP 客户机有支持），云上以特定实例类型提供                            |
| 运维   | 调试受限（无法从宿主机检查 VM 内存），快照与迁移更复杂                                                                   |

表中两列：「方面」「说明」。**典型应用**：金融与医疗的隐私数据联合计算、跨组织的数据协作、AI
模型与权重保护、密钥管理。与其他安全机制的关系：Secure
Boot 保证**启动代码**可信（《[ACPI 设备树与安全启动](/0718_Hardware_Firmware_ACPI)》），TPM
提供度量与密封（《[TPM
与可信启动](/0768_Hardware_Security_Trust)》），机密计算保护**运行时的数据**。内存加密的更多形态见《[内存加密与完整性](/0768_Hardware_Security_Trust)》，CPU
虚拟化基础见《[CPU 虚拟化](/0417_Hardware_CPU_Virtualization)》。

## 相关文章

  - CPU 安全总览见《[CPU 安全](/0418_Hardware_CPU_Security)》；执行跟踪见《[CPU
    可靠性](/0728_Hardware_CPU_RAS)》。

## Reference

  - [Intel Trust Domain
    Extensions](https://www.intel.com/content/www/us/en/developer/tools/trust-domain-extensions/overview.html)
  - [AMD SEV-SNP White Paper](https://www.amd.com/en/developer/sev.html)
  - [Confidential Computing
    Consortium](https://confidentialcomputing.io/)
  - [IEEE 1149.1 JTAG - Wikipedia](https://en.wikipedia.org/wiki/JTAG)
