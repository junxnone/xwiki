-----

| Title     | Programing Debug GDB Inspect                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:13:00Z`                               |
| Updated @ | `2026-11-30T20:13:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/530) |

-----

# 查看变量与内存

在断点处暂停后，下一步就是**检查数据**：变量的值、结构体字段、数组内容、指针指向什么、原始内存字节、寄存器。GDB 提供
`print`、`x`、`display`、`info` 等命令，并能**修改**变量验证假设。断点见 [GDB
断点](0528_Programing_Debug_GDB_Breakpoint.md)，栈帧切换见 [GDB
backtrace](0529_Programing_Debug_GDB_Backtrace.md)。

## print：显示表达式

``` text
(gdb) print count                 # 简写 p
$1 = 42
(gdb) p count * 2 + 1             # 支持 C 表达式
$2 = 85
(gdb) p/x count                   # 十六进制；/d 十进制 /o 八进制 /t 二进制 /c 字符 /f 浮点 /a 地址 /s 字符串
$3 = 0x2a
(gdb) p/t 5
$4 = 101
(gdb) p ptr                       # 指针
$5 = (struct node *) 0x5555555592a0
(gdb) p *ptr                      # 解引用，显示整个结构体
$6 = {id = 7, name = "alice", next = 0x0}
(gdb) p ptr->name                 # 字段
(gdb) p arr                       # 数组：{1, 2, 3, 4, 5}
(gdb) p arr[2]
(gdb) p *arr@3                    # @ 操作符：把指针当作含 3 个元素的数组显示
(gdb) p/x buf[0]@16               # 16 个字节十六进制
(gdb) p $                         # 上一个值；$$ 倒数第二个；$1 历史值
(gdb) p sizeof(struct node)
(gdb) p (char)65                  # 类型转换
(gdb) p &count                    # 地址
(gdb) p func                      # 函数地址
(gdb) p getenv("HOME")            # 调用函数（需要程序在运行）
(gdb) ptype struct node           # 查看类型定义
(gdb) whatis ptr                  # 变量的类型
(gdb) p $rip / p $sp / p $_exitcode / p errno
```

| 格式          | 含义           |
| ----------- | ------------ |
| `/x`        | 十六进制         |
| `/d` / `/u` | 有符号 / 无符号十进制 |
| `/o` / `/t` | 八进制 / 二进制    |
| `/c`        | 字符           |
| `/f`        | 浮点           |
| `/a`        | 地址（带符号名）     |
| `/s`        | C 字符串        |
| `/z`        | 零填充的十六进制     |

`@` 运算符让你把**一个指针或数组的首元素扩展成多个元素**显示——动态分配的数组在 GDB 里只是一个指针，需要 `p *ptr@n`
才能看到全部。

## 漂亮显示

``` text
(gdb) set print pretty on          # 结构体每个字段一行
(gdb) set print array on           # 数组缩进
(gdb) set print elements 200       # 最多显示的元素数（默认 200），0 为不限
(gdb) set print repeats 10
(gdb) set print union on
(gdb) set print address off        # 隐藏地址
(gdb) set print symbol on
(gdb) info locals                  # 当前帧所有局部变量
(gdb) info args
(gdb) info variables regex         # 搜索全局/静态变量
(gdb) info registers               # 所有通用寄存器；info registers rip
(gdb) info all-registers
```

C++ 的 STL 容器（`std::vector`、`std::map`、`std::string`）需要 **libstdc++
pretty printers**（发行版 gdb 通常已启用），可直接 `p vec` 显示元素；否则会看到内部指针结构。

## x：检查原始内存

``` text
x/<数量><格式><单位> <地址>
(gdb) x/8xb  buf          # 8 个字节，十六进制
(gdb) x/4xw  &var         # 4 个字（4 字节），十六进制
(gdb) x/2xg  $sp          # 2 个巨字（8 字节）
(gdb) x/s    name         # 以 C 字符串显示
(gdb) x/20c  buf          # 20 个字符
(gdb) x/5i   $pc          # 5 条汇编指令（从当前指令起）
(gdb) x/16dw arr          # 16 个 4 字节十进制
(gdb) x/3s   argv[0]
```

| 部分 | 取值                                                                           |
| -- | ---------------------------------------------------------------------------- |
| 数量 | 重复次数                                                                         |
| 格式 | `x` 十六进制、`d` 十进制、`u` 无符号、`o` 八进制、`t` 二进制、`a` 地址、`c` 字符、`s` 字符串、`i` 指令、`f` 浮点 |
| 单位 | `b` 1 字节、`h` 2 字节、`w` 4 字节、`g` 8 字节                                          |

``` text
(gdb) x/16xb ptr
0x5555555592a0: 0x07 0x00 0x00 0x00 0x61 0x6c 0x69 0x63
0x5555555592a8: 0x65 0x00 0x00 0x00 0x00 0x00 0x00 0x00
```

