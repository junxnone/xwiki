-----

| Title     | Hardware Data Alignment                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:39:51Z`                               |
| Updated @ | `2026-11-29T13:39:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/429) |

-----

# 内存对齐与结构体布局

**内存对齐（Alignment）** 指数据的地址必须是其大小（或特定值）的整数倍。例如 4 字节的 `int` 应放在地址为 4
的倍数的位置。对齐既是硬件的要求，也影响**性能、原子性和可移植性**。编译器会自动在结构体里插入**填充字节（padding）**
满足对齐，使得 `sizeof(struct)` 常常比成员大小之和更大。理解这些，才能控制数据布局、节省内存、避免伪共享、让 SIMD
高效加载。数据类型的位表示见《[整数与补码](/0347_Hardware_Data_Integer)》《[字节序](/0348_Hardware_Data_Endian)》，缓存行见《[Cache
Line](/0369_Hardware_CPU_Cache_Line)》。

## 为什么需要对齐

| 原因                  | 说明                                                                                                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **硬件访存的粒度**         | 内存和缓存以固定宽度（总线宽度、缓存行）读写；**跨越边界的访问需要两次读取并拼合**                                                                            |
| **早期 / 部分架构不允许未对齐** | 某些 Arm、MIPS、SPARC 在访问未对齐地址时会触发异常，或必须由软件模拟；**x86 允许但可能更慢**                                                              |
| **原子操作要求**          | 原子读写通常要求自然对齐，**跨缓存行的原子操作**在 x86 上会引发"拆分锁"，极慢甚至被系统限制，见《[原子操作与锁](/0409_Hardware_CPU_Atomics)》                            |
| **SIMD 指令**         | 部分向量加载 / 存储指令要求 16 / 32 / 64 字节对齐，否则异常，见《[SSE](/0380_Hardware_SIMD_SSE)》《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》 |
| **缓存行利用**           | 对象横跨两个缓存行会让一次访问变成两次，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》                                                     |

表中两列：「原因」是方面，「说明」是内容。

## 自然对齐规则

在大多数 64 位平台（x86-64、AArch64 的 LP64 模型）上：

| 类型                                        | 大小（字节）       | 对齐要求（字节）     |
| ----------------------------------------- | ------------ | ------------ |
| `char` / `int8_t`                         | 1            | 1            |
| `short` / `int16_t`                       | 2            | 2            |
| `int` / `float` / `int32_t`               | 4            | 4            |
| `long`（Linux） / `double` / `int64_t` / 指针 | 8            | 8            |
| `long double`（x86-64）                     | 16           | 16           |
| `__m128` / `__m256` / `__m512`            | 16 / 32 / 64 | 16 / 32 / 64 |

表中三列：「类型」是 C/C++
类型，「大小」是字节数，「对齐要求」是地址必须是它的倍数。**对齐要求等于类型大小（自然对齐）**，上表是典型值，不同
ABI（如 Windows 64 位的 `long` 为 4 字节）略有差异。

## 结构体布局与填充

结构体的规则：

1.  每个成员按**自己的对齐要求**放置，必要时在**前面**插入填充；
2.  结构体**整体**的对齐要求等于**最大成员的对齐要求**；
3.  结构体大小要向上补齐到**整体对齐的倍数**（尾部填充），这样数组里的每个元素也都对齐。

<!-- end list -->

``` c
struct A {          // 成员顺序不佳
    char  a;        // 偏移 0，占 1
                    // 填充 3 字节
    int   b;        // 偏移 4，占 4
    char  c;        // 偏移 8，占 1
                    // 填充 7 字节（让 double 对齐到 8）
    double d;       // 偏移 16，占 8
};                  // sizeof(A) = 24，整体对齐 8

struct B {          // 按大小降序排列
    double d;       // 偏移 0，占 8
    int    b;       // 偏移 8，占 4
    char   a;       // 偏移 12，占 1
    char   c;       // 偏移 13，占 1
                    // 尾部填充 2 字节
};                  // sizeof(B) = 16，整体对齐 8
```

两个结构体成员完全相同，**仅因顺序不同，大小就是 24 与 16**，节省了 33%。成员大小之和是 $1+4+1+8 = 14$
字节，填充分别占了 10 和 2 字节。

### 布局示意

