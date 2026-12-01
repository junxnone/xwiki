-----

| Title     | Doc Markdown GFM                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:28:49Z`                               |
| Updated @ | `2026-12-01T01:28:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/556) |

-----

# GFM 扩展语法

**GFM（GitHub Flavored Markdown）**是 GitHub 在 **CommonMark**
规范之上增加的一组扩展语法，已被 GitLab、VS
Code、docsify、Typora 等广泛采用，是日常 Markdown 的**事实标准**。基础语法见 [Markdown
概览](0135_Doc_Markdown.md)、[文本格式](0136_Doc_Markdown_Text.md)、[列表](0137_Doc_Markdown_List.md)、[表格](0138_Doc_Markdown_Table.md)、[图像](0139_Doc_Markdown_Image.md)。

## 规范层次

``` mermaid
flowchart LR
    M["原始 Markdown Gruber 2004 歧义多"] --> C["CommonMark 严格统一的规范"]
    C --> G["GFM 加表格 任务列表 删除线 自动链接 围栏代码块"]
    G --> P["各平台再扩展 GitHub 警示 公式 Mermaid 脚注"]
```

图中：Markdown 原版规范模糊，**CommonMark** 给出严格规范；**GFM**
在其上增加常用扩展；各平台再各自添加私有功能，因此"写一份文档处处一致"要谨慎使用平台特有语法。

## GFM 核心扩展

### 表格

``` markdown
| 名称 | 类型 | 说明 |
| :-- | :-: | --: |
| id | int | 左对齐 |
| name | str | 居中 |
```

`:--` 左对齐、`:-:` 居中、`--:` 右对齐；单元格里的 `|` 要写 `\|`，详见
[表格](0138_Doc_Markdown_Table.md)。

### 任务列表

``` markdown
- [x] 已完成
- [ ] 待办
  - [ ] 嵌套子任务
```

  - [x] 已完成
  - [ ] 待办

GitHub 的 Issue/PR 中任务列表**可点击勾选**，并显示进度（`2 of 5`），[Issues 与
Projects](0479_Tools_Github_Issues.md) 的清单与 RoadMap 即用此语法。

### 删除线与自动链接

``` markdown
~~删除线~~ 与 https://example.com 自动识别为链接，也包括 www.example.com 与 邮箱 a@b.com。
```

### 围栏代码块

见 [代码块与语法高亮](0554_Doc_Markdown_Code.md)。

## GitHub 专有语法

| 功能              | 写法                                                            | 说明                                                 |
| --------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| **提及**          | `@user`、`@org/team`                                           | 通知对应用户/团队                                          |
| **引用 Issue/PR** | `#123`、`org/repo#123`                                         | 自动链接并交叉引用                                          |
| **提交引用**        | `a1b2c3d`（7+ 位 SHA）                                           | 自动变成提交链接                                           |
| **关闭关键字**       | `Closes #123`、`Fixes #123`、`Resolves #123`                    | PR 合并时关闭 issue                                     |
| **Emoji**       | `:+1:` `:rocket:`                                             | 见 [GitHub Emoji](0160_Doc_Markdown_GithubEmoji.md) |
| **警示块（Alerts）** | `> [!NOTE]`、`[!TIP]`、`[!IMPORTANT]`、`[!WARNING]`、`[!CAUTION]` | 带图标的醒目提示                                           |
| **脚注**          | `文字[^1]` 与 `[^1]: 说明`                                         | 页底注释                                               |
| **折叠**          | `<details><summary>标题</summary>…</details>`                   | 折叠区                                                |
| **数学公式**        | `$x^2$`、`$$…$$`                                               | 见 [数学公式 LaTeX](0555_Doc_Markdown_Math.md)          |
| **Mermaid 图**   | ` ```mermaid `                                                | 见 [Mermaid](0242_Doc_Mermaid.md)                   |
| **相对链接**        | `[文章](../docs/a.md)`                                          | 仓库内相对路径                                            |
| **图片大小/并排**     | HTML `<img width=...>`、`<picture>`（深浅色）                       | Markdown 不支持尺寸                                     |
| **文件引用**        | 评论中粘贴 `…/blob/main/a.py#L10-L20`                              | 自动嵌入代码片段                                           |
| **颜色预览**        | `` `#ff0000` ``                                               | 行内代码里的颜色值显示色块                                      |
| **目录**          | 文件右上角 Outline（自动）                                             | 由标题生成                                              |

