-----

| Title     | Build Cmake Presets                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:58:19Z`                               |
| Updated @ | `2026-11-30T19:58:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/512) |

-----

# CMakePresets

CMake 命令行选项很多：生成器、构建类型、工具链文件、缓存变量……团队成员各自敲一串，容易不一致，IDE 与 CI
也要各配一遍。**`CMakePresets.json`**（CMake 3.19+）把这些配置**写进仓库里的
JSON 文件**，用一个名字引用：`cmake --preset release`。IDE（VS Code、CLion、Visual
Studio）与 CI 都能直接读取，实现\*\*"一处定义，处处一致"\*\*。基础见 [CMake
概览](0053_Build_Cmake.md)、[命令行](0151_Build_Cmake_CMD.md)。

## 文件结构

``` mermaid
flowchart TD
    F["CMakePresets.json 提交到仓库"] --> C["configurePresets 配置 生成器 构建目录 缓存变量 工具链"]
    F --> B["buildPresets 构建 目标 并行度 配置"]
    F --> T["testPresets 测试 过滤 超时"]
    F --> P["packagePresets 打包"]
    F --> W["workflowPresets 一键 配置 构建 测试 打包"]
    U["CMakeUserPresets.json 个人 不提交"] -.->|"继承 inherits"| F
```

图中：一个预设文件可包含多种预设，彼此**引用**（构建预设引用配置预设）；**`CMakeUserPresets.json`**
给个人本地覆盖（路径、编译器），加入 `.gitignore`，见
[.gitignore](0458_Tools_Git_ignore.md)；`inherits` 实现继承以复用公共设置。

## 一个实用示例

``` json
{
  "version": 6,
  "cmakeMinimumRequired": { "major": 3, "minor": 25, "patch": 0 },
  "configurePresets": [
    {
      "name": "base",
      "hidden": true,
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/${presetName}",
      "cacheVariables": {
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON",
        "CMAKE_CXX_STANDARD": "20"
      }
    },
    {
      "name": "debug",
      "inherits": "base",
      "displayName": "Debug",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Debug" }
    },
    {
      "name": "release",
      "inherits": "base",
      "displayName": "Release",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Release" }
    },
    {
      "name": "asan",
      "inherits": "debug",
      "displayName": "Debug + ASan",
      "cacheVariables": {
        "CMAKE_CXX_FLAGS": "-fsanitize=address,undefined -fno-omit-frame-pointer"
      }
    },
    {
      "name": "arm64",
      "inherits": "release",
      "toolchainFile": "${sourceDir}/cmake/aarch64-toolchain.cmake"
    },
    {
      "name": "vs2022",
      "generator": "Visual Studio 17 2022",
      "architecture": "x64",
      "binaryDir": "${sourceDir}/build/vs2022",
      "condition": { "type": "equals", "lhs": "${hostSystemName}", "rhs": "Windows" }
    }
  ],
  "buildPresets": [
    { "name": "debug",   "configurePreset": "debug" },
    { "name": "release", "configurePreset": "release", "jobs": 8 },
    { "name": "vs-release", "configurePreset": "vs2022", "configuration": "Release" }
  ],
  "testPresets": [
    { "name": "debug", "configurePreset": "debug", "output": { "outputOnFailure": true }, "execution": { "noTestsAction": "error", "stopOnFailure": false } }
  ],
  "workflowPresets": [
    {
      "name": "ci",
      "steps": [
        { "type": "configure", "name": "release" },
        { "type": "build",     "name": "release" }
      ]
    }
  ]
}
```

| 元素                  | 说明                                                                |
| ------------------- | ----------------------------------------------------------------- |
| `version`           | 预设格式版本，越高功能越多（3 起支持 `inherits`；6 起支持 `workflowPresets`、`CTest` 等） |
| `hidden: true`      | 仅用于继承，不出现在列表                                                      |
| `inherits`          | 继承一个或多个预设，后者覆盖前者                                                  |
| `binaryDir`         | 构建目录；`${sourceDir}`、`${presetName}` 为宏                            |
| `cacheVariables`    | 等价 `-D` 选项，可写成 `{"type":"STRING","value":"..."}`                  |
| `toolchainFile`     | 工具链文件，见 [工具链文件](0513_Build_Cmake_Toolchain.md)                    |
| `condition`         | 条件（只在特定平台/环境启用该预设）                                                |
| `environment`       | 设置环境变量（如 `CC`、`VCPKG_ROOT`）                                       |
| `warnings`/`errors` | 控制 CMake 自身的警告                                                    |

## 使用

