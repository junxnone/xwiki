-----

| Title     | Tools Git BotCommit                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:58:53Z`                               |
| Updated @ | `2026-12-15T10:02:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/875) |

-----

# 自动同步与机器人提交

很多自动化任务需要由 CI
**回写仓库**：生成文档、同步数据、更新版本号、重建索引。机器人提交要处理好三件事：**权限、避免循环触发、历史整洁**。

## 最小示例

``` yaml
name: update-docs
on:
  push:
    branches: [main]
    paths: ["src/**"]
permissions:
  contents: write
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/generate-docs.sh
      - name: Commit and push
        run: |
          git config user.name  "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add docs/
          git diff --cached --quiet && exit 0         # 没变化就退出
          git commit -m "docs: auto update [skip ci]"
          git push
```

要点：

  - `permissions: contents: write`，否则默认只读推送会失败。
  - 先检查是否有变化，避免产生空提交。
  - 配置机器人的 `user.name` 与 `user.email`，使用 GitHub 提供的 bot 身份，见
    [用户名与邮箱配置](0780_Tools_Git_UserConfig.md)。

## 避免无限循环

机器人推送提交又触发同一工作流，会陷入循环。几种防护：

| 办法                       | 说明                                          |
| ------------------------ | ------------------------------------------- |
| 使用 `GITHUB_TOKEN` 推送     | GitHub **不会**让这种推送触发新的工作流（内置防循环）            |
| 提交信息加 `[skip ci]`        | GitHub 与多数 CI 识别，跳过运行                       |
| `paths-ignore` / `paths` | 工作流只响应源码，不响应机器人写入的目录                        |
| 在 `if:` 里排除机器人           | `if: github.actor != 'github-actions[bot]'` |
| 先检查有无变化再提交               | 内容无变化就不会产生新提交                               |

反过来，若**希望**机器人提交能触发别的工作流（例如触发部署），需要使用 PAT 或 [GitHub
App](0857_Tools_Github_Apps.md) 令牌，见
[触发条件与事件](0869_Tools_Github_actions_Triggers.md)。

## 并发与冲突

多个机器人任务同时推送，会因 non-fast-forward 失败，参见
[拒绝推送](0843_Tools_Git_RejectedPush.md)：

``` yaml
concurrency:
  group: bot-commit
  cancel-in-progress: false
```

``` bash
git pull --rebase origin main && git push        # 推送前先同步；也可重试几次
```

## 受保护分支

主干通常要求 PR 与评审，机器人无法直接推送。可选方案：

1.  让机器人**创建 PR**，并自动合并（auto-merge）。工具如
    `peter-evans/create-pull-request`。
2.  将机器人（GitHub App）加入分支保护的**绕过列表**。
3.  把生成物放到独立分支（如 `gh-pages`、`generated`），不影响主干。

<!-- end list -->

``` yaml
- uses: peter-evans/create-pull-request@v6
  with:
    commit-message: "chore: update generated files"
    title: "chore: update generated files"
    branch: bot/update-generated
    delete-branch: true
```

## 保持历史整洁

  - **生成物尽量不入库**，在构建或发布时生成。
  - 必须入库时，合并更新，避免每次小改动都产生提交；或定时批量提交。
  - 机器人提交信息统一前缀（`chore(bot):`），便于过滤：`git log --invert-grep
    --grep='chore(bot)'`。
  - 在 [git blame](0789_Tools_Git_blame.md) 中忽略机器人的批量提交，可用
    `.git-blame-ignore-revs`。

## 常见用途

| 用途       | 示例                                           |
| -------- | -------------------------------------------- |
| 文档站点自动更新 | 由 Issue 同步生成文档并提交                            |
| 数据同步     | 定时抓取外部数据写回仓库                                 |
| 版本号与变更日志 | 见 [自动化发布与版本号](0874_Tools_Git_AutoRelease.md) |
| 代码格式化    | 在 PR 上自动提交格式化结果（需要写权限，fork 的 PR 不适用）         |
| 镜像到其他平台  | 见 [备份与镜像](0842_Tools_Git_Mirror.md)          |

## 安全

  - 令牌权限最小化；写权限的工作流不要对不可信的 PR 代码运行。
  - 机器人使用专用账号或 App，避免绑定个人。
  - 提交签名可选：GitHub 对通过 API 创建的提交自动签名，见 [签名提交](0816_Tools_Git_Signing.md)。

## Reference

  - [GitHub Docs - Automatic token
    authentication](https://docs.github.com/en/actions/security-guides/automatic-token-authentication)
  - [peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request)
