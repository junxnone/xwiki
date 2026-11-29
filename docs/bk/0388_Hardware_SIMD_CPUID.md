-----

| Title     | Hardware SIMD CPUID                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:54:21Z`                               |
| Updated @ | `2026-11-29T11:54:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/388) |

-----

# CPU 特性检测 cpuid

不同的 CPU 支持的指令集不同：同样是 x86-64，有的支持 AVX2，有的支持 AVX-512，有的只有
SSE4.2。**要编写一个能在多种机器上运行、又能在支持的机器上使用最快指令的程序，必须在运行时检测
CPU 的能力。** x86 提供了 **`cpuid`** 指令用于查询处理器的型号、特性和缓存等信息。指令集概览见《[指令集 x86 与
ARM](/0355_Hardware_CPU_ISA)》。

## cpuid 的基本用法

`cpuid` 是一条**非特权指令**，任何程序都可以执行：

  - 输入：`EAX` 指定**叶（leaf）**，部分叶还需要 `ECX` 指定**子叶（subleaf）**。
  - 输出：结果放在 `EAX`、`EBX`、`ECX`、`EDX` 四个寄存器里，每一位或一组位代表某个信息。

<!-- end list -->

``` mermaid
flowchart LR
    IN["输入<br/>EAX = 叶编号<br/>ECX = 子叶编号（部分叶）"] --> CPUID["cpuid 指令"]
    CPUID --> OUT["输出<br/>EAX / EBX / ECX / EDX<br/>各比特代表不同特性"]
```

图中：左边是调用前设置的寄存器，右边是 `cpuid` 返回的四个寄存器，通过检查其中的特定位判断某个特性是否存在。

## 常用的叶

| 叶（EAX）        | 子叶（ECX） | 返回内容                                                                                                 |
| ------------- | ------- | ---------------------------------------------------------------------------------------------------- |
| `0`           | \-      | 最大基础叶编号；`EBX/EDX/ECX` 组成厂商字符串（如 `GenuineIntel`、`AuthenticAMD`）                                       |
| `1`           | \-      | 型号信息（Family / Model / Stepping）；`ECX/EDX` 里是基础特性标志（SSE、SSE2、SSE4.2、AVX、FMA、POPCNT、AES、**OSXSAVE** 等） |
| `7`           | `0`     | 扩展特性标志（`EBX`：AVX2、BMI1/2、AVX512F、AVX512DQ/BW/VL 等；`ECX`：VNNI、VBMI 等；`EDX`：AMX 等）                     |
| `7`           | `1`     | 更多特性（AVX-VNNI、AVX10 等），见《[AVX10](/0383_Hardware_SIMD_AVX_AVX10)》                                     |
| `0xD`         | `0/1`   | XSAVE 状态区的大小，与 AVX-512、AMX 的上下文大小有关                                                                  |
| `0x80000000+` | \-      | 扩展叶：处理器名称字符串（品牌）、`LZCNT`、`SYSCALL`、长模式等                                                              |
| `0x24`        | `0`     | AVX10 版本与向量宽度                                                                                        |

表中三列：「叶」是 `EAX` 的值，「子叶」是 `ECX` 的值，「返回内容」是该叶提供的信息。具体的比特位置请参考 Intel/AMD
的手册，这里列出的是常用的几类。

### 几个常见特性位

| 特性                             | 叶与寄存器           | 位            |
| ------------------------------ | --------------- | ------------ |
| SSE4.2                         | 叶 1，`ECX`       | 20           |
| POPCNT                         | 叶 1，`ECX`       | 23           |
| AVX                            | 叶 1，`ECX`       | 28           |
| FMA                            | 叶 1，`ECX`       | 12           |
| OSXSAVE                        | 叶 1，`ECX`       | 27           |
| AVX2                           | 叶 7（子叶 0），`EBX` | 5            |
| AVX512F                        | 叶 7（子叶 0），`EBX` | 16           |
| AVX512\_VNNI                   | 叶 7（子叶 0），`ECX` | 11           |
| AMX-TILE / AMX-INT8 / AMX-BF16 | 叶 7（子叶 0），`EDX` | 24 / 25 / 22 |

表中三列：「特性」是名称，「叶与寄存器」说明查询哪里，「位」是比特编号。这些位置与厂商手册一致，**使用时仍应以手册为准**。

## 只检测 cpuid 还不够：操作系统支持

CPU 支持某条指令只说明**硬件能做**。像 AVX、AVX-512、AMX
这些使用了**额外寄存器状态**的指令，**操作系统必须支持保存和恢复这些寄存器**（在线程切换时），否则程序执行会崩溃。检测流程是：

``` mermaid
flowchart TB
    A["cpuid 叶 1：ECX.OSXSAVE = 1 ?"] -->|否| X["不能使用 AVX 系列"]
    A -->|是| B["执行 xgetbv(0)，读取 XCR0"]
    B --> C{"XCR0 的相应位已启用？<br/>SSE+AVX：位 1、2<br/>AVX-512：位 5、6、7<br/>AMX：位 17、18"}
    C -->|否| X
    C -->|是| D["再检查 cpuid 的具体特性位<br/>AVX2 / AVX512F / ..."]
    D --> E["可以使用"]
```

