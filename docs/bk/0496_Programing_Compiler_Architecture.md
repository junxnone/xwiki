-----

| Title     | Programing Compiler Architecture                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:50:37Z`                               |
| Updated @ | `2026-11-30T19:50:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/496) |

-----

# 前端 优化器 后端

现代编译器（GCC、LLVM/Clang）都采用**三段式架构**：**前端（Frontend）→ 优化器（Middle-end）→
后端（Backend）**，中间用\*\*与语言和机器都无关的中间表示（IR）\*\*连接。这个设计让 "N 种语言 × M 种
CPU" 只需要实现 N 个前端和 M 个后端，而不是 N×M 个编译器。具体命令行阶段见 [预处理 编译 汇编
链接](0495_Programing_Compiler_Stages.md)。

## 三段式架构

``` mermaid
flowchart LR
    C["C 前端 Clang"] --> IR["中间表示 IR LLVM IR 或 GIMPLE"]
    CPP["C++ 前端"] --> IR
    R["Rust 前端 rustc"] --> IR
    S["Swift 前端"] --> IR
    IR --> OPT["优化器 与语言无关 与机器无关 多轮 Pass"]
    OPT --> X["x86-64 后端"]
    OPT --> A["ARM64 后端"]
    OPT --> RV["RISC-V 后端"]
    OPT --> W["WebAssembly 后端"]
```

图中：左侧每种语言有自己的**前端**，把源码翻译成统一的 **IR**；中间的**优化器**只面对 IR，做与语言无关的优化；右侧每种 CPU
有自己的**后端**，把优化后的 IR 翻译成机器码。新增语言只需写前端，新增 CPU 只需写后端，复用中间部分。

## 前端：理解源码

| 步骤                | 输入 → 输出                | 说明                                                               |
| ----------------- | ---------------------- | ---------------------------------------------------------------- |
| **词法分析（Lexing）**  | 字符流 → Token 流          | 切出关键字、标识符、数字、运算符；`int x = 42;` → `int` `x` `=` `42` `;`          |
| **语法分析（Parsing）** | Token → **AST**（抽象语法树） | 按文法检查结构，构建树；语法错误在此报告                                             |
| **语义分析**          | AST → 带类型的 AST         | 类型检查、符号表、重载决议、模板实例化；`incompatible types`、`undeclared identifier` |
| **IR 生成**         | AST → IR               | 降低到三地址码/SSA 形式                                                   |

``` bash
clang -Xclang -dump-tokens -fsyntax-only a.c      # Token 流
clang -Xclang -ast-dump -fsyntax-only a.c         # AST 树
clang -S -emit-llvm a.c -o a.ll                   # 输出 LLVM IR，见 LLVM
gcc -fdump-tree-gimple a.c                        # GCC 的 GIMPLE 中间表示
```

例：表达式 $a = b + c \\times d$ 的 AST 与三地址码：

``` mermaid
flowchart TD
    E["赋值 ="] --> A["a"]
    E --> P["加 +"]
    P --> B["b"]
    P --> M["乘 *"]
    M --> C["c"]
    M --> D["d"]
```

图中：树的叶子是变量，内部节点是运算符，乘法在加法的子树里，体现**运算优先级**；对应三地址码 `t1 = c * d; t2 = b +
t1; a = t2`。

## 中间表示与 SSA

IR 是编译器的"通用语"。LLVM IR 使用
\*\*SSA（静态单赋值）\*\*形式：每个变量只被赋值一次，多次赋值产生新版本；控制流汇合处用
**φ（phi）函数**选择：

``` llvm
define i32 @max(i32 %a, i32 %b) {
entry:
  %cmp = icmp sgt i32 %a, %b
  br i1 %cmp, label %then, label %else
then:
  br label %end
else:
  br label %end
end:
  %r = phi i32 [ %a, %then ], [ %b, %else ]     ; 从哪个分支来就取哪个值
  ret i32 %r
}
```

SSA 让数据流清晰，大多数优化（常量传播、死代码消除）因此更容易实现，见
[LLVM](0227_Programing_Compiler_LLVM.md)。GCC 对应的是 GENERIC → GIMPLE →
RTL。

## 优化器：一系列 Pass

优化器由许多\*\*Pass（遍）\*\*组成，每个 Pass 做一种变换，可反复运行：

