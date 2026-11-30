-----

| Title     | Programing Compiler LinkerScript                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:57:37Z`                               |
| Updated @ | `2026-11-30T19:57:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/504) |

-----

# 链接脚本

**链接脚本（linker script，`.ld`
文件）**告诉链接器**如何把输入段组合成输出段、各段放在哪个地址、导出哪些符号**。普通应用程序使用工具链内置的**默认脚本**，无需关心；但在**嵌入式固件、bootloader、操作系统内核、驱动**里，必须精确控制内存布局（Flash
与 RAM 的地址、中断向量表位置、启动代码顺序），这时就要自己写链接脚本。链接器基础见 [链接器 ld
lld](0503_Programing_Compiler_Linker.md)。

## 为什么需要

``` mermaid
flowchart LR
    O["输入目标文件 .text .rodata .data .bss"] --> L["链接脚本 SECTIONS MEMORY"]
    L --> F["Flash 0x08000000 放 .text .rodata 与 .data 初值"]
    L --> R["RAM 0x20000000 放 .data .bss 栈 堆"]
```

图中：链接脚本决定**哪个段放进哪块物理存储**：代码和常量放在只读的 Flash，变量放在 RAM；`.data` 的**初始值**存在
Flash 中，启动时由启动代码复制到 RAM。

查看默认脚本：

``` bash
ld --verbose | less            # 或 gcc -Wl,--verbose：默认链接脚本，非常值得读一遍
gcc -T my.ld main.o -o app     # 使用自己的脚本；嵌入式常配合 -nostdlib -ffreestanding
```

## 基本结构

``` text
/* link.ld：一个 Cortex-M 风格的最小脚本 */
ENTRY(Reset_Handler)                       /* 程序入口符号 */

MEMORY                                      /* 声明物理存储区域 */
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K    /* r 可读 x 可执行 */
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

_estack = ORIGIN(RAM) + LENGTH(RAM);        /* 定义符号：栈顶 */

SECTIONS                                    /* 描述输出段如何由输入段构成 */
{
    .isr_vector : {                         /* 中断向量表必须在最开头 */
        KEEP(*(.isr_vector))                /* KEEP：即使 --gc-sections 也不丢弃 */
    } > FLASH

    .text : {
        *(.text*)                           /* 所有目标文件的代码段 */
        *(.rodata*)                         /* 只读数据 */
        . = ALIGN(4);
        _etext = .;                         /* 记录代码结束地址 */
    } > FLASH

    _sidata = LOADADDR(.data);              /* .data 初值在 Flash 中的位置 */

    .data : {
        _sdata = .;                         /* RAM 中 .data 起点 */
        *(.data*)
        . = ALIGN(4);
        _edata = .;                         /* RAM 中 .data 终点 */
    } > RAM AT > FLASH                      /* 运行地址在 RAM，加载地址在 FLASH */

    .bss : {
        _sbss = .;
        *(.bss*) *(COMMON)
        . = ALIGN(4);
        _ebss = .;
    } > RAM

    /DISCARD/ : { *(.comment) *(.eh_frame) }   /* 丢弃不需要的段 */
}
```

| 命令                                     | 含义                                                 |
| -------------------------------------- | -------------------------------------------------- |
| `ENTRY(sym)`                           | 指定入口符号，写入 ELF 头                                    |
| `MEMORY { 名 (属性) : ORIGIN=, LENGTH= }` | 定义存储区域                                             |
| `SECTIONS { ... }`                     | 定义输出段与输入段的映射、顺序、地址                                 |
| `.` （点号）                               | **位置计数器**，表示当前地址；可赋值 `. = 0x1000;`、`. = ALIGN(8);` |
| `*(.text*)`                            | 匹配所有输入文件的 `.text` 开头的段；`file.o(.text)` 限定文件        |
| `> REGION`                             | 把输出段放入 MEMORY 区域                                   |
| `AT > REGION` / `AT(addr)`             | 指定**加载地址（LMA）**，与运行地址（VMA）不同时使用                    |
| `KEEP()`                               | 防止被垃圾回收（`--gc-sections`）                           |
| `PROVIDE(sym = ...)`                   | 仅当符号未定义时才定义（弱定义）                                   |
| `ALIGN(n)`                             | 对齐到 n 字节                                           |
| `/DISCARD/`                            | 丢弃的段                                               |
| `ASSERT(cond, "msg")`                  | 链接时检查（如检查栈是否溢出）                                    |

**VMA 与 LMA**：VMA 是**运行时**的地址，LMA 是\*\*存储（加载）\*\*的地址。`.data` 的 VMA 在
RAM（程序运行时读写），LMA 在 Flash（掉电保存初始值）。

