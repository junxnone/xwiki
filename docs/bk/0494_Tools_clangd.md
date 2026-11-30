-----

| Title     | Tools clangd                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:50:26Z`                               |
| Updated @ | `2026-11-30T19:50:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/494) |

-----

# clangd 与 LSP

现代编辑器的"智能"——补全、跳转定义、查找引用、实时报错、重命名——不再由每个编辑器各自实现，而是通过 **LSP（Language
Server Protocol，语言服务器协议）**交给独立的**语言服务器**。C/C++ 的主流语言服务器是 **clangd**（基于
Clang 编译器前端），任何支持 LSP 的编辑器（[VS
Code](0299_Windows_VSCode.md)、Vim/Neovim、Emacs、Sublime、[CLion](0492_Tools_IDE_CLion.md)
的可选后端）都能接入。

## LSP 架构

``` mermaid
flowchart LR
    E["编辑器 客户端 VS Code Neovim Emacs"] <-->|"JSON-RPC 经 stdio 或 socket"| S["语言服务器 clangd Pylance rust-analyzer gopls"]
    S --> C["编译器前端 解析 AST 类型信息"]
    S --> I["索引 符号 引用 持久化"]
    E -->|"textDocument 打开 修改 保存"| S
    S -->|"诊断 补全 悬停 跳转 重命名结果"| E
```

图中：编辑器只负责界面与发请求，**语言服务器**负责理解代码；两者通过 **JSON-RPC**
通信。这样**每种语言写一个服务器，所有编辑器都能用**，避免
N×M 的重复实现。

| LSP 功能                                   | 编辑器里的表现                  |
| ---------------------------------------- | ------------------------ |
| completion                               | 补全（含函数签名、片段）             |
| hover                                    | 悬停显示类型与文档                |
| definition / references / implementation | 跳转定义 / 查找引用 / 跳转实现       |
| diagnostics                              | 实时错误与警告（红线）              |
| rename                                   | 跨文件重命名符号                 |
| code action                              | 快速修复、重构（提取函数、补全 include） |
| formatting                               | 格式化（调用 clang-format）     |
| document/workspace symbol                | 大纲 / 全局符号搜索              |
| inlay hints                              | 行内显示参数名、推导类型             |
| call hierarchy / type hierarchy          | 调用层次 / 类型层次              |
| semantic tokens                          | 语义着色                     |

## clangd 的工作方式：compile\_commands.json

C/C++ 的难点是：**要理解一个 `.cpp` 文件，必须知道它是怎么编译的**（头文件路径 `-I`、宏 `-D`、标准
`-std`）。clangd 通过**编译数据库 `compile_commands.json`** 获得每个文件的编译命令：

``` bash
# CMake：生成编译数据库
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON       # 见 CMake 概览
ln -sf build/compile_commands.json .                          # 放在项目根，clangd 自动向上查找
# 或在 CMakeLists.txt： set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Make/Autotools 项目：用 bear 拦截编译命令生成
sudo apt install bear
bear -- make -j8                                              # 生成 compile_commands.json
# Meson / Ninja 自带：ninja -t compdb > compile_commands.json（Meson 自动生成）
# Bazel：用 hedronvision/bazel-compile-commands-extractor
```

``` json
[
  { "directory": "/proj/build", "command": "g++ -std=c++20 -I/proj/include -DDEBUG -c /proj/src/a.cpp", "file": "/proj/src/a.cpp" }
]
```

缺少编译数据库时，clangd 对头文件路径与宏只能猜测，出现大量误报（"找不到头文件"）。构建系统见 [CMake
概览](0053_Build_Cmake.md)、[Ninja](0508_Build_Ninja.md)、[Meson](0514_Build_Meson.md)、[交叉编译](0497_Programing_Compiler_CrossCompile.md)。

## 安装与配置编辑器

``` bash
sudo apt install clangd            # 或 clangd-18；brew install llvm；Windows 使用 LLVM 安装包
clangd --version
```

VS Code：安装 **clangd**
扩展（`llvm-vs-code-extensions.vscode-clangd`），并**禁用**
Microsoft C/C++ 的 IntelliSense（避免冲突）：

