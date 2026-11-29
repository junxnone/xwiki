-----

| Title     | Hardware CPU Assembly                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:36:28Z`                               |
| Updated @ | `2026-11-29T11:36:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/357) |

-----

# 汇编入门

**汇编语言是机器指令的文字形式**，一条汇编语句通常对应一条机器指令。读懂汇编，可以看到编译器到底生成了什么代码，判断优化是否生效、是否向量化，这是性能分析和调试的重要技能。

## 从 C 到机器码

``` mermaid
flowchart LR
    C["C/C++ 源码"] -->|编译 gcc -S| ASM["汇编 .s"]
    ASM -->|汇编 as| OBJ["目标文件 .o<br/>机器码"]
    OBJ -->|链接 ld| EXE["可执行文件"]
    EXE -->|objdump -d / 调试器| DIS["反汇编"]
```

图中：

  - 编译器把源码翻译成汇编；汇编器把汇编变成机器码目标文件；链接器合并成可执行文件。
  - 反汇编是反方向的：把机器码还原成汇编，用于查看已编译程序，或检查生成的指令。
  - 一般性的编译流程见《[GCC](/0159_Programing_Compiler_GCC)》。

## 两种语法

x86 汇编有两种常见写法，同一条指令的操作数顺序**正好相反**：

| 对比项   | Intel 语法                                 | AT\&T 语法                   |
| ----- | ---------------------------------------- | -------------------------- |
| 操作数顺序 | `目的, 源`                                  | `源, 目的`                    |
| 寄存器   | `rax`                                    | `%rax`                     |
| 立即数   | `5`                                      | `$5`                       |
| 内存引用  | `[rbp-4]`                                | `-4(%rbp)`                 |
| 操作数宽度 | 由寄存器或 `dword ptr` 决定                     | 指令后缀（`movl`、`movq`）        |
| 使用者   | Windows 工具、Intel 手册、Compiler Explorer 默认 | GNU 工具链（gcc、gdb、objdump）默认 |

表中三列：「对比项」是特征，后两列是两种语法的写法。GNU 工具可以用 `-masm=intel`、`objdump -M intel` 切换到
Intel 语法。本文示例使用 Intel 语法。

## 一个小例子

``` c
int add(int a, int b) {
    return a + b;
}
```

用 `gcc -O1 -S -masm=intel` 编译（x86-64，System V ABI），核心部分为：

``` asm
add:
    lea     eax, [rdi + rsi]    ; eax = rdi + rsi（a 在 edi，b 在 esi）
    ret                         ; 返回，结果在 eax
```

分析：

  - 参数 `a` 和 `b` 按调用约定分别通过 `edi`、`esi`
    传入，见《[寄存器](/0356_Hardware_CPU_Registers)》。
  - 编译器用 `lea`（Load Effective Address）完成加法：`lea`
    本来用于计算地址，但可以当作"不影响标志位的三操作数加法"使用。
  - 返回值放在 `eax`，`ret` 弹出返回地址并跳转。

## 常用指令速查

| 类别    | 指令                             | 作用          | 示例                              |
| ----- | ------------------------------ | ----------- | ------------------------------- |
| 数据传送  | `mov`                          | 复制数据        | `mov eax, 5`、`mov [rbp-4], eax` |
|       | `lea`                          | 计算地址（不访问内存） | `lea rax, [rdi+rsi*4]`          |
|       | `push` / `pop`                 | 入栈 / 出栈     | `push rbp`、`pop rbp`            |
| 算术逻辑  | `add` `sub` `imul`             | 加、减、乘       | `add eax, ebx`                  |
|       | `and` `or` `xor` `shl` `shr`   | 位运算与移位      | `xor eax, eax`（清零）              |
| 比较与跳转 | `cmp` / `test`                 | 比较，设置标志位    | `cmp eax, 10`                   |
|       | `jmp` / `je` `jne` `jl` `jg` … | 无条件 / 条件跳转  | `jl .loop`                      |
| 函数调用  | `call` / `ret`                 | 调用 / 返回     | `call printf`                   |
| 向量    | `movaps` `addps` `vaddps` …    | SIMD 运算     | `vaddps ymm0, ymm1, ymm2`       |

