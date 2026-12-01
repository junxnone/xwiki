-----

| Title     | Programing Debug VSCode                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:15:35Z`                               |
| Updated @ | `2026-12-01T01:15:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/537) |

-----

# VS Code 调试配置

[VS Code](0299_Windows_VSCode.md)
本身不是调试器，而是一个**调试前端**：通过\*\*调试适配器协议（DAP，Debug
Adapter Protocol）\*\*连接各语言的调试后端（GDB、LLDB、debugpy、Node、Java…）。你在
`.vscode/launch.json` 里描述"**如何启动/附加到程序**"，之后按 `F5`
即可使用统一的断点、变量、调用栈界面。概念见
[断点与单步](0525_Programing_Debug_Breakpoint.md)。

## 架构

``` mermaid
flowchart LR
    U["VS Code 调试界面 断点 变量 调用栈 控制台"] <-->|"DAP 调试适配器协议 JSON"| A["调试适配器 cpptools CodeLLDB debugpy js-debug"]
    A <-->|"原生协议"| D["调试器 GDB LLDB 或 解释器 Python Node"]
    D --> P["被调试程序"]
    L[".vscode/launch.json 配置"] --> U
    T[".vscode/tasks.json 构建任务"] --> U
```

图中：VS Code 只做界面；**适配器**把 DAP 请求翻译成具体调试器的命令（例如 C++ 的 cpptools 驱动
gdb）。`launch.json` 定义启动参数，`tasks.json`
定义**调试前的构建**（`preLaunchTask`），这就是"一键编译并调试"的由来。扩展安装见
[VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)。

## launch.json 基础

按 `F5` 首次会提示选择环境并生成配置；也可手写 `.vscode/launch.json`：

``` json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug C++ (gdb)",
      "type": "cppdbg",
      "request": "launch",                          // launch：启动程序；attach：附加到进程
      "program": "${workspaceFolder}/build/app",
      "args": ["--input", "data.txt"],
      "cwd": "${workspaceFolder}",
      "environment": [{ "name": "LOG_LEVEL", "value": "debug" }],
      "stopAtEntry": false,
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "/usr/bin/gdb",
      "setupCommands": [
        { "description": "漂亮打印", "text": "-enable-pretty-printing", "ignoreFailures": true }
      ],
      "preLaunchTask": "cmake: build"                 // 调试前先构建
    }
  ]
}
```

| 字段                          | 含义                                                                                |
| --------------------------- | --------------------------------------------------------------------------------- |
| `type`                      | 调试适配器类型：`cppdbg`（cpptools）、`lldb`（CodeLLDB）、`python`/`debugpy`、`node`、`java`、`go` |
| `request`                   | `launch`（启动）/ `attach`（附加）                                                        |
| `program`                   | 可执行文件路径（编译为 Debug，带符号，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)）        |
| `args` / `cwd` / `env`      | 参数、工作目录、环境变量                                                                      |
| `preLaunchTask`             | 调试前运行的 `tasks.json` 任务                                                            |
| `stopAtEntry`               | 停在入口                                                                              |
| `MIMode` / `miDebuggerPath` | 使用 gdb 或 lldb 及路径                                                                 |
| `setupCommands`             | 启动时发给 gdb 的命令（`set sysroot` 等）                                                    |
| `sourceFileMap`             | 源码路径映射                                                                            |
| `console`                   | `integratedTerminal` / `internalConsole` / `externalTerminal`（需要输入时用终端）           |

### 变量替换

| 变量                                               | 含义                |
| ------------------------------------------------ | ----------------- |
| `${workspaceFolder}`                             | 工作区根目录            |
| `${file}` / `${fileBasename}` / `${fileDirname}` | 当前文件相关            |
| `${env:HOME}`                                    | 环境变量              |
| `${command:pickProcess}`                         | 弹出进程选择（attach 用）  |
| `${input:xxx}`                                   | 引用 `inputs` 中的输入框 |
| `${config:xxx}`                                  | 读取设置              |

## tasks.json：调试前构建

``` json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "cmake: build",
      "type": "shell",
      "command": "cmake --build build -j8",
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": ["$gcc"]
    }
  ]
}
```

CMake 项目更推荐 **CMake Tools** 扩展：状态栏选择 Debug 预设、`F5` 自动构建并以
`${command:cmake.launchTargetPath}` 启动，见
[CMakePresets](0512_Build_Cmake_Presets.md)、[CMake
概览](0053_Build_Cmake.md)：

``` json
{ "name": "CMake Debug", "type": "cppdbg", "request": "launch",
  "program": "${command:cmake.launchTargetPath}", "cwd": "${workspaceFolder}",
  "MIMode": "gdb", "args": [] }
```

