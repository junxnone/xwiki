-----

| Title     | Build Ninja                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:57:58Z`                               |
| Updated @ | `2026-11-30T19:57:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/508) |

-----

# Ninja

**Ninja** 是 Google 的 Chrome 团队为**极致构建速度**设计的**小型构建系统**。它的哲学与
[Make](0063_Build_Make.md)
相反：**不追求人类手写**，而是作为**构建系统生成器（CMake、Meson、GN）的后端**，用极简的语法描述"文件如何生成"，把依赖分析、增量判断、并行调度做到最快。大型项目（Chromium、LLVM、Android）换用
Ninja 后，增量构建的**启动开销**从几十秒降到不到一秒。

## 设计思想

``` mermaid
flowchart LR
    A["CMakeLists.txt 或 meson.build 或 GN 人类编写的高层描述"] -->|"生成器"| B["build.ninja 机器生成的低层规则 极简"]
    B --> C["ninja 并行执行 只重建过期目标"]
    C --> D["产物 目标文件 可执行 库"]
```

图中：高层构建描述由 **CMake/Meson/GN** 等工具展开成 `build.ninja`；Ninja
只负责**快速执行**——它把"智能"留给生成器，自身只做依赖图遍历与调度，所以启动和增量判断都极快。

| 对比     | Make                  | Ninja                                                      |
| ------ | --------------------- | ---------------------------------------------------------- |
| 编写方式   | 人手写                   | **机器生成**（可手写但不推荐）                                          |
| 语言能力   | 变量、函数、条件、通配           | 几乎没有（规则 + build 语句 + 变量）                                   |
| 启动与空构建 | 慢（解析大量规则与内置规则）        | **极快**（`build.ninja` 二进制式解析，缓存 `.ninja_log`/`.ninja_deps`） |
| 并行     | `-j` 需指定              | **默认按 CPU 核数并行**                                           |
| 依赖追踪   | `-MMD` + `.d` 文件需手动处理 | 内置 `deps = gcc` 支持，依赖存入 `.ninja_deps`                      |
| 输出     | 刷屏                    | 单行进度 `[12/340] Building ...`                               |
| 命令变化检测 | 默认不检测（命令改了不重建）        | **记录命令哈希**，编译选项变化会重建                                       |

## 基本使用（配合 CMake）

``` bash
sudo apt install ninja-build                  # Windows: winget install Ninja-build.Ninja；pip install ninja
ninja --version

cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release       # 生成 build/build.ninja，见 CMake 概览
cmake --build build                           # 等价于 ninja -C build
ninja -C build                                # 构建全部
ninja -C build app                            # 只构建目标 app
ninja -C build -j4                            # 指定并行度（默认 = 核数 + 2）
ninja -C build -k0                            # 遇错继续（keep going），收集所有错误
ninja -C build -n                             # dry run
ninja -C build -v                             # 打印完整命令
ninja -C build clean
ninja -C build -t targets all | head          # 工具模式：列出目标
ninja -C build -t commands app | head         # 展示构建 app 的所有命令
ninja -C build -t compdb > compile_commands.json     # 生成编译数据库，见 clangd 与 LSP
ninja -C build -t graph app | dot -Tpng > graph.png  # 依赖图（Graphviz）
ninja -C build -d explain                     # 解释为何某目标被重建
ninja -C build -t missingdeps                 # 检查缺失的依赖声明
```

`-t compdb` 生成的 `compile_commands.json` 可直接用于 [clangd 与
LSP](0494_Tools_clangd.md)。

## build.ninja 语法一瞥

``` ninja
# build.ninja（手写示例，仅用于理解）
cflags = -O2 -Wall
rule cc
  command = gcc $cflags -MMD -MF $out.d -c $in -o $out
  depfile = $out.d              # 编译器产生的头文件依赖，Ninja 读取后存入内部数据库
  deps = gcc
  description = CC $out
rule link
  command = gcc $in -o $out
  description = LINK $out

build main.o: cc main.c
build util.o: cc util.c
build app: link main.o util.o
default app
```

