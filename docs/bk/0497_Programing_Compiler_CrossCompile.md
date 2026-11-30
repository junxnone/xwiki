-----

| Title     | Programing Compiler CrossCompile                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:50:42Z`                               |
| Updated @ | `2026-11-30T19:50:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/497) |

-----

# 交叉编译

\*\*交叉编译（cross compilation）**是在一种平台（**主机 host**，如 x86-64 Linux
电脑）上，生成**另一种平台（目标 target，如 ARM64
开发板、RISC-V、Windows）\*\*可运行的程序。目标设备性能弱（嵌入式）、没有编译环境，或需要一次构建多平台发布时，交叉编译是唯一或更高效的选择。编译器架构见
[前端 优化器 后端](0496_Programing_Compiler_Architecture.md)。

## 三个平台概念

``` mermaid
flowchart LR
    B["build 构建平台 运行构建过程的机器"] -->|"使用"| T["交叉编译器 运行在 host"]
    T -->|"产出"| X["target 目标平台 程序最终运行的机器"]
    H["host 宿主平台 编译出的程序运行于何处"]
```

图中：GNU
术语中的三元组：**build**（在哪里编译）、**host**（编译产物运行在哪里）、**target**（仅当构建的是编译器本身时才有意义：该编译器生成代码的目标）。日常交叉编译一个应用时，build
= 开发机，host = 目标板。CMake 的术语简化为 `CMAKE_HOST_*`（构建机）与 `CMAKE_SYSTEM_*`（目标）。

| 术语       | 含义                    | 例子                               |
| -------- | --------------------- | -------------------------------- |
| 原生编译     | build = host          | 在 x86-64 上编译 x86-64 程序           |
| **交叉编译** | build ≠ host          | x86-64 上编译 aarch64 程序            |
| 加拿大交叉    | build、host、target 都不同 | 构建一个运行在 Windows 上、为 ARM 生成代码的编译器 |

## 目标三元组（triple）

用 `<arch>-<vendor>-<os>-<abi>` 描述目标，如：

| 三元组                         | 含义                                                          |
| --------------------------- | ----------------------------------------------------------- |
| `x86_64-linux-gnu`          | x86-64 Linux，glibc                                          |
| `aarch64-linux-gnu`         | ARM64 Linux，glibc                                           |
| `arm-linux-gnueabihf`       | 32 位 ARM Linux，硬浮点 ABI（树莓派旧版）                               |
| `riscv64-linux-gnu`         | RISC-V 64 位                                                 |
| `x86_64-w64-mingw32`        | 为 Windows 生成程序，见 [MinGW](0502_Programing_Compiler_MinGW.md) |
| `aarch64-linux-musl`        | 使用 musl libc（静态链接友好）                                        |
| `wasm32-unknown-emscripten` | WebAssembly                                                 |

``` bash
gcc -dumpmachine                           # 本机三元组 x86_64-linux-gnu
clang --print-targets                      # clang 支持的目标
clang --print-effective-triple
```

## 工具链组成

交叉编译不仅需要编译器，还需要**目标平台的头文件与库（sysroot）**：

| 组件          | 说明                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------- |
| 交叉编译器       | `aarch64-linux-gnu-gcc`、`g++`，或 `clang --target=...`                                        |
| binutils    | `aarch64-linux-gnu-ld/as/objdump/strip/nm`，见 [库查看工具](0011_Programing_Library_Tools.md)      |
| **sysroot** | 目标系统的 `/usr/include`、`/lib`（libc、libstdc++、依赖库的目标架构版本）                                      |
| 调试器         | `gdb-multiarch`，配合 `gdbserver` 远程调试，见 [gdbserver 远程调试](0533_Programing_Debug_GDB_Server.md) |
| 模拟器         | QEMU user-mode（`qemu-aarch64`）可在宿主机上直接运行目标二进制，便于测试                                          |

``` bash
# Debian/Ubuntu 安装
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu qemu-user qemu-user-static
aarch64-linux-gnu-gcc hello.c -o hello_arm64
file hello_arm64                          # ELF 64-bit LSB executable, ARM aarch64
aarch64-linux-gnu-readelf -h hello_arm64 | grep Machine
qemu-aarch64 -L /usr/aarch64-linux-gnu ./hello_arm64      # 在 x86 上用 QEMU 运行
```

