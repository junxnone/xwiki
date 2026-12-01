-----

| Title     | Doc Markdown markdownlint                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:28:54Z`                               |
| Updated @ | `2026-12-01T01:28:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/557) |

-----

# markdownlint

**markdownlint** 是 Markdown
的**风格与结构检查器**：标题层级是否跳级、列表缩进是否一致、代码块有没有指定语言、行尾有没有多余空格、链接是否有效。团队文档用它统一写法，让文档与代码一样可自动检查。核心是
David Anson 的 **markdownlint**（Node），命令行版本 **markdownlint-cli2**，另有 Ruby
版 `mdl`。语法基础见 [Markdown 概览](0135_Doc_Markdown.md)、[GFM
扩展语法](0556_Doc_Markdown_GFM.md)。

## 安装与使用

``` bash
npm install -g markdownlint-cli2            # 推荐；或 npx markdownlint-cli2 "**/*.md"，见 npm
markdownlint-cli2 "**/*.md" "#node_modules"           # 检查所有 md，# 开头表示排除
markdownlint-cli2 --fix "docs/**/*.md"                # 自动修复可修复的问题
markdownlint README.md                                # 旧版 markdownlint-cli
```

``` text
docs/a.md:12 MD022/blanks-around-headings Headings should be surrounded by blank lines [Expected: 1; Actual: 0; Below]
docs/a.md:30:81 MD013/line-length Line length [Expected: 80; Actual: 120]
docs/a.md:45 MD040/fenced-code-language Fenced code blocks should have a language specified
```

输出格式：`文件:行[:列] 规则ID/规则名 说明`。规则 ID `MDxxx` 用于配置与抑制。

## 常用规则

| 规则            | 名称                              | 说明                                                                     |
| ------------- | ------------------------------- | ---------------------------------------------------------------------- |
| MD001         | heading-increment               | 标题**不跳级**（`#` 后不能直接 `###`）                                             |
| MD003         | heading-style                   | 标题风格一致（ATX `#` 或 setext）                                               |
| MD004         | ul-style                        | 无序列表标记一致（`-`/`*`/`+`）                                                  |
| MD007         | ul-indent                       | 列表缩进宽度                                                                 |
| MD009         | no-trailing-spaces              | 行尾不能有空格                                                                |
| MD010         | no-hard-tabs                    | 不用 Tab                                                                 |
| MD012         | no-multiple-blanks              | 不连续多个空行                                                                |
| MD013         | line-length                     | 行宽（默认 80，**中文/长链接文档常关闭**）                                              |
| MD022         | blanks-around-headings          | 标题前后有空行                                                                |
| MD024         | no-duplicate-heading            | 标题重复（同级）                                                               |
| MD025         | single-h1                       | 只能有一个一级标题                                                              |
| MD031 / MD032 | blanks-around-fences / lists    | 代码块、列表前后空行                                                             |
| MD033         | no-inline-html                  | 禁止内联 HTML（`<details>`、`<br>` 常需放行）                                     |
| MD034         | no-bare-urls                    | 裸 URL 应写成 `<url>` 或链接                                                  |
| MD036         | no-emphasis-as-heading          | 不用加粗代替标题                                                               |
| MD040         | fenced-code-language            | 围栏代码块**必须标语言**，见 [代码块与语法高亮](0554_Doc_Markdown_Code.md)                 |
| MD041         | first-line-heading              | 文件第一行应为一级标题                                                            |
| MD047         | single-trailing-newline         | 文件以单个换行结尾（与 [EditorConfig](0552_Programing_Format_EditorConfig.md) 一致） |
| MD051         | link-fragments                  | 页内锚点链接有效                                                               |
| MD055/MD056   | table-pipe-style / column-count | 表格竖线风格与列数一致，见 [表格](0138_Doc_Markdown_Table.md)                         |

## 配置

`.markdownlint-cli2.yaml`（或 `.markdownlint.json`/`.markdownlint.yaml`）：

