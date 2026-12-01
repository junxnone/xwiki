-----

| Title     | Programing Lint clangtidy                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:17Z`                               |
| Updated @ | `2026-12-01T01:22:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/548) |

-----

# clang-tidy

**clang-tidy** 是基于 Clang 的 **C/C++ 静态分析与"代码整洁"工具**：除了发现
bug（空指针、资源泄漏、可疑的逻辑），还能检查**现代化写法**（`nullptr`、`auto`、range-for）、**性能问题**、**命名规范**、**C++
Core Guidelines**，而且许多检查带**自动修复（`--fix`）**。它比编译器警告更深入（见
[警告选项](0498_Programing_Compiler_GCC_Warnings.md)），又比重型商业分析器轻量，常配合
[clangd 与 LSP](0494_Tools_clangd.md) 在编辑器里实时提示。

## 基本使用

``` bash
sudo apt install clang-tidy
clang-tidy --version

# 依赖编译参数（头文件路径、宏、标准）：用 compile_commands.json
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON         # 见 clangd 与 LSP
clang-tidy -p build src/main.cpp                               # 分析一个文件
clang-tidy -p build -checks='-*,bugprone-*,performance-*' src/*.cpp
clang-tidy -p build --fix --fix-errors src/main.cpp            # 自动应用修复（先提交代码再运行！）
clang-tidy -p build --list-checks ; clang-tidy --dump-config
run-clang-tidy -p build -j8 -quiet                              # 并行分析整个项目（LLVM 自带脚本）
run-clang-tidy -p build -fix -format                            # 并行修复并格式化
clang-tidy -p build src/a.cpp --warnings-as-errors='*'          # 当作错误（CI）
```

CMake 内置集成：

``` cmake
set(CMAKE_CXX_CLANG_TIDY clang-tidy;-checks=-*,bugprone-*,modernize-*;--warnings-as-errors=*)    # 编译时同时分析
# 或按 target：set_target_properties(app PROPERTIES CXX_CLANG_TIDY "clang-tidy;-p;${CMAKE_BINARY_DIR}")
```

## 检查类别

| 前缀                                | 内容                  | 例子                                                                                                     |
| --------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------ |
| **`bugprone-*`**                  | 常见 bug 模式           | `bugprone-use-after-move`、`bugprone-narrowing-conversions`、`bugprone-suspicious-memset-usage`          |
| **`clang-analyzer-*`**            | Clang 静态分析器（路径敏感）   | 空指针、除零、内存泄漏、未初始化                                                                                       |
| **`performance-*`**               | 性能                  | `performance-unnecessary-value-param`（按值传大对象）、`performance-for-range-copy`                             |
| **`modernize-*`**                 | 现代 C++ 写法（可自动修复）    | `modernize-use-nullptr`、`use-auto`、`use-override`、`loop-convert`、`use-emplace`                         |
| **`readability-*`**               | 可读性                 | `readability-identifier-naming`（命名）、`readability-else-after-return`、`readability-container-size-empty` |
| **`cppcoreguidelines-*`**         | C++ Core Guidelines | 避免裸 `new`、避免 `reinterpret_cast`、成员初始化                                                                  |
| **`misc-*`**                      | 杂项                  | `misc-unused-parameters`、`misc-const-correctness`                                                      |
| `google-*` / `llvm-*` / `hicpp-*` | 对应编码规范              | —                                                                                                      |
| `cert-*`                          | CERT 安全编码           | 安全相关                                                                                                   |
| `concurrency-*` / `portability-*` | 并发 / 可移植            | —                                                                                                      |

## 配置文件 `.clang-tidy`

项目根的 `.clang-tidy`（YAML）作为统一配置，clangd 与命令行都会读取：

``` yaml
Checks: >
  -*,
  bugprone-*,
  clang-analyzer-*,
  performance-*,
  modernize-*,
  readability-*,
  -modernize-use-trailing-return-type,
  -readability-magic-numbers,
  -readability-identifier-length
WarningsAsErrors: 'bugprone-*,clang-analyzer-*'
HeaderFilterRegex: '^(src|include)/.*'          # 只对自己的头文件报告，不报第三方
FormatStyle: file                                # 修复后按 .clang-format 格式化，见 clang-format
CheckOptions:
  - { key: readability-identifier-naming.NamespaceCase, value: lower_case }
  - { key: readability-identifier-naming.ClassCase,     value: CamelCase }
  - { key: readability-identifier-naming.FunctionCase,  value: lower_case }
  - { key: readability-identifier-naming.MemberSuffix,  value: _ }
  - { key: modernize-use-auto.MinTypeNameLength,        value: 5 }
```

