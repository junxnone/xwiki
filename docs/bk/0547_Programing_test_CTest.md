-----

| Title     | Programing test CTest                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:12Z`                               |
| Updated @ | `2026-12-01T01:22:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/547) |

-----

# CTest

**CTest** 是 CMake
自带的**测试运行器**：把项目里的测试可执行文件（或脚本）**统一注册、批量运行、汇总结果**。无论测试框架是
[googletest](0232_Programing_test_googletest.md)、[Catch2](0542_Programing_test_Catch2.md)、pytest
还是自写程序，只要"**退出码为 0 表示通过**"，就能交给 CTest 管理。它还支持并行、超时、标签筛选、失败重跑、与 CDash/CI
集成。CMake 基础见 [CMake 概览](0053_Build_Cmake.md)。

## 启用与注册测试

``` cmake
cmake_minimum_required(VERSION 3.20)
project(demo LANGUAGES CXX)
enable_testing()                        # 必须在顶层 CMakeLists.txt（或 include(CTest) 同时启用 CDash 支持）

add_library(core src/core.cpp)
add_executable(test_core tests/test_core.cpp)
target_link_libraries(test_core PRIVATE core)

add_test(NAME core.basic COMMAND test_core)                        # 注册：名称 + 命令
add_test(NAME core.args  COMMAND test_core --gtest_filter=Fast.*)
add_test(NAME py.smoke   COMMAND ${Python3_EXECUTABLE} ${CMAKE_SOURCE_DIR}/tests/smoke.py
         WORKING_DIRECTORY ${CMAKE_BINARY_DIR})

set_tests_properties(core.basic PROPERTIES
    TIMEOUT 30                          # 超时秒数
    LABELS "unit;fast"                  # 标签，便于筛选
    ENVIRONMENT "LOG_LEVEL=debug"
    FIXTURES_REQUIRED db                # 夹具依赖
    WILL_FAIL FALSE
    RESOURCE_LOCK serial_port)          # 互斥资源（不并行）
```

`COMMAND` 中的 target 名会自动替换成构建出的可执行文件路径；**测试通过 = 命令退出码为 0**（或匹配
`PASS_REGULAR_EXPRESSION`）。

与测试框架的自动发现：

``` cmake
include(GoogleTest)
gtest_discover_tests(test_core DISCOVERY_MODE PRE_TEST)            # 把每个 TEST() 注册成独立 CTest 用例
include(Catch)
catch_discover_tests(test_core)                                    # 见 Catch2
# pytest：add_test(NAME py COMMAND pytest -q ${CMAKE_SOURCE_DIR}/tests)
```

## 运行

``` bash
cmake -S . -B build && cmake --build build -j
ctest --test-dir build                       # 运行所有测试（CMake 3.20+ 的 --test-dir）
cd build && ctest                            # 旧写法
ctest -j8                                    # 并行（-j 或 CTEST_PARALLEL_LEVEL）
ctest -R "core\."                            # 按名称正则选择
ctest -E "slow"                              # 按名称排除
ctest -L unit                                # 按标签
ctest -LE slow                               # 排除标签
ctest -N                                     # 只列出，不运行
ctest -V                                     # 详细输出（-VV 更多）
ctest --output-on-failure                    # 失败时才显示输出（CI 常用）
ctest --rerun-failed                         # 只重跑上次失败的
ctest --repeat until-fail:10                 # 重复到失败，排查 flaky；after-timeout:3、until-pass:3
ctest --timeout 60                           # 全局超时
ctest --stop-on-failure
ctest -T memcheck                            # 运行 Valgrind（配置 MemoryCheckCommand）
ctest -T coverage                            # 覆盖率
ctest --schedule-random                      # 随机顺序，暴露依赖
```

输出示例：

``` text
Test project /build
    Start 1: core.basic
1/3 Test #1: core.basic .......................   Passed    0.02 sec
    Start 2: core.args
2/3 Test #2: core.args ........................***Failed    0.01 sec
    Start 3: py.smoke
3/3 Test #3: py.smoke .........................   Passed    0.31 sec
67% tests passed, 1 tests failed out of 3
Total Test time (real) =   0.35 sec
```

## 与预设、CI 集成

``` json
// CMakePresets.json
{ "testPresets": [ { "name": "default", "configurePreset": "debug",
    "output": { "outputOnFailure": true }, "execution": { "jobs": 8, "noTestsAction": "error" } } ] }
```

``` bash
ctest --preset default                      # 见 CMakePresets
```

