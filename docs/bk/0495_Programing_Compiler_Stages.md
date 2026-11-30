-----

| Title     | Programing Compiler Stages                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:50:32Z`                               |
| Updated @ | `2026-11-30T19:50:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/495) |

-----

# 预处理 编译 汇编 链接

把一个 `hello.c` 变成可执行文件，要经过**四个阶段**：**预处理 → 编译 → 汇编 →
链接**。理解每个阶段的输入输出，才能看懂编译错误（是预处理错、语法错还是链接错），也才能正确使用
[GCC](0159_Programing_Compiler_GCC.md) 的各种选项。编译器内部结构见 [前端 优化器
后端](0496_Programing_Compiler_Architecture.md)。

## 流程总览

``` mermaid
flowchart LR
    A["hello.c 源文件"] -->|"1 预处理 gcc -E"| B["hello.i 展开后的源码"]
    B -->|"2 编译 gcc -S"| C["hello.s 汇编代码"]
    C -->|"3 汇编 gcc -c"| D["hello.o 目标文件 机器码 未链接"]
    D -->|"4 链接 ld 或 gcc"| E["a.out 可执行文件"]
    L["其他 .o 与 库 .a .so"] --> E
```

图中：每个阶段产生一个中间文件。**预处理**处理 `#` 指令；**编译**把 C/C++
翻译成汇编；**汇编**把汇编变成机器码目标文件；**链接**把多个目标文件与库合并，解析符号，得到可执行文件。

## 一步一步看

``` c
// hello.c
#include <stdio.h>
#define MSG "Hello"
int main(void) { printf("%s, world\n", MSG); return 0; }
```

``` bash
gcc -E hello.c -o hello.i      # 1 预处理：只展开，不编译；hello.i 有几百行（stdio.h 内容被展开）
gcc -S hello.i -o hello.s      # 2 编译：生成汇编（可读文本）
gcc -c hello.s -o hello.o      # 3 汇编：生成目标文件（ELF 可重定位文件）
gcc hello.o -o hello           # 4 链接：生成可执行文件
./hello
gcc hello.c -o hello           # 一条命令完成全部四步
gcc -save-temps hello.c        # 保留所有中间文件 hello.i hello.s hello.o
gcc -v hello.c                 # 打印每个阶段实际调用的程序：cc1 → as → collect2/ld
```

| 阶段  | 工具                 | 输入 → 输出             | 做什么                                       |
| --- | ------------------ | ------------------- | ----------------------------------------- |
| 预处理 | `cpp` / `cc1 -E`   | `.c` → `.i`         | 展开 `#include`、`#define` 宏、条件编译 `#if`、删除注释 |
| 编译  | `cc1`              | `.i` → `.s`         | 词法/语法/语义分析，优化，生成汇编                        |
| 汇编  | `as`               | `.s` → `.o`         | 汇编指令翻译成机器码，生成目标文件（符号表、重定位信息）              |
| 链接  | `ld`（经 `collect2`） | 多个 `.o` + 库 → 可执行/库 | 合并段、**符号解析**、**重定位**、加入启动代码与库             |

## 预处理

``` bash
gcc -E -P hello.c | tail -5        # -P 去掉行号标记，便于阅读
gcc -E -dM - < /dev/null | head    # 列出编译器预定义宏（__linux__ __x86_64__ __GNUC__ ...）
gcc -DDEBUG=1 -UNDEBUG -Iinclude hello.c    # 命令行定义宏 / 取消宏 / 头文件搜索路径
gcc -M hello.c                     # 输出依赖关系（给 Makefile 用）
gcc -MMD -MP -c hello.c            # 生成 hello.d 依赖文件（不含系统头），见 Makefile 规则
```

典型预处理错误：`fatal error: xxx.h: No such file or directory`（缺 `-I`
路径）；宏展开副作用（`#define SQ(x) x*x` 与 `SQ(a+1)`）。

## 编译

``` bash
gcc -S -O2 hello.c -o - | less        # 把汇编输出到终端
gcc -S -masm=intel hello.c            # Intel 语法汇编（默认 AT&T）
gcc -fverbose-asm -S hello.c          # 汇编中附带 C 变量注释
gcc -fsyntax-only hello.c             # 只检查语法，不生成文件（快速）
```

在这一步出现的是**语法错误与类型错误**（`expected ';'`、`incompatible pointer types`）和警告，见
[警告选项](0498_Programing_Compiler_GCC_Warnings.md)；优化发生在这里，见
[优化选项](0499_Programing_Compiler_GCC_Optimize.md)。

