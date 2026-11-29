-----

| Title     | Hardware SIMD AVX AVX10                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:54:04Z`                               |
| Updated @ | `2026-11-29T11:54:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/383) |

-----

# AVX10

**AVX10** 是 Intel 在 2023 年提出的新一代向量指令集规范，目的是**把 AVX-512
的能力整合成一个统一、版本化的指令集**，解决 AVX-512
"子集繁多、不同处理器支持不一、客户端混合架构无法使用"的混乱局面。**该规范仍在演进，以下内容基于公开资料，使用前请以
Intel 最新的 AVX10 文档为准。**
前置知识见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》。

## 要解决的问题

``` mermaid
flowchart TB
    P1["AVX-512 子集碎片化<br/>F · CD · BW · DQ · VL · VNNI · BF16 · FP16 · VBMI ..."] --> I["软件难以判断<br/>需要逐个子集检测与分发"]
    P2["Hybrid 架构<br/>E-Core 不支持 AVX-512"] --> J["客户端被迫禁用 AVX-512<br/>整个平台无法使用新指令"]
    I --> A10["AVX10：统一版本化的指令集<br/>用一个版本号代替一堆子集标志"]
    J --> A10
```

图中：

  - 左上：AVX-512 被拆成很多子集，不同处理器支持不同组合，软件需要对每个子集分别检测。
  - 左下：Intel 的 Hybrid 客户端 CPU 中 E-Core 不支持 AVX-512，导致 12 代起的客户端处理器只能禁用它。
  - 右侧：AVX10 用**统一的版本号**描述所支持的指令集合，同时让不同类型的核心可以拥有一致的指令集。

## 核心思想

| 设计点           | 说明                                                                                         |
| ------------- | ------------------------------------------------------------------------------------------ |
| 以版本号整体描述      | 用 `AVX10.N`（如 AVX10.1、AVX10.2）代替"F/CD/BW/DQ/VL/…"的一长串子集，**每个版本是前一个的超集**                    |
| 以 AVX-512 为基础 | AVX10.1 包含了几乎全部原有的 AVX-512 指令（含 EVEX 编码、掩码、32 个寄存器）                                        |
| 统一支持各种向量宽度    | 同一套指令可以用于 128、256 位以及（视平台）512 位向量，对应 AVX-512VL 的思路                                         |
| 通过 CPUID 枚举   | 新的 CPUID 叶（Leaf `0x24`）报告 AVX10 版本号和支持的向量宽度，见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》 |
| 新指令按版本增加      | 后续版本在此基础上增加新指令，例如 AVX10.2 增加了更多低精度数据格式相关指令                                                 |

表中两列：「设计点」是特性，「说明」是内容。

## 位宽策略的变化

AVX10 最初的设想与后来的调整值得注意：

| 阶段         | 规划                                                                                                 |
| ---------- | -------------------------------------------------------------------------------------------------- |
| 2023 年最初发布 | 所有 AVX10 处理器至少支持 **256 位**；**512 位是可选**的。这样 **E-Core 也可以只支持 256 位的 AVX10**，让 Hybrid 平台所有核心拥有一致的指令集 |
| 2025 年修订   | Intel 宣布将**要求所有 AVX10 处理器都支持 512 位**，取消"仅 256 位"的选项，并说明 E-Core 也将支持完整的 512 位                       |

表中两列：「阶段」是时间，「规划」是当时的位宽策略。这个变化的实际含义是：**未来的指令集发展将趋向统一，并使 AVX-512
级别的向量能力回到客户端平台**。但具体哪一代处理器支持哪个版本，需要以官方产品资料为准。

## 版本与产品

| 版本      | 内容（概述）                                       | 首批支持的平台（公开资料）                    |
| ------- | -------------------------------------------- | -------------------------------- |
| AVX10.1 | 以现有 AVX-512 指令集合为基础（含 FP16 等），版本化            | 服务器 Granite Rapids（Xeon 6 性能核）   |
| AVX10.2 | 新增指令，例如 FP8 相关的数据格式转换与运算、BF16 的 min/max 和比较等 | 后续产品（如 Diamond Rapids 等）；以官方发布为准 |

表中三列：「版本」是编号，「内容」是新增能力概述，「首批支持的平台」是已公开的产品线。

AVX10.2 引入的低精度数据格式支持，与大模型使用的格式直接相关，参见《[FP16 与
BF16](/0351_Hardware_Precision_FP16BF16)》《[FP8](/0352_Hardware_Precision_FP8)》。

## 与相关技术的关系

| 技术      | 与 AVX10 的关系                                                  |
| ------- | ------------------------------------------------------------ |
| AVX-512 | AVX10 是它的"整合版"；已有 AVX-512 代码可以平滑迁移                           |
| AMX     | 独立的矩阵扩展，不属于 AVX10，但常与之配合，见《[AMX](/0384_Hardware_SIMD_AMX)》   |
| VNNI    | AVX10 包含 VNNI 指令，见《[VNNI](/0385_Hardware_SIMD_VNNI)》         |
| APX     | Intel 的另一个新扩展：将通用寄存器从 16 个增加到 32 个，与 AVX10 一起出现在新处理器规划里，二者独立 |

表中两列：「技术」是名称，「与 AVX10 的关系」是说明。

## 对开发者的建议

| 方面          | 建议                                                                                         |
| ----------- | ------------------------------------------------------------------------------------------ |
| 现在写 SIMD 代码 | 以 AVX2 作为主要基线；有需要时加 AVX-512 路径，**运行时检测并分发**，见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》 |
| 提前准备        | 避免依赖"某一个具体的 AVX-512 子集组合"，可以按 AVX10 版本思考                                                   |
| 编译器选项       | 较新的 GCC / Clang 提供 `-mavx10.1`、`-mavx10.2` 选项（以所用版本的文档为准）                                  |
| 判断支持        | CPUID Leaf 7（子叶 1）中的 AVX10 标志，加 Leaf `0x24` 获取版本与位宽                                        |
| 测试          | 目前能运行 AVX10 的硬件有限，可借助 Intel SDE（软件模拟器）验证代码                                                 |

表中两列：「方面」是事项，「建议」是做法。

## 简单示例：检测

``` c
#include <cpuid.h>
#include <stdio.h>

int main() {
    unsigned eax, ebx, ecx, edx;
    // Leaf 7, subleaf 1：EDX bit 19 指示是否支持 AVX10
    __cpuid_count(7, 1, eax, ebx, ecx, edx);
    if (edx & (1u << 19)) {
        // Leaf 0x24：EBX[7:0] 为 AVX10 版本号，EBX 的高位给出支持的向量宽度
        __cpuid_count(0x24, 0, eax, ebx, ecx, edx);
        printf("AVX10 version = %u\n", ebx & 0xFF);
    } else {
        printf("AVX10 not supported\n");
    }
}
```

上面的位位置依据 Intel 公开的规范，**不同文档版本可能有调整，请以官方手册为准**。

## 相关文章

  - 更宽向量的基础见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》。
  - 总览见《[SIMD 概览](/0007_Hardware_SIMD)》。

## Reference

  - [Intel Advanced Vector Extensions 10 (AVX10) Architecture
    Specification](https://www.intel.com/content/www/us/en/developer/articles/technical/advanced-vector-extensions-10-architecture-specification.html)
  - [AVX10 -
    Wikipedia](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions#AVX10)
  - [Intel Software Development Emulator
    (SDE)](https://www.intel.com/content/www/us/en/developer/articles/tool/software-development-emulator.html)
  - [Intel
    APX](https://www.intel.com/content/www/us/en/developer/articles/technical/advanced-performance-extensions-apx.html)
