-----

| Title     | Tools Github actions Triggers                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:58:41Z`                               |
| Updated @ | `2026-12-15T10:02:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/869) |

-----

# 触发条件与事件

GitHub Actions 的工作流由\*\*事件（event）\*\*触发。`on:`
字段决定什么时候运行、对哪些分支/路径/标签生效。写对触发条件能避免无谓的运行，也能避免“该跑的没跑”。基础语法见
[workflow 语法](0483_Tools_Github_actions_Syntax.md)。

## 常用事件

| 事件                         | 触发时机                                                            |
| -------------------------- | --------------------------------------------------------------- |
| `push`                     | 推送提交、创建标签                                                       |
| `pull_request`             | PR 打开、同步（新提交）、重新打开                                              |
| `pull_request_target`      | 同上，但**在目标仓库的上下文**运行，有写权限与 Secrets，需非常小心                         |
| `workflow_dispatch`        | 手动在界面或 API 触发，可带输入参数                                            |
| `schedule`                 | 按 cron 定时                                                       |
| `release`                  | 创建、发布 Release                                                   |
| `issues` / `issue_comment` | Issue 与评论变化                                                     |
| `workflow_run`             | 另一个工作流完成时                                                       |
| `workflow_call`            | 被其他工作流调用，见 [复用 workflow](0870_Tools_Github_actions_Reusable.md) |
| `repository_dispatch`      | 外部系统通过 API 触发                                                   |

## 过滤：分支、标签、路径

``` yaml
on:
  push:
    branches: [main, "release/**"]
    tags: ["v*.*.*"]
    paths:
      - "src/**"
      - "package.json"
      - "!**.md"          # 排除
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
```

要点：

  - `branches` 与 `tags` 同时存在时，满足**任一**即触发（分别匹配分支推送与标签推送）。
  - `paths` 与 `branches` 同时存在时，需要**同时满足**。
  - `branches-ignore`、`paths-ignore` 与对应的正向过滤器**不能同时使用**，改用 `!` 排除。
  - `paths` 过滤对标签推送不生效。
  - `pull_request` 默认类型是 `opened`、`synchronize`、`reopened`。

## 手动触发与输入

``` yaml
on:
  workflow_dispatch:
    inputs:
      env:
        description: 部署环境
        type: choice
        options: [staging, production]
        required: true
      dry_run:
        type: boolean
        default: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: echo "deploy to ${{ inputs.env }} (dry=${{ inputs.dry_run }})"
```

命令行触发：

``` bash
gh workflow run deploy.yml -f env=staging -f dry_run=false
```

注意：`workflow_dispatch` 的工作流文件必须已存在于**默认分支**，界面按钮才会出现。

## 定时触发

``` yaml
on:
  schedule:
    - cron: "0 2 * * 1-5"      # 工作日 UTC 02:00
```

  - 时间是 **UTC**，北京时间要减 8 小时。
  - 只在**默认分支**上运行。
  - 高峰时段可能延迟数分钟到数十分钟；最短间隔 5 分钟。
  - 仓库 60 天无活动，定时工作流会被自动停用。

## 工作流之间串联

``` yaml
on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]
jobs:
  deploy:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
```

## 防止循环触发

  - 使用默认的 `GITHUB_TOKEN` 推送的提交**不会触发**新的工作流（防止无限循环）。需要触发时使用 PAT 或
    [GitHub App](0857_Tools_Github_Apps.md) 令牌。
  - 机器人提交触发自身时，在提交信息中加 `[skip ci]`，或用路径过滤排除其生成的文件，见
    [自动同步与机器人提交](0875_Tools_Git_BotCommit.md)。

## 减少无谓运行

  - 使用 `paths` 过滤，文档变更不跑完整构建。
  - 使用 `concurrency` 取消同一分支上过期的运行：

<!-- end list -->

``` yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

  - 对草稿 PR 跳过昂贵的作业：`if: github.event.pull_request.draft == false`。

## 事件上下文

`github.event` 中是完整的事件载荷，常用的还有
`github.ref`、`github.sha`、`github.actor`、`github.event_name`。调试时打印出来：

``` yaml
- run: echo '${{ toJSON(github.event) }}'
```

排错技巧见 [Actions 调试与排错](0872_Tools_Github_actions_Debug.md)。

## Reference

  - [GitHub Docs - Events that trigger
    workflows](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)
  - [GitHub Docs - Workflow syntax:
    on](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#on)
