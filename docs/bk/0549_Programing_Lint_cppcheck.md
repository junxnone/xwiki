-----

| Title     | Programing Lint cppcheck                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:22Z`                               |
| Updated @ | `2026-12-01T01:22:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/549) |

-----

# cppcheck

**cppcheck** 是一个**独立的 C/C++
静态分析工具**，有自己的解析器，**不需要完整的构建环境**（找不到某些头文件也能分析），设计目标是**极低的误报率**。它专注于编译器不容易发现的缺陷：数组越界、内存泄漏、未初始化变量、空指针、资源泄漏、可疑的类型转换、未使用代码。与
[clang-tidy](0548_Programing_Lint_clangtidy.md) 互补：clang-tidy
更深更全，cppcheck 更轻、更好用、对老旧代码和"不方便编译"的项目友好。

## 基本使用

``` bash
sudo apt install cppcheck ; brew install cppcheck ; winget install Cppcheck.Cppcheck       # 见 系统包管理 apt、winget
cppcheck --version

cppcheck src/                                         # 分析目录
cppcheck --enable=warning,style,performance,portability src/
cppcheck --enable=all --inconclusive --std=c++17 -I include -D DEBUG src/
cppcheck --project=build/compile_commands.json        # 使用编译数据库（最准确），见 clangd 与 LSP
cppcheck -j8 --quiet --error-exitcode=1 src/          # 并行；有错误返回非 0（CI）
cppcheck --suppress=missingIncludeSystem --suppressions-list=supp.txt src/
cppcheck --xml --xml-version=2 src/ 2> report.xml     # XML 输出，供 CI/SonarQube
cppcheck --template='{file}:{line}: [{severity}] {id}: {message}' src/
cppcheck --check-level=exhaustive src/                # 更深入（慢）
cppcheck --addon=misra src/                           # MISRA C 规则（需规则文本）
cppcheck-htmlreport --file=report.xml --report-dir=html --source-dir=.     # HTML 报告
```

## 严重性级别与启用

| 级别（`--enable=`）  | 内容                        |
| ---------------- | ------------------------- |
| `error`（默认）      | 确定的 bug：越界、泄漏、未初始化、空指针解引用 |
| `warning`        | 可疑代码、可能的 bug              |
| `style`          | 风格问题：未使用的变量/函数、冗余代码       |
| `performance`    | 性能：按值传参、不必要的拷贝            |
| `portability`    | 可移植性：未定义/实现定义行为           |
| `information`    | 配置相关提示（如缺失头文件）            |
| `unusedFunction` | 项目级未使用函数（需分析整个项目）         |
| `missingInclude` | 找不到头文件                    |
| `all`            | 以上全部                      |
| `--inconclusive` | 包括"不确定"的结果（可能误报）          |

## 示例输出

``` c
// demo.c
#include <stdlib.h>
void f(int n) {
    int a[10];
    a[10] = 0;                       // 越界
    char *p = malloc(n);
    if (n > 5) return;               // 泄漏：没有 free
    free(p);
    int x; if (x) {}                 // 使用未初始化
}
```

``` text
demo.c:4:6: error: Array 'a[10]' accessed at index 10, which is out of bounds. [arrayIndexOutOfBounds]
demo.c:6:18: error: Memory leak: p [memleak]
demo.c:8:14: error: Uninitialized variable: x [uninitvar]
```

每条结果带
**ID**（`arrayIndexOutOfBounds`、`memleak`），用于抑制与统计。这些检查在编译期间不会报告（[警告选项](0498_Programing_Compiler_GCC_Warnings.md)
能发现部分），运行期则可用
[AddressSanitizer](0538_Programing_Debug_ASan.md)、[Valgrind](0541_Programing_Debug_Valgrind.md)
复现。

## 抑制误报

``` bash
cppcheck --suppress=memleak:src/legacy.c --suppress=unusedFunction src/
```

``` c
// cppcheck-suppress arrayIndexOutOfBounds      ← 下一行抑制（必须解释原因）
buf[idx] = 0;
```

