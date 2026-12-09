---
Title | Hardware Security SideChannel
-- | --
Created @ | `2026-12-09T10:52:48Z`
Updated @| `2026-12-09T11:00:11Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/767)

---
# CPU 侧信道：Spectre Meltdown 缓解代价与缓存攻击

**侧信道**不破解算法，而是从**物理或微架构的副作用**（时间、缓存状态、功耗）推断秘密。2018 年披露的 **Spectre 与 Meltdown** 表明：CPU 的**推测执行**本身就是攻击面。本文讲三件事：两类漏洞的原理，缓解措施与性能代价，缓存侧信道（Prime+Probe 等）。基础见《[CPU 安全](/0418_Hardware_CPU_Security)》《[微架构核心机制](/0724_Hardware_CPU_Microarch_Core)》《[分支预测](/0219_Hardware_CPU_BP)》。

## Spectre 与 Meltdown 原理

**共同基础**：CPU **推测执行**错误路径上的指令，回滚时**架构状态**（寄存器、内存）被恢复，但**微架构状态**（缓存内容、预测器）**不回滚**。攻击者让受害者在推测路径上**访问秘密相关的地址**，再通过**缓存时序**把信息读出来。

**Meltdown（CVE-2017-5754，「流氓数据缓存加载」）**：用户态进程读内核地址，权限检查要到**退休阶段**才触发异常，**而在此之前的推测窗口里**，读出的内核数据可能已被后续依赖指令用来**索引一个探测数组**，在缓存里留下痕迹，再用 **Flush+Reload** 测量恢复秘密。影响：早期的 Intel（以及部分 Arm、IBM）核心；**AMD 不受影响**。

**Spectre（CVE-2017-5753 变体 1，CVE-2017-5715 变体 2）**：**训练分支预测器**使受害者在推测路径上执行攻击者想要的代码。

| 变体 | 机制 | 例子 |
| -- | -- | -- |
| **变体 1：边界检查绕过（Bounds Check Bypass）** | 先用合法索引训练条件分支「预测为真」，再传入越界索引，**推测地**执行越界读与基于读值的探测访问 | `if (x < size) y = probe[array[x] * 256];` |
| **变体 2：分支目标注入（Branch Target Injection）** | **毒化间接分支预测器（BTB）**，让受害者的间接跳转/调用推测地跳转到**攻击者选定的 gadget** | 跨进程、跨 VM、甚至跨内核边界 |
| **变体 4：推测存储绕过（SSB）** | load 越过目标地址未知的前序 store 读到**旧值** | — |
| **Spectre-RSB / Retbleed** | 毒化返回地址栈或利用 `ret` 的间接预测 | 绕过 retpoline |
| **MDS 家族（ZombieLoad、RIDL、Fallout）** | 推测期间从**微架构缓冲区**（Line Fill Buffer、Store Buffer、Load Port）读到其他线程或特权级的**残留数据** | 同核 SMT 兄弟线程最危险 |
| **L1TF（Foreshadow）** | 页表项 Present 位为 0 时，推测地用其中的物理地址从 **L1D** 读 | 攻击 SGX 与虚拟机 |
| **Downfall（GDS）、Inception、Zenbleed、Reptar** | 更多：gather 指令暴露向量寄存器残留、AMD 的 `vzeroupper` 推测错误等 | 持续有新发现 |

表中三列：「变体」「机制」「例子」。**典型利用流程**（Spectre v1）：

```mermaid
flowchart LR
    TRAIN["训练分支预测器：多次传入合法索引"] --> FLUSH["清空探测数组的缓存行 clflush"]
    FLUSH --> ATTACK["传入越界索引：CPU 推测执行越界读与探测访问"]
    ATTACK --> SQUASH["分支判定错误：架构状态回滚，缓存留痕"]
    SQUASH --> PROBE["逐一计时访问探测数组：命中的那条对应秘密字节"]
