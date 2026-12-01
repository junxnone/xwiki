-----

| Title     | Programing Debug UBSan                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:15:46Z`                               |
| Updated @ | `2026-12-01T01:15:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/539) |

-----

# UndefinedBehaviorSanitizer

C/C++ 的**未定义行为（UB，Undefined
Behavior）**——有符号整数溢出、空指针解引用、越界移位、除零、未对齐访问——标准不规定结果，编译器可以假设它"永不发生"并据此优化，导致**优化后行为诡异**、偶发崩溃、安全漏洞。**UBSan**
在这些操作处插入运行时检查，**一旦触发就报告位置与原因**。开销很小（约 20%\~50%），常与
[AddressSanitizer](0538_Programing_Debug_ASan.md) 一起使用。

## 使用

``` bash
gcc -fsanitize=undefined -g -O1 demo.c -o demo              # 一组常用检查
clang -fsanitize=undefined,address -fno-omit-frame-pointer -g demo.c
clang -fsanitize=integer demo.c                              # Clang：含无符号溢出等"定义但常是 bug"的检查
gcc -fsanitize=undefined -fno-sanitize-recover=all demo.c    # 出错即终止（CI 推荐）
UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1 ./demo
```

``` c
// demo.c
#include <limits.h>
int main(int argc, char **argv) {
    int x = INT_MAX;
    x += argc;                  // 有符号溢出
    int s = 1 << (31 + argc);   // 移位越界
    int *p = 0;
    return *p + x + s;          // 空指针解引用
}
```

``` text
demo.c:5:7: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
demo.c:6:15: runtime error: shift exponent 32 is too large for 32-bit type 'int'
demo.c:8:13: runtime error: load of null pointer of type 'int'
```

## 常用检查项

| 选项                                                | 检测内容                    |
| ------------------------------------------------- | ----------------------- |
| `signed-integer-overflow`                         | 有符号整数溢出（UB；无符号溢出是定义的回绕） |
| `shift`                                           | 移位位数越界、对负数左移            |
| `integer-divide-by-zero`                          | 整数除零                    |
| `null`                                            | 解引用空指针                  |
| `alignment`                                       | 未对齐的指针访问                |
| `bounds`                                          | 数组越界访问（编译期已知大小的数组）      |
| `object-size`                                     | 超出对象大小的访问               |
| `vptr`                                            | C++ 错误的向下转型、对象类型不匹配     |
| `float-cast-overflow`                             | 浮点转整型溢出                 |
| `bool` / `enum`                                   | 非法 bool/enum 值          |
| `return` / `unreachable`                          | 到达不可达代码、非 void 函数无返回    |
| `pointer-overflow`                                | 指针算术溢出                  |
| `nonnull-attribute` / `returns-nonnull-attribute` | 传 NULL 给 nonnull 参数     |
| `-fsanitize=undefined`                            | 以上大多数的集合                |

``` bash
gcc -fsanitize=signed-integer-overflow,shift,null,bounds demo.c    # 选择性开启
clang -fsanitize=undefined -fsanitize-minimal-runtime ...          # 极简运行时，可用于生产（只打印/trap，无诊断）
gcc -fsanitize=undefined -fsanitize-trap=all ...                   # 出错直接 trap（SIGILL），零依赖
```

## 为什么 UB 危险：优化的"假设"

``` c
int f(int x) { return x + 1 > x; }      // 若 x 为有符号：编译器可假设不溢出，直接优化为 return 1
```

``` bash
gcc -O2 -S f.c          # f 被优化成 "mov eax, 1; ret"，即使 x = INT_MAX 时数学上应为 0
```

编译器依据"UB 不会发生"优化，所以 **-O0 正常、-O2 出错**是典型的 UB 症状。UBSan
在**运行时**把这类隐患暴露出来；[警告选项](0498_Programing_Compiler_GCC_Warnings.md)
只能发现部分，见 [优化选项](0499_Programing_Compiler_GCC_Optimize.md)、[前端 优化器
后端](0496_Programing_Compiler_Architecture.md)。

## 与 ASan/TSan/MSan 的组合

| 组合                   | 说明                                                                    |
| -------------------- | --------------------------------------------------------------------- |
| **ASan + UBSan**     | 常用组合，可同时开启：`-fsanitize=address,undefined`                             |
| ASan + TSan          | **不能**同时使用                                                            |
| MSan（Clang，检测未初始化读取） | 与 ASan 互斥，需单独构建                                                       |
| `-fsanitize=fuzzer`  | libFuzzer + ASan + UBSan，见 [Clang](0500_Programing_Compiler_Clang.md) |

构建矩阵里为不同 sanitizer 分别建 job，见
[矩阵构建](0484_Tools_Github_actions_Matrix.md)。

## 抑制与报告

``` bash
UBSAN_OPTIONS=suppressions=ubsan.supp:print_stacktrace=1 ./demo
# ubsan.supp
#   signed-integer-overflow:third_party/hash.c       # 对已知问题的第三方文件抑制
#   alignment:*/legacy/*
```

``` c
__attribute__((no_sanitize("undefined"))) uint32_t hash(...) { /* 有意依赖回绕 */ }    // 局部关闭
```

有意利用的回绕应用**无符号类型**或 `__builtin_add_overflow` 明确表达。

## 常见问题

1.  **报告没有堆栈**：`UBSAN_OPTIONS=print_stacktrace=1`，并带 `-g`，见 [调试符号 -g 与
    PDB](0526_Programing_Debug_Symbols.md)。
2.  **只打印不终止，测试不会失败**：加 `-fno-sanitize-recover=all` 让 CI 失败。
3.  **无符号溢出不报**：它是合法回绕；Clang `-fsanitize=unsigned-integer-overflow`
    额外检查。
4.  **第三方库大量报错**：抑制文件，或对其单独不开 sanitizer。
5.  **与 `-O2` 对比**：先用 UBSan 清理，再提高优化级别。
6.  **MSVC**：支持 ASan，UBSan 支持有限；可用 clang-cl，见
    [MSVC](0501_Programing_Compiler_MSVC.md)。

## 相关文章

  - [AddressSanitizer](0538_Programing_Debug_ASan.md)
  - [ThreadSanitizer](0540_Programing_Debug_TSan.md)
  - [警告选项 -Wall -Wextra](0498_Programing_Compiler_GCC_Warnings.md)
  - [优化选项 -O2 -march](0499_Programing_Compiler_GCC_Optimize.md)
