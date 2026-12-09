-----

| Title     | Hardware CPU ISA RISCV                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:47:44Z`                               |
| Updated @ | `2026-12-09T10:55:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/726) |

-----

# RISC-V 与国产 CPU

指令集与厂商生态是 CPU 世界的另一条主线：**RISC-V** 是开放的指令集，正在从嵌入式走向服务器与 AI；**国产 CPU**
则有各自的指令集路线与产品形态。本文给出两者的结构化介绍，帮助读规格与选型。已有的 x86 与 Arm 见《[指令集 x86 与
ARM](/0355_Hardware_CPU_ISA)》《[ARM CPU](/0432_Hardware_CPU_ARM)》《[AMD
CPU](/0431_Hardware_CPU_AMD)》。

## RISC-V

**RISC-V** 是起源于加州大学伯克利分校的**开放指令集架构**，由 RISC-V International
管理，采用开放许可，任何人可实现无需付授权费。

| 特点              | 说明                                                                            |
| --------------- | ----------------------------------------------------------------------------- |
| **模块化**         | 基础整数指令集（RV32I、RV64I、RV128I）加可选扩展                                              |
| 精简与规整           | 固定 32 位基础编码，另有 16 位压缩指令（C 扩展），load/store 架构，无条件码寄存器                           |
| 可扩展             | 为自定义指令预留编码空间，便于加专用加速                                                          |
| **特权架构**        | M（机器）、S（监督）、U（用户）模式，可选 H（虚拟化）扩展                                               |
| **弱内存模型 RVWMO** | 允许大量重排，用 `fence` 与原子指令的 `aq/rl` 位约束，见《[内存模型](/0408_Hardware_CPU_MemoryModel)》 |

表中两列：「特点」「说明」。**常用扩展**：

| 扩展                | 含义                                                    |
| ----------------- | ----------------------------------------------------- |
| M                 | 整数乘除                                                  |
| A                 | 原子操作（LR/SC 与 AMO）                                     |
| F、D               | 单、双精度浮点                                               |
| G                 | 通用组合：IMAFD（加 Zicsr、Zifencei）                          |
| C                 | 压缩指令，降低代码体积                                           |
| **V**             | 向量扩展，向量长度无关，见《[向量扩展进阶](/0738_Hardware_SIMD_Advanced)》 |
| B                 | 位操作（Zba、Zbb、Zbc、Zbs）                                  |
| Zicond 等          | 条件操作与其他小扩展                                            |
| **配置文件（profile）** | RVA22、RVA23 等，规定一组必需扩展，方便软件生态以统一目标发布二进制               |

表中两列：「扩展」「含义」。**产品与生态**：嵌入式微控制器（SiFive 与众多国内厂商）、Linux
级应用处理器（如平头哥玄铁系列、SiFive
的高性能核、多家厂商的开发板与笔记本）、服务器与 AI
方向正在推进；操作系统与工具链（Linux、GCC、LLVM、Debian、Fedora
等）已有较完整支持，但**软件生态成熟度仍落后于 x86 与
Arm**（部分高性能库缺少手工优化）。重要概念：**可定制性**是它的核心卖点，也带来碎片化风险，所以才有
profile。

## 国产 CPU 鲲鹏 龙芯 海光 飞腾

| 产品线              | 指令集与来源                            | 特点                          |
| ---------------- | --------------------------------- | --------------------------- |
| **鲲鹏（华为）**       | Arm 架构，自研核心（TaiShan 系列，基于 Arm 授权） | 面向服务器，多核数量多，生态使用 Arm Linux  |
| **飞腾（Phytium）**  | Arm 架构授权，自研与采用 Arm 核              | 桌面与服务器，政务与信创市场              |
| **海光（Hygon）**    | 早期基于 AMD Zen 授权，x86 兼容            | 兼容 x86 生态，服务器与桌面            |
| **龙芯（Loongson）** | **自研 LoongArch 指令集**（此前为 MIPS 兼容） | 独立指令集，需要软件重新编译或二进制翻译，生态逐步完善 |
| 兆芯（Zhaoxin）      | x86 兼容（授权 VIA 技术）                 | 桌面与嵌入式                      |
| 申威（Sunway）       | 自主指令集（早期基于 Alpha 架构衍生）            | 超算（神威系列）                    |
| 平头哥玄铁            | RISC-V                            | 嵌入式与应用处理器                   |

表中三列：「产品线」是名称，「指令集与来源」是路线，「特点」是定位。**阅读与选型要点**：

  - 首先看**指令集**：x86 兼容的软件迁移最容易；Arm 与 LoongArch 需要重新编译与适配（闭源商业软件常不支持）；
  - **软件栈**：操作系统（麒麟、统信 UOS、openEuler、龙芯 Loongnix）、编译器、数据库、中间件的适配；用
    `lscpu` 与 `uname -m` 确认架构，见《[lscpu 与
    lspci](/0401_Hardware_Info_Lscpu)》；
  - **性能**：核心微架构与主频、内存通道、缓存、互连都影响实际性能，不能只看核数，用《[Roofline
    模型](/0406_Hardware_Perf_Roofline)》与实测验证；
  - **向量与加密**：不同产品的 SIMD（NEON/SVE、LSX/LASX、AVX
    家族）与加密指令支持不同，见《[向量扩展进阶](/0738_Hardware_SIMD_Advanced)》；
  - **平台**：芯片组、BMC、固件（UEFI）与驱动生态；
  - 资料更新很快，具体型号与规格以厂商官方文档为准。

## 相关文章

  - 微架构演进见《[Intel 与 AMD
    微架构演进](/0727_Hardware_CPU_Evolution)》；机密计算与可信见《[硬件调试与机密计算](/0729_Hardware_CPU_Debug)》。

## Reference

  - [RISC-V International](https://riscv.org/)
  - [The RISC-V Instruction Set
    Manual](https://riscv.github.io/riscv-isa-manual/)
  - [LoongArch
    龙芯架构参考手册](https://loongson.github.io/LoongArch-Documentation/)
  - Patterson & Waterman, *The RISC-V Reader*
