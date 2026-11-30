-----

| Title     | Programing Debug GDB Server                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:13:16Z`                               |
| Updated @ | `2026-11-30T20:13:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/533) |

-----

# gdbserver 远程调试

嵌入式开发板、容器、没有安装 GDB 的服务器、资源极少的设备，往往**不能（或不适合）在目标机上运行完整
GDB**。**gdbserver** 是一个**很小的调试代理**：运行在**目标机**上，控制被调试进程；**完整的 GDB
运行在开发机**，通过网络或串口与它通信。这样开发机上有完整的源码与符号，目标机只需一个几百 KB
的程序。交叉编译背景见
[交叉编译](0497_Programing_Compiler_CrossCompile.md)。

## 架构

``` mermaid
flowchart LR
    G["开发机 gdb 或 gdb-multiarch 含源码 符号 vmlinux"] <-->|"GDB 远程串行协议 RSP TCP 或 串口"| S["目标机 gdbserver"]
    S -->|"ptrace"| P["被调试进程 无符号 精简二进制"]
```

图中：开发机的 GDB 通过 \*\*RSP（Remote Serial Protocol）\*\*向目标机的 gdbserver
发送"读寄存器/内存、设断点、继续"等请求；gdbserver 在目标机上用 **ptrace**
完成实际操作并回传结果。所有"智能"（符号、源码、表达式求值）都在开发机侧完成。

## 基本使用

**目标机**：

``` bash
gdbserver :2345 ./app arg1 arg2          # 启动程序并监听 2345 端口，等待 GDB 连接
gdbserver --multi :2345                  # 多进程模式：可由 GDB 启动不同程序
gdbserver --attach :2345 1234            # 附加到运行中的进程 1234
gdbserver --once :2345 ./app             # 调试结束后自动退出
gdbserver localhost:2345 ./app           # 仅本机监听（配合 SSH 隧道更安全）
gdbserver /dev/ttyS0 ./app               # 串口连接（无网络的设备）
```

**开发机**：

``` bash
gdb-multiarch ./app                      # 使用带符号的可执行文件（与目标机上的是同一次构建，未 strip 的版本）
(gdb) target remote 192.168.1.50:2345    # 连接目标机（旧写法 target remote；新版可 target extended-remote）
(gdb) b main                             # 设置断点，见 GDB 断点
(gdb) c                                  # 继续运行
(gdb) bt                                 # 其余命令与本地调试相同
(gdb) detach                             # 结束调试，目标进程继续运行
(gdb) monitor exit ; quit
```

要点：开发机上的二进制要有**调试符号**（见 [调试符号 -g 与
PDB](0526_Programing_Debug_Symbols.md)），目标机上可以是 **strip
后的精简版本**，两者必须来自**同一次构建**（Build ID 一致）。架构不同需用
**`gdb-multiarch`** 或交叉版 `aarch64-linux-gnu-gdb`，见
[交叉编译](0497_Programing_Compiler_CrossCompile.md)。

## 共享库与 sysroot

目标机的共享库（libc、libstdc++）在开发机上也需要对应版本，GDB 才能解析库内符号与回溯：

``` text
(gdb) set sysroot /opt/sysroot-aarch64               # 目标机根文件系统的拷贝（从目标机 rsync 或 SDK 提供）
(gdb) set solib-search-path /opt/sysroot-aarch64/lib:/opt/sysroot-aarch64/usr/lib
(gdb) set substitute-path /build/src /home/me/src    # 源码路径映射（构建机与本机路径不同）
(gdb) info sharedlibrary                             # 确认库已加载符号
```

否则 `bt` 里看到的库帧显示为 `??`；也可 `set sysroot target:`，让 GDB **通过 gdbserver
从目标机读取库文件**（较慢但免维护）。

## 通过 SSH 隧道更安全

gdbserver 的 RSP 协议**没有认证与加密**，不要直接暴露到公网：

``` bash
# 方案 A：SSH 端口转发，见 ssh 端口转发
ssh -L 2345:localhost:2345 user@board           # 开发机：本地 2345 → 目标机 2345
# 目标机上：gdbserver localhost:2345 ./app
(gdb) target remote localhost:2345

# 方案 B：由 GDB 通过 SSH 启动 gdbserver（stdio）
(gdb) target remote | ssh user@board gdbserver - ./app
```

端口转发见 [ssh
端口转发](https://junxnone.github.io/linux/#/0236_Tools_Remote_ssh_Forward)、[SSH
Key](0123_Tools_Github_SSHKey.md)。

