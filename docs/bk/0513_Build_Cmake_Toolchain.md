-----

| Title     | Build Cmake Toolchain                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:58:24Z`                               |
| Updated @ | `2026-11-30T19:58:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/513) |

-----

# 工具链文件

\*\*工具链文件（toolchain file）\*\*是一个小的 CMake 脚本，用来告诉
CMake：**用哪个编译器、为哪个目标平台构建、到哪里找目标系统的库**。它是
CMake **交叉编译**的标准做法，也用于固定编译器、集成 vcpkg/Conan、配置
Emscripten（WebAssembly）、Android NDK。通过
`-DCMAKE_TOOLCHAIN_FILE=...` 或
[CMakePresets](0512_Build_Cmake_Presets.md) 指定。交叉编译概念见
[交叉编译](0497_Programing_Compiler_CrossCompile.md)。

## 工作原理

``` mermaid
flowchart LR
    T["工具链文件 toolchain cmake 声明 系统 编译器 sysroot"] -->|"CMake 在 project 之前最先读取"| C["CMake 配置"]
    C --> D["检测编译器 若 CMAKE_SYSTEM_NAME 被设置 则进入交叉编译模式"]
    D --> E["find_package 与 find_library 受 FIND_ROOT_PATH 约束 只在 sysroot 查找"]
    E --> G["生成构建系统 使用交叉编译器"]
```

图中：工具链文件在配置**最早阶段**被读取（所以必须通过命令行/预设传入，不能写在 `CMakeLists.txt` 的
`project()` 之后）。一旦设置了 `CMAKE_SYSTEM_NAME`，CMake
就认为是**交叉编译**，不会再假设"能在本机运行测试程序"，并限制查找路径。

## 最小示例：ARM64 Linux

``` cmake
# cmake/aarch64-linux.cmake
set(CMAKE_SYSTEM_NAME      Linux)                  # 目标系统：Linux / Windows / Android / Generic（裸机）
set(CMAKE_SYSTEM_PROCESSOR aarch64)                # 目标架构

set(TOOLCHAIN_PREFIX aarch64-linux-gnu)
set(CMAKE_C_COMPILER   ${TOOLCHAIN_PREFIX}-gcc)
set(CMAKE_CXX_COMPILER ${TOOLCHAIN_PREFIX}-g++)
set(CMAKE_AR           ${TOOLCHAIN_PREFIX}-ar)
set(CMAKE_STRIP        ${TOOLCHAIN_PREFIX}-strip)

set(CMAKE_SYSROOT /opt/sysroot-aarch64)            # 目标系统的头文件与库（可选，建议）
set(CMAKE_FIND_ROOT_PATH ${CMAKE_SYSROOT})

# find_* 的行为：程序在宿主机找；库/头文件/包只在 sysroot 找
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)

set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)  # 检测编译器时只编译不链接运行（裸机常用）
```

``` bash
cmake -S . -B build-arm64 -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/aarch64-linux.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build-arm64
file build-arm64/app            # ELF 64-bit LSB executable, ARM aarch64
```

| 变量                                        | 含义                                                                              |
| ----------------------------------------- | ------------------------------------------------------------------------------- |
| `CMAKE_SYSTEM_NAME`                       | **目标**操作系统，设置它即启用交叉编译                                                           |
| `CMAKE_SYSTEM_PROCESSOR`                  | 目标 CPU 架构                                                                       |
| `CMAKE_C_COMPILER` / `CMAKE_CXX_COMPILER` | 交叉编译器（绝对路径或在 PATH 中）                                                            |
| `CMAKE_SYSROOT`                           | 目标系统根目录，自动传 `--sysroot`                                                         |
| `CMAKE_FIND_ROOT_PATH` 与 `_MODE_*`        | 控制 `find_*` 在哪里查找（宿主 vs 目标）                                                     |
| `CMAKE_<LANG>_FLAGS_INIT`                 | 初始编译选项（如 `-mcpu=cortex-a72`），见 [优化选项](0499_Programing_Compiler_GCC_Optimize.md) |
| `CMAKE_CROSSCOMPILING_EMULATOR`           | 运行目标可执行文件的模拟器（如 `qemu-aarch64`），使 `ctest`/`add_test` 能运行                        |
| `CMAKE_TRY_COMPILE_TARGET_TYPE`           | 编译器检测时的目标类型                                                                     |

## 常用场景

### Clang 多目标

``` cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR riscv64)
set(CMAKE_C_COMPILER   clang)
set(CMAKE_CXX_COMPILER clang++)
set(CMAKE_C_COMPILER_TARGET   riscv64-linux-gnu)         # clang --target
set(CMAKE_CXX_COMPILER_TARGET riscv64-linux-gnu)
set(CMAKE_SYSROOT /opt/sysroot-riscv64)
set(CMAKE_EXE_LINKER_FLAGS_INIT "-fuse-ld=lld")
```

见 [Clang](0500_Programing_Compiler_Clang.md)。

### Windows（MinGW 在 Linux 上交叉编译）

``` cmake
set(CMAKE_SYSTEM_NAME Windows)
set(CMAKE_C_COMPILER   x86_64-w64-mingw32-gcc)
set(CMAKE_CXX_COMPILER x86_64-w64-mingw32-g++)
set(CMAKE_RC_COMPILER  x86_64-w64-mingw32-windres)       # 资源编译器
set(CMAKE_FIND_ROOT_PATH /usr/x86_64-w64-mingw32)
set(CMAKE_CROSSCOMPILING_EMULATOR wine64)                # 用 Wine 运行测试
```

