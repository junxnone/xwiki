-----

| Title     | Build ccache                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:04:51Z`                               |
| Updated @ | `2026-11-30T20:04:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/517) |

-----

# ccache 加速

C/C++ 项目重新编译很慢——切换分支、`make clean`、CI
全新环境、改了公共头文件，都会让几乎相同的源文件被**反复编译**。**ccache**（compiler
cache）是一个**编译器缓存**：用源文件、头文件、编译选项算出哈希，**命中缓存就直接取出上次生成的
`.o`**，跳过真正的编译，把几分钟的全量构建缩短到几十秒。对应的 Rust/分布式方案是
`sccache`。

## 原理

``` mermaid
flowchart LR
    A["编译命令 gcc -c a.c"] --> W["ccache 包装器"]
    W --> H["预处理源码 计算哈希 源文本 头文件内容 编译器版本 选项"]
    H --> Q{"缓存命中?"}
    Q -->|"是"| R["直接取出缓存的 .o 与诊断输出 约毫秒级"]
    Q -->|"否"| C["调用真正的编译器 保存结果到缓存"]
    R --> O["a.o"]
    C --> O
```

图中：ccache
像一个**代理**——先对输入做哈希，命中直接返回缓存的目标文件；未命中才调用真实编译器并把结果存起来。命中的前提是**所有输入完全一致**（含预处理后的内容与编译选项），所以结果与真实编译**等价**。

## 安装与使用

``` bash
sudo apt install ccache                        # brew install ccache；winget install ccache；conda
ccache --version
```

三种启用方式：

``` bash
# 1. 前缀命令
ccache gcc -c a.c -o a.o

# 2. 软链接/符号链接（透明替换编译器；apt 安装后 /usr/lib/ccache 已提供）
export PATH=/usr/lib/ccache:$PATH              # 之后 gcc/g++/clang 都走 ccache
which gcc                                      # /usr/lib/ccache/gcc

# 3. 构建系统的编译器启动器（推荐）
cmake -S . -B build -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache   # 见 CMake 概览
make CC="ccache gcc" CXX="ccache g++"           # Make，见 Makefile 规则
meson setup build -Dc_launcher=ccache           # Meson；或环境变量 CC="ccache gcc"，见 Meson
```

CMake 在 [CMakePresets](0512_Build_Cmake_Presets.md) 中可固定这些变量；与
[Ninja](0508_Build_Ninja.md) 配合同样有效。

## 查看统计与配置

``` bash
ccache -s                       # 统计：命中率、缓存大小
ccache -sv                      # 详细统计
ccache -z                       # 清零统计（测试前做）
ccache -p                       # 打印所有配置
ccache -M 20G                   # 设置缓存上限（默认 5G）
ccache -C                       # 清空缓存
ccache --show-stats --verbose
```

``` text
Cacheable calls:   1204 / 1230 (97.88%)
  Hits:            1150 / 1204 (95.52%)
    Direct:        1100 / 1150 (95.65%)
    Preprocessed:    50 / 1150 ( 4.35%)
  Misses:            54 / 1204 ( 4.48%)
Cache size (GB):     3.2 / 20.0 (16.00%)
```

**命中率**是核心指标：首次构建几乎全是 miss；第二次相同构建应接近 100%。

| 模式                | 说明                                   |
| ----------------- | ------------------------------------ |
| **direct 模式**（默认） | 先对源文件与其用到的头文件做哈希（用依赖文件列表），不跑预处理，速度更快 |
| preprocessed 模式   | direct 未命中时，预处理后哈希（更鲁棒）              |
| depend 模式         | 使用编译器生成的依赖文件，兼容更多情况                  |

配置文件 `~/.config/ccache/ccache.conf`：

``` ini
max_size = 20G
compression = true              # 压缩缓存
compression_level = 3
sloppiness = time_macros,include_file_mtime,include_file_ctime,pch_defines   # 放宽（谨慎）
hash_dir = false                # 目录不参与哈希 → 不同路径的同一项目也能共享缓存
base_dir = /home/user/projects  # 把绝对路径改为相对，提高命中
```

## 提高命中率