图中：

  - **OSXSAVE** 表示操作系统启用了 `XSAVE` 机制，允许程序用 `xgetbv` 指令读取**扩展控制寄存器
    XCR0**。
  - **XCR0** 中的各个位表示操作系统是否为某类寄存器状态（AVX 的 YMM 高半部分、AVX-512 的 ZMM
    与掩码寄存器、AMX 的 tile）保留了上下文空间。
  - 只有 **CPU 特性位** 与 **XCR0 对应位**
    都满足，才可以安全使用。在**虚拟机**里或者某些**被禁用的系统**上，CPU
    标志可能与实际可用性不一致，这是必须检查 XCR0 的原因。

## C/C++ 示例

### 使用 GCC/Clang 内建函数（最简单）

``` c
#include <stdio.h>

int main() {
    __builtin_cpu_init();
    printf("sse4.2   : %d\n", __builtin_cpu_supports("sse4.2"));
    printf("avx2     : %d\n", __builtin_cpu_supports("avx2"));
    printf("fma      : %d\n", __builtin_cpu_supports("fma"));
    printf("avx512f  : %d\n", __builtin_cpu_supports("avx512f"));
    printf("avx512vnni: %d\n", __builtin_cpu_supports("avx512vnni"));
}
```

`__builtin_cpu_supports` 内部会同时检查 cpuid 和 XCR0，是推荐用法。

### 直接调用 cpuid 与 xgetbv

``` c
#include <cpuid.h>
#include <stdint.h>
#include <stdio.h>

static uint64_t xgetbv0(void) {
    uint32_t eax, edx;
    __asm__ volatile("xgetbv" : "=a"(eax), "=d"(edx) : "c"(0));
    return ((uint64_t)edx << 32) | eax;
}

int main() {
    unsigned eax, ebx, ecx, edx;
    __cpuid(1, eax, ebx, ecx, edx);
    int osxsave = (ecx >> 27) & 1;
    int avx_hw  = (ecx >> 28) & 1;

    int avx_os = 0;
    if (osxsave) avx_os = (xgetbv0() & 0x6) == 0x6;       // XCR0 位 1 (SSE)、2 (AVX)

    __cpuid_count(7, 0, eax, ebx, ecx, edx);
    int avx2 = (ebx >> 5) & 1;

    printf("AVX2 usable: %d\n", avx_hw && avx_os && avx2);
}
```

### MSVC

``` c
#include <intrin.h>
int info[4];
__cpuid(info, 1);                 // info[0..3] = EAX, EBX, ECX, EDX
__cpuidex(info, 7, 0);            // 带子叶
unsigned long long xcr0 = _xgetbv(0);
```

## 命令行与系统工具

``` bash
lscpu | grep -E "Model name|Flags"                   # 型号与特性标志
grep -o -w -E 'avx|avx2|fma|avx512[a-z_0-9]*|amx[a-z_0-9]*' /proc/cpuinfo | sort -u
cpuid                                                # 独立的 cpuid 工具，输出完整解析
```

  - Linux 的 `/proc/cpuinfo` 里的 `flags` 由内核综合 cpuid 与操作系统支持情况得出，**比单纯看
    cpuid 更接近"实际可用"**。
  - Windows 上可以用 CPU-Z、Coreinfo，或 `IsProcessorFeaturePresent` API。

## 运行时分发

得到检测结果之后，常用做法是**为不同指令集准备多份实现，运行时选择最快的**：

| 做法              | 说明                                                                        |
| --------------- | ------------------------------------------------------------------------- |
| 函数指针 / `ifunc`  | 程序启动时检测一次，把函数指针指向最合适的实现；glibc 用 `ifunc`（GNU indirect function）机制实现内存函数的分发 |
| `target_clones` | 编译器自动生成多版本并分发，见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》             |
| 独立库             | 为每个指令集编译一个库，加载时选择                                                         |
| 数学库自带分发         | MKL、oneDNN、OpenVINO 等库内部自动检测 CPU 并选择最优内核                                  |

表中两列：「做法」是方式，「说明」是机制。

## 需要注意的情况

| 情况        | 说明                                                                                                 |
| --------- | -------------------------------------------------------------------------------------------------- |
| 虚拟机       | 宿主机可能屏蔽部分 CPU 特性，**以客户机里 cpuid 的结果为准**                                                             |
| Hybrid 架构 | P-Core 与 E-Core 的特性应一致；早期 Alder Lake 的 AVX-512 差异导致客户端禁用，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》 |
| 厂商差异      | Intel 与 AMD 对同名特性标志的位置一致，但支持的子集不同                                                                  |
| 缓存信息      | 叶 `4`（Intel）或 `0x8000001D`（AMD）可以获得缓存参数，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》     |
| 检测成本      | `cpuid` 本身较慢（在虚拟机中可能触发退出，耗时可达微秒级），**不要在热点循环里反复调用**，初始化时检测一次并缓存结果                                   |

表中两列：「情况」是场景，「说明」是要点。

## 相关文章

  - 指令集扩展见《[AVX2 与
    FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》《[AMX](/0384_Hardware_SIMD_AMX)》《[VNNI](/0385_Hardware_SIMD_VNNI)》。
  - 编译选项与分发见《[AVX 编译](/0150_Hardware_SIMD_AVX_CodeCompile)》。

## Reference

  - [CPUID - Wikipedia](https://en.wikipedia.org/wiki/CPUID)
  - [GCC: x86 Built-in Functions
    (\_\_builtin\_cpu\_supports)](https://gcc.gnu.org/onlinedocs/gcc/x86-Built-in-Functions.html)
  - [cpuid - Linux 命令行工具](http://www.etallen.com/cpuid.html)
  - Intel 64 and IA-32 Architectures Software Developer's Manual, Volume
    2 (CPUID instruction)