```

图中：缓存状态变化是**通道**；**每次只能泄露一个字节**，但可高速重复。**影响**：浏览器中的 JavaScript（高精度计时器被降低精度并引入站点隔离）、云里的跨租户攻击、内核与 SGX 的保密性。

## 缓解措施与性能代价

| 缓解 | 做法 | 代价 |
| -- | -- | -- |
| **KPTI / KAISER**（对付 Meltdown） | 用户态运行时**内核页表映射极少**（只保留入口），进入内核时切换页表 | 每次系统调用与中断切换 CR3；有 **PCID** 时代价较小，系统调用密集负载约几个百分点到更多（旧 CPU 无 PCID 时更高）；**新 CPU 已在硬件上修复，不需要** |
| **Retpoline**（对付 v2） | 编译器把间接跳转换成「返回」序列，让推测被**捕获在无害循环**里 | 间接调用变慢，函数调用密集的内核路径有几个百分点；Skylake 后因 RSB 下溢问题需配合其他措施 |
| **IBRS / eIBRS / STIBP / IBPB** | 微码提供的**间接分支限制**：IBRS 限制低特权级预测影响高特权级，**增强型 eIBRS 常开**，STIBP 防同核线程相互影响，IBPB 在上下文切换时**清空预测器** | IBRS 老实现开销很大；eIBRS 较小；IBPB 在进程切换时代价明显（可选择性启用） |
| **SSBD** | 禁止推测存储绕过 | 对部分负载有性能影响，按需启用（`prctl`、seccomp 默认策略） |
| **`lfence` / 序列化** | 在边界检查后插入屏障；`array_index_nospec` 用掩码代替依赖推测 | 热点路径影响可见；内核对特定位置手工加固 |
| **MDS 缓解：`VERW` 清缓冲区** | 在返回用户态/进入 VM 时用 `VERW` 指令**清除微架构缓冲区** | 每次权限切换增加数十到数百周期；**禁用 SMT** 是最彻底的做法（代价是少一半线程） |
| **L1D 刷新** | 进入 VM 前冲刷 L1D | 虚拟机切换开销 |
| **微码更新** | 提供上述新指令与行为 | 微码勘误与性能变化，见《[微码](/0434_Hardware_CPU_Microcode)》 |
| **硬件修复** | 新一代 CPU（Intel Cascade Lake/Ice Lake 后，AMD Zen 系的不同变体）在硅里修复部分漏洞 | 无软件代价，**这是长期方案** |
| **应用层** | 浏览器**站点隔离**、降低计时器精度；进程内 JIT 加固；**敏感操作使用恒定时间**算法 | — |

表中三列：「缓解」「做法」「代价」。**Linux 查看状态**：`cat /sys/devices/system/cpu/vulnerabilities/*`（每个漏洞显示 *Not affected*、*Mitigation: ...*、*Vulnerable*），`lscpu` 也列出；内核参数 `mitigations=off`（**关闭全部缓解，仅限隔离环境**）、`mitigations=auto,nosmt`、`spectre_v2=`、`mds=`、`l1tf=`；`spectre-meltdown-checker` 脚本检查。**代价的量级**：与负载强相关——**纯计算**几乎无影响；**系统调用与中断密集**（数据库、网络、文件服务）可达 **5% 到 30%**；**虚拟化与 I/O 密集**更明显；不同 CPU 世代差异大（新 CPU 硬件缓解后代价小）。**决策**：多租户与互联网暴露的系统**保持缓解开启**；单租户、可信代码、对性能极端敏感的 HPC 集群可评估关闭部分缓解，**但要有书面的风险评估**；基准测试时记录缓解状态，见《[基准结果统计与可复现性](/0751_Hardware_Perf_Benchmarks)》。

## 缓存侧信道 Prime+Probe

**缓存侧信道**利用**共享缓存的访问时间差**。主要技术：

| 技术 | 做法 | 前提 |
| -- | -- | -- |
| **Flush+Reload** | 攻击者与受害者**共享物理页**（共享库、页面去重）；攻击者 `clflush` 一条缓存行，等待后**计时重新访问**：快说明受害者在期间访问了它 | 需要共享内存；分辨度高（缓存行粒度） |
| **Prime+Probe** | **不需要共享内存**。攻击者**填满（prime）**某个缓存组（set），等受害者运行，再**逐条访问（probe）**自己的数据：**变慢的行说明被受害者驱逐了**，从而知道受害者访问了该组 | 需要知道缓存组映射（LLC 用物理地址哈希，可用大页简化）；噪声大，但可跨 VM |
| **Evict+Reload / Evict+Time** | 用驱逐代替 `clflush` | 无 `clflush` 权限时 |
| **Flush+Flush** | 测 `clflush` 本身的耗时 | 更隐蔽 |
| **其他共享资源通道** | **TLB**、分支预测器、**执行端口争用（PortSmash）**、内存总线（锁总线）、DRAM 行缓冲（DRAMA）、**功耗与频率**（Hertzbleed：功耗影响降频，把数据相关的功耗变成**远程可测的时间**）、**GPU 缓存** | SMT 共享核时端口与缓存通道更强 |

表中三列：「技术」「做法」「前提」。**典型受害者**：**AES 的 T-table 实现**（查表地址依赖密钥，缓存留痕泄露密钥，这是 **AES-NI 与恒定时间实现**被强调的原因，见《[专用指令 AES-NI CLMUL SHA BMI](/0727_Hardware_CPU_Evolution)》）、RSA 的平方乘法序列、键盘击键时序、JavaScript 数组访问。**防御**：

| 层面 | 方法 |
| -- | -- |
| **算法与实现** | **恒定时间**（无秘密依赖的分支与内存访问）、使用硬件加密指令、位切片实现 |
| **硬件与系统** | **缓存分区**（Intel CAT 给不同租户分隔 LLC，见《[缓存与带宽分配 RDT CAT](/0733_Hardware_Memory_Types)》）、**页着色**、禁用 SMT、**关闭页面去重（KSM）**、核绑定隔离租户、见《[核隔离](/0730_Hardware_CPU_Scheduling)》 |
| **随机化** | 缓存组映射随机化（研究，如 CEASER） |
| **检测** | 用 PMU 监测异常的缓存缺失模式（HexPADS 等），误报率高 |
| **云策略** | **独占物理核与整机**给敏感租户，**机密计算**（见《[硬件调试与机密计算](/0729_Hardware_CPU_Debug)》，但侧信道不一定被覆盖） |
| **降低时钟分辨率** | 浏览器与沙箱限制计时 API |

表中两列：「层面」「方法」。**判断风险**：侧信道攻击要求攻击者与受害者**共享某种微架构资源**（同核、同 LLC、同机器），所以**物理隔离**是最强防御；编写密码代码时用经过审计的库（libsodium、BoringSSL），不要自己实现，见《[哈希与签名](/0640_Network_Hash_Signature)》《[硬件信任根](/0768_Hardware_Security_Trust)》。

## 相关文章

- 推测执行机制见《[微架构核心机制](/0724_Hardware_CPU_Microarch_Core)》；CPU 安全总览见《[CPU 安全](/0418_Hardware_CPU_Security)》。

## Reference

- Kocher et al., *Spectre Attacks: Exploiting Speculative Execution*, S&P 2019；Lipp et al., *Meltdown*, USENIX Security 2018
- [Linux kernel: Hardware vulnerabilities](https://docs.kernel.org/admin-guide/hw-vuln/index.html)
- Yarom & Falkner, *FLUSH+RELOAD*, USENIX Security 2014；Osvik, Shamir, Tromer, *Cache Attacks and Countermeasures: the Case of AES*
- [Intel Security Advisories](https://www.intel.com/content/www/us/en/security-center/default.html)