警示块示例：

``` markdown
> [!NOTE]
> 补充信息，用户应该知道。

> [!WARNING]
> 需要立即注意的风险。
```

> \[\!NOTE\] 补充信息，用户应该知道。

> \[\!WARNING\] 需要立即注意的风险。

## 标题锚点与目录

GitHub 为每个标题自动生成锚点：**小写、空格变 `-`、去掉标点**：

``` markdown
## 安装与配置      →  #安装与配置
## Getting Started →  #getting-started

[跳到安装](#安装与配置)
```

用于文内跳转与自动生成目录（Pandoc `--toc`，见 [生成目录
TOC](0273_Doc_Tools_pandoc_mdtoc.md)）；**docsify/Jekyll 的锚点规则不同**（docsify
路由为 `#/page?id=标题`），站内链接优先用文件相对路径。

## 平台差异（可移植性）

| 语法            | GitHub | GitLab | docsify                                             | VS Code 预览 | Pandoc      |
| ------------- | ------ | ------ | --------------------------------------------------- | ---------- | ----------- |
| 表格、任务列表、删除线   | ✔      | ✔      | ✔                                                   | ✔          | ✔（`gfm` 扩展） |
| 警示块 `[!NOTE]` | ✔      | ✔（新版）  | 需插件                                                 | ✔          | 部分          |
| Mermaid       | ✔      | ✔      | 需插件，见 [docsify](0130_Tools_Github_Pages_docsify.md) | 扩展         | 需过滤器        |
| 数学公式          | ✔      | ✔      | 需插件                                                 | ✔          | ✔           |
| 脚注            | ✔      | ✔      | 需插件                                                 | ✔          | ✔           |
| 原始 HTML       | 部分（清理） | 部分     | ✔                                                   | ✔          | ✔           |

写给多平台使用的文档，**坚持核心 GFM**，把平台特有功能当作"增强"，缺失时不影响理解。

## 编写习惯与检查

  - 标题层级**不跳级**（`#` → `##` → `###`），每页一个 `#`；
  - 列表缩进**一致**（2 或 4 空格），嵌套代码块与列表对齐；
  - 段落间空一行；硬换行用行尾两个空格或 `<br>`；
  - 链接用**相对路径**指向仓库内文章，不用绝对 URL/docsify 路由；
  - 用 [markdownlint](0557_Doc_Markdown_markdownlint.md)
    自动检查以上规则，在编辑器/CI/钩子中运行，见
    [hooks](0470_Tools_Git_hooks.md)。

## 常见问题

1.  **表格不显示**：表头下的分隔行缺失，列数不一致，或表格前没有空行。
2.  **任务列表不可点**：只有 Issue/PR/评论中可交互，文件里只是静态显示。
3.  **自动链接误把 `http://localhost` 识别**：用反引号包裹。
4.  **`#123` 在仓库文件里不链接**：自动引用只在 Issue/PR/评论与提交信息中生效，文件里写完整 URL。
5.  **文档在 GitHub 正常，在站点上不对**：站点生成器（docsify/Jekyll）不完全等同 GFM，见
    [docsify](0130_Tools_Github_Pages_docsify.md)、[jekyll](0129_Tools_Github_Pages_jekyll.md)。
6.  **脚注/警示块不渲染**：渲染器版本或插件缺失。

## 相关文章

  - [Markdown 概览](0135_Doc_Markdown.md)
  - [代码块与语法高亮](0554_Doc_Markdown_Code.md)
  - [markdownlint](0557_Doc_Markdown_markdownlint.md)
  - [表格](0138_Doc_Markdown_Table.md)