``` mermaid
flowchart LR
    subgraph SA["struct A（24 字节）"]
        direction LR
        a1["a<br/>1"] --- p1["pad<br/>3"] --- b1["b<br/>4"] --- c1["c<br/>1"] --- p2["pad<br/>7"] --- d1["d<br/>8"]
    end
    subgraph SB["struct B（16 字节）"]
        direction LR
        d2["d<br/>8"] --- b2["b<br/>4"] --- a2["a<br/>1"] --- c2["c<br/>1"] --- p3["pad<br/>2"]
    end
```

图中：

  - 方框里的数字是占用的字节数，**`pad` 是编译器插入的填充**，不存储有用数据。
  - `struct A` 把小成员和大成员交错放置，**每次遇到更大对齐要求的成员，前面就要补足填充**。
  - `struct B` 按**对齐要求从大到小**排列，几乎没有内部填充，只在尾部补齐。

### 查看与控制

``` c
#include <stddef.h>
#include <stdalign.h>

printf("sizeof(A)=%zu alignof(A)=%zu\n", sizeof(struct A), alignof(struct A));
printf("offsetof(A, d)=%zu\n", offsetof(struct A, d));
```

``` bash
# 查看实际布局：pahole（dwarves 包），需要带调试信息编译
gcc -g -c layout.c && pahole -C A layout.o
# struct A { char a; /* 0 1 */  /* XXX 3 bytes hole */  int b; /* 4 4 */ ... }
```

`pahole` 会明确标出 `hole`（内部空洞）和 `padding`（尾部填充），是**分析和优化数据结构布局**的标准工具。

## 控制对齐

| 方法                                                                       | 作用                | 示例                                         |
| ------------------------------------------------------------------------ | ----------------- | ------------------------------------------ |
| `alignas(N)`（C++11）/ `_Alignas(N)`（C11）                                  | 强制变量或类型按 $N$ 字节对齐 | `alignas(64) char buf[1024];`              |
| `__attribute__((aligned(N)))`（GCC / Clang）                               | 同上                | `float v[8] __attribute__((aligned(32)));` |
| `#pragma pack(push, 1)` / `__attribute__((packed))`                      | **取消填充**，成员紧挨排列   | 用于网络协议、文件格式的二进制映射                          |
| `alignof(T)`                                                             | 查询类型的对齐要求         |                                            |
| `aligned_alloc` / `posix_memalign` / `_mm_malloc` / `std::aligned_alloc` | 按指定对齐分配堆内存        | `aligned_alloc(64, size)`                  |
| `std::hardware_destructive_interference_size`                            | 避免伪共享的推荐对齐（通常 64） | 并发数据结构                                     |

表中三列：「方法」是手段，「作用」是功能，「示例」是用法。

``` cpp
// 避免伪共享：每个计数器独占一个缓存行
struct alignas(64) PaddedCounter {
    std::atomic<long> v;
    // 编译器会自动补齐到 64 字节
};
PaddedCounter counters[NUM_THREADS];
```

## 打包结构（packed）的代价与陷阱

``` c
#pragma pack(push, 1)
struct Packet {
    uint8_t  type;       // 偏移 0
    uint32_t length;     // 偏移 1  ← 未对齐！
    uint16_t crc;        // 偏移 5
};                       // sizeof = 7，没有填充
#pragma pack(pop)
```

| 问题           | 说明                                                      |
| ------------ | ------------------------------------------------------- |
| **未对齐访问**    | `length` 位于偏移 1，访问它是未对齐读：x86 上较慢（尤其跨缓存行时），部分 Arm 平台可能异常 |
| **取地址 / 引用** | 对 packed 成员取指针后**用普通指针解引用，是未定义行为**，编译器可能生成对齐假设的指令而崩溃    |
| **可移植性**     | 字节序与对齐都影响跨平台解析                                          |

表中两列：「问题」是风险，「说明」是原因。**更安全的做法**是用 `memcpy` 逐字段拷贝到对齐的局部变量：

``` c
uint32_t length;
memcpy(&length, p + 1, sizeof(length));      // 编译器会优化成合适的（可能未对齐的）单条加载指令
length = le32toh(length);                    // 再处理字节序，见《字节序》
```

## 未对齐访问的性能

