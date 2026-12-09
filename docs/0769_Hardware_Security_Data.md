---
Title | Hardware Security Data
-- | --
Created @ | `2026-12-09T10:53:02Z`
Updated @| `2026-12-09T11:00:23Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/769)

---
# 数据安全：磁盘加密与安全擦除

存储设备上的数据要在**静止时加密**，在**退役时可靠销毁**。本文讲磁盘加密与硬件加速（全盘加密、自加密盘、AES-NI），以及安全擦除与数据残留。信任根基础见《[硬件信任根](/0768_Hardware_Security_Trust)》，存储介质见《[存储高级](/0734_Hardware_Storage_Advanced)》。

## 磁盘加密与硬件加速

| 方案 | 层次 | 说明 |
| -- | -- | -- |
| **软件全盘加密** | 操作系统块层 | Linux **dm-crypt/LUKS**、Windows **BitLocker**、macOS **FileVault**；用 **AES-XTS** 模式，密钥由口令、TPM 或密钥文件保护 |
| **自加密盘（SED，Opal）** | SSD 控制器内部 | 盘内硬件 AES 引擎，**加密对主机透明且几乎无性能损失**；密钥由 **TCG Opal** 协议管理，口令或 TPM 解锁 |
| **文件系统级加密** | 文件系统 | fscrypt（ext4/F2FS）、eCryptfs，按目录或文件加密，可多用户不同密钥 |
| **应用与数据库加密** | 应用层 | 表空间加密、对象存储的服务端加密（SSE） |

表中三列：「方案」「层次」「说明」。**为什么用 XTS**：磁盘扇区需要**原地加密、长度不变**，XTS 用扇区号作为调整值（tweak），相同明文在不同扇区加密结果不同；但它**不提供完整性认证**，攻击者可篡改密文使明文随机损坏。需要完整性用 **dm-integrity + AEAD** 或文件系统自带校验，见《[数据完整性](/0722_Hardware_Data_Integrity)》。**硬件加速**：现代 CPU 的 **AES-NI** 使 XTS 吞吐达每核数 GB/s，软件全盘加密的开销通常在个位数百分比，NVMe 高速盘上要关注 CPU 占用；见《[专用指令 AES-NI CLMUL SHA BMI](/0727_Hardware_CPU_Evolution)》。**SED 的注意**：部分早期固件实现有缺陷（只靠盘内加密、密钥管理薄弱），敏感场景建议**软件加密叠加**或确认固件审计；密钥保存在 TPM 并绑定启动状态，可抵御「拔盘离线读取」，**不抵御**运行中的内存提取，见《[硬件信任根](/0768_Hardware_Security_Trust)》。

**密钥管理要点**：密钥与数据分离（密钥封装层次，更换口令不必重加密数据）；备份恢复密钥并**离线保管**；服务器大规模场景用 KMIP 或云 KMS；笔记本启用**预启动认证**或 TPM+PIN。

## 安全擦除与数据残留

**数据残留**：普通删除只改文件系统元数据，数据仍在介质上；SSD 还有**过度配置区、磨损均衡留下的旧副本**，用户态覆盖写**不保证**覆盖到所有物理位置。

| 方法 | 适用 | 说明 |
| -- | -- | -- |
| **覆盖写（`shred`、`dd`）** | HDD | 一遍随机或零写通常足够；对 SSD **不可靠** |
| **ATA Secure Erase / Enhanced Erase** | HDD/SATA SSD | 固件命令，擦除包括重映射区 |
| **NVMe Format（SES）与 Sanitize** | NVMe SSD | `nvme format -s1/-s2`；**Sanitize（块擦除、加密擦除、覆盖）**可擦除全部包括缓存 |
| **加密擦除（Crypto Erase）** | SED 或全盘加密 | **销毁密钥**即让数据不可恢复，**秒级完成**，是 SSD 的首选 |
| **TRIM/Discard** | SSD | 只提示不再使用，**不是**安全擦除 |
| **物理销毁** | 报废介质 | 消磁（HDD）、粉碎、熔化；最高密级场景 |

表中三列：「方法」「适用」「说明」。**标准**：**NIST SP 800-88** 把净化分为 Clear、Purge、Destroy 三级，按数据敏感度选；操作后要**验证**（读回抽查）并留存记录。**实践**：新盘从一开始就启用全盘加密，则退役只需销毁密钥；云盘依赖提供商的加密擦除保证与合规证明；容错场景下 RAID 与副本也要**逐一**处理。

## 相关文章

- 固件与可信启动见《[硬件信任根](/0768_Hardware_Security_Trust)》；存储运维见《[存储运维](/0735_Hardware_Storage_Operations)》。

## Reference

- NIST SP 800-88 Rev.1, *Guidelines for Media Sanitization*
- [Linux dm-crypt / LUKS](https://gitlab.com/cryptsetup/cryptsetup)
- TCG Storage Opal SSC 规范