表中各列：「类别」是功能分组，「指令」是助记符，「作用」是语义，「示例」给出写法。**`xor eax, eax`
是清零寄存器的惯用写法**，比 `mov eax, 0` 编码更短。

## 条件分支怎么实现

高级语言的 `if`、`for` 在汇编里由"比较 + 条件跳转"实现。比较指令会设置**标志寄存器**，跳转指令读取标志位决定是否跳转：

``` c
int sum(int n) {
    int s = 0;
    for (int i = 0; i < n; i++) s += i;
    return s;
}
```

``` asm
sum:
    xor     eax, eax            ; s = 0
    xor     edx, edx            ; i = 0
    test    edi, edi            ; n <= 0 ?
    jle     .done
.loop:
    add     eax, edx            ; s += i
    add     edx, 1              ; i++
    cmp     edx, edi            ; i < n ?
    jne     .loop               ; 不相等就继续循环
.done:
    ret
```

这里的 `jne` 就是**一条分支指令**，CPU 需要预测它是否会跳转，见《[分支预测](/0219_Hardware_CPU_BP)》。

## 栈帧与函数调用

不优化（`-O0`）时，函数通常以下面的方式开头和结尾：

``` asm
    push    rbp                 ; 保存调用者的栈帧基址
    mov     rbp, rsp            ; 建立新的栈帧
    sub     rsp, 16             ; 为局部变量分配空间
    ...
    leave                       ; 等价于 mov rsp, rbp; pop rbp
    ret
```

  - 栈向低地址增长，`rsp` 指向栈顶；`call` 会把返回地址压栈。
  - `-O1` 及以上通常会省略栈帧指针，并把变量放进寄存器。

## 查看汇编的方法

| 方法      | 用法                                                                         |
| ------- | -------------------------------------------------------------------------- |
| 编译器输出   | `gcc -O2 -S -masm=intel foo.c -o foo.s`                                    |
| 反汇编目标文件 | `objdump -d -M intel --no-show-raw-insn foo.o`                             |
| 带源码对照   | `objdump -d -S -M intel foo.o`（编译时加 `-g`）                                  |
| 调试器     | `gdb`：`disassemble`、`x/10i $rip`                                           |
| 在线工具    | [Compiler Explorer](/0253_Tools_CompilerExplorer)，可以选择不同编译器和优化级别，实时对照源码与汇编 |
| 性能分析    | `perf annotate` 把采样热点对应到汇编行                                                |

表中两列：「方法」是工具，「用法」是命令或说明。

## 用汇编判断优化效果

  - **是否向量化**：循环里出现 `vaddps`、`vfmadd231ps`、`ymm`/`zmm` 寄存器，说明用了
    AVX/AVX2/AVX-512；只出现 `addss` 则是标量，参见《[AVX
    编译](/0150_Hardware_SIMD_AVX_CodeCompile)》。
  - **是否内联**：看不到对应的 `call` 指令，说明函数被内联了。
  - **有没有多余的访存**：循环里反复 `mov` 到栈，说明变量没有放进寄存器（`-O0` 的典型表现）。

## 相关文章

  - 汇编对应的指令集见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》。
  - 指令执行的微架构细节见《[流水线](/0359_Hardware_CPU_Pipeline)》。

## Reference

  - [x86 assembly language -
    Wikipedia](https://en.wikipedia.org/wiki/X86_assembly_language)
  - [Compiler Explorer](https://godbolt.org/)
  - [x86-64 Assembly (Intel syntax) - Stanford
    CS107](https://web.stanford.edu/class/cs107/guide/x86-64.html)
  - Intel 64 and IA-32 Architectures Software Developer's Manual