| 问题                          | 方案                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------ |
| 路径不同（CI 工作目录每次变化）导致 miss    | `base_dir` + `hash_dir=false`；使用 `-fdebug-prefix-map` 去掉调试路径                                           |
| 使用了 `__DATE__`/`__TIME__` 宏 | 每次不同无法缓存，避免这些宏；或 `sloppiness=time_macros`                                                              |
| 预编译头 PCH                    | `sloppiness=pch_defines,time_macros`，或不用 PCH                                                           |
| 编译选项变化                      | 选项参与哈希；保持开发/CI 一致                                                                                      |
| 并行与锁                        | ccache 线程安全，`make -j` 没问题                                                                              |
| 缓存目录太小                      | 增大 `max_size`                                                                                          |
| 链接不缓存                       | ccache 只缓存**编译**（`.c → .o`），链接仍每次执行；用 [链接器 ld lld](0503_Programing_Compiler_Linker.md) 的 lld/mold 加速链接 |

## 与 CI 配合（共享缓存）

``` yaml
# GitHub Actions
- uses: hendrikmuhs/ccache-action@v1.2
  with: { key: "${{ runner.os }}-${{ matrix.compiler }}", max-size: 1G }
- run: cmake -S . -B build -DCMAKE_CXX_COMPILER_LAUNCHER=ccache && cmake --build build -j
- run: ccache -s
```

缓存保存/恢复机制见 [缓存依赖](0485_Tools_Github_actions_Cache.md)，矩阵构建要把编译器放进 key，见
[矩阵构建](0484_Tools_Github_actions_Matrix.md)。

**远程缓存**：团队共享——ccache 4.4+ 支持**远程存储**（HTTP/Redis/文件服务器，`remote_storage =
http://cache.local:8080`）；更成熟的分布式方案有 **sccache**（支持 S3/GCS/Redis，也支持
Rust/NVCC/MSVC）、**distcc/icecc**（分布式编译）、Bazel 远程缓存（见
[Bazel](0515_Build_Bazel.md)）。

## 与其他加速手段

| 手段                       | 作用                                                         |
| ------------------------ | ---------------------------------------------------------- |
| **ccache/sccache**       | 复用相同编译结果（分支切换、clean 后、CI）                                  |
| 增量构建（Make/Ninja）         | 只重编译改动的文件                                                  |
| 并行（`-j`）                 | 同时编译多个文件                                                   |
| 预编译头/Unity build/modules | 减少重复解析头文件                                                  |
| 前置声明、拆分头文件               | 降低依赖                                                       |
| LTO/优化级别                 | 开发时用低优化，见 [优化选项](0499_Programing_Compiler_GCC_Optimize.md) |
| lld/mold                 | 加速链接                                                       |
| 分布式编译                    | distcc、icecc、Bazel RBE                                     |

`clang -ftime-trace` 与 `ninja -d stats` 可分析瓶颈，见
[Clang](0500_Programing_Compiler_Clang.md)。

## 注意事项与限制

1.  ccache 的缓存是**可信的**前提：编译器与系统头文件未变；升级编译器后命中会失效（编译器版本在哈希里）。
2.  不要把调试用的 `-g` 路径差异忽略后又需要精确源码路径调试（`-fdebug-prefix-map` 会影响调试器找源码），见
    [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)。
3.  安全：共享缓存要信任所有写入者（缓存被污染等同于被植入代码）。
4.  多用户共享可设 `umask`/`cache_dir` 权限。
5.  对 **MSVC**，使用 `sccache` 或 ccache（支持 `/Z7`，不支持 `/Zi` 共享 PDB，改用
    `/Z7`），见 [MSVC](0501_Programing_Compiler_MSVC.md)。

## 常见问题

1.  **命中率很低**：先 `ccache -z` 再重复构建一次；`CCACHE_DEBUG=1` 查看未命中原因（`ccache -s
    -v`、`.ccache-log`）。
2.  **改了无关的注释也重编译？** ccache 对预处理后内容哈希，注释不影响，故不会 miss。
3.  **`ccache: error: ... Failed to create temporary file`**：缓存目录权限/磁盘满。
4.  **怀疑缓存导致错误结果**：`CCACHE_DISABLE=1` 或 `ccache -C` 对照；极少见。
5.  **链接/Cmake 检测也用 ccache 吗**：只包装编译命令；CMake 的编译器检测不受影响。

## 相关文章

  - [缓存依赖](0485_Tools_Github_actions_Cache.md)
  - [Ninja](0508_Build_Ninja.md)
  - [CMake 概览](0053_Build_Cmake.md)
  - [优化选项 -O2 -march](0499_Programing_Compiler_GCC_Optimize.md)
