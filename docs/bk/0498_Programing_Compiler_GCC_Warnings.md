-----

| Title     | Programing Compiler GCC Warnings                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:50:47Z`                               |
| Updated @ | `2026-11-30T19:50:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/498) |

-----

# 警告选项 -Wall -Wextra

编译器能发现大量**潜在 bug**——未初始化变量、格式化字符串不匹配、隐式类型转换、遗漏的
`return`——但默认只报告很少的警告。**开启并认真对待警告**，是成本最低的质量保障手段。GCC
与 Clang 的警告选项基本通用。常用选项汇总见 [GCC
常用选项](0155_Programing_Compiler_GCC_UseCase.md)。

## 基础组合

``` bash
gcc -Wall -Wextra hello.c -o hello             # 推荐起点
gcc -Wall -Wextra -Wpedantic -Werror hello.c   # 严格：严格标准一致性，警告当错误
gcc -Wall -Wextra -Wshadow -Wconversion -Wformat=2 -Wnull-dereference hello.c   # 更多
```

| 选项               | 作用                                                                        |
| ---------------- | ------------------------------------------------------------------------- |
| `-Wall`          | 启用**大部分**常用警告（名字叫 all，其实不是全部）：未使用变量、未初始化、`return` 缺失、`printf` 格式不匹配、可疑括号等 |
| `-Wextra`        | 额外的警告：未使用参数、有符号/无符号比较、空 `if` 体、缺少字段初始化等                                   |
| `-Wpedantic`     | 严格遵守 ISO 标准，报告 GNU 扩展用法（`-pedantic-errors` 作为错误）                          |
| `-Werror`        | **把所有警告变成错误**；`-Werror=format` 只把某类变成错误                                   |
| `-Wno-xxx`       | 关闭某个警告：`-Wno-unused-parameter`                                            |
| `-w`             | 关闭**所有**警告（不推荐）                                                           |
| `-Wfatal-errors` | 遇到第一个错误就停止                                                                |

## 值得单独开启的警告

| 选项                                          | 发现的问题                                           |
| ------------------------------------------- | ----------------------------------------------- |
| `-Wshadow`                                  | 局部变量**遮蔽**外层变量/参数                               |
| `-Wconversion`                              | 隐式的窄化转换（`int` → `char`、`double` → `float`、符号变化） |
| `-Wsign-conversion`                         | 有符号与无符号间隐式转换                                    |
| `-Wformat=2` / `-Wformat-security`          | `printf(user_input)` 等格式化字符串漏洞                  |
| `-Wnull-dereference`                        | 可能的空指针解引用（需优化）                                  |
| `-Wuninitialized` / `-Wmaybe-uninitialized` | 使用未初始化变量（需 `-O1` 以上）                            |
| `-Wstrict-overflow`                         | 依赖有符号溢出未定义的优化                                   |
| `-Wcast-align` / `-Wcast-qual`              | 指针转换破坏对齐/丢掉 `const`                             |
| `-Wold-style-cast`（C++）                     | C 风格转换                                          |
| `-Woverloaded-virtual`（C++）                 | 虚函数被隐藏                                          |
| `-Wnon-virtual-dtor`（C++）                   | 含虚函数的类缺虚析构                                      |
| `-Wdouble-promotion`                        | `float` 被隐式提升为 `double`                         |
| `-Wundef`                                   | `#if` 中使用未定义的宏                                  |
| `-Wmissing-declarations`                    | 全局函数没有前置声明                                      |
| `-Wimplicit-fallthrough`                    | `switch` 的 case 穿透未标注                           |
| `-Wduplicated-cond` / `-Wlogical-op`        | 重复条件、可疑逻辑运算                                     |
| `-Wunused`                                  | 未使用的变量/函数/参数的总开关                                |
| `-Warray-bounds` / `-Wstringop-overflow`    | 数组越界、字符串操作溢出（需优化）                               |

``` c
// demo.c
#include <stdio.h>
int main(void) {
    int x;                      // -Wuninitialized
    unsigned u = 1; int s = -1;
    if (u > s) puts("?");       // -Wsign-compare：s 被转成无符号，比较结果出人意料
    char c = 300;               // -Woverflow
    printf("%d\n", x, c);       // -Wformat-extra-args
}
```

