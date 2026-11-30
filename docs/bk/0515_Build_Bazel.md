-----

| Title     | Build Bazel                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:04:40Z`                               |
| Updated @ | `2026-11-30T20:04:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/515) |

-----

# Bazel

**Bazel** 是 Google 开源的\*\*可扩展、可复现、面向大规模代码库（monorepo）\*\*的构建系统，支持
C++、Java、Go、Python、Rust、TypeScript、Protobuf
等多语言，**一个工具构建全部**。它强调：**沙箱化的封闭构建（hermetic）**、**精确的依赖声明**、**远程缓存与分布式执行**，所以增量构建正确且快。代价是学习曲线较陡、与生态外工具（IDE、CMake
库）整合需要适配。

## 核心概念

``` mermaid
flowchart TD
    W["WORKSPACE 或 MODULE.bazel 外部依赖"] --> P["package 含 BUILD 文件的目录"]
    P --> T["target 规则 cc_library cc_binary cc_test"]
    T --> L["label 标识 如 //app:main 或 @abseil//absl/strings"]
    T --> A["action 具体命令 在沙箱中运行"]
    A --> C["缓存 本地 远程 内容寻址"]
```

图中：代码按\*\*包（package）**组织，每个包有一个 `BUILD`（或 `BUILD.bazel`）文件声明若干
**target（规则实例）**；target 用**标签（label）\*\*唯一标识；构建时每个 **action**
在沙箱里执行，输入输出按内容哈希缓存，命中缓存即跳过。

| 概念                          | 说明                                                      |
| --------------------------- | ------------------------------------------------------- |
| **workspace**               | 项目根目录（含 `MODULE.bazel`/`WORKSPACE`）                     |
| **package**                 | 含 `BUILD` 文件的目录                                         |
| **target**                  | 可构建对象：规则（rule）、源文件、生成文件                                 |
| **label**                   | `@repo//path/to/pkg:name`；`//` 表示当前仓库根；`:name` 省略时等于目录名 |
| **rule**                    | 构建规则：`cc_binary`、`cc_library`、`py_test`、`java_binary`…  |
| **toolchain**               | 编译器与平台的抽象（支持交叉编译、多平台）                                   |
| **BUILD / .bzl / Starlark** | 配置语言（Python 子集），可自定义规则与宏                                |

## 一个 C++ 例子

``` text
my_project/
├── MODULE.bazel
├── app/
│   ├── BUILD.bazel
│   └── main.cc
└── lib/
    ├── BUILD.bazel
    ├── greet.cc
    └── greet.h
```

``` python
# MODULE.bazel（Bzlmod，Bazel 7+ 的依赖管理方式）
module(name = "my_project", version = "1.0")
bazel_dep(name = "abseil-cpp", version = "20240722.0")
bazel_dep(name = "googletest", version = "1.15.2")
```

``` python
# lib/BUILD.bazel
cc_library(
    name = "greet",
    srcs = ["greet.cc"],
    hdrs = ["greet.h"],
    deps = ["@abseil-cpp//absl/strings"],
    visibility = ["//visibility:public"],        # 谁可以依赖它
)

cc_test(
    name = "greet_test",
    srcs = ["greet_test.cc"],
    deps = [":greet", "@googletest//:gtest_main"],
)

# app/BUILD.bazel
cc_binary(
    name = "main",
    srcs = ["main.cc"],
    deps = ["//lib:greet"],
)
```

``` bash
bazel build //app:main                  # 构建某个 target
bazel build //...                       # 构建所有目标
bazel run //app:main -- --flag          # 构建并运行
bazel test //lib:greet_test --test_output=errors
bazel test //... --test_tag_filters=-slow
bazel query 'deps(//app:main)'          # 依赖查询
bazel query 'rdeps(//..., //lib:greet)' # 谁依赖 greet（改动影响范围）
bazel cquery ...                        # 带配置的查询
bazel aquery ...                        # 查看 action 命令
bazel build --config=release -c opt //app:main
bazel clean ; bazel clean --expunge
bazel info                              # 工作目录、输出路径
```

## 为什么正确且快