## 不同语言的示例

``` json
{
  "name": "Python: 当前文件",
  "type": "debugpy", "request": "launch",
  "program": "${file}", "console": "integratedTerminal",
  "justMyCode": false,                              // 同时进入第三方库代码
  "args": ["--debug"], "env": { "PYTHONPATH": "${workspaceFolder}/src" }
},
{
  "name": "Python: pytest 当前文件",
  "type": "debugpy", "request": "launch", "module": "pytest",
  "args": ["${file}", "-x", "-s"]
},
{
  "name": "Attach to gdbserver",
  "type": "cppdbg", "request": "launch",
  "program": "${workspaceFolder}/build/app",
  "miDebuggerServerAddress": "192.168.1.50:2345",
  "miDebuggerPath": "/usr/bin/gdb-multiarch",
  "setupCommands": [{ "text": "set sysroot /opt/sysroot" }]
},
{
  "name": "Attach to process",
  "type": "cppdbg", "request": "attach",
  "program": "${workspaceFolder}/build/app", "processId": "${command:pickProcess}",
  "MIMode": "gdb"
},
{
  "name": "LLDB",
  "type": "lldb", "request": "launch",
  "program": "${workspaceFolder}/build/app", "args": [], "cwd": "${workspaceFolder}"
}
```

对应工具：Python 见 [Python Debug](0321_Programing_Python_Debug.md)、[pdb 与
ipdb](0303_Programing_Python_Tools_pdb.md)；C++ 后端见 [GDB
断点](0528_Programing_Debug_GDB_Breakpoint.md)、[LLDB](0534_Programing_Debug_LLDB.md)；远程见
[gdbserver 远程调试](0533_Programing_Debug_GDB_Server.md)；容器/SSH 中调试见
[Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md)。

## 调试界面功能

| 功能             | 说明                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------- |
| 断点             | 行断点；右键可设置**条件**、**命中次数**、**日志点（Logpoint，打印不停止）**，见 [日志调试](0527_Programing_Debug_Logging.md) |
| 函数断点/数据断点/异常断点 | 在 Breakpoints 面板添加                                                                          |
| **变量/监视/调用栈**  | 左侧面板；监视输入表达式；点击调用栈帧切换，见 [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md)             |
| **调试控制台**      | 在当前上下文中求值表达式；gdb 命令前缀 `-exec`：`-exec info threads`                                          |
| 悬停求值           | 鼠标悬停变量查看值                                                                                   |
| 内联值            | 变量值直接显示在代码行末                                                                                |
| 多会话/复合配置       | `compounds` 同时启动多个（前后端联调）                                                                   |
| 反汇编视图          | 命令 `Debug: Open Disassembly View`                                                           |
| 内存视图           | 扩展 **Hex Editor**，在变量上"查看二进制数据"                                                             |

``` json
"compounds": [ { "name": "Server + Client", "configurations": ["Server", "Client"], "stopAll": true } ]
```

## 快捷键

| 键                           | 功能             |
| --------------------------- | -------------- |
| `F5`                        | 开始/继续          |
| `Ctrl+F5`                   | 不调试运行          |
| `F9`                        | 切换断点           |
| `F10` / `F11` / `Shift+F11` | 单步跳过 / 进入 / 跳出 |
| `Shift+F5`                  | 停止             |
| `Ctrl+Shift+F5`             | 重启             |

## 常见问题

1.  **断点是灰色空心圆**：没有调试信息或未命中模块；编译 `-g -O0`，`program` 路径指向 Debug 产物。
2.  **`Unable to start debugging. Unexpected GDB
    output`**：`miDebuggerPath` 不对、gdb 版本问题，或 `setupCommands`
    出错；看调试控制台输出，`logging: { "engineLogging": true
    }`。
3.  **无法附加进程 `ptrace: Operation not permitted`**：`sudo sysctl
    kernel.yama.ptrace_scope=0`，或 root，容器需 `SYS_PTRACE`。
4.  **cpptools 与 clangd 冲突（影响补全而非调试）**：关闭其一，见 [clangd 与
    LSP](0494_Tools_clangd.md)。
5.  **程序需要标准输入**：`"console": "integratedTerminal"` 或 `externalConsole`。
6.  **源码路径不一致（交叉编译/容器）**：`sourceFileMap`。
7.  **想调试 Release 问题**：构建 `RelWithDebInfo`（`-O2 -g`），变量可能被优化，见
    [优化选项](0499_Programing_Compiler_GCC_Optimize.md)。

## 相关文章

  - [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)
  - [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)
  - [Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md)
  - [Visual Studio 调试器](0535_Programing_Debug_VisualStudio.md)
