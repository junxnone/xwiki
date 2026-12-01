-----

| Title     | Programing test Catch2                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:16:03Z`                               |
| Updated @ | `2026-12-01T01:16:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/542) |

-----

# Catch2

**Catch2** 是现代 C++ 的**测试框架**：**头文件/单库、无宏样板、写法直观**——用普通的 `REQUIRE(a ==
b)` 表达断言，失败时自动展开两边的值。支持 BDD 风格（`SCENARIO/GIVEN/WHEN/THEN`）、**SECTION
嵌套**、数据驱动、基准测试（Benchmark）。相比
[googletest](0232_Programing_test_googletest.md) 更轻量，上手更快。测试总览见
[测试概览](0231_Programing_test.md)。

## 安装与引入

``` cmake
# CMake：FetchContent（推荐，见 FetchContent）
include(FetchContent)
FetchContent_Declare(Catch2 GIT_REPOSITORY https://github.com/catchorg/Catch2.git GIT_TAG v3.7.1)
FetchContent_MakeAvailable(Catch2)

add_executable(tests test_math.cpp)
target_link_libraries(tests PRIVATE Catch2::Catch2WithMain)       # 自带 main()
include(CTest)
include(Catch)
catch_discover_tests(tests)                                        # 把每个 TEST_CASE 注册为 CTest 测试，见 CTest
```

``` bash
sudo apt install catch2            # 系统包；vcpkg install catch2；conan：catch2/3.x，见 vcpkg、Conan
```

Catch2 **v3** 是编译型库（不再是单头文件），需要链接 `Catch2::Catch2` 或 `Catch2WithMain`；v2
的单头文件已停止更新。

## 基本用法

``` cpp
#include <catch2/catch_test_macros.hpp>
#include <catch2/matchers/catch_matchers_string.hpp>
#include "calc.h"

TEST_CASE("addition", "[math]") {                 // 名称 + 标签
    REQUIRE(add(2, 3) == 5);                      // 失败则终止该用例
    CHECK(add(-1, 1) == 0);                       // 失败继续执行
    REQUIRE_FALSE(add(1, 1) == 3);
    REQUIRE_THROWS_AS(divide(1, 0), std::domain_error);
    REQUIRE_NOTHROW(add(1, 1));
}

TEST_CASE("strings", "[string]") {
    using Catch::Matchers::StartsWith;
    REQUIRE_THAT(greet("Bob"), StartsWith("Hello"));
    REQUIRE(1.0 == Catch::Approx(0.99999).epsilon(1e-3));         // 浮点近似比较
}
```

失败输出自动显示表达式两边的值：

``` text
calc.cpp:12: FAILED:
  REQUIRE( add(2, 3) == 6 )
with expansion:
  5 == 6
```

| 断言                                             | 失败行为             |
| ---------------------------------------------- | ---------------- |
| `REQUIRE(expr)`                                | 终止当前测试用例         |
| `CHECK(expr)`                                  | 记录失败，继续          |
| `REQUIRE_FALSE` / `CHECK_FALSE`                | 期望为假             |
| `REQUIRE_THROWS[_AS/_WITH]`                    | 期望抛出异常           |
| `REQUIRE_NOTHROW`                              | 期望不抛             |
| `REQUIRE_THAT(x, Matcher)`                     | 使用匹配器（字符串、容器、浮点） |
| `INFO("...")` / `CAPTURE(x)` / `WARN` / `FAIL` | 附加信息与手动失败        |

## SECTION：共享初始化

每个 `SECTION` 都从 `TEST_CASE` 开头重新执行，**每次只运行一个叶子 section**，因此天然隔离，无需
`SetUp/TearDown`：

``` cpp
TEST_CASE("vector operations", "[vector]") {
    std::vector<int> v{1, 2, 3};                   // 每个 SECTION 都会重新构造
    REQUIRE(v.size() == 3);

    SECTION("push_back increases size") {
        v.push_back(4);
        REQUIRE(v.size() == 4);
    }
    SECTION("clear empties") {
        v.clear();
        REQUIRE(v.empty());
        SECTION("then capacity stays") { REQUIRE(v.capacity() >= 3); }   // 可嵌套
    }
}
```

``` mermaid
flowchart TD
    T["TEST CASE 构造 v 为 1 2 3"] --> S1["SECTION push_back 运行 一次独立执行"]
    T --> S2["SECTION clear 运行 另一次独立执行"]
    S2 --> S3["嵌套 SECTION capacity 再一次独立执行"]
```

