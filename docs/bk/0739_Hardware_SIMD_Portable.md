-----

| Title     | Hardware SIMD Portable                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:49:20Z`                               |
| Updated @ | `2026-12-09T10:57:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/739) |

-----

# 可移植 SIMD：WebAssembly SIMD 与 Highway xsimd 手写汇编

写 SIMD 代码的难点是**可移植性**：不同指令集、不同向量宽度、不同 CPU 型号。本文讲三种应对思路：**WebAssembly
SIMD**（浏览器与运行时的统一向量接口）、**可移植 SIMD 库**（Highway、xsimd 等）、**手写汇编
Kernel**（性能极限的最后手段）及案例。基础见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》《[自动向量化](/0387_Hardware_SIMD_AutoVec)》《[向量扩展进阶](/0738_Hardware_SIMD_Advanced)》。

## WebAssembly SIMD

**Wasm SIMD**（128 位固定宽度）是 WebAssembly 的向量扩展，类型 `v128`，可按
i8x16、i16x8、i32x4、i64x2、f32x4、f64x2
解释，指令包括算术、比较、位运算、`shuffle`/`swizzle`、`narrow`/`extend`、点积（`i32x4.dot_i16x8_s`）、**Relaxed
SIMD**（允许结果略有平台差异的 FMA、`laneselect`、不严格的 swizzle 等，以便映射到更快的原生指令）。

| 方面 | 说明                                                                                                                                        |
| -- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 映射 | 引擎（V8、SpiderMonkey、JavaScriptCore、Wasmtime）把 Wasm SIMD 编译为 x86 SSE/AVX、Arm NEON 等；**固定 128 位**，在 AVX-512 平台上无法利用更宽向量                      |
| 编程 | C/C++ 用 Emscripten，包含 `<wasm_simd128.h>` 内建函数（`wasm_i32x4_add` 等）；或用 `-msimd128` 让编译器自动向量化；Rust 的 `core::arch::wasm32`；也可使用 SSE 兼容头文件的翻译层 |
| 检测 | 运行时用 `WebAssembly.validate` 检测 SIMD 支持，**同时发布 SIMD 与非 SIMD 两个 .wasm** 并选择加载                                                               |
| 性能 | 通常比标量 Wasm 快数倍，但仍低于本地代码；受限于固定宽度、缺少某些指令（如 gather）、边界检查与引擎编译质量                                                                              |
| 并行 | 多线程需要 `SharedArrayBuffer` 与跨源隔离；与 SIMD 结合提升吞吐，见 OpenCV.js 的 `--simd --threads` 构建                                                         |

表中两列：「方面」「说明」。**典型应用**：浏览器内的图像与视频处理、音频、机器学习推理（TFLite、ONNX Runtime
Web、OpenCV.js）、游戏物理。**可移植性好**是它的目标，代价是抽象层带来的性能损失；性能分析用浏览器的 Profiler 与
`performance.now`。

## 可移植 SIMD 库 Highway xsimd

库把「不同 ISA 的 intrinsics」封装成**统一的向量类型与操作**，同一份源码编译到多个目标。

| 库                                            | 特点                                                                                                                                                                  |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Google Highway**                           | C++，面向**运行时分发**：同一函数用 `HWY_EXPORT` 与 `HWY_DYNAMIC_DISPATCH` 在运行时按 CPU 选择最优实现；支持 SSE4、AVX2、AVX-512、NEON、SVE、RVV、Wasm 等；可伸缩向量（`ScalableTag`）与固定宽度；操作集经过挑选，保证各平台都能高效实现 |
| **xsimd**（QuantStack）                        | C++ 头文件库，**类 `std::` 数学函数的批量版本**（`xsimd::batch<float>`），含 `exp`、`log`、`sin` 的向量实现；`xtensor`、`pythran` 使用；编译期选择指令集，也有 `dispatch` 机制                                  |
| **std::simd**（C++26 / `<experimental/simd>`） | 标准化中的数据并行类型；GCC 11+ 提供实验实现                                                                                                                                          |
| **Eigen、Blaze**                              | 线性代数库内部自带向量化                                                                                                                                                        |
| **SIMDe**                                    | 把 x86 intrinsics 翻译成其他平台（Arm、Wasm、RISC-V）的实现，**移植现有 x86 代码**用                                                                                                       |
| **sse2neon**                                 | SSE intrinsics 到 NEON 的头文件翻译                                                                                                                                        |
| **VCL（Agner Fog）**、**Vc**、**libsimdpp**      | 其他 C++ 向量类库                                                                                                                                                         |
| **OpenCV Universal Intrinsics**              | OpenCV 自带的可移植层，见 OpenCV RoadMap 的 SIMD 章节                                                                                                                           |

表中两列：「库」「特点」。**选择思路**：