``` yaml
# .markdownlint-cli2.yaml
config:
  default: true
  MD013: false                       # 关闭行宽限制（中文/长表格）
  MD033:
    allowed_elements: [details, summary, br, img, kbd]     # 允许这些 HTML 元素
  MD024:
    siblings_only: true              # 只禁止同一级下的重复标题
  MD041: false                       # 不强制首行为 H1（如有 front matter/徽章）
  MD007: { indent: 2 }
  MD046: { style: fenced }           # 代码块风格：围栏
globs:
  - "docs/**/*.md"
ignores:
  - "node_modules/**"
  - "docs/bk/**"                     # 自动生成的备份
```

配置语法见 [YAML](0140_Doc_YAML.md)。行内抑制：

``` markdown
<!-- markdownlint-disable MD033 -->
<img src="a.png" width="200">
<!-- markdownlint-enable MD033 -->

<!-- markdownlint-disable-next-line MD013 -->
这是一行特别长的需要保留的内容……
```

## 编辑器与 CI

| 位置             | 做法                                                                                                                                |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **VS Code**    | 安装 *markdownlint* 扩展（`DavidAnson.vscode-markdownlint`），实时下划线提示，`Ctrl+.` 快速修复；见 [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md) |
| **Neovim/Vim** | ALE 或 nvim-lint 集成，见 [Vim 配置与插件](0491_Tools_Vim_Config.md)                                                                        |
| **提交前钩子**      | pre-commit：见下，见 [hooks](0470_Tools_Git_hooks.md)                                                                                  |
| **CI**         | GitHub Action，PR 里给出注释                                                                                                            |

``` yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/DavidAnson/markdownlint-cli2
    rev: v0.14.0
    hooks: [ { id: markdownlint-cli2, args: [--fix] } ]
```

``` yaml
# .github/workflows/docs.yml
- uses: DavidAnson/markdownlint-cli2-action@v16
  with: { globs: "docs/**/*.md" }
```

工作流写法见 [workflow 语法](0483_Tools_Github_actions_Syntax.md)、[GitHub
Actions](0122_Tools_Github_actions.md)、[pre-commit](0117_Tools_Git_precommit.md)。

## 与其他文档检查工具

| 工具                               | 检查内容                                          |
| -------------------------------- | --------------------------------------------- |
| **markdownlint**                 | Markdown **结构与风格**                            |
| **Prettier**                     | 自动**格式化**（表格对齐、换行），可与 markdownlint 配合（关闭冲突规则） |
| **lychee / markdown-link-check** | **链接有效性**（死链检测）                               |
| **Vale / textlint / write-good** | **文字**风格与术语（英语/中文标点、术语表）                      |
| **cspell / codespell**           | 拼写检查                                          |
| **remark-lint**                  | 基于 AST 的另一套规则体系                               |
| Pandoc                           | 转换时的警告，见 [Pandoc](0268_Doc_Tools_pandoc.md)   |

``` bash
npx lychee --offline "docs/**/*.md"             # 链接检查（lychee 为 Rust 工具）
npx prettier --check "docs/**/*.md"
```

## 常见问题

1.  **规则太严格**：从 `default: true` 起，逐条关闭不适合的（MD013、MD033、MD041 最常被关）。
2.  **中文文档行宽**：关闭 MD013，或设置较大 `line_length`/`code_blocks: false`。
3.  **自动生成的文档被检查**：用 `ignores` 排除（如本仓库 `docs/bk`）。
4.  **`--fix` 改动大**：先单独提交一个"格式化提交"，见
    [提交信息规范](0469_Tools_Git_ConventionalCommits.md)。
5.  **与 Prettier 冲突**：Prettier 管排版，markdownlint 只启用结构类规则。
6.  **想检查站点构建**：配合
    [MkDocs](0565_Doc_Tools_MkDocs.md)/[VitePress](0568_Tools_Github_Pages_VitePress.md)
    的 `--strict` 构建发现坏链接。

## 相关文章

  - [GFM 扩展语法](0556_Doc_Markdown_GFM.md)
  - [代码块与语法高亮](0554_Doc_Markdown_Code.md)
  - [EditorConfig](0552_Programing_Format_EditorConfig.md)
  - [pre-commit](0117_Tools_Git_precommit.md)