图中：每个叶子 SECTION 对应**一次完整重新执行**整个用例（从头构造），所以各 section 的副作用互不影响；这是 Catch2
取代传统 fixture 的核心设计。

## BDD 风格

``` cpp
SCENARIO("stack behaves", "[stack]") {
    GIVEN("an empty stack") {
        Stack<int> s;
        WHEN("an element is pushed") {
            s.push(7);
            THEN("size is 1 and top is 7") { REQUIRE(s.size() == 1); REQUIRE(s.top() == 7); }
        }
    }
}
```

## 数据驱动与生成器

``` cpp
#include <catch2/generators/catch_generators.hpp>
TEST_CASE("is_prime", "[math]") {
    auto [n, expected] = GENERATE(table<int, bool>({ {2,true}, {4,false}, {17,true}, {18,false} }));
    REQUIRE(is_prime(n) == expected);
}
TEST_CASE("random ints") { auto x = GENERATE(take(100, random(1, 1000))); REQUIRE(f(x) > 0); }
TEMPLATE_TEST_CASE("add on types", "[template]", int, long, double) { TestType a = 1, b = 2; REQUIRE(a + b == TestType(3)); }
```

## 运行与筛选

``` bash
./tests                         # 运行全部
./tests "[math]"                # 按标签
./tests "addition"              # 按名称
./tests "[math],[string]"       # 或（逗号）；"[math][fast]" 为与
./tests "~[slow]"               # 排除标签
./tests -s                      # 显示成功的断言
./tests -r junit -o report.xml  # JUnit 报告，供 CI 使用
./tests -r compact --durations yes
./tests --list-tests ; --list-tags
./tests --order rand --rng-seed 42      # 随机顺序检测测试间依赖
./tests -b                      # 首次失败时 break（调试器中停下，见 GDB 断点）
```

`catch_discover_tests` 让 `ctest -R math` 也能单独运行；覆盖率见
[测试覆盖率](0545_Programing_test_Coverage.md)，运行时检查可在用例上配
[AddressSanitizer](0538_Programing_Debug_ASan.md)。

## Benchmark

``` cpp
#include <catch2/benchmark/catch_benchmark.hpp>
TEST_CASE("fib benchmark", "[!benchmark]") {
    BENCHMARK("fib 20") { return fib(20); };
    BENCHMARK_ADVANCED("setup") (Catch::Benchmark::Chronometer meter) { auto d = make_data(); meter.measure([&] { return process(d); }); };
}
```

输出平均值与标准差、自动预热与统计分析；与
[基准测试](https://junxnone.github.io/linux/#/0129_Tools_Benchmark)
的注意事项一致：关闭频率缩放、固定环境。

## 与 googletest 对比

| 维度      | Catch2                       | googletest              |
| ------- | ---------------------------- | ----------------------- |
| 断言写法    | `REQUIRE(a == b)` 自然表达式，自动展开 | `EXPECT_EQ(a, b)` 宏族    |
| 夹具      | **SECTION**，也支持 fixture      | `TEST_F` 类夹具            |
| BDD     | 内置                           | 无（需第三方）                 |
| Mock    | 无                            | **googlemock** 内置       |
| 基准      | 内置                           | 另有 google benchmark     |
| 入门      | 简单                           | 稍多样板                    |
| 生态/企业使用 | 广                            | **更广**（Google、Chromium） |

需要 mock 时：Catch2 配合 **Trompeloeil/FakeIt/hippomocks**，或直接使用 googletest，见
[mock](0544_Programing_test_mock.md)。

## 常见问题

1.  **链接错误 `undefined reference to main`**：链接 `Catch2::Catch2WithMain`
    或自己写 `main`。
2.  **编译很慢**：Catch2 v3 已改进；把 `#include` 分开，只包含需要的头。
3.  **浮点比较失败**：用 `Catch::Approx` 或 `WithinRel/WithinAbs` 匹配器。
4.  **SECTION 外的副作用被重复执行**：这是设计，初始化代码每个 section 都会重跑。
5.  **在 CI 查看结果**：JUnit/XML 报告，见 [GitHub
    Actions](0122_Tools_Github_actions.md)。

## 相关文章

  - [测试概览](0231_Programing_test.md)
  - [googletest](0232_Programing_test_googletest.md)
  - [CTest](0547_Programing_test_CTest.md)
  - [测试覆盖率 gcov lcov](0545_Programing_test_Coverage.md)
