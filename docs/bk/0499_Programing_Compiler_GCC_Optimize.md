-----

| Title     | Programing Compiler GCC Optimize                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:50:53Z`                               |
| Updated @ | `2026-11-30T19:50:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/499) |

-----

# 优化选项 -O2 -march

编译器优化选项在**运行速度、代码大小、编译时间、可调试性**之间做取舍。最常用的 `-O` 级别决定启用哪些优化
Pass，`-march`/`-mtune` 决定生成**哪个 CPU 的指令**。优化的内部机制见 [前端 优化器
后端](0496_Programing_Compiler_Architecture.md)。

## \-O 优化级别

| 选项           | 说明                                        | 适用               |
| ------------ | ----------------------------------------- | ---------------- |
| `-O0`        | **不优化**（默认）；编译快，代码与源码一一对应                 | 调试               |
| `-O1`        | 基本优化，不显著增加编译时间与体积                         | —                |
| **`-O2`**    | **大多数优化**（内联小函数、循环优化、指令调度），不做以空间换时间的大优化   | **发布默认选择**       |
| `-O3`        | 在 `-O2` 基础上更激进：更多内联、循环展开、**自动向量化**、函数克隆   | 数值计算、热点；**需实测**  |
| `-Os`        | 在 `-O2` 基础上**优化体积**                       | 嵌入式、缓存敏感         |
| `-Oz`（Clang） | 比 `-Os` 更激进地减小体积                          | 极限体积             |
| `-Og`        | **适合调试体验的优化**：不破坏调试的轻度优化                  | 开发调试（推荐代替 `-O0`） |
| `-Ofast`     | `-O3` + `-ffast-math`，**可能违反 IEEE 浮点与标准** | 对精度宽松的计算，慎用      |

``` bash
gcc -O2 -DNDEBUG main.c -o app          # 发布：优化 + 关闭 assert
gcc -Og -g main.c -o app_dbg            # 调试：见 调试符号
gcc -Q --help=optimizers -O2 | grep enabled | head      # 查看该级别启用了哪些具体优化
```

常见组合：开发 `-O0 -g` / `-Og -g`；发布 `-O2` 或 `-O3`；嵌入式 `-Os`；CMake 的 `Release`
默认 `-O3 -DNDEBUG`、`RelWithDebInfo` 为 `-O2 -g`，见 [CMake
概览](0053_Build_Cmake.md)。

## 指定目标 CPU：-march 与 -mtune

默认编译出的是**通用 x86-64**（只用 SSE2），兼容性最好，但无法使用新指令（AVX2、AVX-512、BMI）。

| 选项                    | 含义                                             |
| --------------------- | ---------------------------------------------- |
| `-march=<cpu>`        | 生成**该 CPU 支持的指令集**；产物**只能在该 CPU 及更新的 CPU 上运行** |
| `-mtune=<cpu>`        | 只**调度优化**为该 CPU，但不使用其特有指令，仍兼容通用 CPU            |
| `-march=native`       | 使用**本机**CPU 的全部指令集（最快，但**不可移植**）               |
| `-mavx2 -mfma -mbmi2` | 单独启用某指令集扩展                                     |
| `-mcpu=`（ARM/PowerPC） | ARM 上等价于 march+mtune，如 `-mcpu=cortex-a72`      |

``` bash
gcc -O2 -march=native -mtune=native hello.c         # 针对本机；在本机最快
gcc -O2 -march=x86-64-v3 hello.c                    # 微架构级别 v3：AVX2/BMI2/FMA（2013 年后 CPU）
gcc -O2 -march=skylake-avx512 hello.c               # 指定具体微架构
gcc -march=native -Q --help=target | grep march     # 看 native 被解析成什么
lscpu | grep -E 'Model name|Flags'                  # 查看本机 CPU 支持的指令，见 lscpu
```

| x86-64 微架构级别 | 包含的指令集（大致）        | 大致对应              |
| ------------ | ----------------- | ----------------- |
| `x86-64`（v1） | SSE2              | 所有 64 位 CPU       |
| `x86-64-v2`  | SSE4.2、POPCNT     | 2009 年后           |
| `x86-64-v3`  | **AVX2、BMI2、FMA** | Haswell/Zen2 之后   |
| `x86-64-v4`  | AVX-512           | Skylake-X/Zen4 之后 |

**发布给用户的二进制不要用 `-march=native`**（用户 CPU 不同会报 `Illegal instruction`）；可选择
`x86-64-v2/v3` 作为基线，或做**运行时分发**（`-fPIC` 多版本函数
`__attribute__((target_clones("avx2","default")))`，或用动态库加载不同实现）。

## 向量化与浮点

``` bash
gcc -O3 -march=native -fopt-info-vec-optimized loop.c        # 报告哪些循环被向量化
gcc -O3 -fopt-info-vec-missed loop.c                          # 为什么没有向量化
objdump -d a.out | grep -E 'vaddps|vfmadd'                    # 检查生成了 AVX 指令，见 库查看工具
```