``` yaml
- run: cmake --preset ci && cmake --build --preset ci
- run: ctest --preset ci --output-junit results.xml            # JUnit XML 供 CI 展示
- uses: actions/upload-artifact@v4
  if: always()
  with: { name: ctest-log, path: "build/Testing/Temporary/LastTest.log\nresults.xml" }
```

见 [CMakePresets](0512_Build_Cmake_Presets.md)、[GitHub
Actions](0122_Tools_Github_actions.md)、[矩阵构建](0484_Tools_Github_actions_Matrix.md)、[构建产物与发布](0486_Tools_Github_actions_Artifacts.md)。日志位置：`build/Testing/Temporary/LastTest.log`。

## 夹具（Fixtures）与依赖

``` cmake
add_test(NAME start_db COMMAND ./scripts/start_db.sh)
add_test(NAME stop_db  COMMAND ./scripts/stop_db.sh)
add_test(NAME it_query COMMAND test_query)
set_tests_properties(start_db PROPERTIES FIXTURES_SETUP db)       # 运行前准备
set_tests_properties(stop_db  PROPERTIES FIXTURES_CLEANUP db)     # 运行后清理
set_tests_properties(it_query PROPERTIES FIXTURES_REQUIRED db)    # 依赖夹具；CTest 自动排序、并行时保证
set_tests_properties(it_query PROPERTIES DEPENDS start_db)        # 简单顺序依赖
```

适合集成测试（见
[集成测试与回归测试](0546_Programing_test_Integration.md)）：数据库、服务启动/清理；`RESOURCE_LOCK`
保证争用同一资源的测试不并行。

## 常用属性

| 属性                                                    | 作用                 |
| ----------------------------------------------------- | ------------------ |
| `TIMEOUT`                                             | 单个测试超时，超时视为失败（防卡死） |
| `LABELS`                                              | 标签筛选               |
| `WILL_FAIL`                                           | 期望失败（退出非 0 才算通过）   |
| `PASS_REGULAR_EXPRESSION` / `FAIL_REGULAR_EXPRESSION` | 按输出判定              |
| `SKIP_RETURN_CODE`                                    | 指定退出码表示"跳过"        |
| `ENVIRONMENT` / `WORKING_DIRECTORY`                   | 环境与工作目录            |
| `PROCESSORS`                                          | 测试占用的核数（并行调度用）     |
| `RUN_SERIAL`                                          | 独占运行               |
| `DISABLED`                                            | 禁用                 |
| `COST`                                                | 预估耗时，调度时先运行耗时的     |

## 内存检查与覆盖率

``` cmake
set(MEMORYCHECK_COMMAND_OPTIONS "--leak-check=full --error-exitcode=1")
include(CTest)                                       # 提供 memcheck 与 coverage 目标
```

``` bash
ctest -T memcheck --test-dir build                   # 使用 Valgrind，见 Valgrind
# Sanitizer：构建时加 -fsanitize，然后直接 ctest，见 AddressSanitizer
```

覆盖率与 gcov/lcov 配合见 [测试覆盖率](0545_Programing_test_Coverage.md)；运行时检查见
[AddressSanitizer](0538_Programing_Debug_ASan.md)、[Valgrind](0541_Programing_Debug_Valgrind.md)。

## 常见问题

1.  **`No tests were found!!!`**：没有
    `enable_testing()`、`add_test`，或在子目录里没有
    `add_subdirectory` 到包含测试的目录；`--test-dir` 指向构建目录。
2.  **测试用的可执行文件找不到**：先构建（`cmake --build`），或 CMake 3.x 把 `all` 与测试目标分开：使用
    `ctest` 前确保已构建。
3.  **并行测试互相干扰**：共享端口/文件；`RESOURCE_LOCK`、独立临时目录、`RUN_SERIAL`。
4.  **多配置生成器**（Visual Studio）：`ctest -C Release`，见
    [Generators](0156_Build_Cmake_Generators.md)。
5.  **想看某个测试的输出**：`ctest -R name -V` 或 `--output-on-failure`。
6.  **Windows 动态库找不到**：测试运行时需把 DLL 目录加入
    `PATH`（`ENVIRONMENT_MODIFICATION`），见
    [MSVC](0501_Programing_Compiler_MSVC.md)。

## 相关文章

  - [Catch2](0542_Programing_test_Catch2.md)
  - [googletest](0232_Programing_test_googletest.md)
  - [测试覆盖率 gcov lcov](0545_Programing_test_Coverage.md)
  - [CMakePresets](0512_Build_Cmake_Presets.md)
