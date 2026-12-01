-----

| Title     | Programing Format clangformat                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:32Z`                               |
| Updated @ | `2026-12-01T01:22:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/551) |

-----

# clang-format

**clang-format** 按**统一规则自动格式化 C/C++/Objective-C/Java/JavaScript/Protobuf
代码**：缩进、换行、空格、括号位置、`#include` 排序。团队不再为"大括号放哪"争论，评审也不再被风格噪声淹没。配置写在项目根的
**`.clang-format`**，编辑器、命令行、Git 钩子、CI 使用同一份规则。与 Python 的 `ruff format`
对应，见 [ruff](0550_Programing_Lint_ruff.md)。

## 基本使用

``` bash
sudo apt install clang-format ; brew install clang-format ; pip install clang-format
clang-format --version

clang-format -style=file src/main.cpp                 # 输出格式化结果到 stdout（-style=file 读取 .clang-format）
clang-format -i -style=file src/*.cpp include/*.h     # 原地修改
clang-format -style=file --dry-run --Werror src/*.cpp # 只检查，有差异返回非 0（CI）
clang-format -style=LLVM -dump-config > .clang-format # 以预设风格生成配置文件
git clang-format                                       # 只格式化暂存区/改动的行（Git 集成，见下）
find . -name '*.[ch]pp' | xargs clang-format -i        # 批量
```

## .clang-format 配置

``` yaml
# .clang-format
BasedOnStyle: Google          # 预设：LLVM | Google | Chromium | Mozilla | WebKit | Microsoft | GNU
IndentWidth: 4
ColumnLimit: 100
UseTab: Never
BreakBeforeBraces: Attach     # Attach(K&R) | Allman | Linux | Stroustrup | Custom
PointerAlignment: Left        # int* p
AllowShortFunctionsOnASingleLine: Inline
AllowShortIfStatementsOnASingleLine: Never
IncludeBlocks: Regroup
IncludeCategories:
  - { Regex: '^<.*\.h>',  Priority: 1 }       # C 系统头
  - { Regex: '^<.*>',     Priority: 2 }       # C++ 标准库
  - { Regex: '.*',        Priority: 3 }       # 项目头
SortIncludes: CaseSensitive
SpaceAfterCStyleCast: false
NamespaceIndentation: None
AlignAfterOpenBracket: Align
BinPackArguments: false
Cpp11BracedListStyle: true
```