| 情形                      | 代价                                                                 |
| ----------------------- | ------------------------------------------------------------------ |
| x86，未对齐但**不跨缓存行**       | 现代 CPU 上**几乎没有额外开销**                                               |
| x86，**跨缓存行**（分裂加载 / 存储） | 需要两次缓存访问，**延迟和吞吐约翻倍**                                              |
| x86，**跨页边界**            | 还要两次 TLB 查询，更慢，见《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》 |
| x86，**跨缓存行的原子操作（拆分锁）**  | **极慢（数千周期），并锁住总线**，Linux 可以检测并告警（`split_lock_detect`）              |
| 较老的 / 严格的 Arm、MIPS      | 可能触发对齐异常，由内核模拟（很慢）或直接崩溃                                            |
| SIMD 对齐加载（如 `movaps`）   | 地址未对齐会触发 `#GP` 异常                                                  |

表中两列：「情形」是场景，「代价」是后果。**数据保持自然对齐是最稳妥的做法**。

## 数据布局优化

| 做法                      | 说明                                                                             |
| ----------------------- | ------------------------------------------------------------------------------ |
| **成员按大小降序排列**           | 减少内部填充，结构体更小，**同样缓存里能放更多对象**                                                   |
| **冷热分离**                | 常访问的成员放在一起，使它们落在同一缓存行，其余放另一个结构，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》  |
| **AoS 转 SoA**           | 数组结构体改为"结构体数组"，同一字段连续存放，有利于 SIMD 与缓存，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》   |
| **用更小的类型**              | `int32` → `int16` / `uint8`，同一缓存行放更多元素，见《[整数与补码](/0347_Hardware_Data_Integer)》 |
| **位域（bitfield）**        | 把多个小标志位打包到一个整数里；**位域的布局由实现定义，跨平台不可靠**                                          |
| **对齐到缓存行（64 B）**        | 对多线程各自独立使用的数据，避免伪共享                                                            |
| **大对象按 4 KB / 2 MB 对齐** | 配合大页，见《[大页](/0375_Hardware_Memory_HugePage)》                                   |

表中两列：「做法」是手段，「说明」是目的与注意事项。

## 对齐与 SIMD

``` c
#include <immintrin.h>
alignas(32) float a[8];                       // 栈或全局数组，32 字节对齐
float* p = (float*)aligned_alloc(32, 8 * sizeof(float));   // 堆：注意 size 要是对齐的倍数（C11 要求）
__m256 v = _mm256_load_ps(a);                 // 对齐加载（要求 32 字节对齐，否则崩溃）
__m256 w = _mm256_loadu_ps(p + 1);            // 未对齐加载（不要求，现代 CPU 上对齐时同样快）
free(p);
```

  - 对齐加载 / 存储指令（`load`、`store`）要求对齐；**不对齐的版本（`loadu`、`storeu`）在现代 CPU
    上对齐数据时与对齐版同样快**，所以常见做法是**默认用 `loadu`，同时尽量让数据对齐**。
  - 对**长度也要对齐**：循环处理时，数组长度补齐到向量宽度的倍数，可以避免尾部处理。

## 调试与检查

| 工具                                                                 | 用途                   |
| ------------------------------------------------------------------ | -------------------- |
| `pahole`                                                           | 查看结构体布局、空洞、填充，给出优化建议 |
| `-Wpadded`（GCC / Clang）                                            | 编译时对每处填充发出警告         |
| `-fsanitize=alignment`（UBSan）                                      | 运行时检查未对齐访问           |
| `static_assert(sizeof(T) == N)` / `static_assert(alignof(T) == N)` | 在代码里固定约定             |
| `perf stat -e misalign_mem_ref.loads`（Intel，事件名随微架构）               | 统计未对齐访存              |

表中两列：「工具」是名称，「用途」是功能。

## Reference

  - [Data structure alignment -
    Wikipedia](https://en.wikipedia.org/wiki/Data_structure_alignment)
  - [The Lost Art of Structure Packing (Eric
    Raymond)](http://www.catb.org/esr/structure-packing/)
  - [pahole(1) -
    dwarves](https://man7.org/linux/man-pages/man1/pahole.1.html)
  - [alignas specifier -
    cppreference](https://en.cppreference.com/w/cpp/language/alignas)
  - [What Every Programmer Should Know About Memory
    (Drepper)](https://www.akkadia.org/drepper/cpumemory.pdf)