这段内存可对照结构体布局：`id`（4 字节小端 `07 00 00 00`）+ `name`（`alice\0`）。**用 `x`
看真实字节**，对排查字节序、对齐/填充、缓冲区溢出（相邻内存被覆盖）极有帮助。

## display：每步自动显示

``` text
(gdb) display count               # 每次暂停都显示 count
(gdb) display/x flags
(gdb) display/i $pc               # 每步显示当前汇编指令
(gdb) info display
(gdb) undisplay 1
(gdb) tui enable                  # 文本界面：layout regs / asm
```

单步时 `display` 比反复 `print` 方便，用来观察一个变量在循环中的变化。

## 修改数据：验证假设

``` text
(gdb) set var count = 10          # 修改变量（也可 p count = 10）
(gdb) set var ptr->id = 99
(gdb) set var arr[3] = 7
(gdb) p $rax = 0                  # 修改寄存器
(gdb) set var *(int *)0x7ffe1234 = 1     # 直接写内存
(gdb) call free(ptr)              # 调用函数
(gdb) set var $myvar = 5          # 调试器的便捷变量（不影响程序）
(gdb) jump demo.c:50              # 跳到某行执行
```

典型用法：**不重新编译就验证修复**——把变量改成"正确"值后继续运行，看问题是否消失。注意修改会影响后续执行，使用时记录好。

## 监视内存变化与比较

``` text
(gdb) watch *(int *)0x601040              # 监视某地址，见 GDB 断点
(gdb) watch -l list->head->count
(gdb) dump binary memory out.bin buf buf+256       # 导出内存到文件
(gdb) restore in.bin binary buf
(gdb) find &arr[0], &arr[99], 0x42        # 在内存范围查找值
(gdb) info proc mappings                  # 进程内存映射（可看到栈、堆、库的地址范围）
(gdb) info sharedlibrary
(gdb) info line demo.c:30
(gdb) disassemble /s main                 # 带源码的反汇编
```

`info proc mappings` 对应 `/proc/<pid>/maps`，可理解地址属于堆/栈/共享库，见 [Linux
进程虚拟地址空间](https://junxnone.github.io/linux/#/0371_Linux_Kernel_AddressSpace)。

## 排查常见内存问题

| 问题        | 在 GDB 中的线索                                                                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 空指针       | `p ptr` → `0x0`；`bt` 指向使用处                                                                                                                  |
| 野指针/释放后使用 | 指针指向的内存内容被改写为 `0xdd`/`0xfe`（调试分配器填充）；用 [AddressSanitizer](0538_Programing_Debug_ASan.md)/[Valgrind](0541_Programing_Debug_Valgrind.md) 精确定位 |
| 缓冲区溢出     | `x/32xb buf` 看后续字节被覆盖；`watch` 保护区域；栈破坏在 `bt` 中显示异常                                                                                          |
| 整数溢出/符号问题 | `p/x var` 与 `p/d var` 对比，`p (unsigned)var`                                                                                                  |
| 字节序       | `x/4xb &int_var` 小端显示低字节在前                                                                                                                  |
| 未初始化变量    | 值为栈上残留的随机数或 `0xbebebebe` 等；`-Wuninitialized`，见 [警告选项](0498_Programing_Compiler_GCC_Warnings.md)                                             |
| 字符串没有结束符  | `x/s buf` 继续显示后面的垃圾                                                                                                                         |
| 对齐/填充     | `ptype/o struct node` 显示字段偏移与空洞                                                                                                             |

``` text
(gdb) ptype/o struct node
/* offset      |    size */  type = struct node {
/*      0      |       4 */    int id;
/* XXX  4-byte hole      */
/*      8      |       8 */    char *name;
                               /* total size (bytes):   16 */
                             }
```

## 常见问题

1.  **`<optimized out>`**：变量被优化；`-O0`/`-Og`，见 [调试符号 -g 与
    PDB](0526_Programing_Debug_Symbols.md)。
2.  **`Cannot access memory at address 0x...`**：指针非法或进程已退出。
3.  **看不到整个数组/字符串被截断**：`set print elements 0`，`p *arr@n`。
4.  **`No symbol "x" in current context`**：当前帧不在变量作用域，`frame N` 切换，见
    [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md)。
5.  **`p func()` 报错**：程序未运行，或函数被内联/缺符号。
6.  **想观察浮点/SIMD 寄存器**：`info registers xmm0`、`p $xmm0`、`p/f`、`vector
    registers`。

## 相关文章

  - [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)
  - [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md)
  - [多线程调试](0531_Programing_Debug_GDB_Thread.md)
  - [AddressSanitizer](0538_Programing_Debug_ASan.md)