## 汇编与目标文件

目标文件是 **ELF
可重定位文件**，含代码段、数据段、**符号表**与**重定位表**，但**函数地址还没确定**（调用外部函数的地方留空待链接填写）：

``` bash
file hello.o                      # ELF 64-bit LSB relocatable
objdump -d hello.o | head -20     # 反汇编，call printf 处的地址是 0（待重定位）
objdump -r hello.o                # 重定位表：哪些位置需要链接时填写
nm hello.o                        # 符号表：T main（已定义）  U printf（未定义，需链接）
readelf -S hello.o                # 段：.text .data .bss .rodata .symtab
size hello.o                      # 各段大小
```

| `nm` 符号类型 | 含义                  |
| --------- | ------------------- |
| `T` / `t` | 代码段中的全局 / 局部函数（已定义） |
| `D` / `d` | 已初始化数据              |
| `B` / `b` | 未初始化数据（.bss）        |
| `U`       | **未定义**，需要链接时从别处解析  |
| `W`       | 弱符号                 |

工具详情见 [库查看工具 nm objdump dumpbin](0011_Programing_Library_Tools.md)。

## 链接

``` bash
gcc main.o util.o -o app                 # 链接多个目标文件
gcc main.o -L/opt/lib -lfoo -o app       # -L 库搜索目录；-lfoo 链接 libfoo.so 或 libfoo.a
gcc main.o -static -o app                # 静态链接：库代码复制进可执行文件
ldd app                                  # 查看动态依赖，见 ldd
readelf -d app | grep NEEDED             # 动态库依赖
gcc -Wl,--verbose -o app main.o | head   # 传递选项给链接器；查看默认链接脚本
gcc -Wl,-Map=app.map main.o -o app       # 生成链接映射文件，查看各符号落在哪
```

链接器做三件事：**①合并**各目标文件的同名段；**②符号解析**：每个 `U`
符号必须找到唯一定义；**③重定位**：确定最终地址，修正指令中的地址。常见链接错误：

| 错误                                                    | 原因                                                                                        |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `undefined reference to 'foo'`                        | 声明了但没有定义/没链接对应的 `.o` 或库；**库顺序错**（静态库要放在使用它的目标文件之后）                                        |
| `multiple definition of 'x'`                          | 多个目标文件定义了同名全局符号（头文件里定义了变量/函数而没加 `static`/`inline`）                                        |
| `cannot find -lfoo`                                   | 没有 `libfoo.so/.a` 或没加 `-L` 路径                                                             |
| 运行时 `error while loading shared libraries: libfoo.so` | 动态库不在运行时搜索路径，见 [ldd](https://junxnone.github.io/linux/#/0124_Tools_ldd)、`LD_LIBRARY_PATH` |

动态库/静态库见 [动态库与静态库](0010_Programing_Library.md)；链接器细节见 [链接器 ld
lld](0503_Programing_Compiler_Linker.md)、[链接脚本](0504_Programing_Compiler_LinkerScript.md)。

## 与构建系统的关系

大项目不会手工敲这些命令：**构建系统**按文件粒度调用编译器（每个 `.c` → `.o`，只重编译改动的文件），最后统一链接，见
[Make](0063_Build_Make.md)、[CMake 概览](0053_Build_Cmake.md)、[Makefile
规则](0505_Build_Make_Rules.md)。头文件变动触发重编译依赖 `-MMD` 生成的依赖文件。加速见
[ccache 加速](0517_Build_ccache.md)。

## 常见问题

1.  **能只做编译不链接吗**：`-c`，生成 `.o`，大项目的标准做法。
2.  **`.i`/`.s` 有什么用**：调试宏展开问题、研究优化后的汇编。
3.  **C++ 的编译过程相同吗**：相同，但有\*\*名字改编（name mangling）\*\*与模板实例化，`nm -C`
    解码符号名。
4.  **为什么 `#include` 的头文件内容会出现在
    `.i`**：预处理是**文本替换**，所以包含越多头文件编译越慢，可用前置声明或预编译头。
5.  **JIT/解释型语言怎么对应**：见 [JIT 与
    AOT](0308_X_JITvsAOT.md)、[编译器概览](0012_Programing_Compiler.md)。

## 相关文章

  - [前端 优化器 后端](0496_Programing_Compiler_Architecture.md)
  - [GCC 常用选项](0155_Programing_Compiler_GCC_UseCase.md)
  - [链接器 ld lld](0503_Programing_Compiler_Linker.md)
  - [动态库与静态库](0010_Programing_Library.md)
