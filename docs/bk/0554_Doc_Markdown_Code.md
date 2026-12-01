-----

| Title     | Doc Markdown Code                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:28:38Z`                               |
| Updated @ | `2026-12-01T01:28:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/554) |

-----

# 代码块与语法高亮

Markdown 里展示代码有两种写法：**行内代码**与**围栏代码块**。GitHub、GitLab、VS
Code、docsify、Jekyll
等渲染器都会按**语言标识**做**语法高亮**。写好代码块是技术文档最基本的功夫。Markdown
概览见 [Markdown 概览](0135_Doc_Markdown.md)，文本格式见
[文本格式](0136_Doc_Markdown_Text.md)。

## 行内代码

用单个反引号包裹：

``` markdown
使用 `git status` 查看状态，变量 `count` 的类型是 `int`。
```

渲染：使用 `git status` 查看状态。若代码里含反引号，用**更多反引号**包裹并留空格：

``` markdown
`` 代码里有 ` 反引号 ``
```

## 围栏代码块（fenced code block）

用三个反引号（或三个波浪线 `~~~`）开始和结束，**开头后紧跟语言名**即可高亮：

```` markdown
```python
def hello(name: str) -> str:
    return f"Hello, {name}"
```
````

渲染效果：

``` python
def hello(name: str) -> str:
    return f"Hello, {name}"
```

| 写法                  | 说明                               |
| ------------------- | -------------------------------- |
| ` ```语言 ` … ` ``` ` | **推荐**，GFM 标准围栏                  |
| `~~~语言` … `~~~`     | 波浪线围栏，等价                         |
| 4 空格/Tab 缩进         | 传统缩进代码块，**无法指定语言**，不推荐           |
| 嵌套围栏                | 外层用比内层**更多**的反引号（4 个包 3 个），如本文示例 |

## 常用语言标识

| 语言         | 标识（任选）                                     | 语言         | 标识                                               |
| ---------- | ------------------------------------------ | ---------- | ------------------------------------------------ |
| Bash/Shell | `bash`、`sh`、`shell`、`zsh`                  | C          | `c`                                              |
| PowerShell | `powershell`、`ps1`                         | C++        | `cpp`、`c++`                                      |
| Python     | `python`、`py`                              | Java       | `java`                                           |
| JavaScript | `javascript`、`js`                          | TypeScript | `typescript`、`ts`                                |
| JSON       | `json`、`jsonc`（含注释）                        | YAML       | `yaml`、`yml`                                     |
| TOML       | `toml`                                     | INI        | `ini`                                            |
| HTML       | `html`                                     | CSS        | `css`                                            |
| SQL        | `sql`                                      | Go         | `go`                                             |
| Rust       | `rust`、`rs`                                | Makefile   | `makefile`、`make`                                |
| CMake      | `cmake`                                    | Dockerfile | `dockerfile`                                     |
| Diff/补丁    | `diff`                                     | 纯文本        | `text`、`plaintext`                               |
| Mermaid 图  | `mermaid`，见 [Mermaid](0242_Doc_Mermaid.md) | LaTeX 公式   | `math`，见 [数学公式 LaTeX](0555_Doc_Markdown_Math.md) |

不确定时用 `text`，避免错误的高亮；语言名**不区分大小写**，具体支持取决于渲染器（GitHub 使用 Linguist，docsify
使用 Prism，Jekyll 使用 Rouge）。

## 高亮 diff 与命令输出

``` diff
- old line
+ new line
  unchanged
```

用 `diff` 能清楚显示增删（红/绿），常用于展示补丁，见 [git diff](0277_Tools_Git_diff.md)、[git
与补丁](https://junxnone.github.io/linux/#/0467_Driver_Dev_Patch)。

**命令与输出分开写**：命令用 `bash`，输出用 `text`，不要把 `$` 提示符混进可复制的命令：

```` markdown
```bash
git log --oneline -3
```

```text
a1b2c3d fix: handle empty input
9f8e7d6 feat: add login
5c4b3a2 docs: update readme
```
````

交互会话要展示提示符时可用 `console`（` $  ` 提示符与输出自动区分）。

## 扩展功能（依渲染器而定）

| 功能         | 写法                                                   | 支持                                                                                                                           |
| ---------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **行号**     | 部分主题自动；Jekyll Rouge `{% highlight python linenos %}` | 视主题                                                                                                                          |
| **文件名标题**  | ` ```python title="app.py" `                         | MkDocs Material、Docusaurus、VitePress（见 [MkDocs](0565_Doc_Tools_MkDocs.md)、[VitePress](0568_Tools_Github_Pages_VitePress.md)） |
| 高亮指定行      | ` ```python {2,4-5} `                                | VitePress、Docusaurus、Prism 行高亮插件                                                                                             |
| **复制按钮**   | 主题/插件提供                                              | GitHub 自带；docsify 用 `docsify-copy-code` 或 [docsify-github-codeblock](https://github.com/junxnone/docsify-github-codeblock)   |
| 代码分组（tabs） | `::: code-group` / `=== "Python"`                    | VitePress / MkDocs Material                                                                                                  |
| 折叠         | HTML `<details>` 包裹                                  | 通用                                                                                                                           |
| 嵌入文件内容     | `<<< @/path.js` / `--8<-- "file"`                    | VitePress / MkDocs                                                                                                           |

```` html
<details>
<summary>点击展开完整示例</summary>

```bash
echo "long script..."
```

</details>
````

注意：`<details>` 内的代码块前后要**留空行**才能正常渲染。

## 排版建议

1.  **每个代码块都标语言**，缺失会失去高亮、有些 linter 会警告（MD040，见
    [markdownlint](0557_Doc_Markdown_markdownlint.md)）；
2.  代码块**不宜过长**，示例聚焦；长示例放链接或折叠；
3.  注释说明关键行；不要贴无关的完整文件；
4.  命令中的**占位符**用明显格式，如 `<your-token>`，并在文字里解释；
5.  **不要在代码块里放密钥/令牌**，见 [Git 配置](0112_Tools_Git_config.md)；
6.  保持**缩进一致**，Tab/空格混用会错位；
7.  行内路径、命令名、变量名统一用反引号，提高可读性；
8.  在表格单元格里的代码，竖线用 `\|` 转义，见 [表格](0138_Doc_Markdown_Table.md)。

## 常见问题

1.  **高亮不生效**：语言标识拼错；渲染器未启用该语言（docsify 需加载 Prism 语言组件）。
2.  **代码块里出现 \`\`\` 导致提前结束**：外层使用 4 个反引号或 `~~~`。
3.  **代码块在列表里错位**：缩进要与列表项文字对齐（通常 3 或 4 个空格），或在代码块前留空行。
4.  **Windows 换行导致代码块多空行**：保存为 LF，见 [CRLF 与
    LF](0145_X_CRLF.md)、[EditorConfig](0552_Programing_Format_EditorConfig.md)。
5.  **想在文档里展示 Markdown 源码**：用 `markdown` 语言标识并配合更长的外层围栏。

## 相关文章

  - [Markdown 概览](0135_Doc_Markdown.md)
  - [GFM 扩展语法](0556_Doc_Markdown_GFM.md)
  - [Mermaid](0242_Doc_Mermaid.md)
  - [数学公式 LaTeX](0555_Doc_Markdown_Math.md)