| 特性                 | 说明                                                  |
| ------------------ | --------------------------------------------------- |
| **封闭（hermetic）构建** | action 在**沙箱**中执行，只能看到声明的输入；**不会因隐含依赖而产生不可复现的结果**   |
| 精确依赖图              | 必须显式声明 `deps`，`bazel query` 可精准分析影响范围，**只重建受影响的目标** |
| **内容寻址缓存**         | action 的输入哈希 + 命令 → 输出，命中则复用，可跨机器共享                 |
| **远程缓存/执行（RBE）**   | 团队共享缓存，CI 与开发者互相受益；把 action 分发到集群并行执行               |
| 并行                 | 按依赖图自动并行                                            |
| 多语言/多平台            | 一个工作区同时构建 C++ 服务、Python 工具、Java 应用与 Protobuf        |
| 可扩展                | Starlark 自定义规则                                      |
| 增量正确性              | 不会出现 "make clean 才能好" 的缓存污染                         |

远程缓存配置示例：

``` ini
# .bazelrc
build --remote_cache=grpcs://cache.example.com
build --remote_download_minimal
build:ci --remote_executor=grpcs://rbe.example.com
build --cxxopt=-std=c++20 --copt=-Wall
build:release -c opt --copt=-O2
test --test_output=errors
```

## 与 CMake / Make 对比

| 维度     | Bazel                                                                   | CMake                                                 | Make     |
| ------ | ----------------------------------------------------------------------- | ----------------------------------------------------- | -------- |
| 规模     | **超大 monorepo**                                                         | 中大型项目                                                 | 小中型      |
| 构建正确性  | **沙箱封闭**，可复现                                                            | 依赖声明靠自觉，可能漏                                           | 易遗漏头文件依赖 |
| 缓存     | **远程缓存/RBE**                                                            | ccache/sccache 外挂，见 [ccache 加速](0517_Build_ccache.md) | 无        |
| 多语言    | 一流支持                                                                    | 主要 C/C++                                              | 任意但需自己写  |
| 外部库生态  | 需要为每个库写/找 BUILD 规则（BCR 注册表）                                             | **最丰富**（几乎所有 C++ 库）                                   | —        |
| IDE 支持 | 需要插件/`compile_commands.json` 生成器，见 [clangd 与 LSP](0494_Tools_clangd.md) | 原生                                                    | —        |
| 学习成本   | 高                                                                       | 中                                                     | 低        |
| 使用者    | Google、Uber、Stripe、TensorFlow、Envoy                                     | 广泛                                                    | 传统       |

## 适用建议

1.  **小项目/个人项目不需要 Bazel**，[CMake
    概览](0053_Build_Cmake.md)、[Meson](0514_Build_Meson.md) 更轻；
2.  **多语言 monorepo、数百人团队、需要构建缓存与可复现性**时价值显著；
3.  采用成本：把所有依赖声明为 Bazel target（Bzlmod 的 BCR 注册表持续丰富）；
4.  周边：**Bazelisk**（按 `.bazelversion` 自动下载对应 Bazel
    版本）、`buildifier`（BUILD 格式化）、`gazelle`（Go 自动生成
    BUILD）、`hedronvision/bazel-compile-commands-extractor`（clangd
    支持）、`rules_python`、`rules_rust`；
5.  轻量替代：**Buck2**（Meta）、**Pants**、**Please**、**Nix**。

## 常见问题

1.  **提示找不到头文件**：沙箱只包含声明的依赖；把缺失头文件所属库加入 `deps`，或检查 `hdrs`/`includes`。
2.  **首次构建很慢**：需要下载依赖与工具链，之后有缓存；设置磁盘缓存
    `--disk_cache=~/.cache/bazel-disk`。
3.  **Windows 支持**：可用但需 MSVC/clang-cl、较多配置，见
    [MSVC](0501_Programing_Compiler_MSVC.md)。
4.  **想调用系统库**：`cc_import`/`new_local_repository`，或用 `pkg_config`
    规则，不如声明 Bazel 依赖封闭。
5.  **构建很吃内存**：限制 `--jobs`、`--local_ram_resources`。
6.  **与现有 CMake 库集成**：`rules_foreign_cc` 封装 CMake/Make 构建，或自己编写 BUILD
    规则。

## 相关文章

  - [Meson](0514_Build_Meson.md)
  - [CMake 概览](0053_Build_Cmake.md)
  - [ccache 加速](0517_Build_ccache.md)
  - [构建工具概览](0190_Build.md)
