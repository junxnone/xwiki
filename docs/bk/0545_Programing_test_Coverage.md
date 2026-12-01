-----

| Title     | Programing test Coverage                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:02Z`                               |
| Updated @ | `2026-12-01T01:22:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/545) |

-----

# 测试覆盖率 gcov lcov

**测试覆盖率（code
coverage）**度量"**测试运行时执行到了多少代码**"：哪些行、分支、函数从未被任何测试执行。它能指出**测试盲区**，但**不能证明测试质量**——100%
覆盖不等于没有 bug。GCC 提供 **gcov**，**lcov** 把结果生成 HTML 报告；Clang 用
`llvm-cov`；Python 用 `coverage.py`/`pytest-cov`。

## 覆盖率指标

| 指标               | 含义                                              |
| ---------------- | ----------------------------------------------- |
| **行覆盖（line）**    | 被执行的源码行比例                                       |
| **函数覆盖**         | 被调用的函数比例                                        |
| **分支覆盖（branch）** | `if/else`、`switch`、逻辑与/或的每个分支是否都走过（**比行覆盖更严格**） |
| 条件/MC-DC         | 每个子条件独立影响结果（航空、汽车安全标准要求）                        |

覆盖率计算：

$$ C = \\frac{N\_{\\text{executed}}}{N\_{\\text{total}}} \\times 100% $$

其中：

  - $N\_{\\text{executed}}$：被至少执行一次的行（或分支、函数）数量；
  - $N\_{\\text{total}}$：可执行的行（或分支、函数）总数（不含注释、空行、声明）；
  - $C$：覆盖率百分比。

## GCC：gcov + lcov

``` mermaid
flowchart LR
    A["gcc --coverage 编译 插桩 每个基本块计数"] --> B["运行测试 程序退出时写 gcda 计数文件"]
    B --> C["gcov 或 lcov 读取 gcno 与 gcda 与源码"]
    C --> D["生成 gcov 文本 或 lcov info 再 genhtml 出 HTML 报告"]
```

图中：编译时带 `--coverage` 会在**每个基本块**插入计数器并生成 `.gcno`（结构）；运行后写出
`.gcda`（计数）；`gcov/lcov` 结合两者与源码得到逐行覆盖。注意要用 `-O0`，优化会让行号与计数对不上。

``` bash
gcc --coverage -O0 -g calc.c test_calc.c -o test_calc      # 等价 -fprofile-arcs -ftest-coverage；链接也要带
./test_calc                                                # 生成 *.gcda
gcov calc.c                                                # 生成 calc.c.gcov：每行执行次数
# calc.c.gcov：   5:   12:int add(int a,int b)   #####: 本行未执行 用 ##### 标记；-: 非可执行行

# lcov + HTML
sudo apt install lcov
lcov --capture --directory . --output-file coverage.info --rc branch_coverage=1
lcov --remove coverage.info '/usr/*' '*/tests/*' '*/third_party/*' -o coverage.filtered.info
genhtml coverage.filtered.info --branch-coverage --output-directory cov_html
xdg-open cov_html/index.html
lcov --summary coverage.filtered.info
lcov --zerocounters -d .                                   # 清零计数，重新开始
```

HTML 报告按目录/文件展示覆盖率，源码中**红色**行是未覆盖，可直接点进去看哪些分支没走。更现代的前端：**gcovr**（`gcovr
-r . --html-details cov.html --xml cobertura.xml`，易于 CI），见下。

## CMake + CTest

``` cmake
option(ENABLE_COVERAGE "coverage" OFF)
if (ENABLE_COVERAGE AND CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(mylib PUBLIC --coverage -O0 -g)
    target_link_options(mylib PUBLIC --coverage)
endif()
```

``` bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DENABLE_COVERAGE=ON
cmake --build build -j && ctest --test-dir build              # 见 CTest
gcovr -r . --exclude 'tests/' --exclude-throw-branches --html-details build/coverage.html --print-summary
```

见 [CMake 概览](0053_Build_Cmake.md)、[target 与现代
CMake](0509_Build_Cmake_Target.md)、[CTest](0547_Programing_test_CTest.md)、[googletest](0232_Programing_test_googletest.md)。

## Clang：源码级覆盖率

