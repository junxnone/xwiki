-----

| Title     | Programing Debug ASan                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:15:41Z`                               |
| Updated @ | `2026-12-01T01:15:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/538) |

-----

# AddressSanitizer

**AddressSanitizer（ASan）**是编译器插桩的**内存错误检测器**：越界访问（堆/栈/全局）、释放后使用（use-after-free）、重复释放、内存泄漏（配合
LeakSanitizer）。它把传统上要靠 [Valgrind](0541_Programing_Debug_Valgrind.md)
几十倍慢速发现的问题，缩小到约 **2 倍**开销，所以可以放进日常测试与
CI。GCC、Clang、MSVC（`/fsanitize=address`）都支持。内核版本见 [KASAN 与
lockdep](https://junxnone.github.io/linux/#/0465_Driver_Debug_KASAN)。

## 原理：影子内存

``` mermaid
flowchart LR
    A["访问地址 addr"] --> B["影子地址 等于 addr 右移 3 位 再加偏移"]
    B --> C{"影子字节 表示 可访问?"}
    C -->|"是"| D["正常访问"]
    C -->|"否 红区 或 已释放"| E["报告错误 并终止"]
```

图中：每 8 字节应用内存对应 1 字节**影子内存**，记录这 8 字节的可访问状态；编译器在每次读写前插入检查。`malloc`
的对象两侧放**红区（redzone）**，`free`
的内存进入\*\*隔离区（quarantine）\*\*并标记为不可访问，所以越界与释放后使用立即被发现。

影子地址计算：

$$ \\text{shadow}(a) = (a \\gg 3) + \\text{offset} $$

其中：

  - $a$：应用访问的地址；
  - $\\gg 3$：右移 3 位（除以 8，8 字节一组）；
  - $\\text{offset}$：平台相关的固定偏移，决定影子区的位置；
  - $\\text{shadow}(a)$：存放该 8 字节状态的影子字节地址。

## 使用

``` bash
gcc -fsanitize=address -fno-omit-frame-pointer -g -O1 demo.c -o demo     # clang 同
g++ -fsanitize=address,undefined -fno-omit-frame-pointer -g main.cpp     # 组合 UBSan，见 UndefinedBehaviorSanitizer
cmake -S . -B build -DCMAKE_CXX_FLAGS="-fsanitize=address -fno-omit-frame-pointer" -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address"
./demo
```

`-fno-omit-frame-pointer` 让报告里的栈更准确；`-O1` 兼顾速度与可读性；链接时也要带
`-fsanitize=address`。Windows：`cl /fsanitize=address /Zi`，见
[MSVC](0501_Programing_Compiler_MSVC.md)。

## 读报告

``` c
int main(void) { int a[4]; a[4] = 1; return 0; }       // 栈越界
```

``` text
==1234==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7ffe... at pc 0x55... bp ... sp ...
WRITE of size 4 at 0x7ffe... thread T0
    #0 0x55... in main demo.c:1
    #1 0x7f... in __libc_start_main
Address 0x7ffe... is located in stack of thread T0 at offset 48 in frame
    #0 0x55... in main demo.c:1
  This frame has 1 object(s):
    [32, 48) 'a' (line 1) <== Memory access at offset 48 overflows this variable
SUMMARY: AddressSanitizer: stack-buffer-overflow demo.c:1 in main
```

| 报告类型                                                                   | 含义                      |
| ---------------------------------------------------------------------- | ----------------------- |
| `heap-buffer-overflow`                                                 | 堆越界，并给出**分配者栈**         |
| `stack-buffer-overflow`                                                | 栈数组越界                   |
| `global-buffer-overflow`                                               | 全局变量越界                  |
| `heap-use-after-free`                                                  | 释放后使用，给出**分配栈与释放栈**     |
| `stack-use-after-return` / `use-after-scope`                           | 函数返回/作用域结束后使用栈变量        |
| `double-free` / `attempting free on address which was not malloc()-ed` | 重复/非法释放                 |
| `detected memory leaks`                                                | 泄漏（LeakSanitizer，退出时汇总） |

报告三段式：**出错访问的栈、分配栈、释放栈**——对 use-after-free 几乎直接指出谁释放早了。栈符号化需要 `-g` 与
`llvm-symbolizer`，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)。

## 运行时选项