``` bash
gcc -Wall -Wextra demo.c
# demo.c:5:12: warning: comparison of integer expressions of different signedness: 'unsigned int' and 'int' [-Wsign-compare]
# demo.c:7:...: warning: format '%d' ... [-Wformat-extra-args]
```

每条警告末尾的 `[-Wxxx]` 就是它的开关名，要关闭或升级为错误时直接使用。

## 把警告用起来

``` mermaid
flowchart LR
    A["本地开发 -Wall -Wextra 立刻看到问题"] --> B["CI 构建 -Werror 阻止带警告的代码合入"]
    B --> C["静态分析 clang-tidy cppcheck 更深入"]
    C --> D["运行时检查 Sanitizer 补充动态问题"]
```

图中：警告是**第一道**自动检查，成本最低；CI 用 `-Werror` 强制零警告；静态分析与运行时检查是更深的后续层，见
[clang-tidy](0548_Programing_Lint_clangtidy.md)、[cppcheck](0549_Programing_Lint_cppcheck.md)、[AddressSanitizer](0538_Programing_Debug_ASan.md)。

实践：

1.  **新项目一开始就开 `-Wall -Wextra` 并保持零警告**；老项目逐步收紧，先对新文件开启。
2.  **CI 里用 `-Werror`，本地开发不强制**（避免编译器升级后新警告阻塞他人），或用 `-Werror`
    配合固定的编译器版本。
3.  **别压制警告，修复它**；必须忽略时局部处理：

<!-- end list -->

``` c
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wunused-parameter"
void cb(int unused) { }
#pragma GCC diagnostic pop

void f(int x) { (void)x; }              // 标记参数有意不用
[[maybe_unused]] int y;                 // C++17/C23 属性
__attribute__((fallthrough));           // 标注 switch 穿透（C++17 [[fallthrough]]）
```

4.  第三方头文件的警告用 `-isystem` 包含（系统头不报警），避免淹没自己的警告。
5.  老代码迁移：可按目录设置 `-Wno-xxx`，在 CMake 用 `target_compile_options`，见 [CMake
    概览](0053_Build_Cmake.md)。

<!-- end list -->

``` cmake
if (CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(app PRIVATE -Wall -Wextra -Wpedantic -Wshadow -Wconversion)
elseif (MSVC)
    target_compile_options(app PRIVATE /W4 /permissive-)
endif()
```

## GCC、Clang、MSVC 对照

| 目的    | GCC / Clang                   | MSVC                                                    |
| ----- | ----------------------------- | ------------------------------------------------------- |
| 常用警告  | `-Wall -Wextra`               | `/W3` 或 **`/W4`**                                       |
| 全部警告  | Clang：`-Weverything`（过多，一般反选） | `/Wall`（噪声大，见 [MSVC](0501_Programing_Compiler_MSVC.md)） |
| 警告转错误 | `-Werror`                     | `/WX`                                                   |
| 标准严格  | `-Wpedantic`                  | `/permissive-`                                          |

Clang 的 `-Weverything` 很嘈杂，常用法是 `-Weverything -Wno-c++98-compat
-Wno-padded ...` 反选，见 [Clang](0500_Programing_Compiler_Clang.md)。

## 常见问题

1.  **`-Wall` 为什么不是全部警告**：历史原因，`-Wall` 是"大多数人觉得有用的"，需要加 `-Wextra` 与其他选项。
2.  **优化级别影响警告**：`-Wmaybe-uninitialized`、`-Wnull-dereference`
    等依赖数据流分析，需要 `-O1`/`-O2` 才准确；常用 `-O2 -Wall` 检查。
3.  **误报怎么办**：确认确实是误报后，局部抑制并注释原因；升级编译器常能消除误报。
4.  **想看警告对应的开关**：默认输出末尾 `[-Wxxx]`；`-fdiagnostics-show-option`。
5.  **彩色输出**：`-fdiagnostics-color=always`。
6.  **提高质量的下一步**：[AddressSanitizer](0538_Programing_Debug_ASan.md)、[UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md)
    在运行期发现编译期看不到的问题。

## 相关文章

  - [优化选项 -O2 -march](0499_Programing_Compiler_GCC_Optimize.md)
  - [GCC 常用选项](0155_Programing_Compiler_GCC_UseCase.md)
  - [clang-tidy](0548_Programing_Lint_clangtidy.md)
  - [GCC](0159_Programing_Compiler_GCC.md)