## 启动代码如何使用脚本符号

链接脚本导出的符号（`_sdata`、`_edata`、`_sidata`、`_sbss`、`_ebss`）在 C
代码里作为**外部变量**使用，启动代码据此初始化内存：

``` c
extern uint32_t _sidata, _sdata, _edata, _sbss, _ebss;      // 注意：符号的"地址"才有意义

void Reset_Handler(void)
{
    uint32_t *src = &_sidata, *dst = &_sdata;
    while (dst < &_edata) *dst++ = *src++;      // 把 .data 初值从 Flash 拷到 RAM
    for (dst = &_sbss; dst < &_ebss; ) *dst++ = 0;   // .bss 清零
    main();
    for (;;) ;
}
```

要点：脚本里的符号**没有存储空间**，它们的**地址**就是脚本给的值，所以代码里要写
`&_sdata`。这个"符号即地址"的技巧是链接脚本与代码通信的基本方式。

## 查看结果

``` bash
arm-none-eabi-gcc -T link.ld -nostdlib -Wl,-Map=out.map startup.o main.o -o fw.elf
arm-none-eabi-size fw.elf                  # text data bss 大小
arm-none-eabi-objdump -h fw.elf            # 各段 VMA LMA 大小
arm-none-eabi-nm -n fw.elf | head          # 按地址排序的符号
arm-none-eabi-objcopy -O binary fw.elf fw.bin    # 生成可烧录的二进制
arm-none-eabi-readelf -l fw.elf            # 程序头（LOAD 段）
```

映射文件 `out.map` 逐项列出每个输入段放在哪里，是排查"Flash 放不下"、"RAM 溢出"（`region 'RAM'
overflowed by xxx bytes`）的首选，工具见 [库查看工具 nm objdump
dumpbin](0011_Programing_Library_Tools.md)。

## 应用场景

| 场景                     | 链接脚本作用                                                                                                                                                            |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MCU 固件**（STM32、nRF）  | Flash/RAM 布局、向量表、栈/堆大小，厂商 SDK 提供模板                                                                                                                                |
| **Bootloader / 双镜像更新** | 把固件放在特定偏移，预留升级区；`.app_header` 放版本信息，见 [U-Boot](https://junxnone.github.io/linux/#/0472_Linux_Embedded_UBoot)                                                      |
| **Linux 内核**           | `vmlinux.lds` 定义 `.text`、`.init`、`__ex_table`、`initcall` 段，**section 作为注册表**（驱动注册利用 `__init` 段），见 [启动流程](https://junxnone.github.io/linux/#/0362_Linux_Boot_Init) |
| **插件/注册表模式**           | 自定义段收集（如 `__attribute__((section("tests")))`），链接脚本给出 `__start_tests/__stop_tests` 符号遍历                                                                            |
| **自定义对象放置**            | 把热点函数放到快速 RAM（ITCM）、把大数组放入外部 SDRAM                                                                                                                                |
| **Fuzzing/覆盖率**        | 编译器在特定段放计数器                                                                                                                                                       |

``` c
// 利用段做自动注册表（GNU 链接器自动提供 __start_/__stop_ 符号）
typedef struct { const char *name; void (*fn)(void); } test_t;
#define TEST(n) static void n(void); \
    __attribute__((used, section("tests"))) static const test_t t_##n = { #n, n }; static void n(void)
extern const test_t __start_tests[], __stop_tests[];     // 段名为合法 C 标识符时自动生成
```

## 常见问题

1.  **`region 'FLASH' overflowed by N
    bytes`**：代码太大；`-Os`、`--gc-sections`、去掉未用库，见
    [优化选项](0499_Programing_Compiler_GCC_Optimize.md)。
2.  **全局变量初值不对**：`.data` 的 LMA→VMA 拷贝没做或符号写错。
3.  **中断不触发**：向量表没有在期望的地址（`.isr_vector` 位置，或 VTOR 配置）。
4.  **丢了某个段**：`--gc-sections` 删除了未被引用的段，加 `KEEP`。
5.  **`undefined symbol _estack`**：脚本里没有定义，或入口名拼错。
6.  **GNU ld 之外**：lld 支持大部分脚本语法；mold 不支持传统脚本（只部分支持），嵌入式通常使用 GNU ld，见
    [链接器 ld lld](0503_Programing_Compiler_Linker.md)。

## 相关文章

  - [链接器 ld lld](0503_Programing_Compiler_Linker.md)
  - [预处理 编译 汇编 链接](0495_Programing_Compiler_Stages.md)
  - [交叉编译](0497_Programing_Compiler_CrossCompile.md)
  - [动态库与静态库](0010_Programing_Library.md)