``` bash
ASAN_OPTIONS=detect_leaks=1:halt_on_error=0:abort_on_error=1:detect_stack_use_after_return=1 ./demo
ASAN_OPTIONS=symbolize=1:print_stacktrace=1:log_path=/tmp/asan.log ./demo
LSAN_OPTIONS=suppressions=lsan.supp:print_suppressions=0 ./demo     # 泄漏抑制
ASAN_SYMBOLIZER_PATH=/usr/bin/llvm-symbolizer ./demo
```

| 选项                              | 作用                                                                         |
| ------------------------------- | -------------------------------------------------------------------------- |
| `detect_leaks`                  | 退出时检查泄漏（Linux x86 默认开）                                                     |
| `halt_on_error=0`               | 报告后继续（需 `-fsanitize-recover=address`）                                      |
| `abort_on_error=1`              | 出错调用 `abort()` 产生 core，见 [core dump 分析](0532_Programing_Debug_GDB_Core.md) |
| `detect_stack_use_after_return` | 检测返回后使用栈                                                                   |
| `quarantine_size_mb`            | 隔离区大小，越大越容易抓 use-after-free                                                |
| `fast_unwind_on_malloc=0`       | 更完整的分配栈                                                                    |

## 与调试器、CI 配合

  - **在 gdb 里**：对 `__asan::ReportGenericError` 下断点（`b
    __asan_report_error`），出错时停在现场，见 [GDB
    断点](0528_Programing_Debug_GDB_Breakpoint.md)；
  - **CI**：Debug 构建 + ASan 跑单元测试，见
    [CTest](0547_Programing_test_CTest.md)、[矩阵构建](0484_Tools_Github_actions_Matrix.md)：

<!-- end list -->

``` yaml
- run: cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer"
- run: cmake --build build -j && ctest --test-dir build --output-on-failure
  env: { ASAN_OPTIONS: "detect_leaks=1:abort_on_error=1" }
```

  - **fuzzing**：libFuzzer/AFL 通常与 ASan 一起使用以发现内存错误，见
    [Clang](0500_Programing_Compiler_Clang.md)。

## 局限

| 局限                     | 说明                                                            |
| ---------------------- | ------------------------------------------------------------- |
| 开销                     | 运行约 2×、内存约 2–3×                                               |
| 不能与 TSan/MSan 同时       | 它们互斥，需分别构建，见 [ThreadSanitizer](0540_Programing_Debug_TSan.md) |
| 只检测**被执行到**的路径         | 依赖测试覆盖率，见 [测试覆盖率](0545_Programing_test_Coverage.md)           |
| 越界跳过红区                 | 偏移很大的越界可能落到另一个有效对象                                            |
| 未初始化读取                 | 不检测，用 MSan（Clang）或 Valgrind                                   |
| 第三方闭源库                 | 未插桩，错误只在被插桩代码访问时发现                                            |
| 与 `LD_PRELOAD`/某些分配器冲突 | 避免同时使用                                                        |

## 与 Valgrind 对比

|         | ASan      | [Valgrind](0541_Programing_Debug_Valgrind.md) Memcheck |
| ------- | --------- | ------------------------------------------------------ |
| 方式      | **编译期插桩** | 运行期二进制翻译（无需重编译）                                        |
| 速度      | \~2×      | \~20–50×                                               |
| 未初始化内存  | 不支持       | 支持                                                     |
| 栈/全局越界  | **支持**    | 基本不支持                                                  |
| 需要源码重编译 | 是         | 否                                                      |

## 常见问题

1.  **链接报 `undefined reference to __asan_...`**：链接时漏了
    `-fsanitize=address`。
2.  **泄漏报告太多（第三方库）**：用 `LSAN_OPTIONS=suppressions=` 抑制。
3.  **报告栈没有行号**：缺 `-g` 或 symbolizer。
4.  **容器/ptrace 限制下 LeakSanitizer 失败**：`detect_leaks=0` 或加权限。
5.  **想在生产使用**：开销偏大，可用 **HWASan**（ARM64）、GWP-ASan（采样式），或
    `-fsanitize=address` 仅用于预发布。

## 相关文章

  - [UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md)
  - [ThreadSanitizer](0540_Programing_Debug_TSan.md)
  - [Valgrind](0541_Programing_Debug_Valgrind.md)
  - [警告选项 -Wall -Wextra](0498_Programing_Compiler_GCC_Warnings.md)
