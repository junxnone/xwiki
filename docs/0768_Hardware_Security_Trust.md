---
Title | Hardware Security Trust
-- | --
Created @ | `2026-12-09T10:52:55Z`
Updated @| `2026-12-09T11:00:17Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/768)

---
# 硬件可信：TPM 信任根 固件安全 内存加密与供应链

**可信计算**回答的问题是：这台机器**启动的是不是预期的软件**？数据**离开 CPU 后是否被保护**？硬件与固件**本身是否可信**？本文讲五项：TPM 与可信启动，硬件信任根，固件安全与 BMC 加固，内存加密与完整性，供应链安全。与启动链的关系见《[ACPI 设备树与安全启动](/0718_Hardware_Firmware_ACPI)》，机密计算见《[硬件调试与机密计算](/0729_Hardware_CPU_Debug)》，侧信道见《[CPU 侧信道](/0767_Hardware_Security_SideChannel)》。

## TPM 与可信启动

**TPM（Trusted Platform Module）**是一颗**安全芯片**（独立芯片 dTPM、固件实现的 fTPM 如 Intel PTT 与 AMD fTPM、虚拟 vTPM），提供：

| 能力 | 说明 |
| -- | -- |
| **安全存储密钥** | 密钥生成并**不出芯片**（私钥不导出），用于签名、解密 |
| **PCR（平台配置寄存器）** | 只能**扩展（extend）**不能直接写：$\text{PCR}_{\text{new}} = H(\text{PCR}_{\text{old}} \,\Vert\, \text{measurement})$，形成**度量链** |
| **密封（Seal）与解封（Unseal）** | 把数据（如磁盘密钥）绑定到**特定 PCR 值**，只有平台处于预期状态才能解封 |
| **远程证明（Attestation）** | TPM 用**证明密钥（AK）**对 PCR 值与随机数**签名**，让远程验证方确认平台状态 |
| **随机数与时钟、NV 存储** | 硬件随机数发生器、计数器、小型非易失存储 |
| 标准 | **TPM 2.0**（Windows 11 要求），TCG 规范 |

表中两列：「能力」「说明」。**度量启动（Measured Boot）**：每个启动阶段在**执行下一阶段之前**，先把它的哈希**扩展进 PCR**：

```mermaid
flowchart LR
    CRTM["核心信任根 CRTM/固件起点"] -->|"度量"| FW["UEFI 固件"]
    FW -->|"度量并扩展 PCR0-7"| BL["引导加载器"]
    BL -->|"度量并扩展 PCR4/8-9"| KRN["内核与 initrd"]
    KRN -->|"度量应用 IMA PCR10"| APP["应用与配置"]
