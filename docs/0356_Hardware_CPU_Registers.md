---
Title | Hardware CPU Registers
-- | --
Created @ | `2026-11-29T11:36:25Z`
Updated @| `2026-11-29T11:36:25Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/356)

---
# 寄存器

**寄存器（Register）是 CPU 内部最快的存储单元**，直接参与运算，访问延迟约为 1 个时钟周期甚至更少。内存、缓存再快也比不上它，但数量极少，所以编译器的一项重要工作就是**决定哪些变量放在寄存器里**（寄存器分配）。

## 存储层次中的位置

| 层次 | 容量（典型） | 访问延迟（典型） |
| -- | -- | -- |
| 寄存器 | 几百字节 ~ 几 KB | 不到 1 周期 |
| L1 缓存 | 32~48 KB / 核 | 约 4~5 周期 |
| L2 缓存 | 0.5~2 MB / 核 | 约 12~16 周期 |
| L3 缓存 | 几十 MB 共享 | 约 40~70 周期 |
| 内存 DRAM | GB 级 | 约 200~400 周期 |

表中三列：「层次」是存储类型，「容量」「访问延迟」是数量级的典型值，具体数字随型号变化。**越靠近核心越快、越小**，缓存与内存见《[Cache](/0016_Hardware_CPU_Cache)》《[Memory](/0004_Hardware_Memory)》。

## x86-64 的主要寄存器

| 类别 | 寄存器 | 位宽 | 作用 |
| -- | -- | -- | -- |
| 通用寄存器 | `RAX` `RBX` `RCX` `RDX` `RSI` `RDI` `RBP` `RSP` `R8`~`R15` | 64 | 整数运算、地址、参数传递（共 16 个） |
| 指令指针 | `RIP` | 64 | 存放下一条指令的地址，即程序计数器 PC |
| 标志寄存器 | `RFLAGS` | 64 | 进位 CF、零 ZF、符号 SF、溢出 OF 等状态位 |
| 段寄存器 | `CS` `DS` `SS` `FS` `GS` 等 | 16 | 现代 64 位模式下作用有限，`FS/GS` 常用于线程局部存储 |
| 向量寄存器 | `XMM0~15`、`YMM0~15`、`ZMM0~31` | 128 / 256 / 512 | SIMD 运算，见《[SIMD 概览](/0007_Hardware_SIMD)》 |
| 掩码寄存器 | `K0~K7` | 64 | AVX-512 的条件掩码 |
| 控制寄存器 | `CR0` `CR3` `CR4` 等 | 64 | 分页、保护模式等系统设置，用户程序不可直接访问 |

表中各列：「类别」是功能分类，「寄存器」是名称，「位宽」是宽度，「作用」是用途。其中 `RSP` 是栈指针，`RBP` 常作栈帧基址。

## 寄存器的"别名"

x86 为了兼容历史，同一个物理寄存器可以用不同名字访问它的低位部分：

```mermaid
flowchart LR
    subgraph RAX["RAX 64 位"]
        direction LR
        H["高 32 位<br/>(写 EAX 时清零)"] --- EAX["EAX 低 32 位"]
    end
    EAX --- AX["AX 低 16 位"]
    AX --- AH["AH 高 8 位"]
    AX --- AL["AL 低 8 位"]
```

图中：

- `RAX` 是完整的 64 位寄存器；`EAX` 是它的低 32 位；`AX` 是低 16 位；`AL` 是低 8 位，`AH` 是 `AX` 的高 8 位。
- 一个特殊规则：**写 32 位寄存器 `EAX` 会把 `RAX` 的高 32 位清零**，写 16 位或 8 位则不会改变其余位。
- 这些别名在 `RBX/RCX/RDX` 上同理（`EBX` `BX` `BL` ...），在 `R8~R15` 上命名为 `R8D` `R8W` `R8B`。

## ARM64 的寄存器

| 类别 | 寄存器 | 位宽 | 作用 |
| -- | -- | -- | -- |
| 通用寄存器 | `X0`~`X30`（64 位）/ `W0`~`W30`（低 32 位） | 64 | 整数运算、参数、返回值，`X30` 是链接寄存器 `LR` |
| 零寄存器 | `XZR` / `WZR` | 64 | 读取恒为 0，写入被丢弃 |
| 栈指针 | `SP` | 64 | 栈顶 |
| 程序计数器 | `PC` | 64 | 不能被直接读写，通过分支指令改变 |
| 向量/浮点寄存器 | `V0`~`V31`（NEON 128 位） | 128 | SIMD 与浮点 |
| 状态寄存器 | `NZCV` | - | 负、零、进位、溢出标志 |

表中各列含义与上表一致。与 x86 相比，ARM64 的通用寄存器更多（31 个对 16 个），**寄存器溢出到栈上的情况更少**。

## 调用约定中的寄存器

函数之间如何传参、谁负责保存寄存器，由**调用约定（ABI）**规定：

| 约定 | 整数参数寄存器 | 返回值 | 说明 |
| -- | -- | -- | -- |
| System V AMD64（Linux / macOS） | `RDI` `RSI` `RDX` `RCX` `R8` `R9` | `RAX` | 浮点参数用 `XMM0~7` |
| Microsoft x64（Windows） | `RCX` `RDX` `R8` `R9` | `RAX` | 前四个参数，调用者需预留"影子空间" |
| ARM64 AAPCS64 | `X0`~`X7` | `X0` | 浮点参数用 `V0~V7` |

表中两列之后：「整数参数寄存器」按顺序传递前几个参数，超出的放在栈上；「返回值」是函数结果所在的寄存器。**被调用者保存**的寄存器（如 x86-64 System V 的 `RBX` `RBP` `R12~R15`）在函数返回前必须还原。

## 寄存器重命名

CPU 内部的**物理寄存器**数量远多于 ISA 规定的**架构寄存器**（例如 x86-64 只有 16 个通用寄存器，但现代核心内部有上百个物理整数寄存器）。硬件在执行时动态把架构寄存器映射到物理寄存器，这就是**寄存器重命名**：

- 消除"假依赖"：两条指令只是恰好用了同一个寄存器名，实际数据无关，重命名后可以并行执行。
- 是**乱序执行**的基础，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。

## 在调试器中查看

```bash
gdb ./a.out
(gdb) break main
(gdb) run
(gdb) info registers          # 查看通用寄存器
(gdb) p $rip                  # 查看指令指针
(gdb) p $xmm0                 # 查看向量寄存器
```

寄存器如何被指令使用，见《[汇编入门](/0357_Hardware_CPU_Assembly)》。

## 相关文章

- 指令集与寄存器的关系见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》。
- 总览见《[CPU 概览](/0002_Hardware_CPU)》。

## Reference

- [Processor register - Wikipedia](https://en.wikipedia.org/wiki/Processor_register)
- [X86 calling conventions - Wikipedia](https://en.wikipedia.org/wiki/X86_calling_conventions)
- [Procedure Call Standard for the Arm 64-bit Architecture](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst)

