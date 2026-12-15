-----

| Title     | Tools Git DocsCollab                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:11Z`                               |
| Updated @ | `2026-12-15T10:02:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/881) |

-----

# Git 与 Markdown 文档协作

用 Git 管理文档（“Docs as Code”）：文档和代码一样放在仓库中，通过分支、Pull Request 评审、CI
检查与自动发布来协作。适合技术文档、知识库、博客、规范与设计文档。

## 为什么用 Git 管文档

| 优势     | 说明                    |
| ------ | --------------------- |
| 版本历史   | 每次修改可追溯，随时回退          |
| 评审流程   | 通过 PR 评论、批准后合并，提高质量   |
| 与代码同步  | 代码改动与文档更新放在同一个 PR     |
| 自动化    | 拼写、链接、格式检查，自动构建发布     |
| 离线与可迁移 | 纯文本 Markdown，不被某个平台锁定 |

局限：非技术成员上手有门槛；二进制文档（Word、PDF）无法有意义地 diff。

## 仓库结构建议

    repo/
    ├── docs/
    │   ├── index.md
    │   ├── guide/
    │   └── images/
    ├── README.md
    ├── .github/workflows/docs.yml
    └── mkdocs.yml / .vitepress/ / _sidebar.md

  - 图片放在 `docs/images/`，用相对路径引用，大文件使用 [Git LFS](0473_Tools_Git_LFS.md)。
  - 文件名使用小写与连字符，避免空格与大小写问题，见
    [大小写敏感与文件重命名](0796_Tools_Git_CaseRename.md)。

## 让 Git 更好地处理文本

Markdown 一段话常写在一行，修改一个词会让整行变化，diff 难读。可以：

  - **一句一行**（semantic line breaks）：每句话独立成行，diff 精确到句子。
  - 使用单词级 diff：

<!-- end list -->

``` bash
git diff --word-diff
git diff --color-words
```

  - 统一换行符，避免假改动，见 [换行符与权限造成的假改动](0848_Tools_Git_FalseDiff.md)。
  - 在 `.gitattributes` 里指定 Markdown 的 diff 驱动：`*.md diff=markdown`。

## 质量保障

| 检查          | 工具                          |
| ----------- | --------------------------- |
| Markdown 格式 | markdownlint                |
| 拼写          | codespell、cspell、Vale（风格检查） |
| 死链          | lychee、markdown-link-check  |
| 代码块可运行性     | 在 CI 里执行示例                  |
| 术语一致性       | Vale 自定义词表                  |

可以放入 pre-commit 与 CI，见 [提交前检查](0827_Tools_Git_PreCommitChecks.md)。

## 评审与协作流程

1.  创建分支修改文档，提交 PR。
2.  评审者使用 Suggested changes 直接提出修改，见 [Code Review
    与评论建议](0480_Tools_Github_CodeReview.md)。
3.  CI 检查通过，预览站点（PR preview）可供查看渲染效果。
4.  合并后自动构建并发布。

针对非开发者，可使用 GitHub 网页编辑器（按 `.` 打开 github.dev）或在文档页面放“编辑此页”链接。

## 发布

| 方式                                 | 说明                                                                 |
| ---------------------------------- | ------------------------------------------------------------------ |
| GitHub Pages + docsify             | 无需构建，直接渲染 Markdown，见 [docsify](0130_Tools_Github_Pages_docsify.md) |
| MkDocs / VitePress / Hugo / Sphinx | 构建静态站点，见 [Actions 部署 Pages](0861_Tools_Github_Pages_Actions.md)    |
| 平台自带 Wiki                          | 简单，但无评审，见 [Discussions 与 Wiki](0853_Tools_Github_Discussions.md)   |

## 版本化文档

产品有多个版本时，文档也要有版本：

  - 每个发布分支维护一份文档，见 [发布分支与热修复](0812_Tools_Git_ReleaseBranch.md)。
  - 或使用工具的多版本支持（mike for MkDocs、Docusaurus versioning）。

## 一种“Issue 驱动”的写作流程

有些仓库让文章在 Issue 中撰写、再由工作流同步成 Markdown 文件，文档的历史由 Issue
编辑记录和提交共同保留，适合在网页里直接协作、不需要本地 Git
环境的写作场景。这类同步是单向的，需要注意直接修改生成的文件会被覆盖。自动提交的实现细节见
[自动同步与机器人提交](0875_Tools_Git_BotCommit.md)。

## Reference

  - [Write the Docs - Docs as
    Code](https://www.writethedocs.org/guide/docs-as-code/)
  - [Google developer documentation style
    guide](https://developers.google.com/style)