配置语法为 [YAML](0140_Doc_YAML.md)；`Checks` 中 `-*` 先全部禁用，再逐项启用，`-name` 排除。

## 抑制

``` cpp
int x = *ptr;                                   // NOLINT(clang-analyzer-core.NullDereference)   当前行
// NOLINTNEXTLINE(readability-magic-numbers)
const int kTimeout = 3000;
// NOLINTBEGIN(bugprone-*)
legacy_code();
// NOLINTEND(bugprone-*)
```

必须说明原因，避免随意 `NOLINT`；对第三方/生成代码用 `HeaderFilterRegex` 或目录级 `.clang-tidy`
禁用。

## 与 CI、钩子集成

``` yaml
- run: cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
- run: run-clang-tidy -p build -quiet -warnings-as-errors='*' 'src/.*\.cpp'
```

``` yaml
# .pre-commit-config.yaml：只检查改动文件，见 pre-commit
- repo: https://github.com/pocc/pre-commit-hooks
  hooks: [ { id: clang-tidy, args: [-p=build] } ]
```

| 做法              | 说明                                                                                                   |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| 只检查**改动文件/行**   | 把 `git diff -U0` 的输出交给 `clang-tidy-diff.py -p1 -path build`，大型项目避免历史问题淹没新问题                          |
| 渐进式启用           | 老项目先开 `bugprone-*`、`clang-analyzer-*`，逐步加入                                                           |
| **`--fix` 前提交** | 自动修复可能很大，分开提交便于评审，见 [提交信息规范](0469_Tools_Git_ConventionalCommits.md)、[hooks](0470_Tools_Git_hooks.md) |
| 缓存              | 分析慢，使用并行与 ccache 无关（它不走编译），可按文件哈希缓存结果                                                                |

## 与其他静态分析对比

| 工具                                           | 特点                                                       |
| -------------------------------------------- | -------------------------------------------------------- |
| **clang-tidy**                               | 基于 AST，规则丰富、可自动修复、可自定义                                   |
| [cppcheck](0549_Programing_Lint_cppcheck.md) | 独立解析器，误报少，不需要完整编译环境，擅长数组越界/资源泄漏                          |
| 编译器警告                                        | 最快最基础，见 [警告选项](0498_Programing_Compiler_GCC_Warnings.md) |
| Clang Static Analyzer（`scan-build`）          | 路径敏感深度分析（clang-tidy 的 `clang-analyzer-*` 即其子集）           |
| SonarQube/Coverity/PVS-Studio                | 商业/大型平台，报告与追踪完整                                          |
| [Sanitizer](0538_Programing_Debug_ASan.md)   | **运行时**检测，与静态互补                                          |

## 常见问题

1.  **`error: unable to handle compilation, expected exactly one
    compiler job`/找不到头文件**：缺 compile\_commands.json 或使用了 gcc
    专有选项，clang-tidy
    不认识；`-extra-arg=-Wno-unknown-warning-option`，或用 clang 构建，见
    [Clang](0500_Programing_Compiler_Clang.md)。
2.  **分析很慢**：只检查必要目录、并行 `run-clang-tidy -j`、减少检查项（`clang-analyzer-*`
    较慢）。
3.  **报告第三方头文件警告**：设置 `HeaderFilterRegex`，包含路径用 `-isystem`。
4.  **`--fix` 改坏代码**：只对 `modernize-*` 等安全项自动修复，修复后编译并跑测试，见
    [CTest](0547_Programing_test_CTest.md)。
5.  **想在编辑器里实时看**：clangd 读取 `.clang-tidy`，见 [clangd 与
    LSP](0494_Tools_clangd.md)。

## 相关文章

  - [clang-format](0551_Programing_Format_clangformat.md)
  - [cppcheck](0549_Programing_Lint_cppcheck.md)
  - [clangd 与 LSP](0494_Tools_clangd.md)
  - [警告选项 -Wall -Wextra](0498_Programing_Compiler_GCC_Warnings.md)
