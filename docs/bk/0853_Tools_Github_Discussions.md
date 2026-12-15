-----

| Title     | Tools Github Discussions                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:11Z`                               |
| Updated @ | `2026-12-15T10:02:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/853) |

-----

# Discussions 与 Wiki

GitHub 除了 Issues，还提供 **Discussions**（讨论区）与 **Wiki**（文档）两个社区与文档工具。合理分工能让
Issues 保持“可执行的任务清单”的定位。

## Discussions

Discussions 是仓库或组织级别的论坛，用于**不一定会变成任务**的交流。

| 适合放在 Discussions    | 适合放在 Issues |
| ------------------- | ----------- |
| 提问与求助（Q\&A）         | 明确的 bug 报告  |
| 想法与需求的初步讨论          | 已确认要做的功能任务  |
| 公告、版本说明             | 可指派、可关闭的工作项 |
| 展示作品（Show and tell） | 需要被追踪和关闭的事项 |
| 民意调查（Polls）         | —           |

### 开启与分类

`Settings → General → Features →
Discussions`。默认分类：Announcements、General、Ideas、Polls、Q\&A、Show
and tell。可以自定义分类，每个分类有类型：

  - **Open-ended**：开放式讨论。
  - **Question / Answer**：问答，可标记“最佳答案”。
  - **Announcement**：仅维护者可发起。
  - **Poll**：投票。

### 常用功能

  - 把 Issue 转成 Discussion，或把 Discussion 转成 Issue（讨论成熟、需要排期时）。
  - 置顶（Pin）重要讨论，标记已答复。
  - 给讨论加标签，通过 Discussion 模板（`.github/DISCUSSION_TEMPLATE/`）规范提问格式。
  - GraphQL API 访问，可做机器人。

## Wiki

每个仓库自带一个 Wiki，**本身就是一个独立的 Git 仓库**：

``` bash
git clone https://github.com/org/repo.wiki.git
```

  - 用 Markdown（或 AsciiDoc、Org 等）编写，页面即文件。
  - 通过 `_Sidebar.md`、`_Footer.md` 自定义侧栏和页脚。
  - 页面文件名即标题，空格用 `-` 代替：`Getting-Started.md`。
  - 可以本地编辑、批量修改、推送。

### 局限

| 局限       | 说明                      |
| -------- | ----------------------- |
| 无评审流程    | 不支持 Pull Request，直接推送生效 |
| 无版本与代码绑定 | 与源码分支、发布版本不对应           |
| 搜索能力弱    | 站内搜索有限，不适合大型文档          |
| 默认可见性    | 默认权限为仓库有写权限者可编辑（可限制）    |

## Wiki、README 还是文档站点

| 方案                                                   | 适合                    |
| ---------------------------------------------------- | --------------------- |
| README                                               | 简介、快速开始               |
| Wiki                                                 | 内部笔记、FAQ、非正式文档        |
| `docs/` + [GitHub Pages](0126_Tools_Github_Pages.md) | 需要评审、版本管理、正式发布的文档（推荐） |
| Discussions                                          | 社区交流、问答               |

文档放在仓库里（`docs/`），可以走 PR 评审并与代码同步，见
[docsify](0130_Tools_Github_Pages_docsify.md)。

## 相关内容

任务追踪见 [Issues
与标签](0479_Tools_Github_Issues.md)；仓库中的社区文件（`CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`、`SECURITY.md`）可放在
`.github/` 目录统一管理。

## Reference

  - [GitHub Docs - About
    discussions](https://docs.github.com/en/discussions/collaborating-with-your-community-using-discussions/about-discussions)
  - [GitHub Docs - About
    wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
