-----

| Title     | Programing Format EditorConfig                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:37Z`                               |
| Updated @ | `2026-12-01T01:22:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/552) |

-----

# EditorConfig

团队里有人用 VS Code、有人用 Vim、有人用 CLion，有人 Windows 有人 Linux：缩进是 Tab 还是 4 空格、行尾是
`LF` 还是 `CRLF`、文件末尾有没有换行、编码是不是 UTF-8——这些**最基础的格式**不一致，会造成无意义的 diff
与评审噪声。**EditorConfig** 用一个 **`.editorconfig`**
文件声明这些约定，**几乎所有编辑器/IDE 都能读取**，在保存时自动应用。

## 工作方式

``` mermaid
flowchart LR
    F[".editorconfig 提交到仓库 由根目录向上查找 root equals true 停止"] --> E["编辑器 或 插件 读取"]
    E --> A["打开 或 保存文件时 自动设置 缩进 行尾 编码 末尾换行 去除行尾空白"]
```

图中：编辑器打开文件时，从文件所在目录逐级**向上查找** `.editorconfig`，直到遇到 `root =
true`；匹配的节（section）里的设置会应用到该文件，所以整个仓库的所有人、所有编辑器行为一致。

## 示例

``` ini
# .editorconfig
root = true                              # 不再向上层目录查找

[*]
charset = utf-8
end_of_line = lf                         # 统一 LF，见 CRLF 与 LF
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4

[*.{js,ts,json,yml,yaml,html,css}]
indent_size = 2

[*.md]
trim_trailing_whitespace = false         # Markdown 行尾两个空格表示换行

[Makefile]                               # Make 必须用 Tab，见 Makefile 规则
indent_style = tab

[*.{bat,cmd,ps1}]
end_of_line = crlf                       # Windows 脚本

[*.{c,h,cpp,hpp,cc}]
indent_size = 4
max_line_length = 100

[linux/**.[ch]]
indent_style = tab
indent_size = 8                          # 内核风格
```

## 属性

| 属性                         | 取值                                               | 作用                          |
| -------------------------- | ------------------------------------------------ | --------------------------- |
| `root`                     | `true`                                           | 顶部，停止向上查找                   |
| `indent_style`             | `space` / `tab`                                  | 缩进用空格还是 Tab                 |
| `indent_size`              | 数字 / `tab`                                       | 缩进宽度                        |
| `tab_width`                | 数字                                               | Tab 显示宽度（默认同 `indent_size`） |
| `end_of_line`              | `lf` / `cr` / `crlf`                             | 行尾符                         |
| `charset`                  | `utf-8` / `utf-8-bom` / `latin1` / `utf-16be/le` | 编码                          |
| `trim_trailing_whitespace` | `true` / `false`                                 | 删除行尾空白                      |
| `insert_final_newline`     | `true` / `false`                                 | 文件末尾保留一个换行                  |
| `max_line_length`          | 数字 / `off`                                       | 行宽（部分编辑器用于折行提示）             |

**节名使用通配符**：`*` 任意字符（不含 `/`）、`**` 任意路径、`?`、`{a,b}` 选项、`[abc]`
字符集；后面的节**覆盖**前面的同名属性。

## 编辑器支持

| 编辑器                                     | 支持方式                                                                             |
| --------------------------------------- | -------------------------------------------------------------------------------- |
| **VS Code**                             | 安装 EditorConfig 扩展，见 [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)          |
| **JetBrains 系**（CLion、PyCharm、IntelliJ） | **内置支持**，见 [CLion](0492_Tools_IDE_CLion.md)、[PyCharm](0493_Tools_IDE_PyCharm.md) |
| **Visual Studio**                       | 内置                                                                               |
| Vim/Neovim                              | `editorconfig-vim` 插件或 Neovim 内置（0.9+），见 [Vim 配置与插件](0491_Tools_Vim_Config.md)   |
| Emacs / Sublime / Atom / Notepad++      | 插件                                                                               |
| GitHub 网页编辑器                            | 部分尊重                                                                             |

## 与其他格式化工具的分工

| 层面                    | 工具                                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **最基础**：缩进、行尾、编码、末尾换行 | **EditorConfig**                                                                                                    |
| 语言级排版（空格、换行、括号、导入排序）  | [clang-format](0551_Programing_Format_clangformat.md)、`ruff format`、Prettier，见 [ruff](0550_Programing_Lint_ruff.md) |
| 提交前强制                 | [hooks](0470_Tools_Git_hooks.md)、[pre-commit](0117_Tools_Git_precommit.md)                                          |
| Git 换行转换              | `.gitattributes`（`* text=auto eol=lf`），见 [CRLF 与 LF](0145_X_CRLF.md)、[.gitignore](0458_Tools_Git_ignore.md)         |
| CI 校验                 | `editorconfig-checker`                                                                                              |

注意：多个工具的缩进/行宽设置要**保持一致**（例如 `.editorconfig` 的 `indent_size=4` 与
`.clang-format` 的
`IndentWidth: 4`），否则保存后又被另一个工具改回来。大多数格式化器（Prettier、ruff、clang-format
部分）会读取 `.editorconfig` 作为默认值。

## 校验

``` bash
npm install -g editorconfig-checker            # 或 pip install editorconfig-checker
editorconfig-checker                           # 检查整个仓库是否符合 .editorconfig
ec -exclude '^vendor/|\.min\.js$'
```

``` yaml
# GitHub Actions
- uses: editorconfig-checker/action-editorconfig-checker@main
- run: editorconfig-checker
```

``` yaml
# .pre-commit-config.yaml
- repo: https://github.com/editorconfig-checker/editorconfig-checker.python
  rev: 3.0.3
  hooks: [ { id: editorconfig-checker } ]
```

## 常见问题

1.  **没有生效**：编辑器未装插件；`.editorconfig` 位置不对；节名通配不匹配；被上层带 `root = true`
    的文件截断。
2.  **CRLF 与 LF 混乱**：同时设置 `.editorconfig` 的 `end_of_line = lf` 与
    `.gitattributes`；Windows 的 Git 用 `core.autocrlf` 要与之协调，见 [CRLF 与
    LF](0145_X_CRLF.md)、[Git 配置](0112_Tools_Git_config.md)。
3.  **Markdown 行尾空格被删除**：该节 `trim_trailing_whitespace = false`，见
    [markdownlint](0557_Doc_Markdown_markdownlint.md)。
4.  **子目录需要不同风格**：在子目录再放一个 `.editorconfig`，或用路径节。
5.  **只对新文件有效**：EditorConfig 保存时才应用到被编辑的文件；批量调整已有文件需要格式化工具或脚本。

## 相关文章

  - [clang-format](0551_Programing_Format_clangformat.md)
  - [ruff](0550_Programing_Lint_ruff.md)
  - [CRLF 与 LF](0145_X_CRLF.md)
  - [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)
