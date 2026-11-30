-----

| Title     | Tools Github Issues                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:38Z`                               |
| Updated @ | `2026-11-30T19:31:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/479) |

-----

# Issues 与 Projects

**Issue** 是 GitHub 上跟踪"**一件事**"的单元：bug、需求、任务、讨论。**Projects** 则把 issue 与
PR 组织成**看板/表格/路线图**，用来排期与追踪进度。两者结合可替代轻量级的项目管理工具（Jira、Trello）。本 wiki
的所有文章也是用 issue 管理的，见 [GitHub 概览](0259_Tools_Github.md)。

## Issue 基础

``` mermaid
flowchart LR
    A["创建 Issue 标题 描述 标签 负责人"] --> B["讨论 评论 指派"]
    B --> C["PR 关联 Closes 编号"]
    C --> D["PR 合并 自动关闭 Issue"]
    B --> E["手动关闭 完成或不做"]
```

图中：一个 issue 的生命周期——创建、讨论、由 PR 解决并**自动关闭**（提交/PR 描述中写 `Closes
#123`、`Fixes #123`），或手动关闭。

| 要素                 | 作用                                                                 |
| ------------------ | ------------------------------------------------------------------ |
| 标题与描述              | 一句话说清问题；描述含复现步骤、预期/实际、环境                                           |
| **Labels（标签）**     | 分类：`bug`、`enhancement`、`documentation`、`good first issue`、优先级 `p0` |
| **Assignees**      | 负责人                                                                |
| **Milestone（里程碑）** | 关联版本/迭代，显示完成进度                                                     |
| **Projects**       | 加入看板，追踪状态                                                          |
| 引用                 | `#123` 引用 issue/PR；`@user` 提及；`org/repo#123` 跨仓库                   |
| 关键字                | `Closes/Fixes/Resolves #123` 在 PR 合并时关闭 issue                      |
| 任务列表               | `- [ ] 子任务` 在 issue 中形成清单，进度显示 `2 of 5`                            |
| 订阅/通知              | Watch、@提及、自动订阅                                                     |

## Issue 模板

在 `.github/ISSUE_TEMPLATE/` 放模板，规范报告格式：

``` yaml
# .github/ISSUE_TEMPLATE/bug_report.yml
name: Bug 报告
description: 报告一个问题
labels: ["bug", "triage"]
body:
  - type: textarea
    id: what
    attributes:
      label: 发生了什么？
      placeholder: 描述问题与预期行为
    validations:
      required: true
  - type: input
    id: version
    attributes:
      label: 版本号
  - type: dropdown
    id: os
    attributes:
      label: 操作系统
      options: [Windows, Linux, macOS]
  - type: textarea
    id: logs
    attributes:
      label: 日志
      render: shell
```

`config.yml` 可禁用空白 issue 并添加外部链接（如"提问请去讨论区"）。模板（表单）的语法是
[YAML](0140_Doc_YAML.md)；`CONTRIBUTING.md` 与 `SECURITY.md`
说明参与方式与安全问题上报。

## 标签与分类实践

| 类别    | 示例标签                                                       |
| ----- | ---------------------------------------------------------- |
| 类型    | `bug`、`feature`、`docs`、`question`、`chore`                  |
| 优先级   | `p0 紧急`、`p1`、`p2`                                          |
| 状态    | `triage`（待分类）、`needs-info`、`blocked`、`wontfix`、`duplicate` |
| 难度/范围 | `good first issue`、`help wanted`、`area/api`                |

关键是**数量少而一致**；用自动化（Actions）按文件路径/关键字自动打标，见 [GitHub
Actions](0122_Tools_Github_actions.md)。命令行管理见 [gh
CLI](0478_Tools_Github_CLI.md)。

## Projects（新版 Projects）

``` mermaid
flowchart LR
    T["Todo"] --> D["In Progress"] --> R["In Review"] --> C["Done"]
```

图中：看板的典型列；卡片是 issue/PR，拖动即更新**状态字段**；Projects 本质是**带自定义字段的表格**，可有多种视图。

| 视图               | 用途                                     |
| ---------------- | -------------------------------------- |
| **Board（看板）**    | 按状态分列，拖拽流转                             |
| **Table（表格）**    | 类似电子表格，可排序/过滤/分组，增删自定义字段（优先级、估点、迭代、日期） |
| **Roadmap（路线图）** | 按日期/迭代的时间轴                             |

| 功能                 | 说明                                 |
| ------------------ | ---------------------------------- |
| 自定义字段              | 单选、数字、日期、迭代（Sprint）                |
| **自动化（Workflows）** | 加入项目时设为 Todo；PR 合并后设为 Done；归档已关闭项目 |
| 跨仓库                | 一个 Project 可聚合多个仓库的 issue/PR       |
| 洞察（Insights）       | 图表统计进度、燃尽                          |
| 草稿项（Draft）         | 不想建 issue 的临时条目                    |
| API                | GraphQL 管理，Actions 自动同步            |

## 日常工作流

1.  **收集**：用户/团队提 issue（使用模板）。
2.  **分诊（triage）**：打标签、指派、设优先级、关联里程碑；不清楚的标 `needs-info`。
3.  **计划**：把本迭代的 issue 加入 Project，设迭代与估点。
4.  **开发**：分支名带 issue 号（`feat/123-login`），PR 里 `Closes #123`，见 [Pull
    Requests](0301_Tools_Github_PullRequests.md)。
5.  **评审与合并**：见 [Code Review](0480_Tools_Github_CodeReview.md)，合并后 issue
    自动关闭，看板卡片自动移到 Done。
6.  **回顾**：看里程碑完成情况，发布版本，见 [Releases](0481_Tools_Github_Releases.md)。

## 把 Issue 当作文档源

像本 wiki 一样，把 issue 作为**内容源**：用 Actions 在 issue 创建/编辑时自动导出成 Markdown
文档并提交，实现"在网页上写、自动发布成站点"，见 [GitHub
Pages](0126_Tools_Github_Pages.md)、[docsify](0130_Tools_Github_Pages_docsify.md)。

## 常见问题

1.  **Issue 与 Discussions 区别**：issue 是可执行、可关闭的工作项；Discussions
    用于提问、想法与社区讨论。
2.  **`Closes #123` 没有关闭**：PR 必须合并到**默认分支**才触发；关键字格式要正确。
3.  **想批量处理 issue**：[gh CLI](0478_Tools_Github_CLI.md) 或 GraphQL；也可用
    Actions 的 `stale` 自动关闭长期无响应 issue。
4.  **标签乱**：定期整理，使用标签描述与颜色规范；导入/导出标签用 `gh label`。
5.  **私有项目需求**：Project 可设为私有、组织级。
6.  **Issue 迁移**：`Transfer issue` 在仓库间转移，保留评论。

## 相关文章

  - [gh CLI](0478_Tools_Github_CLI.md)
  - [Code Review](0480_Tools_Github_CodeReview.md)
  - [Pull Requests](0301_Tools_Github_PullRequests.md)
  - [GitHub 概览](0259_Tools_Github.md)