见
[MinGW](0502_Programing_Compiler_MinGW.md)、[MSVC](0501_Programing_Compiler_MSVC.md)。

### 裸机/嵌入式（无操作系统）

``` cmake
set(CMAKE_SYSTEM_NAME Generic)                  # 没有操作系统
set(CMAKE_SYSTEM_PROCESSOR arm)
set(CMAKE_C_COMPILER arm-none-eabi-gcc)
set(CMAKE_CXX_COMPILER arm-none-eabi-g++)
set(CMAKE_ASM_COMPILER arm-none-eabi-gcc)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)       # 无法链接可执行，只测试编译
set(CMAKE_C_FLAGS_INIT "-mcpu=cortex-m4 -mthumb -mfloat-abi=hard -mfpu=fpv4-sp-d16 -ffunction-sections -fdata-sections")
set(CMAKE_EXE_LINKER_FLAGS_INIT "-T${CMAKE_SOURCE_DIR}/link.ld -Wl,--gc-sections --specs=nosys.specs")
```

链接脚本见 [链接脚本](0504_Programing_Compiler_LinkerScript.md)。

### Android NDK / Emscripten / vcpkg

| 工具链                         | 指定方式                                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Android NDK**             | `-DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-24` |
| **Emscripten**（WebAssembly） | `-DCMAKE_TOOLCHAIN_FILE=$EMSDK/upstream/emscripten/cmake/Modules/Platform/Emscripten.cmake` 或 `emcmake cmake ...`               |
| **vcpkg**                   | `-DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake`，自动设置前缀路径，见 [vcpkg](0518_Programing_Package_vcpkg.md)      |
| **Conan**                   | 生成 `conan_toolchain.cmake`，见 [Conan](0519_Programing_Package_Conan.md)                                                          |
| **Yocto / Buildroot SDK**   | SDK 自带 `OEToolchainConfig.cmake` / `toolchainfile.cmake`                                                                        |

## 工具链文件与项目代码的配合

``` cmake
# CMakeLists.txt 中判断是否交叉编译
if (CMAKE_CROSSCOMPILING)
    message(STATUS "Cross compiling for ${CMAKE_SYSTEM_PROCESSOR}")
endif()

# 构建过程中需要运行的工具（如代码生成器）必须是宿主架构
add_executable(gen tools/gen.cpp)              # 它会被编译为目标架构！无法在宿主运行
# 解决：使用 CMAKE_CROSSCOMPILING_EMULATOR，或单独用宿主编译器构建工具（ExternalProject / 预构建 / find_program）
find_program(GEN_EXE gen REQUIRED)             # 从宿主机取预先构建好的
```

要在构建中运行**宿主工具**：把它独立成一个宿主构建（`ExternalProject_Add`
使用宿主编译器），再在目标构建中引用其产物，类似
Protobuf 的 `protoc` 做法。条件见 [if](0288_Build_Cmake_if.md)、变量见
[变量](0056_Build_Cmake_VAR.md)。

## 排错

``` bash
cmake ... --debug-find                         # 看 find_package 是否在 sysroot 查找，见 find_package
cmake ... -DCMAKE_VERBOSE_MAKEFILE=ON          # 看完整编译命令
cmake --build build -v                         # Ninja：显示命令，见 Ninja
file build/app ; aarch64-linux-gnu-readelf -h build/app | grep Machine
```

| 现象                                                            | 原因                                                                                                                      |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `The C compiler is not able to compile a simple test program` | 缺 sysroot/标准库，或需要 `CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY`（裸机）                                                    |
| 找到宿主机的库                                                       | 没设置 `FIND_ROOT_PATH_MODE_*` 或 sysroot；检查 `pkg-config`（`PKG_CONFIG_SYSROOT_DIR`），见 [pkg-config](0064_Build_pkgconfig.md) |
| 工具链文件改了不生效                                                    | `CMakeCache.txt` 缓存了编译器；删除构建目录重来（工具链文件只在首次配置读取）                                                                         |
| 链接 glibc 版本过高                                                 | sysroot/工具链与目标系统不匹配，见 [交叉编译](0497_Programing_Compiler_CrossCompile.md)                                                  |
| 运行 `ctest` 失败                                                 | 设置 `CMAKE_CROSSCOMPILING_EMULATOR`（QEMU/Wine）或在板上运行，见 [CTest](0547_Programing_test_CTest.md)                            |

## 常见问题

1.  **工具链文件放哪**：项目的 `cmake/` 目录，并在
    [CMakePresets](0512_Build_Cmake_Presets.md) 引用。
2.  **中途切换工具链**：必须使用**新的构建目录**，不要在同一目录换工具链。
3.  **能在工具链文件里设置编译选项吗**：可以使用 `*_INIT` 变量，项目级选项仍用
    `target_compile_options`，见 [target 与现代
    CMake](0509_Build_Cmake_Target.md)。
4.  **想用 ccache**：`set(CMAKE_C_COMPILER_LAUNCHER ccache)`，见 [ccache
    加速](0517_Build_ccache.md)。
5.  **ASan 等 sanitizer 在交叉环境**：需要目标平台运行库，见
    [AddressSanitizer](0538_Programing_Debug_ASan.md)。

## 相关文章

  - [交叉编译](0497_Programing_Compiler_CrossCompile.md)
  - [CMakePresets](0512_Build_Cmake_Presets.md)
  - [find\_package 与 Config 文件](0510_Build_Cmake_FindPackage.md)
  - [CMake Platforms](0058_Build_Cmake_Platforms.md)