``` json
// .vscode/settings.json
{
  "C_Cpp.intelliSenseEngine": "disabled",
  "clangd.arguments": [
    "--background-index",             // 后台索引整个项目，跨文件跳转/引用
    "--clang-tidy",                   // 实时 clang-tidy 诊断
    "--header-insertion=iwyu",        // 自动补全 #include
    "--completion-style=detailed",
    "--compile-commands-dir=build",
    "-j=8"
  ]
}
```

Neovim（内置 LSP）：

``` lua
require("lspconfig").clangd.setup({ cmd = { "clangd", "--background-index", "--clang-tidy" } })
```

Vim 使用 coc.nvim/vim-lsp，见 [Vim 配置与插件](0491_Tools_Vim_Config.md)。

## `.clangd` 项目配置

项目根目录的 `.clangd`（YAML）可调整编译参数与诊断：

``` yaml
CompileFlags:
  Add: [-std=c++20, -Wall]
  Remove: [-mno-direct-extern-access]       # 去掉 clang 不认识的 gcc 选项
  CompilationDatabase: build
Diagnostics:
  ClangTidy:
    Add: [modernize-*, bugprone-*, performance-*]
    Remove: [modernize-use-trailing-return-type]
  UnusedIncludes: Strict
InlayHints:
  Enabled: true
  ParameterNames: true
  DeducedTypes: true
If:
  PathMatch: .*\.h
CompileFlags:
  Add: [-xc++]
```

`.clang-format` 控制格式化（见
[clang-format](0551_Programing_Format_clangformat.md)），`.clang-tidy`
控制检查（见 [clang-tidy](0548_Programing_Lint_clangtidy.md)）。

## 与其他方案对比

| 方案                              | 特点                                                                                                                    |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **clangd**                      | 基于真实编译器前端，**准确**；开源；索引快；需要 compile\_commands.json                                                                     |
| Microsoft cpptools IntelliSense | 自有引擎，配置简单，闭源，复杂模板场景稍弱                                                                                                 |
| ccls                            | 另一个基于 clang 的 LSP，功能类似                                                                                                |
| ctags/cscope                    | 基于文本符号表，**无类型信息**但极快、配置少，见 [ctags](https://junxnone.github.io/linux/#/0003_Tools_ctags)                               |
| CLion 内置引擎                      | 自有（也可选 clangd），重构强，见 [CLion](0492_Tools_IDE_CLion.md)                                                                 |
| OpenGrok/Sourcegraph            | 浏览大型代码库，不是编辑期补全，见 [OpenGrok](0143_Tools_opengrok.md)、[Sourcegraph](0125_Tools_Github_ChromeExtensions_Sourcegraph.md) |

## 常见问题

1.  **提示 `'xxx.h' file not found`**：缺少/过期的
    compile\_commands.json；重新生成并确认
    `--compile-commands-dir`。
2.  **gcc 项目里出现 clang 不认识的参数错误**：`.clangd` 的 `CompileFlags.Remove`，或使用
    `--query-driver=/usr/bin/g++*` 让 clangd 询问 gcc 的内置头路径（交叉编译器尤其需要）。
3.  **索引占用 CPU/内存**：`--background-index` 首次索引会忙一阵；`-j` 限制线程；索引缓存在
    `.cache/clangd`。
4.  **头文件被误判为 C**：`.clangd` 加 `-xc++`。
5.  **跳转到 `.h` 而不是实现**：用"Go to Implementation"或 `clangd` 的 switch
    source/header（`Alt+O`）。
6.  **与 `cpptools` 冲突**：只启用一个引擎。
7.  **更多语言**：Python 用 Pylance/pyright/**ruff-lsp**，见
    [ruff](0550_Programing_Lint_ruff.md)；Rust `rust-analyzer`；Go
    `gopls`。

## 相关文章

  - [CLion](0492_Tools_IDE_CLion.md)
  - [clang-tidy](0548_Programing_Lint_clangtidy.md)
  - [Clang](0500_Programing_Compiler_Clang.md)
  - [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)