``` bash
clang++ -fprofile-instr-generate -fcoverage-mapping -O0 -g a.cpp -o a
LLVM_PROFILE_FILE="a-%p.profraw" ./a
llvm-profdata merge -sparse a-*.profraw -o a.profdata
llvm-cov report ./a -instr-profile=a.profdata
llvm-cov show ./a -instr-profile=a.profdata -format=html -output-dir=cov_html
llvm-cov export ./a -instr-profile=a.profdata -format=lcov > coverage.info      # 可喂给 lcov/Codecov
```

LLVM 的区域（region）覆盖更精细（同一行的多个表达式分别统计），见
[Clang](0500_Programing_Compiler_Clang.md)。

## Python：coverage.py / pytest-cov

``` bash
pip install coverage pytest-cov
coverage run -m pytest ; coverage report -m ; coverage html           # -m 显示未覆盖的行号
pytest --cov=src --cov-branch --cov-report=term-missing --cov-report=xml --cov-fail-under=80
```

``` toml
# pyproject.toml
[tool.coverage.run]
branch = true
source = ["src"]
omit = ["*/tests/*"]
[tool.coverage.report]
fail_under = 80
exclude_lines = ["pragma: no cover", "if __name__ == .__main__.:"]
```

见
[pytest](0543_Programing_test_pytest.md)、[pip](0095_Programing_Python_pip.md)。

## CI 集成与门槛

``` yaml
- run: cmake -S . -B build -DENABLE_COVERAGE=ON && cmake --build build -j && ctest --test-dir build
- run: gcovr -r . --xml coverage.xml --exclude 'tests/' --fail-under-line 80
- uses: codecov/codecov-action@v4          # 上传到 Codecov / Coveralls，PR 里显示覆盖率变化
  with: { files: coverage.xml }
```

| 做法                       | 说明                                                                           |
| ------------------------ | ---------------------------------------------------------------------------- |
| 设置**门槛**（`--fail-under`） | 防止覆盖率下滑；常见 70–85%                                                            |
| 看**增量覆盖**（diff coverage） | 新增代码是否被覆盖，比总体数字更有意义                                                          |
| PR 评论展示                  | Codecov/Coveralls/SonarQube，见 [Code Review](0480_Tools_Github_CodeReview.md) |
| 排除生成代码/第三方               | `--exclude`、`omit`                                                           |
| 合并多次运行/多平台               | `lcov -a a.info -a b.info -o all.info`                                       |

工作流与产物见 [GitHub
Actions](0122_Tools_Github_actions.md)、[构建产物与发布](0486_Tools_Github_actions_Artifacts.md)。

## 覆盖率的正确使用

| 观点             | 说明                                                                   |
| -------------- | -------------------------------------------------------------------- |
| 低覆盖 = 风险提示     | 没被执行的代码一定没被测试验证                                                      |
| **高覆盖 ≠ 高质量**  | 执行了但没有有效断言也算覆盖；"为覆盖率而测试"产生无价值测试                                      |
| 关注分支与关键路径      | 错误处理、边界分支通常最容易遗漏                                                     |
| 不要追求 100%      | 防御性代码、不可达分支成本高；设定合理目标                                                |
| 结合变异测试         | `mutmut`、`mutants`、PIT：修改代码看测试能否发现，衡量断言质量                            |
| 与 sanitizer 配合 | 覆盖到的路径上再跑 [AddressSanitizer](0538_Programing_Debug_ASan.md) 才能发现内存错误 |

## 常见问题

1.  **gcda 文件没生成**：程序异常退出（`abort`）、没有 `exit()`；用 `__gcov_dump()`；链接缺
    `--coverage`。
2.  **覆盖率数字异常**：开了优化（`-O2`），改 `-O0`；多次编译的 `gcno` 与 `gcda` 不匹配（重新构建后需清除旧
    `gcda`）。
3.  **头文件/模板重复计数**：gcovr/lcov 合并；`--gcov-ignore-parse-errors`。
4.  **分支覆盖偏低**：C++ 异常、模板产生隐藏分支，用 `--exclude-throw-branches`。
5.  **多线程并发写 gcda**：`-fprofile-update=atomic`。
6.  **嵌入式/内核**：内核有 `gcov-kernel`（`CONFIG_GCOV_KERNEL`），见
    [kselftest](https://junxnone.github.io/linux/#/0469_Driver_Dev_kselftest)。

## 相关文章

  - [CTest](0547_Programing_test_CTest.md)
  - [pytest](0543_Programing_test_pytest.md)
  - [Catch2](0542_Programing_test_Catch2.md)
  - [集成测试与回归测试](0546_Programing_test_Integration.md)
