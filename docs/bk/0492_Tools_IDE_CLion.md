-----

| Title     | Tools IDE CLion                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:53Z`                               |
| Updated @ | `2026-11-30T19:38:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/492) |

-----

# CLion

**CLion** 是 JetBrains 的跨平台 **C/C++ IDE**，以 **CMake**
为一等公民的项目模型，提供深度代码分析、重构、调试、测试与性能分析。相比
[Visual Studio](0144_Tools_VisualStudio.md)（以 MSBuild/Windows 为主）和 [VS
Code](0299_Windows_VSCode.md)（轻量，需自行配置），CLion 开箱即用、重构强、对 CMake 支持好，适合中大型
C/C++ 项目。

## 核心能力

| 能力           | 说明                                                                                                                                                                         |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CMake 集成** | 直接打开含 `CMakeLists.txt` 的目录即成项目；自动重新加载、显示 target、多构建配置，见 [CMake 概览](0053_Build_Cmake.md)                                                                                    |
| 代码分析         | 实时错误、潜在 bug（空指针、未初始化、死代码）、内置 **clang-tidy**，见 [clang-tidy](0548_Programing_Lint_clangtidy.md)                                                                              |
| 智能补全/导航      | 跳转定义/实现、查找用法、类型层次、调用层次                                                                                                                                                     |
| **重构**       | 重命名、提取函数/变量/参数、改变签名、移动、内联——安全地改动整个项目                                                                                                                                       |
| 代码生成         | 生成构造/析构/getter/setter、实现虚函数、`#include` 修复                                                                                                                                  |
| **调试器**      | 集成 GDB/LLDB：断点、条件断点、观察点、内存视图、反汇编、核心转储，见 [LLDB](0534_Programing_Debug_LLDB.md)、[GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)                                            |
| 测试           | Google Test、Catch2、Boost.Test、CTest，图形化运行与覆盖率，见 [Catch2](0542_Programing_test_Catch2.md)、[CTest](0547_Programing_test_CTest.md)                                            |
| 性能与运行时检查     | Valgrind Memcheck、Sanitizers（ASan/UBSan/TSan）、Profiler（Perf/Instruments），见 [AddressSanitizer](0538_Programing_Debug_ASan.md)、[Valgrind](0541_Programing_Debug_Valgrind.md) |
| 远程开发         | 远程工具链、WSL、Docker、SSH 同步，**Remote Development（Gateway）**                                                                                                                    |
| 嵌入式          | PlatformIO、Embedded GDB Server、SVD 外设视图、OpenOCD、Zephyr                                                                                                                     |
| 集成           | Git、数据库、Docker、HTTP 客户端、Markdown                                                                                                                                           |

## 项目模型

``` mermaid
flowchart LR
    A["打开目录 CMakeLists.txt"] --> B["CMake Profile 配置 构建类型 生成器 工具链"]
    B --> C["CMake 生成 build 目录"]
    C --> D["Targets 可执行 库 测试"]
    D --> E["运行 调试 测试 配置 Run Debug Configuration"]
```

图中：CLion 的一切围绕 **CMake
Profile（配置档）**：它指定构建类型（Debug/Release）、生成器（Ninja/Make）、编译器**工具链**与
CMake 选项；Profile 生成各自的构建目录，产出的 **target** 对应可运行/调试的配置。

设置位置：`Settings → Build, Execution, Deployment → CMake / Toolchains`。

``` text
Toolchains：Local（gcc/clang/MSVC）、WSL、Remote Host、Docker
CMake Profile 示例：
  Debug    : -DCMAKE_BUILD_TYPE=Debug   -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
  Release  : -DCMAKE_BUILD_TYPE=Release
  ASan     : -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=address -fno-omit-frame-pointer"
```

CMake 变量与选项见 [变量](0056_Build_Cmake_VAR.md)、[option
编译选项](0228_Build_Cmake_CMD_option.md)；项目更多地使用
[CMakePresets](0512_Build_Cmake_Presets.md) 时，CLion 能直接导入预设；构建加速见
[ccache 加速](0517_Build_ccache.md)、[Ninja](0508_Build_Ninja.md)。

## 常用快捷键（默认 Keymap）

