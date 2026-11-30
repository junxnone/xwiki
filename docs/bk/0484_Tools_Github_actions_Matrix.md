-----

| Title     | Tools Github actions Matrix                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:10Z`                               |
| Updated @ | `2026-11-30T19:38:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/484) |

-----

# 矩阵构建

**矩阵（matrix）**让一个 job 定义**自动展开成多个并行
job**：同一套步骤在不同操作系统、语言版本、编译器、配置组合下各跑一遍。用来验证"**在所有支持的环境里都能构建通过**"，是开源库和跨平台项目的标配。语法基础见
[workflow 语法](0483_Tools_Github_actions_Syntax.md)。

## 基本用法

``` yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false                    # 某组合失败时不取消其他组合
      max-parallel: 4                     # 最多并行数（可选）
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        python: ["3.10", "3.11", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "${{ matrix.python }}" }
      - run: pip install -e .[test] && pytest
```

``` mermaid
flowchart TD
    M["matrix os 3 项 乘 python 3 项"] --> J1["ubuntu 3.10"]
    M --> J2["ubuntu 3.11"]
    M --> J3["ubuntu 3.12"]
    M --> J4["windows 3.10"]
    M --> J5["... 共 9 个并行 job"]
```

图中：矩阵是各维度的**笛卡尔积**——3 个系统 × 3 个版本 = **9 个 job**，每个有独立的
runner，互不影响，可并行运行。

组合数为各维度取值个数的乘积：

$$ N = \\prod\_{i=1}^{d} n\_i $$

其中：

  - $d$：矩阵的维度数量（上例 `os`、`python` 共 2 维）；
  - $n\_i$：第 $i$ 个维度的取值个数；
  - $N$：生成的 job 总数（GitHub 限制单个 workflow 最多 256 个矩阵 job）。

## include 与 exclude

``` yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [18, 20, 22]
    exclude:
      - os: windows-latest          # 排除不需要的组合
        node: 18
    include:
      - os: ubuntu-latest           # 给匹配的组合追加变量
        node: 22
        coverage: true
      - os: macos-latest            # 追加一个全新的组合（不在笛卡尔积里）
        node: 22
        experimental: true
```

| 关键字                  | 作用                                                                       |
| -------------------- | ------------------------------------------------------------------------ |
| `exclude`            | 从笛卡尔积中**删除**匹配的组合                                                        |
| `include`            | 给匹配的组合**添加额外键**；若不匹配任何现有组合，则**新增**一个组合                                   |
| `fail-fast`（默认 true） | 任一 job 失败则取消其余进行中的；通常 CI 设为 `false` 看全部结果                                |
| `max-parallel`       | 限制同时运行数（节省配额/避免压垮服务）                                                     |
| `continue-on-error`  | 允许特定组合失败（如实验性版本）：`continue-on-error: ${{ matrix.experimental == true }}` |

## C/C++ 多编译器与配置示例

``` yaml
strategy:
  matrix:
    include:
      - { name: gcc-13,   cc: gcc-13,   cxx: g++-13,     os: ubuntu-24.04 }
      - { name: clang-18, cc: clang-18, cxx: clang++-18, os: ubuntu-24.04 }
      - { name: msvc,     os: windows-2022, cmake_args: "-A x64" }
    build_type: [Debug, Release]
runs-on: ${{ matrix.os }}
steps:
  - uses: actions/checkout@v4
  - run: cmake -S . -B build -DCMAKE_BUILD_TYPE=${{ matrix.build_type }} ${{ matrix.cmake_args }}
    env: { CC: "${{ matrix.cc }}", CXX: "${{ matrix.cxx }}" }
  - run: cmake --build build --config ${{ matrix.build_type }} && ctest --test-dir build -C ${{ matrix.build_type }}
```

CMake 构建与测试见 [CMake
概览](0053_Build_Cmake.md)、[CTest](0547_Programing_test_CTest.md)；编译器见
[GCC](0159_Programing_Compiler_GCC.md)、[Clang](0500_Programing_Compiler_Clang.md)、[MSVC](0501_Programing_Compiler_MSVC.md)。

## 动态矩阵

矩阵内容可以由前一个 job **运行时生成**：

``` yaml
jobs:
  plan:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.set.outputs.matrix }}
    steps:
      - uses: actions/checkout@v4
      - id: set
        run: |
          # 例：根据改动的目录生成需要构建的服务列表
          echo "matrix=$(ls services | jq -R -s -c 'split("\n")[:-1]')" >> "$GITHUB_OUTPUT"
  build:
    needs: plan
    strategy:
      matrix:
        service: ${{ fromJSON(needs.plan.outputs.matrix) }}
    runs-on: ubuntu-latest
    steps:
      - run: echo "build ${{ matrix.service }}"
```

适合 monorepo：**只构建发生变化的服务**，节省时间与成本。

## 使用建议

| 建议       | 说明                                                                          |
| -------- | --------------------------------------------------------------------------- |
| 控制组合数    | 全组合爆炸；用 `exclude`/`include` 只测试关键组合，比如"最旧 + 最新"版本                           |
| 与缓存配合    | 缓存 key 含 `matrix.os`、版本，见 [缓存依赖](0485_Tools_Github_actions_Cache.md)        |
| 产物名唯一    | 上传 artifact 时 name 带矩阵值，见 [构建产物与发布](0486_Tools_Github_actions_Artifacts.md) |
| 实验版本允许失败 | nightly/beta 版本用 `continue-on-error`                                        |
| 注意计费倍率   | macOS runner 分钟数倍率高，Windows 次之                                              |
| job 名称   | 自动带矩阵值，也可 `name: test (${{ matrix.os }}, py${{ matrix.python }})` 便于分支保护识别  |

## 常见问题

1.  **分支保护要求的状态检查名称**：矩阵 job 名含参数，需要把每个都设为 required，或用一个汇总 job（`needs:
    [test]` + `if: always()`）作为唯一必需检查。
2.  **YAML 把 `3.10` 当成数字 3.1**：版本号加引号 `"3.10"`。
3.  **`matrix` 中不能用表达式直接生成维度**：用 `fromJSON` 动态矩阵。
4.  **某组合失败其他被取消**：设置 `fail-fast: false`。
5.  **矩阵里想访问数组/对象**：`matrix` 的值可以是对象，用 `${{ matrix.cfg.name }}`。

## 相关文章

  - [workflow 语法](0483_Tools_Github_actions_Syntax.md)
  - [缓存依赖](0485_Tools_Github_actions_Cache.md)
  - [构建产物与发布](0486_Tools_Github_actions_Artifacts.md)
  - [GitHub Actions](0122_Tools_Github_actions.md)
