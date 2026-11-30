-----

| Title     | Programing Compiler Linker                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:51:16Z`                               |
| Updated @ | `2026-11-30T19:51:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/503) |

-----

# 链接器 ld lld

**链接器（linker）**把编译得到的多个**目标文件（`.o`）**和**库**合并成最终的可执行文件或共享库，核心工作是**符号解析**与**重定位**。它是编译链条的最后一步，也是"undefined
reference"、"multiple definition"、运行时找不到共享库等问题的出处。流程概览见 [预处理 编译 汇编
链接](0495_Programing_Compiler_Stages.md)。

## 链接做什么

``` mermaid
flowchart TD
    A["输入 目标文件 a.o b.o 与 库 libfoo.a libbar.so"] --> B["符号解析 每个未定义符号找到唯一定义"]
    B --> C["合并段 .text .data .rodata .bss 按链接脚本布局"]
    C --> D["重定位 确定最终地址 修正指令中的地址引用"]
    D --> E["生成 ELF 可执行文件 或 共享库 .so"]
    B -.->|"找不到定义"| X["undefined reference"]
    B -.->|"多个强定义"| Y["multiple definition"]
```

图中：链接器先做**符号解析**（解决"函数 `foo` 在哪个目标文件里"），再**合并同名段并分配地址**，最后**重定位**——把
`call foo` 里留空的地址填上真实值；符号找不到或重复定义就是链接错误。

| 概念             | 说明                                                                      |
| -------------- | ----------------------------------------------------------------------- |
| **符号**         | 函数名、全局变量名；强符号（已初始化的全局、函数）与弱符号（`__attribute__((weak))`、未初始化全局可能为 common） |
| **段（section）** | `.text` 代码、`.rodata` 只读数据、`.data` 已初始化数据、`.bss` 未初始化数据、`.symtab` 符号表    |
| **重定位**        | 目标文件里的地址是占位符，附带"重定位项"，链接时按最终地址修正                                        |
| **静态库 `.a`**   | 目标文件归档（`ar`）；**只提取被引用的目标文件**放进可执行文件                                     |
| **共享库 `.so`**  | 运行时由动态链接器加载；可执行文件只记录依赖（`DT_NEEDED`）                                     |

## 常用链接器

| 链接器             | 说明                                                                                               |
| --------------- | ------------------------------------------------------------------------------------------------ |
| **GNU ld**（BFD） | 经典默认；功能最全、支持最多平台与链接脚本，速度较慢                                                                       |
| **gold**        | GNU 的较快版本（已逐步停止维护）                                                                               |
| **lld**（LLVM）   | **很快**（比 ld 快数倍），跨平台（ELF/COFF/Mach-O/Wasm），Clang 常用，见 [Clang](0500_Programing_Compiler_Clang.md) |
| **mold**        | **极快**的现代链接器（Rui Ueyama），并行实现，大项目链接时间显著缩短                                                        |
| MSVC `link.exe` | Windows 官方，见 [MSVC](0501_Programing_Compiler_MSVC.md)                                            |

``` bash
gcc -fuse-ld=lld main.o -o app            # 切换到 lld（clang 同理）
gcc -fuse-ld=mold main.o -o app           # 使用 mold
ld --version ; ld.lld --version ; mold --version
```

大型 C++ 项目（浏览器、LLVM）链接耗时占比高，`lld`/`mold` 常把几十秒缩到几秒；CMake 中
`-DCMAKE_EXE_LINKER_FLAGS="-fuse-ld=lld"`，见 [CMake
概览](0053_Build_Cmake.md)。

## 常用选项

``` bash
gcc main.o -o app -L/opt/lib -lfoo              # -L 库目录；-lfoo = libfoo.so 或 libfoo.a
gcc main.o -Wl,-rpath,/opt/lib -lfoo            # -Wl, 把选项传给链接器；rpath 写入运行时库搜索路径
gcc main.o -Wl,--as-needed -lfoo                # 只链接真正用到的库
gcc main.o -Wl,--no-undefined -shared -o libx.so   # 共享库不允许未定义符号（提早发现缺依赖）
gcc main.o -Wl,--gc-sections -ffunction-sections -fdata-sections -o app   # 丢弃未使用的段，减小体积
gcc main.o -Wl,-Map=app.map -o app              # 生成链接映射，查看每个符号的地址与来源
gcc main.o -Wl,--start-group -la -lb -Wl,--end-group    # 解决静态库循环依赖
gcc -static main.o -o app                       # 全静态链接
gcc -shared -fPIC -o libfoo.so foo.c            # 共享库（位置无关代码）
gcc main.o -Wl,-z,relro,-z,now -pie -o app      # 加固：RELRO、立即绑定、PIE
gcc -Wl,--verbose                               # 打印默认链接脚本
```

| 选项                                 | 作用                                   |
| ---------------------------------- | ------------------------------------ |
| `-l` / `-L`                        | 指定库与库搜索目录；**库顺序很重要**（见下）             |
| `-rpath`                           | 把运行时搜索目录写入可执行文件                      |
| `--gc-sections`                    | 配合 `-ffunction-sections`，删除未引用的函数/数据 |
| `--as-needed`                      | 不引入多余依赖，避免 `DT_NEEDED` 膨胀            |
| `-Map`                             | 生成符号布局，分析体积                          |
| `-soname`                          | 共享库的 soname，版本管理                     |
| `--version-script`                 | 控制导出符号（隐藏内部符号，减小体积与加速加载）             |
| `-z noexecstack` / `relro` / `now` | 安全加固                                 |

## 库的顺序与静态库

链接器**从左到右**处理命令行，遇到静态库时**只解析当前未定义的符号**：