| 快捷键（Win/Linux）            | 功能                                                                                |
| ------------------------- | --------------------------------------------------------------------------------- |
| `Shift` 两次                | 全局搜索（Search Everywhere）                                                           |
| `Ctrl+Shift+A`            | 查找动作（命令面板）                                                                        |
| `Ctrl+N` / `Ctrl+Shift+N` | 跳转类/符号 / 文件                                                                       |
| `Ctrl+B`（或 `Ctrl+click`）  | 跳转到声明                                                                             |
| `Alt+F7`                  | 查找用法                                                                              |
| `Shift+F6`                | 重命名重构                                                                             |
| `Ctrl+Alt+L`              | 格式化代码（读取 `.clang-format`，见 [clang-format](0551_Programing_Format_clangformat.md)） |
| `Alt+Enter`               | 显示意图动作/快速修复                                                                       |
| `Shift+F10` / `Shift+F9`  | 运行 / 调试                                                                           |
| `Ctrl+F9`                 | 构建项目                                                                              |
| `F8` / `F7` / `F9`        | 单步跳过 / 单步进入 / 继续                                                                  |
| `Ctrl+F8`                 | 切换断点                                                                              |

## 配置与规范

  - **代码风格**：`Settings → Editor → Code Style → C/C++`，可从 `.clang-format`
    自动读取（"Enable ClangFormat"）；
  - **EditorConfig** 自动应用，见
    [EditorConfig](0552_Programing_Format_EditorConfig.md)；
  - **Inspections（检查）**：可启用 clang-tidy 并指定 `.clang-tidy`；
  - **File and Code Templates**：新文件的版权头等；
  - 把 `.idea/` 的部分文件（代码风格、检查配置）提交到仓库，个人文件（`workspace.xml`）加入
    `.gitignore`，见 [.gitignore](0458_Tools_Git_ignore.md)。

## 调试

``` text
1. 在行号旁点击设置断点（红点）；右键断点：条件、日志表达式、命中次数、依赖断点
2. Shift+F9 启动调试；"Debug" 窗口：Frames 调用栈、Variables 变量、Watches 监视、Threads 线程、Memory View 内存、Disassembly 反汇编
3. 数据视图：std::vector/map/string 自带漂亮打印（pretty printer）
4. Attach to Process：附加到运行中的进程；Remote GDB：连接 gdbserver 调试远程/嵌入式目标
```

对应命令行操作见 [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)、[GDB
backtrace](0529_Programing_Debug_GDB_Backtrace.md)、[gdbserver
远程调试](0533_Programing_Debug_GDB_Server.md)、[多线程调试](0531_Programing_Debug_GDB_Thread.md)。

## 许可与版本

JetBrains 在 2025 年起提供 **CLion
非商业用途免费**版（学习、开源、爱好），商业使用需订阅；学生/教师/开源项目维护者有免费许可。IDE
与 **ReSharper C++**（Visual Studio 插件）使用相同的分析引擎。

## 与 VS Code、Visual Studio 的选择

| 需求                                      | 选择                                                                       |
| --------------------------------------- | ------------------------------------------------------------------------ |
| Linux/macOS/跨平台 C++、CMake 项目、重构需求强      | **CLion**                                                                |
| Windows 为主、MSVC、MSBuild、.NET 混合、DirectX | [Visual Studio](0144_Tools_VisualStudio.md)                              |
| 轻量、多语言、远程、自己组合工具                        | [VS Code](0299_Windows_VSCode.md) + [clangd 与 LSP](0494_Tools_clangd.md) |
| 很大代码库的性能                                | CLion/VS 都需较多内存；VS Code + clangd 更轻                                      |

## 常见问题

1.  **CMake 加载失败/没有 target**：看 `View → Tool Windows → CMake` 的输出；工具链路径与
    CMake 版本；删除 `cmake-build-*` 重新加载。
2.  **索引很慢/内存不足**：`Help → Change Memory Settings` 调大堆；排除大目录（`Mark
    Directory as → Excluded`）。
3.  **补全找不到头文件**：确认 `compile_commands.json`；vcpkg/Conan 需配置工具链文件，见
    [vcpkg](0518_Programing_Package_vcpkg.md)、[Conan](0519_Programing_Package_Conan.md)、[工具链文件](0513_Build_Cmake_Toolchain.md)。
4.  **调试器无法启动（Windows）**：选择 MinGW 的 GDB 或 MSVC 的调试器，见
    [MinGW](0502_Programing_Compiler_MinGW.md)。
5.  **从 VS Code 迁移**：打开同一目录即可；快捷键可选 VS Code Keymap。
6.  **远程开发延迟**：使用 JetBrains Gateway 的 Remote Development 或 WSL
    工具链，避免通过网络盘编辑。

## 相关文章

  - [PyCharm](0493_Tools_IDE_PyCharm.md)
  - [clangd 与 LSP](0494_Tools_clangd.md)
  - [Visual Studio](0144_Tools_VisualStudio.md)
  - [CMake 概览](0053_Build_Cmake.md)