| 需求                                | 推荐                         |
| --------------------------------- | -------------------------- |
| 运行时按 CPU 自动选最优路径，覆盖 x86 与 Arm、RVV | Highway                    |
| 数学函数批量版（exp、log）与 NumPy 风格        | xsimd                      |
| 把已有 x86 intrinsics 代码迁移到 Arm/Wasm | SIMDe、sse2neon             |
| 新项目且接受标准化                         | 关注 `std::simd`             |
| 数值核极致性能                           | 某一目标上手写 intrinsics 或汇编（下节） |

表中两列：「需求」「推荐」。**库的局限**：抽象只覆盖**各平台共有**的操作，平台特有的强大指令（如
`VPERMB`、`PDEP`、AMX）要走专用分支；不同平台上同一操作的**性能可能差别很大**（如
gather、`shuffle`），要分平台测试；调试时编译器生成的代码需要看汇编（`objdump -d`、Compiler
Explorer）。

## 手写汇编 Kernel 案例

何时手写汇编：编译器无法生成最优调度（寄存器分配、指令顺序、预取与软件流水）、需要用编译器不暴露的指令、或要保证**确定的性能**（不受编译器版本影响）。典型代表：**BLAS
的 GEMM 微内核**（OpenBLAS、BLIS、MKL）、FFmpeg 的 `x86asm`（NASM/YASM
汇编编写的图像与音频内核）、加密库（OpenSSL 的
AES-GCM、ChaCha20，perl 生成汇编）、视频编码器（x264、dav1d）。

**案例：GEMM 微内核的结构**（以 x86 AVX2 + FMA 的 FP32 为例，示意）。目标：计算 $C\_{m\_r
\\times n\_r} \\mathrel{+}= A\_{m\_r \\times k} B\_{k \\times
n\_r}$，其中寄存器块 $m\_r \\times n\_r$ 取 6×16（AVX2 共 16 个 YMM
寄存器：12 个存放 C，其余存放 B 的行与 A 的广播）。

``` asm
; 外层循环沿 k：每次迭代
vmovups   ymm12, [rbx]            ; 加载 B 的 16 个元素（两个 ymm）
vmovups   ymm13, [rbx+32]
vbroadcastss ymm14, [rax]         ; 广播 A 的一个元素
vfmadd231ps ymm0, ymm14, ymm12    ; C[0,0:8]  += a0 * B[0:8]
vfmadd231ps ymm1, ymm14, ymm13    ; C[0,8:16] += a0 * B[8:16]
vbroadcastss ymm15, [rax+4]       ; 下一行 A 元素
vfmadd231ps ymm2, ymm15, ymm12
vfmadd231ps ymm3, ymm15, ymm13
; ... 重复 6 行，k 方向展开若干次，指针前进，预取下一块
```

| 设计要点            | 说明                                                                                             |
| --------------- | ---------------------------------------------------------------------------------------------- |
| **寄存器分块**       | 让 C 的块常驻寄存器，$m\_r n\_r$ 取使 FMA 吞吐饱和并装得进寄存器                                                     |
| 延迟隐藏            | FMA 延迟约 4 周期、吞吐每周期 2 条，需要至少 $4 \\times 2 = 8$ 条**独立**累加链才能打满，这决定了 $m\_r n\_r$ 的下限              |
| **打包（packing）** | 外层把 A、B 块重排成连续存放，使内核顺序访问，利于缓存与预取，见《[GEMM 优化演进](/0412_Hardware_Practice_GEMM)》                  |
| 预取与对齐           | 软件预取下一块；使用对齐加载                                                                                 |
| 多层分块            | L1 放微内核用的小块，L2 放 A 的块，L3 放 B 的块，参数由缓存大小决定，见《[L1 L2 L3 层次](/0368_Hardware_CPU_Cache_Hierarchy)》 |
| 多 ISA 版本        | 每个 CPU 家族一套内核，运行时按 `cpuid` 选择（OpenBLAS 的 DYNAMIC\_ARCH）                                        |
| 验证              | 与参考实现逐元素对比；注意累加顺序引起的浮点误差差异，见《[数值精度](/0281_Hardware_Precision)》                                 |

表中两列：「设计要点」「说明」。**现代替代**：先用 **intrinsics**
编写，让编译器分配寄存器，通常能达到手写汇编的九成以上；汇编留给最热的内核。**代价**：可读性与可维护性差、每个
ISA 一套、对新微架构需要重新调优，并且要处理 ABI（调用约定、被调用者保存的寄存器）。性能验证用《[Roofline
模型](/0406_Hardware_Perf_Roofline)》判断距离峰值多远。

## 相关文章

  - OpenCV 的 SIMD 工程实践见 OpenCV RoadMap 的「SIMD 与 Universal Intrinsics
    框架」一章。

## Reference

  - [Highway](https://github.com/google/highway)
  - [xsimd](https://github.com/xtensor-stack/xsimd)
  - [WebAssembly SIMD proposal](https://github.com/WebAssembly/simd)
  - Goto & van de Geijn, *Anatomy of High-Performance Matrix
    Multiplication*, ACM TOMS 2008