``` bash
cmake --list-presets                       # 列出可用配置预设
cmake --preset debug                       # 配置：等价于一串 -G -B -D
cmake --build --preset debug               # 构建
ctest --preset debug                       # 测试，见 CTest
cpack --preset release                     # 打包
cmake --workflow --preset ci               # 一键流程：配置 → 构建 → 测试 → 打包
cmake --list-presets=build ; cmake --list-presets=test
```

之前需要："`cmake -S . -B build/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
-DCMAKE_EXPORT_COMPILE_COMMANDS=ON && cmake --build build/debug
-j8`"；现在只需 `cmake --preset debug && cmake --build --preset
debug`。

## 与 vcpkg、编译器、环境集成

``` json
{
  "name": "vcpkg",
  "hidden": true,
  "toolchainFile": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake",
  "cacheVariables": { "VCPKG_TARGET_TRIPLET": "x64-linux" }
},
{
  "name": "clang",
  "hidden": true,
  "cacheVariables": { "CMAKE_C_COMPILER": "clang", "CMAKE_CXX_COMPILER": "clang++", "CMAKE_EXE_LINKER_FLAGS": "-fuse-ld=lld" },
  "environment": { "CCACHE_DIR": "$env{HOME}/.ccache" }
}
```

  - `$env{VAR}` 读取环境变量，适合不同机器路径不同的场景；
  - 配合
    [vcpkg](0518_Programing_Package_vcpkg.md)/[Conan](0519_Programing_Package_Conan.md)
    的工具链文件，在预设里固定；
  - 编译器选择见
    [Clang](0500_Programing_Compiler_Clang.md)、[MSVC](0501_Programing_Compiler_MSVC.md)、[MinGW](0502_Programing_Compiler_MinGW.md)；加速见
    [ccache 加速](0517_Build_ccache.md)、[Ninja](0508_Build_Ninja.md)；
  - Windows 使用 Ninja + MSVC 时要设置 vcvars 环境，可用 `"toolset"/"architecture"`
    的 `strategy: external` 让 IDE 设置环境。

## IDE 与 CI 集成

| 工具                          | 支持                                                                                                        |
| --------------------------- | --------------------------------------------------------------------------------------------------------- |
| **VS Code**（CMake Tools 扩展） | 自动读取预设，状态栏选择 Configure/Build/Test 预设，见 [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)                 |
| **CLion**                   | 自动导入为 CMake Profile，见 [CLion](0492_Tools_IDE_CLion.md)                                                    |
| **Visual Studio**           | 打开文件夹直接使用 `CMakePresets.json`，见 [Visual Studio](0144_Tools_VisualStudio.md)                               |
| **GitHub Actions**          | `cmake --preset ci-linux`；与 `lukka/run-cmake` 动作、[矩阵构建](0484_Tools_Github_actions_Matrix.md) 结合：矩阵里换预设名即可 |
| 命令行与脚本                      | 同一条命令，本地和 CI 完全一致                                                                                         |

``` yaml
- run: cmake --workflow --preset ci        # CI 与开发者本地完全相同
```

## 版本与兼容

  - 不同 CMake 版本支持不同 `version`；设置 `cmakeMinimumRequired` 并保持 `version`
    不要过高（团队最低 CMake 版本决定）；
  - `include` 字段可拆分到多个文件（`version >= 4`）；
  - 预设文件**不能包含个人路径**；个人定制放 `CMakeUserPresets.json`；
  - 预设**不是脚本**：只能设置变量与环境，复杂逻辑仍写在 CMake 脚本里。

## 常见问题

1.  **`CMake Error: Could not read presets`**：JSON 语法错误或 `version` 高于本机
    CMake 支持；`cmake --version` 对照。
2.  **预设里的 `binaryDir` 相对路径**：必须用 `${sourceDir}` 展开，推荐
    `build/${presetName}`。
3.  **修改预设不生效**：已有构建目录的缓存优先；`cmake --preset x --fresh`（3.24+）重新配置。
4.  **CI 与本地编译器不同**：把编译器/工具链写入预设，或在 CI 中设置环境变量 `CC/CXX`。
5.  **多配置生成器下 `CMAKE_BUILD_TYPE` 无效**：在构建预设里用 `configuration`，见
    [Generators](0156_Build_Cmake_Generators.md)。
6.  **想把预设与 Makefile 并用**：Makefile 里封装 `cmake --preset` 命令，见 [Makefile
    规则](0505_Build_Make_Rules.md)。

## 相关文章

  - [target 与现代 CMake](0509_Build_Cmake_Target.md)
  - [工具链文件](0513_Build_Cmake_Toolchain.md)
  - [CTest](0547_Programing_test_CTest.md)
  - [CMake 概览](0053_Build_Cmake.md)