| 优化               | 作用                                 | 例                                 |
| ---------------- | ---------------------------------- | --------------------------------- |
| 常量折叠/传播          | 编译期计算                              | `3*4` → `12`，`x=5; y=x+1` → `y=6` |
| 死代码消除            | 删除无影响的代码                           | 未使用的变量、不可达分支                      |
| **内联（Inlining）** | 用函数体替换调用                           | 消除调用开销并暴露更多优化机会                   |
| 公共子表达式消除         | 避免重复计算                             | `a*b + a*b` 只算一次                  |
| **循环优化**         | 循环不变量外提、**展开**、**向量化（SIMD）**、融合/交换 | 把标量循环变成 AVX/NEON 指令               |
| 强度削减             | 用便宜运算代替昂贵运算                        | `x*8` → `x<<3`                    |
| 逃逸分析/标量替换        | 把堆对象放到栈/寄存器                        | 减少分配                              |
| 链接时优化 LTO        | 跨文件优化                              | `-flto`                           |
| PGO（按配置文件优化）     | 用运行数据指导布局与内联                       | `-fprofile-use`                   |

优化级别如 `-O0/-O1/-O2/-O3` 就是启用不同的 Pass 组合，见
[优化选项](0499_Programing_Compiler_GCC_Optimize.md)。优化可能导致调试困难（变量被优化掉、代码重排），调试时用
`-O0` 或 `-Og`，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)。

## 后端：生成机器码

| 步骤        | 说明                                                     |
| --------- | ------------------------------------------------------ |
| **指令选择**  | 把 IR 操作映射为目标 CPU 指令（含 SIMD）                            |
| **指令调度**  | 重排指令，掩盖延迟、利用流水线与多发射                                    |
| **寄存器分配** | 把无限多的虚拟寄存器映射到有限物理寄存器（图着色/线性扫描），放不下就\*\*溢出（spill）\*\*到栈 |
| 窥孔优化      | 对局部指令序列做替换                                             |
| 目标文件输出    | 汇编/机器码，生成 ELF/COFF/Mach-O                              |
| ABI 约定    | 参数传递、调用约定、栈对齐，决定能否与其他代码互操作                             |

``` bash
gcc -O2 -march=native -S a.c          # 针对本机 CPU 指令集生成汇编，见 优化选项
llc -march=aarch64 a.ll -o a.s        # LLVM 后端：IR → ARM64 汇编
clang --target=riscv64-linux-gnu -S a.c    # 一个前端，换目标，见 交叉编译
```

## GCC 与 LLVM 对比

|      | GCC                                                           | LLVM/Clang                                                                           |
| ---- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| 架构   | 前端/中端/后端（GENERIC → GIMPLE → RTL），模块耦合较紧                       | **库化设计**，IR 稳定，工具链可独立使用                                                              |
| 许可   | GPL                                                           | Apache 2.0（带 LLVM 例外）                                                                |
| 诊断信息 | 逐步改进                                                          | 更友好，支持 fix-it                                                                        |
| 周边工具 | gdb、gprof                                                     | clang-tidy、clang-format、clangd、sanitizer、LLDB，见 [clangd 与 LSP](0494_Tools_clangd.md) |
| 目标支持 | 极广（嵌入式、旧架构）                                                   | 广且新（WebAssembly、GPU、RISC-V）                                                          |
| 使用   | Linux 内核、GNU 软件传统工具链，见 [GCC](0159_Programing_Compiler_GCC.md) | macOS/iOS、Android、Rust、Julia 后端；[Clang](0500_Programing_Compiler_Clang.md)           |

## 相关概念

  - **JIT**：运行时编译（Java HotSpot、V8、LLVM ORC），见 [JIT 与
    AOT](0308_X_JITvsAOT.md)；
  - **交叉编译**：在 A 架构上为 B 架构生成代码，见
    [交叉编译](0497_Programing_Compiler_CrossCompile.md)；
  - **MLIR**：多层 IR，用于 AI 编译（TensorFlow、PyTorch 编译、OpenVINO 的部分后端）；
  - **Sanitizer**：编译器插桩的运行时检查，见
    [AddressSanitizer](0538_Programing_Debug_ASan.md)。

## 常见问题

1.  **为什么要中间表示**：解耦语言与架构，复用优化；也方便静态分析与跨语言链接时优化。
2.  **优化会改变程序含义吗**：合法的程序不会；若依赖**未定义行为**（越界、有符号溢出），优化可能让结果出乎意料，用
    [UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md) 排查。
3.  **`-O3` 一定比 `-O2` 快吗**：不一定，可能增大代码体积影响缓存，需要实测。
4.  **编译很慢的原因**：模板展开、头文件过大、优化级别高、LTO；对策是 [ccache
    加速](0517_Build_ccache.md)、前置声明、拆分。

## 相关文章

  - [预处理 编译 汇编 链接](0495_Programing_Compiler_Stages.md)
  - [LLVM](0227_Programing_Compiler_LLVM.md)
  - [优化选项 -O2 -march](0499_Programing_Compiler_GCC_Optimize.md)
  - [编译器概览](0012_Programing_Compiler.md)