```

图中：**度量链**使任何一环被篡改都会改变最终 PCR 值。**安全启动 vs 度量启动**：Secure Boot **阻止**未签名代码运行（强制）；Measured Boot **记录**运行了什么（审计与证明，并不阻止）。**典型应用**：**BitLocker 与 LUKS+TPM**（磁盘密钥密封在 PCR 上，启动链被篡改则无法自动解锁，Linux 用 `systemd-cryptenroll`、`clevis`）；**远程证明**（Keylime 持续验证服务器、机密计算的证明，见《[机密计算](/0729_Hardware_CPU_Debug)》）；**IMA（Linux 完整性度量架构）**度量文件；设备身份。**局限**：TPM 通常挂在慢速 LPC/SPI/I2C 总线，**不能抵御对总线的物理嗅探**（早期攻击者可截获未加密的 LPC/SPI 总线上的密钥，**TPM 2.0 的参数加密会话**可缓解）；**不防运行时漏洞**；PCR 值**脆弱**（固件更新会改变 PCR，需要重新密封，要有恢复密钥）。

## 硬件信任根

**信任根（Root of Trust, RoT）**是**无条件信任**的最小组件，信任链从这里延伸。分类：

| 信任根 | 作用 |
| -- | -- |
| **RTM（度量根）** | 启动时第一段代码（**不可变的 ROM 或经熔丝固定的**），度量下一阶段 |
| **RTS（存储根）** | 保护密钥（TPM、HSM、安全元件） |
| **RTV（验证根）/ RTU（更新根）** | 验证并更新固件签名 |
| **硅根（Silicon RoT）** | 芯片内置的**不可变启动 ROM + 一次性熔丝（OTP）里的公钥哈希**，验证第一阶段启动加载器签名 |

表中两列：「信任根」「作用」。**典型实现**：

| 平台 | 机制 |
| -- | -- |
| **Intel** | **Boot Guard**（用熔丝中的 OEM 公钥哈希验证 BIOS 初始启动块）、**ME（Management Engine）/ CSME**（独立微控制器，是 RoT 同时也是争议的攻击面）、**PFR（Platform Firmware Resiliency）**用 FPGA/CPLD 监控 BIOS 与 BMC 固件 |
| **AMD** | **PSP（Platform Security Processor，Arm 核）**作为 RoT，验证 BIOS，**Platform Secure Boot** |
| **Arm** | **TrustZone**（安全世界与普通世界）、**ARM TF-A**（可信固件）、PSA 认证 |
| **开放** | **OpenTitan**（开源硅 RoT）、**Google Titan**、**Microsoft Cerberus**、**AWS Nitro Security Chip**、**Apple Secure Enclave** |
| **服务器** | **DICE（Device Identifier Composition Engine）**——用设备唯一秘密与每层的度量**逐层派生密钥与身份**；**SPDM**（设备认证与证明协议，PCIe/NVMe 设备向主机证明身份，**CXL 与 GPU 的机密计算**依赖它） |

表中两列：「平台」「机制」。**设计原则**：RoT **小而不可变**、**默认拒绝**、**防回滚**（安全版本号，见《[固件升级与回滚流程](/0754_Hardware_Practice_Operations)》）、**密钥层级**与可吊销。**检查**：Linux 的 `/sys/class/tpm/`、`tpm2_pcrread`、`fwupdmgr security`（评估 HSI 安全等级）。

## 固件安全与 BMC 加固

固件（UEFI、BMC、设备固件）运行在**最高特权**且常**不可被 OS 监控**，是高价值目标（如 **BlackLotus**（绕过 Secure Boot 的 bootkit）、**LoJax**（UEFI rootkit）、**ThunderStrike**、BMC 的 **iLOBleed** 等真实事件）。

| 威胁 | 缓解 |
| -- | -- |
| **SPI 闪存写入** | 硬件写保护（`BIOS_CNTL`、`SMM_BWP`、**Intel BIOS Guard**、写保护跳线）、**固件更新必须签名验证** |
| **SMM（系统管理模式）漏洞** | SMM 代码以**最高权限**运行并对 OS 不可见；减少 SMM 代码、**SMM 隔离与 STM（SMI 传输监视器）**、W^X 保护；SMI 处理中**校验指针**（防权限提升） |
| **Secure Boot 绕过** | 及时更新 **dbx**（吊销列表），吊销被利用的 shim 与引导程序 |
| **供应链植入固件** | 固件度量与证明，签名验证 |
| **UEFI 变量与配置** | 保护 `SetupMode`、PK/KEK，管理员密码 |
| **DMA 攻击（Thunderbolt、PCIe 热插拔）** | **IOMMU**（启动早期即启用 **Pre-boot DMA protection**），见《[IOMMU](/0725_Hardware_CPU_Privilege)》 |
| **固件恢复** | 双固件备份、**PFR** 自动恢复 |

表中两列：「威胁」「缓解」。**BMC 加固**（BMC 是**带外**的完整计算机，一旦被攻破可远程控制主机，见《[BMC 与带外管理](/0445_Hardware_Management_BMC)》）：

| 措施 | 说明 |
| -- | -- |
| **网络隔离** | BMC 管理口接**专用管理网络**，**不暴露公网**，ACL/防火墙限制来源 |
| **账户与认证** | **修改默认口令**（admin/ADMIN 之类）、强密码、MFA、LDAP/AD 集成、最小权限角色 |
| **关闭不需要的服务** | IPMI over LAN（**IPMI 2.0 的 RAKP 认证有已知弱点**，可导出哈希离线破解）、Telnet、HTTP、未使用的 SNMP；优先用 **Redfish over HTTPS**，证书管理 |
| **固件更新** | 及时升级 BMC 固件修复漏洞，只用厂商签名固件，见《[固件升级与回滚流程](/0754_Hardware_Practice_Operations)》 |
| **日志与审计** | 集中收集 BMC SEL 与登录日志，异常告警 |
| **OpenBMC** | 开源 BMC 栈，便于审计与快速响应漏洞 |
| **KVM 与虚拟介质** | 限制访问、会话超时 |
| **自动化检查** | 机队扫描 BMC 版本与配置合规，见《[机队管理与固件合规](/0759_Hardware_Datacenter_Infra)》 |

表中两列：「措施」「说明」。

## 内存加密与完整性

**威胁**：物理攻击（冷启动攻击、总线嗅探、内存拆卸）、恶意 Hypervisor 或特权软件读取内存。

| 技术 | 说明 |
| -- | -- |
| **全内存加密（TME / TME-MK，Intel）** | **内存控制器**中的 **AES-XTS** 引擎用**每次启动随机生成的密钥**加密写出 DRAM 的所有数据，读时解密，**对软件透明**；**TME-MK / MKTME** 支持**多密钥**（每个租户一个密钥），用于 **TDX** |
| **SME / TSME（AMD）** | 安全内存加密：页表标志位选择加密（SME）或全部加密（**TSME**）；**SEV** 为每个 VM 一个密钥 |
| **Arm CCA / MTE** | Realm 内存加密；**MTE（内存标记扩展）**为指针与内存加 4 位标签，**检测内存安全错误**（不属于加密，但属于硬件安全） |
| **完整性与重放保护** | 仅加密不防**篡改与重放**（攻击者可以替换密文块）；**SEV-SNP**、**TDX**、**SGX** 增加**MAC 与版本计数器（Merkle 树）**，检测篡改与回滚，代价是容量与带宽开销 |
| **总线加密** | 如 CXL 的 **IDE（Integrity and Data Encryption）**、PCIe IDE、NVLink 加密，保护链路上的数据 |
| **性能代价** | 加密在内存控制器内流水化，**延迟增加数纳秒，带宽开销一般个位数百分比**；完整性（MAC、树）开销更大 |
| **存储静态加密** | 磁盘加密，见《[磁盘加密与硬件加速](/0769_Hardware_Security_Data)》 |

表中两列：「技术」「说明」。**局限**：内存加密保护**离开芯片的数据**，**不防**同一 CPU 上的**侧信道与软件漏洞**，见《[CPU 侧信道](/0767_Hardware_Security_SideChannel)》；密钥**由芯片内部生成与保存**，管理员不可导出（决定其对「云管理员」的威胁模型）；**冷启动攻击**因加密而失效。与机密计算的关系见《[硬件调试与机密计算](/0729_Hardware_CPU_Debug)》。

## 供应链安全与硬件木马

**硬件供应链**长且分散：芯片设计 IP → 晶圆厂 → 封测 → 板卡与整机 → 分销 → 运输 → 部署，每个环节都可能被篡改或夹带。

| 威胁 | 说明 |
| -- | -- |
| **硬件木马（Hardware Trojan）** | 在设计或制造阶段**植入的恶意电路**，通常**极小**，用特定触发条件激活（泄露密钥、禁用安全功能、后门），**难以检测**，因为芯片通过功能测试 |
| **假冒与翻新件** | 翻新或贴牌的芯片、内存、SSD、光模块，**可靠性与安全性不可信** |
| **固件与软件植入** | 出厂预装的固件、驱动被篡改（拦截运输时植入） |
| **第三方 IP 与开源组件** | 含漏洞或后门的 IP 核、库 |
| **运输与物流拦截** | 开箱前被改装（如网口附近加装植入物） |
| **关键部件单一来源** | 地缘政治与出口管制导致的供应中断 |

表中两列：「威胁」「说明」。**防御与管理**：

1. **可信采购**：从**授权渠道**采购；对敏感系统采用**可信供应商清单**；
2. **来料检查**：外观与封装检查，**X 射线、开盖与对比**用于高安全场景；核对序列号与厂商验证（防伪）；
3. **固件签名与度量**：**到货即核对固件哈希**，度量启动证明，见《[TPM 与可信启动](/0768_Hardware_Security_Trust)》；
4. **SBOM / FBOM（固件物料清单）**：知道固件里有哪些组件与版本，快速评估漏洞影响；
5. **安全设计**：**芯片内安全监测**、检测篡改的**传感器**、Chip ID 与证明（DICE）；
6. **验证与测试**：硬件木马检测（侧信道指纹、逻辑测试、逆向对比）；**形式验证**；
7. **多源与冗余**：关键位置双供应商、**异构冗余**（不同厂商的实现互相比较）；
8. **物流安全**：防拆封条、全程追踪、到货后**重刷固件**；
9. **标准与框架**：**NIST SP 800-161**（供应链风险管理）、**SCRM**、**OCP S.A.F.E.（安全固件评估）**、**CHIPS 与出口管制**合规。

**现实判断**：硬件木马的**公开确证案例很少**（有争议的报道），但**固件层面的供应链攻击与假冒件**是现实威胁；多数组织的优先级应是：**授权采购 → 固件基线与签名验证 → BMC 加固 → 度量启动与证明 → 监测**，见《[机队管理与固件合规](/0759_Hardware_Datacenter_Infra)》《[采购与生命周期](/0761_Hardware_Datacenter_Cost)》。

## 相关文章

- 数据保护见《[磁盘加密与硬件加速 安全擦除](/0769_Hardware_Security_Data)》；CPU 安全总览见《[CPU 安全](/0418_Hardware_CPU_Security)》。

## Reference

- [TCG TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/)
- [OpenTitan](https://opentitan.org/)
- [NIST SP 800-193: Platform Firmware Resiliency Guidelines](https://csrc.nist.gov/publications/detail/sp/800-193/final)
- [Open Compute Project S.A.F.E.](https://www.opencompute.org/)
- [Keylime](https://keylime.dev/)