配置是 [YAML](0140_Doc_YAML.md)；`BasedOnStyle` 选预设，再覆盖个别项最容易维护。Linux
内核风格：`BasedOnStyle: LLVM`，`IndentWidth: 8`，`UseTab:
Always`，`BreakBeforeBraces: Linux`（内核树有现成 `.clang-format`，见 [代码风格
checkpatch](https://junxnone.github.io/linux/#/0466_Driver_Dev_CodeStyle)）。

| 选项                                    | 作用                                         |
| ------------------------------------- | ------------------------------------------ |
| `BasedOnStyle`                        | 起点预设                                       |
| `IndentWidth` / `TabWidth` / `UseTab` | 缩进                                         |
| `ColumnLimit`                         | 行宽（0 表示不限制）                                |
| `BreakBeforeBraces`                   | 大括号风格                                      |
| `PointerAlignment`                    | `*`/`&` 靠左、靠右或居中                           |
| `AllowShort*OnASingleLine`            | 允许单行的短函数/if/循环                             |
| `IncludeCategories`/`SortIncludes`    | `#include` 分组与排序                           |
| `AlignConsecutiveAssignments`         | 对齐连续赋值                                     |
| `BinPackParameters/Arguments`         | 参数是否"紧凑排列"                                 |
| `Language`                            | 多语言分段（C++/Java/Proto/JS）写在同一文件中，用 `---` 分隔 |

## 关闭局部格式化

``` cpp
// clang-format off
const int matrix[3][3] = {
    {1, 0, 0},
    {0, 1, 0},
    {0, 0, 1},
};
// clang-format on

#define LIST  \
    X(a)      \
    X(b)      // 宏与表格常需关闭
```

只对**确实需要保持排版**的片段使用（矩阵、对齐的表格、汇编嵌入），不要滥用。

## 与编辑器集成

| 编辑器               | 方式                                                                                                                                                          |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VS Code**       | C/C++ 扩展或 clangd 使用 `.clang-format`；`"editor.formatOnSave": true`，见 [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)、[clangd 与 LSP](0494_Tools_clangd.md) |
| **CLion**         | 设置 → Code Style → "Enable ClangFormat"，见 [CLion](0492_Tools_IDE_CLion.md)                                                                                   |
| **Visual Studio** | 2019+ 支持读取 `.clang-format`，见 [Visual Studio](0144_Tools_VisualStudio.md)                                                                                    |
| **Vim/Neovim**    | `clang-format.py` 或 LSP 格式化，见 [Vim 配置与插件](0491_Tools_Vim_Config.md)                                                                                         |
| **Xcode/Emacs**   | 插件                                                                                                                                                          |

## 与 Git、CI 配合

``` bash
git clang-format --diff HEAD~1                 # 仅看最近提交改动行的格式化差异
git clang-format                               # 格式化已暂存的改动行（不动历史旧代码）
git diff -U0 --no-color HEAD^ | clang-format-diff -i -p1      # 只格式化修改过的行
```

**渐进式引入**：老项目一次性全量格式化会产生巨大 diff 并破坏 `git blame`。做法：

1.  单独一个"仅格式化"提交（先 `clang-format -i` 全部）；
2.  把该提交哈希加入 **`.git-blame-ignore-revs`**，并 `git config
    blame.ignoreRevsFile .git-blame-ignore-revs`，让 blame 忽略它，见 [git
    log](0459_Tools_Git_log.md)；
3.  之后用 `git clang-format` 仅格式化改动。

<!-- end list -->

``` yaml
# .pre-commit-config.yaml：提交前自动格式化，见 hooks / pre-commit
repos:
  - repo: https://github.com/pre-commit/mirrors-clang-format
    rev: v18.1.8
    hooks: [ { id: clang-format, types_or: [c, c++] } ]
```

``` yaml
# GitHub Actions：CI 检查格式
- run: |
    git ls-files '*.cpp' '*.hpp' '*.h' '*.c' | xargs clang-format --dry-run --Werror
```

见
[hooks](0470_Tools_Git_hooks.md)、[pre-commit](0117_Tools_Git_precommit.md)、[GitHub
Actions](0122_Tools_Github_actions.md)、[代码评审清单](0553_Programing_Review_Checklist.md)。

## 与其他格式化工具

| 语言                 | 工具                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------- |
| C/C++              | **clang-format**                                                                                        |
| Python             | `ruff format`、black，见 [ruff](0550_Programing_Lint_ruff.md)、[yapf](0093_Programing_Python_Tools_yapf.md) |
| JS/TS/CSS/Markdown | Prettier                                                                                                |
| Rust               | rustfmt                                                                                                 |
| Go                 | gofmt                                                                                                   |
| CMake              | cmake-format、`gersemi`                                                                                  |
| 通用                 | [EditorConfig](0552_Programing_Format_EditorConfig.md)（基础缩进/换行/编码）                                      |
| Markdown           | [markdownlint](0557_Doc_Markdown_markdownlint.md)、Prettier                                              |

[EditorConfig](0552_Programing_Format_EditorConfig.md)
管**最基础的缩进/行尾/编码**，clang-format
管**语言级排版**，两者互补，缩进设置应保持一致。

## 常见问题

1.  **格式化结果与预期不同**：`clang-format -style=file -dump-config`
    确认使用的配置；版本差异（不同 clang-format
    版本输出略有不同，团队固定版本，用 `pip install
    clang-format==18.1.8` 或容器）。
2.  **`.clang-format` 没生效**：必须放在文件所在目录或上级目录，且用 `-style=file`；`.vscode`
    设置里 `C_Cpp.clang_format_style: file`。
3.  **`#include` 顺序变化导致编译失败**：个别头文件有顺序依赖（如 `windows.h` 必须在前），用
    `IncludeCategories` 优先级或 `// clang-format off`。
4.  **行宽超长字符串被拆**：`BreakStringLiterals: false`。
5.  **与 clang-tidy 的修复冲突**：`.clang-tidy` 的 `FormatStyle: file`，见
    [clang-tidy](0548_Programing_Lint_clangtidy.md)。
6.  **想自定义风格细节**：`clang-format -style=... -dump-config` 找选项，官方文档
    *Clang-Format Style Options*。

## 相关文章

  - [EditorConfig](0552_Programing_Format_EditorConfig.md)
  - [clang-tidy](0548_Programing_Lint_clangtidy.md)
  - [hooks](0470_Tools_Git_hooks.md)
  - [代码风格
    checkpatch](https://junxnone.github.io/linux/#/0466_Driver_Dev_CodeStyle)