## 脚本与自动化

``` bash
# 开发机一条命令：部署、远程运行 gdbserver、本地 gdb 连接
scp build/app user@board:/tmp/app
ssh user@board 'gdbserver :2345 /tmp/app' &
gdb-multiarch -q build/app.debug \
    -ex 'set sysroot /opt/sysroot' \
    -ex 'target remote board:2345' \
    -ex 'b main' -ex 'c'
```

``` text
# .gdbinit：保存常用设置
set pagination off
set sysroot /opt/sysroot-aarch64
set substitute-path /build /home/me/project
define connect
  target remote $arg0
end
```

## 与 IDE 集成

| IDE                          | 方式                                                                                                                                                                    |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VS Code**                  | `launch.json` 中 `"request": "launch"`、`"miDebuggerServerAddress": "board:2345"`、`"miDebuggerPath": "gdb-multiarch"`，见 [VS Code 调试配置](0537_Programing_Debug_VSCode.md) |
| **CLion**                    | Run/Debug Configurations → *Remote Debug*（GDB Remote Debug），设置 "target remote" 参数与符号文件，见 [CLion](0492_Tools_IDE_CLion.md)                                             |
| **Eclipse CDT / Qt Creator** | 内置远程调试                                                                                                                                                                |
| **Visual Studio**            | Linux 远程调试（通过 SSH，内置 gdbserver），见 [Visual Studio 调试器](0535_Programing_Debug_VisualStudio.md)                                                                          |

``` json
{
  "name": "Remote gdbserver",
  "type": "cppdbg",
  "request": "launch",
  "program": "${workspaceFolder}/build/app",
  "miDebuggerPath": "/usr/bin/gdb-multiarch",
  "miDebuggerServerAddress": "192.168.1.50:2345",
  "cwd": "${workspaceFolder}",
  "setupCommands": [ { "text": "set sysroot /opt/sysroot-aarch64" } ]
}
```

## 其他远程调试方式

| 方式                                      | 说明                                                                                                                                                          |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **gdbserver**（用户态）                      | 本文主题，调试单个/多个进程                                                                                                                                              |
| **lldb-server**（`lldb-server platform`） | LLDB 的对应物，见 [LLDB](0534_Programing_Debug_LLDB.md)                                                                                                           |
| **QEMU gdbstub**（`-s -S`）               | 调试模拟的机器，包括**内核**，见 [QEMU 调试内核](https://junxnone.github.io/linux/#/0464_Driver_Debug_QEMU)                                                                   |
| **kgdb**                                | 内核调试，见 [kgdb](https://junxnone.github.io/linux/#/0463_Driver_Debug_kgdb)                                                                                    |
| **OpenOCD + JTAG/SWD**                  | 裸机/MCU：OpenOCD 提供 GDB server，GDB 连 `target remote :3333`                                                                                                    |
| **rr / Core 分析**                        | 非实时：[core dump 分析](0532_Programing_Debug_GDB_Core.md)                                                                                                       |
| **Docker/Kubernetes**                   | 容器里运行 gdbserver，开放端口；需要 `--cap-add=SYS_PTRACE --security-opt seccomp=unconfined`，见 [Docker](https://junxnone.github.io/linux/#/0295_Linux_Container_Docker) |

## 常见问题

1.  **`Connection refused` / 连不上**：gdbserver 没启动；端口被防火墙拦；监听地址为
    localhost（用隧道）。
2.  **`Remote 'g' packet reply is too long`**：GDB 架构与目标不一致，用对应的
    `gdb-multiarch`，`set architecture aarch64`。
3.  **断点不命中/地址错乱**：二进制与目标上的不是同一版本；PIE 偏移（GDB 会处理，但源码/二进制不匹配会失败）。
4.  **`bt` 里库函数 `??`**：没设置 sysroot/库不匹配。
5.  **`ptrace: Operation not
    permitted`**：目标机限制，`kernel.yama.ptrace_scope`、容器缺
    `SYS_PTRACE`、seccomp。
6.  **想调试多个进程**：`gdbserver --multi`，或 `set follow-fork-mode`，见
    [多线程调试](0531_Programing_Debug_GDB_Thread.md)。
7.  **串口速度慢**：设置波特率 `set serial baud 115200`；改用网络。

## 相关文章

  - [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)
  - [交叉编译](0497_Programing_Compiler_CrossCompile.md)
  - [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)
  - [VS Code 调试配置](0537_Programing_Debug_VSCode.md)