``` text
# supp.txt
unusedFunction
missingInclude:*/third_party/*
constParameter:src/api.c:42
```

``` text
# cppcheck.cfg / --library：为自定义函数描述语义（如分配/释放函数、noreturn），减少误报
--library=std --library=posix --library=gnu --library=mylib.cfg
```

## 项目配置与 CI

``` bash
# 与 CMake 配合
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cppcheck --project=build/compile_commands.json --enable=warning,performance,portability \
         --suppress=missingIncludeSystem --inline-suppr --error-exitcode=1 -j"$(nproc)"
```

``` cmake
set(CMAKE_CXX_CPPCHECK cppcheck;--enable=warning,performance;--inline-suppr;--suppress=missingIncludeSystem)   # 编译时同步分析
```

``` yaml
- run: sudo apt-get install -y cppcheck
- run: cppcheck --project=build/compile_commands.json --enable=warning,performance --inline-suppr --error-exitcode=1 -j4 --xml 2> cppcheck.xml
- uses: actions/upload-artifact@v4
  if: always()
  with: { name: cppcheck, path: cppcheck.xml }
```

见 [GitHub
Actions](0122_Tools_Github_actions.md)、[构建产物与发布](0486_Tools_Github_actions_Artifacts.md)、[CMake
概览](0053_Build_Cmake.md)。预提交检查见 [hooks](0470_Tools_Git_hooks.md)：

``` yaml
# .pre-commit-config.yaml
- repo: https://github.com/pocc/pre-commit-hooks
  hooks: [ { id: cppcheck, args: ["--enable=warning", "--inline-suppr"] } ]
```

## 与其他工具对比

| 工具                                              | 优势                                                        | 限制                          |
| ----------------------------------------------- | --------------------------------------------------------- | --------------------------- |
| **cppcheck**                                    | 不依赖编译环境、误报低、上手快、免费 MISRA addon                            | 检查深度不如编译器级分析，模板/现代 C++ 支持一般 |
| [clang-tidy](0548_Programing_Lint_clangtidy.md) | **深度强、规则多、能自动修复**                                         | 需要准确的编译参数                   |
| 编译器警告                                           | 即时、零配置，见 [警告选项](0498_Programing_Compiler_GCC_Warnings.md) | 只能报告部分问题                    |
| `gcc -fanalyzer`                                | GCC 的路径敏感分析（C）                                            | 较慢，C 为主                     |
| Coverity/SonarQube/PVS-Studio                   | 商业，完整平台                                                   | 成本                          |
| [Sanitizer](0538_Programing_Debug_ASan.md)      | 运行时精确                                                     | 只检测执行到的路径                   |

实践：**同时使用多个工具**，它们发现的缺陷类型有重叠也有差异；cppcheck 因误报低，适合做**强制门槛**。

## 常见问题

1.  **`Include file: <xxx.h> not found. Please note: Cppcheck does not
    need standard library headers`**：属于 `information`，可抑制
    `missingIncludeSystem`；它并不需要系统头也能分析。
2.  **分析大项目很慢**：`-j` 并行、`--project` 指定编译数据库、排除目录 `-i third_party`、增量
    `--cppcheck-build-dir=cache` 缓存。
3.  **误报**：`--inline-suppr` + 注释说明；提供 `--library` 描述；升级版本。
4.  **宏太多导致分析不全**：`-D` 指定配置，或让 cppcheck 遍历所有配置（`--max-configs=N`，默认 12）。
5.  **想要 GUI**：`cppcheck-gui`；VS Code 有 cppcheck 扩展，Visual Studio 有插件，见
    [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)。
6.  **与 MISRA**：`--addon=misra` 需要自己提供合法的规则文本文件。

## 相关文章

  - [clang-tidy](0548_Programing_Lint_clangtidy.md)
  - [警告选项 -Wall -Wextra](0498_Programing_Compiler_GCC_Warnings.md)
  - [AddressSanitizer](0538_Programing_Debug_ASan.md)
  - [代码评审清单](0553_Programing_Review_Checklist.md)