| 元素                                           | 说明                                             |
| -------------------------------------------- | ---------------------------------------------- |
| `rule`                                       | 定义命令模板，使用 `$in`（输入）、`$out`（输出）                 |
| `build 输出: 规则 输入 \| 隐式依赖 \|\| order-only 依赖` | 声明一个构建边                                        |
| 变量                                           | `name = value`，可在 rule/build 级覆盖               |
| `pool`                                       | 限制某类任务的并行度（如链接占内存大，`pool link_pool depth = 2`） |
| `default`                                    | 默认目标                                           |
| `include`/`subninja`                         | 引入其他文件                                         |

语法刻意简单：**没有通配符、没有条件、没有函数**——这些由生成器负责。对应 Make 概念见 [Makefile
规则](0505_Build_Make_Rules.md)、[模式规则](0507_Build_Make_Pattern.md)。

## 为什么快

1.  **极小的内存表示**：`build.ninja` 解析后构建紧凑图。
2.  **增量判断高效**：依赖信息存入二进制 `.ninja_deps`，不用反复解析 `.d` 文件；`.ninja_log`
    记录上次构建的命令哈希与时间。
3.  **并行调度**：充分利用多核，且按目标依赖关键路径安排任务。
4.  **控制台刷新**：单行滚动输出，减少终端 I/O 开销。

典型：Chromium 数万个目标，修改一个文件后"计算该重编什么"只需零点几秒。

## 与 CMake / Meson / GN 配合

``` bash
cmake -G Ninja ...                    # 单配置生成器；多配置用 "Ninja Multi-Config"
cmake -G "Ninja Multi-Config" -S . -B build && cmake --build build --config Release
meson setup build && ninja -C build   # Meson 默认后端就是 Ninja，见 Meson
gn gen out/Default && ninja -C out/Default chrome     # Chromium 的 GN
```

在 Windows 上，Ninja + MSVC 需先设置 vcvars 环境（或在 "Developer PowerShell" 中），比
Visual Studio 生成器更快，见 [MSVC](0501_Programing_Compiler_MSVC.md)、[CMake on
Windows](0061_Build_Cmake_Windows.md)、[Generators](0156_Build_Cmake_Generators.md)。结合
[ccache 加速](0517_Build_ccache.md) 可进一步缩短全量编译。

## 调优

| 目的                    | 方法                                                                             |
| --------------------- | ------------------------------------------------------------------------------ |
| 限制链接并行（内存吃紧）          | CMake：`set_property(GLOBAL PROPERTY JOB_POOLS link=2)` + `CMAKE_JOB_POOL_LINK` |
| 按负载动态限制               | `ninja -l 8`（系统负载超过 8 就不启动新任务）                                                 |
| 分析耗时                  | `ninjatracing`（把 `.ninja_log` 转为 Chrome trace）、`ninja -d stats`                |
| 编译器耗时分析               | Clang `-ftime-trace`，见 [Clang](0500_Programing_Compiler_Clang.md)              |
| 分布式构建                 | `distcc`、`icecc`、`sccache`、Bazel/RBE（见 [Bazel](0515_Build_Bazel.md)）           |
| 一直 "up to date" 或重复重建 | `-d explain` 查原因；检查时钟/时间戳                                                      |

## 常见问题

1.  **`ninja: error: loading 'build.ninja': No such file`**：先用
    CMake/Meson 生成；或 `-C` 指向构建目录。
2.  **Windows 报 `cl not found`**：未在 vcvars 环境，见
    [MSVC](0501_Programing_Compiler_MSVC.md)。
3.  **改了编译选项没重新编译**：Ninja 会检测命令变化并重建——若看到全量重建属正常；Make 则不会。
4.  **要自己手写 Ninja 吗**：一般不；除非为小项目或学习，推荐 CMake/Meson。
5.  **输出太简略看不到命令**：`ninja -v`，或 CMake 设置 `CMAKE_VERBOSE_MAKEFILE`。
6.  **子项目嵌套**：用 `subninja`，或让 CMake 的 `add_subdirectory` 处理。

## 相关文章

  - [Makefile 规则 目标 依赖](0505_Build_Make_Rules.md)
  - [CMake 概览](0053_Build_Cmake.md)
  - [Meson](0514_Build_Meson.md)
  - [ccache 加速](0517_Build_ccache.md)
