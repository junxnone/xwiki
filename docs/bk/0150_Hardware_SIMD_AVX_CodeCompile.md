-----

| Title     | Hardware SIMD AVX CodeCompile                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2022-05-26T09:24:29Z`                               |
| Updated @ | `2026-11-29T11:54:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/150) |

-----

# AVX 编译

使用 AVX 系列指令（无论是手写 intrinsics，还是依赖编译器自动向量化），都必须**告诉编译器目标 CPU
支持哪些指令集**。本文整理 GCC / Clang / MSVC / Intel
编译器的常用选项，以及如何确认编译结果。各扩展的介绍见《[AVX2 与
FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》。

## C++ 文件编译

  - gcc compile the code

<!-- end list -->

    g++ example.cpp -std=c++17 -mavx512f -mavx2 -mfma -O

## 常用编译选项

### GCC / Clang

| 选项                                           | 作用                                                    |
| -------------------------------------------- | ----------------------------------------------------- |
| `-msse4.2`                                   | 允许使用 SSE4.2 指令                                        |
| `-mavx` / `-mavx2`                           | 允许使用 AVX / AVX2 指令；`-mavx2` 隐含 `-mavx`                |
| `-mfma`                                      | 允许使用 FMA3 指令，**与 AVX2 通常一起打开**（`-mavx2 -mfma`）        |
| `-mavx512f -mavx512bw -mavx512vl -mavx512dq` | 打开 AVX-512 的常用子集                                      |
| `-mavx512vnni`、`-mavxvnni`                   | 打开 VNNI，见《[VNNI](/0385_Hardware_SIMD_VNNI)》           |
| `-mamx-tile -mamx-int8 -mamx-bf16`           | 打开 AMX，见《[AMX](/0384_Hardware_SIMD_AMX)》              |
| `-march=haswell`                             | 目标为 Haswell：包含 AVX2、FMA、BMI 等                         |
| `-march=skylake-avx512`                      | 目标为 Skylake-SP：包含 AVX-512F/BW/VL/DQ/CD                |
| `-march=sapphirerapids`                      | 目标为 Sapphire Rapids：包含 AVX-512 全家桶、AMX 等              |
| `-march=native`                              | **使用本机支持的全部指令集**；生成的程序可能无法在较旧的 CPU 上运行                |
| `-mtune=native`                              | 只做调度优化，不增加指令集要求                                       |
| `-mprefer-vector-width=256/512`              | 自动向量化时偏好的向量宽度，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》 |

表中两列：「选项」是写法，「作用」是含义。`-m*` 控制**允许使用**哪些指令，`-march` 是一组 `-m*`
的集合，并同时设定调度；`-mtune` 只影响调度，不影响兼容性。

### 其他编译器

| 编译器                 | 选项                                                      |
| ------------------- | ------------------------------------------------------- |
| MSVC                | `/arch:AVX`、`/arch:AVX2`、`/arch:AVX512`                 |
| Intel oneAPI（`icx`） | `-xHost`（本机）、`-march=...`；`-xCORE-AVX2`、`-xCORE-AVX512` |
| NVIDIA nvcc（主机端代码）  | 通过 `-Xcompiler -mavx2` 传给主机编译器                          |

表中两列：「编译器」是工具，「选项」是对应写法。

## 完整示例

``` c
// vec.c
#include <immintrin.h>

void add(const float* a, const float* b, float* c, int n) {
    int i = 0;
    for (; i + 8 <= n; i += 8) {
        __m256 va = _mm256_loadu_ps(a + i);
        __m256 vb = _mm256_loadu_ps(b + i);
        _mm256_storeu_ps(c + i, _mm256_add_ps(va, vb));
    }
    for (; i < n; i++) c[i] = a[i] + b[i];
}
```

``` bash
gcc -O2 -mavx2 -c vec.c -o vec.o     # 能编译通过
gcc -O2 -c vec.c -o vec.o            # 不加 -mavx2：报错 "inlining failed ... target specific option mismatch"
```

  - 不加 `-mavx2` 时，GCC 会因为 AVX2 的 intrinsics 需要 `target("avx2")` 而报错；这是
    intrinsics 忘记加编译选项的典型表现。
  - 想让**只有部分函数**使用 AVX2，可以用
    `__attribute__((target("avx2")))`，见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》。

## 确认编译结果

``` bash
# 查看反汇编，确认出现 ymm/zmm 寄存器和向量指令
objdump -d -M intel --no-show-raw-insn vec.o | grep -E "ymm|zmm" | head

# 让编译器报告是否向量化
gcc -O3 -mavx2 -fopt-info-vec-optimized vec.c -c

# 查看某个二进制文件用到了哪些扩展（粗略）
objdump -d a.out | grep -c -E "ymm"
objdump -d a.out | grep -c -E "zmm"
```

  - 汇编中出现 `vaddps ymm...`、`vfmadd231ps ymm...` 说明使用了 AVX2/FMA；出现 `zmm`
    说明使用了 AVX-512，见《[汇编入门](/0357_Hardware_CPU_Assembly)》。
  - 在 [Compiler Explorer](/0253_Tools_CompilerExplorer)
    中切换编译选项，可以实时对比生成的汇编。

## 兼容性与分发

| 问题                   | 说明                                                           | 处理                                                                |
| -------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------- |
| 可执行文件在老机器上崩溃         | 用 `-march=native` 或 `-mavx2` 编译，里面包含了老 CPU 不支持的指令，运行时报"非法指令" | 对外发布的二进制用较低的基线（如 `-march=x86-64-v2`/`v3`），再对热点函数做运行时分发            |
| 同一个软件需要在多代 CPU 上都跑得快 | 单一选项不能兼顾                                                     | 为每种指令集生成多份实现，运行时选择，见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》 |
| 想用微架构级别的统一名称         | 用 `x86-64-v2/v3/v4` 标准化基线                                    | `v2`≈SSE4.2；`v3`≈AVX2+FMA+BMI；`v4`≈AVX-512                        |

表中三列：「问题」是情形，「说明」是原因，「处理」是常见做法。

## 容器与 CI 中的注意事项

  - 在 CI 机器上用 `-march=native` 编译，产物可能在用户机器上无法运行，**不要用 `native` 编译发布版**。
  - 构建机和运行机的 CPU 不同（尤其是云上的异构实例）时，要显式指定目标，而不是依赖 `native`。

## Reference

  - [Accelerating Compute-Intensive Workloads with Intel®
    AVX-512](https://devblogs.microsoft.com/cppblog/accelerating-compute-intensive-workloads-with-intel-avx-512/)
    \[[windows
    code](https://github.com/intel/Developer-Tools-Runtimes-Blogs)\]
  - [GCC: x86
    Options](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html)
  - [x86-64 microarchitecture levels -
    Wikipedia](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels)
