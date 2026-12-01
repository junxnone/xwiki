-----

| Title     | Programing Debug Valgrind                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:15:57Z`                               |
| Updated @ | `2026-12-01T01:15:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/541) |

-----

# Valgrind

**Valgrind** 是一个**动态二进制插桩框架**：它在软件
CPU（虚拟机）里运行你的程序，**无需重新编译**就能检查内存错误、泄漏、线程问题与性能热点。最著名的工具是
**Memcheck**（内存检查）。相比 [AddressSanitizer](0538_Programing_Debug_ASan.md)
更慢（20–50×），但**不用改构建**，且能检测**未初始化内存使用**。Linux 内存泄漏的概念见
[内存泄漏排查](https://junxnone.github.io/linux/#/0318_Linux_Perf_MemoryLeak)（若无请参照
valgrind 部分）。

## 工具套件

| 工具                  | 用途                                                           |
| ------------------- | ------------------------------------------------------------ |
| **Memcheck**（默认）    | 非法读写、使用未初始化值、泄漏、重复释放、`malloc/free` 不匹配                       |
| **Helgrind / DRD**  | 数据竞争与锁序检测，见 [ThreadSanitizer](0540_Programing_Debug_TSan.md) |
| **Callgrind**       | 函数调用与指令计数，配合 **KCachegrind** 可视化，做性能剖析                       |
| **Cachegrind**      | 缓存与分支预测模拟                                                    |
| **Massif**          | **堆内存使用**随时间变化的剖析                                            |
| **DHAT**            | 堆分配的使用模式（短命/低利用率分配）                                          |
| **Lackey/Nulgrind** | 示例/空工具                                                       |

## Memcheck 使用

``` bash
sudo apt install valgrind                       # 见 系统包管理 apt
gcc -g -O0 demo.c -o demo                       # 带调试信息，低优化，见 调试符号 -g 与 PDB
valgrind ./demo                                 # 默认 Memcheck
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes --error-exitcode=1 ./demo
valgrind --leak-check=full --log-file=vg.%p.log ./demo arg1
valgrind --suppressions=my.supp ./demo
```

``` c
// demo.c
#include <stdlib.h>
#include <string.h>
int main(void) {
    int *a = malloc(4 * sizeof(int));
    a[4] = 1;                    // 堆越界写
    int x; if (x) a[0] = 2;      // 使用未初始化的值
    free(a); free(a);            // 重复释放
    malloc(100);                 // 泄漏
    return 0;
}
```

``` text
==1234== Invalid write of size 4
==1234==    at 0x109171: main (demo.c:5)
==1234==  Address 0x4a4a050 is 0 bytes after a block of size 16 alloc'd
==1234==    at 0x483B7F3: malloc (vg_replace_malloc.c:307)
==1234==    by 0x109162: main (demo.c:4)
==1234== Conditional jump or move depends on uninitialised value(s)
==1234==    at 0x10917E: main (demo.c:6)
==1234==  Uninitialised value was created by a stack allocation   (--track-origins=yes)
==1234== Invalid free() / delete / delete[] / realloc()
==1234== HEAP SUMMARY:  in use at exit: 100 bytes in 1 blocks
==1234== LEAK SUMMARY:  definitely lost: 100 bytes in 1 blocks
```

## 泄漏分类

| 类别                  | 含义                       | 是否严重      |
| ------------------- | ------------------------ | --------- |
| **definitely lost** | 没有任何指针指向，确定泄漏            | **要修复**   |
| **indirectly lost** | 被"definitely lost"的块引用的块 | 修复上层即可    |
| **possibly lost**   | 只有指向块**内部**的指针（可能是指针运算）  | 通常也需检查    |
| **still reachable** | 退出时仍有指针（全局/静态持有）         | 多数无害，不是泄漏 |
| suppressed          | 已被抑制                     | —         |

`--leak-check=full` 给出每个泄漏块的**分配栈**，定位到 `malloc` 的调用点。

## Massif：堆使用剖析

``` bash
valgrind --tool=massif --time-unit=B ./app
ms_print massif.out.1234 | less           # 文本图：堆随时间变化与峰值的分配栈
massif-visualizer massif.out.1234         # 图形
```

回答"**内存主要被哪些调用栈占用**"，对排查内存暴涨、优化峰值很有用，见
[内存泄漏排查](https://junxnone.github.io/linux/#/0318_Linux_Perf_MemoryLeak)
一类问题。

## Callgrind：性能剖析

``` bash
valgrind --tool=callgrind --dump-instr=yes ./app
callgrind_annotate callgrind.out.1234 | head -30
kcachegrind callgrind.out.1234            # 调用图与逐行成本
valgrind --tool=cachegrind --branch-sim=yes ./app
```

Callgrind 给的是**确定性的指令数**（不受系统噪声影响），适合小范围对比优化效果；采样型剖析见
[FlameGraph](0285_Doc_FlameGraph.md)、`perf`。

## 抑制文件

``` text
{
   ignore_libfoo_leak
   Memcheck:Leak
   match-leak-kinds: reachable
   fun:malloc
   ...
   obj:*/libfoo.so*
}
```

``` bash
valgrind --gen-suppressions=all ./app 2>&1 | grep -A20 '^{'     # 自动生成抑制条目
```

## 在测试与 CI 中使用

``` bash
valgrind --error-exitcode=1 --leak-check=full -q ./unit_tests       # 有错误则返回非 0
ctest -T memcheck                                                    # CTest 集成，见 CTest
```

CTest 的 `MemoryCheckCommand` 设为 valgrind，即可用 `ctest -T memcheck` 批量检查，见
[CTest](0547_Programing_test_CTest.md)；速度慢，常放在夜间任务。

## 局限

| 局限                 | 说明                                                         |
| ------------------ | ---------------------------------------------------------- |
| **慢**（20–50×）、内存翻倍 | 不适合大规模/实时测试                                                |
| 不检测**栈数组与全局变量**越界  | 只检测堆块与已知区域；用 ASan 补充                                       |
| 优化代码可能误报/漏报        | 建议 `-O0`/`-O1`                                             |
| 不支持所有指令/新 CPU 特性   | 新指令集（AVX-512 等）可能缺失                                        |
| 平台                 | Linux、macOS（部分）、Solaris；**Windows 不支持**（用 Dr. Memory/ASan） |
| 多线程串行化             | Valgrind 将线程串行运行，行为与真实并发不同                                 |
| Go/JIT 语言          | 不合适                                                        |

## 与其他工具对比

| 工具                                                | 方式    | 速度 | 未初始化 | 需重编译      |
| ------------------------------------------------- | ----- | -- | ---- | --------- |
| **Valgrind Memcheck**                             | 二进制翻译 | 慢  | ✔    | 否         |
| [AddressSanitizer](0538_Programing_Debug_ASan.md) | 编译插桩  | 快  | ✘    | 是         |
| MSan（Clang）                                       | 编译插桩  | 中  | ✔    | 是（所有依赖也要） |
| `mtrace`/`MALLOC_CHECK_`/`libc` 钩子                | 运行时   | 极快 | ✘    | 否         |
| `heaptrack`/`jemalloc profiling`                  | 采样分配  | 快  | —    | 否         |
| Dr. Memory（Windows）                               | 二进制插桩 | 慢  | ✔    | 否         |

## 常见问题

1.  **`Invalid read ... by 0x...: ???`**：缺调试信息，加 `-g`；系统库符号 `libc6-dbg`。
2.  **`still reachable` 很多**：多为全局/单例，不是泄漏；用
    `--show-leak-kinds=definite,possible` 关注重点。
3.  **跑起来太慢**：缩小输入；只对可疑测试运行；换 ASan。
4.  **`Warning: client switching stacks?`**：协程/自定义栈，使用
    `--max-stackframe`；
5.  **`Conditional jump depends on uninitialised value`
    找不到来源**：`--track-origins=yes`。
6.  **在容器中运行**：需要足够内存；Alpine/musl 可能不兼容。

## 相关文章

  - [AddressSanitizer](0538_Programing_Debug_ASan.md)
  - [ThreadSanitizer](0540_Programing_Debug_TSan.md)
  - [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)
  - [CTest](0547_Programing_test_CTest.md)