``` bash
gcc main.o -lfoo         # 正确：main.o 引用的符号由 libfoo 解决
gcc -lfoo main.o         # 错误：处理 libfoo 时还没有未定义符号，库被"跳过" → undefined reference
gcc main.o -lfoo -lbar   # 若 libfoo 依赖 libbar，bar 必须放在 foo 之后
```

即**被依赖的库放在依赖它的对象之后**；循环依赖用 `--start-group ...
--end-group`。共享库默认（`--as-needed` 时）也受此影响。

## 运行时：动态链接器

可执行文件启动时由**动态链接器**（`/lib64/ld-linux-x86-64.so.2`）加载依赖的 `.so`：

``` mermaid
flowchart LR
    E["可执行文件 记录 NEEDED 与 interpreter"] --> D["动态链接器 ld.so"]
    D --> S["按顺序搜索 RPATH RUNPATH LD_LIBRARY_PATH ld.so.cache 默认目录"]
    S --> L["加载 so 重定位 符号绑定 PLT GOT"]
    L --> M["跳转 main"]
```

图中：运行前由 `ld.so` 找到并映射依赖库，通过 **PLT/GOT**
在首次调用时（延迟绑定）解析函数地址；搜索路径的优先级决定了加载哪个版本的库。

``` bash
ldd app                                   # 列出依赖及其实际路径，见 ldd
readelf -d app | grep -E 'NEEDED|RPATH|RUNPATH'
readelf -l app | grep interpreter         # 动态链接器路径
LD_DEBUG=libs ./app                       # 打印库搜索过程
LD_LIBRARY_PATH=/opt/lib ./app            # 临时指定搜索目录（调试用，不建议用于发布）
sudo ldconfig ; ldconfig -p | grep libfoo # 刷新/查看系统库缓存（/etc/ld.so.conf.d/）
patchelf --set-rpath '$ORIGIN/../lib' app # 修改 rpath：$ORIGIN 表示可执行文件所在目录（便携）
```

库格式、符号版本见
[动态库与静态库](0010_Programing_Library.md)、[ldd](https://junxnone.github.io/linux/#/0124_Tools_ldd)、[库查看工具
nm objdump dumpbin](0011_Programing_Library_Tools.md)。

## 查看符号与排错

``` bash
nm -C app | grep foo                      # 符号表（-C 解码 C++ 名）；T 已定义 U 未定义
nm -D libfoo.so                           # 共享库导出的动态符号
objdump -T libfoo.so                      # 同上
c++filt _ZN3foo3barEv                     # 解码 C++ mangled 名
readelf -s app | grep -w main
ld -verbose | head -50                    # 默认链接脚本
```

| 错误                                                                                                     | 排查                                                                 |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `undefined reference to 'xxx'`                                                                         | 缺库/库顺序/忘记实现/C 与 C++ 链接（`extern "C"`）；`nm` 确认符号是否存在                 |
| `multiple definition of 'xxx'`                                                                         | 头文件定义了变量/非 inline 函数；使用 `extern` 声明、`static`、`inline`              |
| `cannot find -lxxx`                                                                                    | 找不到 `libxxx.so/.a`；`-L`；开发包（`libxxx-dev`）                          |
| `relocation R_X86_64_32 against ... can not be used when making a shared object; recompile with -fPIC` | 静态库未用 `-fPIC` 编译却被链进 `.so`                                         |
| `DSO missing from command line`                                                                        | 依赖的共享库未显式链接，加 `-lxxx`                                              |
| `error while loading shared libraries: libxxx.so: cannot open shared object file`                      | 运行时找不到库：`ldconfig`、`rpath`、`LD_LIBRARY_PATH`                       |
| `version 'GLIBC_2.xx' not found`                                                                       | 构建机 glibc 比运行机新；见 [交叉编译](0497_Programing_Compiler_CrossCompile.md) |

## 进阶

  - **符号可见性**：`-fvisibility=hidden` +
    `__attribute__((visibility("default")))` 只导出公共 API；
  - **LTO**：链接时跨文件优化，见 [优化选项](0499_Programing_Compiler_GCC_Optimize.md)；
  - **版本脚本**：为导出符号标注版本，维持 ABI 兼容；
  - **插桩与劫持**：`LD_PRELOAD` 优先加载自定义库覆盖函数（`malloc` 替换、调试），也是 sanitizer
    的实现方式之一，见 [AddressSanitizer](0538_Programing_Debug_ASan.md)；
  - **嵌入式/内核**：用**链接脚本**精确控制内存布局，见
    [链接脚本](0504_Programing_Compiler_LinkerScript.md)。

## 常见问题

1.  **为什么静态库放前面会失败**：链接器单遍从左到右处理，见上文。
2.  **`-rpath` 与 `LD_LIBRARY_PATH` 区别**：前者写进二进制，后者是运行时环境变量，优先级更高也更脆弱。
3.  **`RPATH` 与 `RUNPATH`**：新工具链默认 `RUNPATH`，优先级低于
    `LD_LIBRARY_PATH`，高于系统缓存。
4.  **`.so` 与 `.a` 同时存在时选谁**：默认优先 `.so`；`-static` 或 `-l:libfoo.a` 指定静态。
5.  **链接太慢**：换 lld/mold；减少符号（`-fvisibility`、`--gc-sections`）；增量构建。

## 相关文章

  - [链接脚本](0504_Programing_Compiler_LinkerScript.md)
  - [预处理 编译 汇编 链接](0495_Programing_Compiler_Stages.md)
  - [动态库与静态库](0010_Programing_Library.md)
  - [库查看工具 nm objdump dumpbin](0011_Programing_Library_Tools.md)