获取工具链的其他方式：发行版包、**ARM GNU Toolchain**、Linaro、**Bootlin**
预编译工具链、[Buildroot](https://junxnone.github.io/linux/#/0471_Linux_Embedded_Buildroot)/Yocto
自动构建、**crosstool-NG** 自定义构建、**zig cc**（自带多目标 libc，简化交叉编译）。

## Clang 的交叉编译

Clang 是**天然的多目标编译器**：一个二进制可生成多种架构，只需 `--target` 与 sysroot：

``` bash
clang --target=aarch64-linux-gnu --sysroot=/opt/sysroot-aarch64 -fuse-ld=lld hello.c -o hello_arm64
# 使用 LLVM 的 lld 链接器（多目标，见 链接器）；需 sysroot 提供 libc 与 crt 文件
```

见
[Clang](0500_Programing_Compiler_Clang.md)、[LLVM](0227_Programing_Compiler_LLVM.md)。

## 构建系统中的交叉编译

### CMake：工具链文件

``` cmake
# aarch64-toolchain.cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)
set(CMAKE_C_COMPILER   aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)
set(CMAKE_SYSROOT /opt/sysroot-aarch64)                          # 目标系统文件
set(CMAKE_FIND_ROOT_PATH ${CMAKE_SYSROOT})
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)                     # 构建工具（cmake/protoc）在宿主机找
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)                      # 库与头文件只在 sysroot 找
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```

``` bash
cmake -S . -B build-arm64 -DCMAKE_TOOLCHAIN_FILE=aarch64-toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build-arm64
```

详见
[工具链文件](0513_Build_Cmake_Toolchain.md)、[CMakePresets](0512_Build_Cmake_Presets.md)、[CMake
Platforms](0058_Build_Cmake_Platforms.md)。

### Autotools / Make / Meson

``` bash
./configure --host=aarch64-linux-gnu --prefix=/usr CC=aarch64-linux-gnu-gcc      # autotools：--host 指目标
make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64                                  # Linux 内核风格，见 Makefile 规则
meson setup build --cross-file arm64.ini                                          # Meson：cross file，见 Meson
```

### Rust / Go / Python

``` bash
rustup target add aarch64-unknown-linux-gnu && cargo build --target aarch64-unknown-linux-gnu    # 需配置 linker
GOOS=linux GOARCH=arm64 go build                                                                  # Go 原生支持，最简单
pip download --platform manylinux2014_aarch64 --only-binary=:all: numpy                           # 下载目标平台的 wheel，见 pip
```

## 依赖库的处理

最大的难点是**第三方依赖**要有**目标架构**的版本：

| 方案                    | 说明                                                                                                                     |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 发行版多架构支持              | `dpkg --add-architecture arm64` 后安装 `libfoo-dev:arm64`（Debian multiarch），见 [系统包管理 apt](0520_Programing_Package_apt.md) |
| **vcpkg / Conan**     | 为目标三元组构建依赖，见 [vcpkg](0518_Programing_Package_vcpkg.md)、[Conan](0519_Programing_Package_Conan.md)                       |
| **Yocto / Buildroot** | 生成与目标系统匹配的 sysroot 与 SDK                                                                                               |
| 从设备同步 sysroot         | `rsync -a pi@board:/{lib,usr} sysroot/`（注意符号链接路径）                                                                      |
| 静态链接                  | `-static` 减少目标上的依赖问题（glibc 静态有限制，musl 更合适）                                                                             |
| 容器                    | `docker buildx` + QEMU 做多架构镜像构建，见 [Docker](https://junxnone.github.io/linux/#/0295_Linux_Container_Docker)             |

## 常见问题

1.  **在目标板上提示 `Exec format error` 或 `No such file or
    directory`**：架构不匹配，或动态链接器路径（`/lib/ld-linux-aarch64.so.1`）缺失；`file`、`readelf
    -l` 检查解释器。
2.  **`GLIBC_2.xx not found`**：交叉编译时的 glibc 比目标板新；用与目标一致的
    sysroot，或静态/musl，或在旧系统容器里构建。
3.  **链接到了宿主机的库**：`-L`/`pkg-config` 指向宿主路径；设置
    `PKG_CONFIG_SYSROOT_DIR`、`PKG_CONFIG_LIBDIR`，见
    [pkg-config](0064_Build_pkgconfig.md)。
4.  **构建过程中要运行目标程序（代码生成器）**：把生成器单独用宿主机编译，或用 QEMU 运行。
5.  **浮点 ABI 不一致**：`gnueabihf` 与 `gnueabi` 不兼容。
6.  **调试目标程序**：目标上 `gdbserver :1234 ./app`，宿主 `gdb-multiarch` 连接，见
    [gdbserver 远程调试](0533_Programing_Debug_GDB_Server.md)。

## 相关文章

  - [前端 优化器 后端](0496_Programing_Compiler_Architecture.md)
  - [工具链文件](0513_Build_Cmake_Toolchain.md)
  - [MinGW](0502_Programing_Compiler_MinGW.md)
  - [Clang](0500_Programing_Compiler_Clang.md)