| 选项                                       | 说明                                                       |
| ---------------------------------------- | -------------------------------------------------------- |
| `-ftree-vectorize`                       | 开启自动向量化（`-O3` 默认开，`-O2` 在新版 GCC 12+ 有限开启）                |
| `-ffast-math`                            | 允许不遵守 IEEE：结合律重排、忽略 NaN/Inf、倒数近似；**加速明显但结果可能变化**，影响数值稳定性 |
| `-fno-math-errno` / `-fno-trapping-math` | 安全的局部放宽，更可预测                                             |
| `-ffp-contract=fast`                     | 允许 FMA 融合乘加（精度略不同）                                       |
| `-fopenmp`                               | OpenMP 并行                                                |
| `-funroll-loops`                         | 循环展开（体积增大，不一定更快）                                         |

## 链接时优化与 PGO

``` bash
gcc -O2 -flto a.c b.c -o app                   # LTO：链接时跨文件优化（内联跨编译单元），常有 5~15% 提升
gcc -O2 -flto=auto -fuse-linker-plugin ...     # 并行 LTO
# PGO：用真实运行数据指导优化
gcc -O2 -fprofile-generate a.c -o app && ./app < typical.in      # 生成 .gcda
gcc -O2 -fprofile-use -fprofile-correction a.c -o app            # 使用数据优化：分支布局、内联
# BOLT / AutoFDO：对已编译二进制按采样重排，见 perf
```

PGO 与 LTO 在大型项目（浏览器、数据库、编译器本身）中常带来 10–30% 的提升；它们依赖
[perf](https://junxnone.github.io/linux/#/0337_Tools_Perf_perfstat)
等采样工具时更实用。

## 安全与加固选项（与优化并存）

| 选项                                | 作用                         |
| --------------------------------- | -------------------------- |
| `-fstack-protector-strong`        | 栈溢出金丝雀                     |
| `-D_FORTIFY_SOURCE=2`（需 `-O1` 以上） | 对 `memcpy`/`strcpy` 等做边界检查 |
| `-fPIE -pie`                      | 位置无关可执行，配合 ASLR            |
| `-Wl,-z,relro,-z,now`             | 全 RELRO，防止 GOT 覆盖          |
| `-fcf-protection`                 | 控制流保护（CET）                 |

发行版编译器默认已开启其中一部分（Ubuntu）。内核加固见
[内核加固](https://junxnone.github.io/linux/#/0417_Linux_Kernel_Security_Hardening)。

## 调试与优化的关系

  - `-O2` 下变量可能被优化掉（`<optimized out>`）、代码重排、函数被内联，调试器单步会"跳来跳去"；
  - 要同时保留调试信息：`-O2 -g`（`-g` 不影响生成的代码，只增加调试段），见 [调试符号 -g 与
    PDB](0526_Programing_Debug_Symbols.md)、[GDB
    断点](0528_Programing_Debug_GDB_Breakpoint.md)；
  - 复现问题时与发布保持**相同**优化级别，因为某些 bug 只在优化后出现（依赖未定义行为、竞态）；可用
    [UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md) 排查。

## 实测而非猜测

``` bash
perf stat -r 5 ./app                    # 重复测量，见 perf stat
hyperfine './app_O2' './app_O3' './app_native'      # 对比不同编译选项的耗时
size app_O2 app_Os                      # 对比体积
```

`-O3`、`-march=native`、`-funroll-loops`
都**不保证更快**——代码膨胀可能增加指令缓存缺失。基准测试注意事项见
[基准测试的注意事项](https://junxnone.github.io/linux/#/0336_Tools_Benchmark_Notes)。

## 常见问题

1.  **运行时 `Illegal instruction`**：用了 `-march=native` 而目标 CPU 较旧；改用
    `-march=x86-64-v2/v3`。
2.  **`-O3` 比 `-O2` 慢**：代码膨胀/向量化收益小；实测选择。
3.  **开了优化结果不同**：浮点（`-ffast-math`）或依赖未定义行为/未初始化变量；用 sanitizer。
4.  **编译太慢**：降低 `-O` 级别、关闭 LTO 用于开发、使用 [ccache
    加速](0517_Build_ccache.md)。
5.  **想知道某函数是否被内联**：`-Winline`、`-fopt-info-inline`，或看汇编 `objdump -d`。
6.  **MSVC 对应选项**：`/O2`、`/Ox`、`/arch:AVX2`、`/GL`（LTO）+ `/LTCG`，见
    [MSVC](0501_Programing_Compiler_MSVC.md)。

## 相关文章

  - [警告选项 -Wall -Wextra](0498_Programing_Compiler_GCC_Warnings.md)
  - [前端 优化器 后端](0496_Programing_Compiler_Architecture.md)
  - [GCC 常用选项](0155_Programing_Compiler_GCC_UseCase.md)
  - [交叉编译](0497_Programing_Compiler_CrossCompile.md)
