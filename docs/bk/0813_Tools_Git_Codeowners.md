-----

| Title     | Tools Git Codeowners                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:10Z`                               |
| Updated @ | `2026-12-15T10:00:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/813) |

-----

# 分支保护与代码所有者 CODEOWNERS

在团队协作中，需要保证关键分支（`main`、`release/*`）不会被误操作破坏，并让合适的人评审合适的代码。**分支保护规则**与
**CODEOWNERS** 文件分别负责这两件事。

## 分支保护

以 GitHub 的 Branch protection rules / Rulesets 为例，常见选项：

| 选项                                | 作用                        |
| --------------------------------- | ------------------------- |
| Require a pull request            | 禁止直接推送，必须通过 PR            |
| Required approvals                | 至少 N 个批准才能合并              |
| Dismiss stale approvals           | 推送新提交后，旧的批准失效             |
| Require status checks             | CI、Lint 等必须通过             |
| Require branches up to date       | 合并前分支必须包含最新主干             |
| Require signed commits            | 提交必须签名                    |
| Require linear history            | 禁止合并提交，只能 squash / rebase |
| Restrict force pushes / deletions | 禁止强制推送与删除分支               |
| Include administrators            | 规则对管理员同样生效                |

设置位置：仓库 `Settings → Branches`（或 `Rules → Rulesets`）。GitLab 对应 `Settings
→ Repository → Protected branches`。

## CODEOWNERS

在仓库中放置 `CODEOWNERS` 文件（位置可为 `.github/`、仓库根目录或 `docs/`），指定**哪些路径由谁负责**。PR
修改了相应文件时，会**自动请求对应所有者评审**；若启用 “Require review from Code
Owners”，则必须获得他们的批准才能合并。

    # 默认所有者
    *                    @team/maintainers
    
    # 文档
    /docs/               @alice @team/docs
    
    # 前端与后端
    /web/                @team/frontend
    /server/**/*.go      @team/backend
    
    # CI 配置需要平台组批准
    /.github/workflows/  @team/platform
    
    # 后面的规则优先于前面的
    /server/auth/        @bob @team/security

规则说明：

  - 语法与 `.gitignore` 类似，**最后匹配的规则生效**。
  - 所有者可以是用户（`@user`）、团队（`@org/team`）或邮箱。
  - 文件路径写错或所有者没有仓库写权限时，规则会被忽略；GitHub 会在编辑器中提示语法错误。

## 推荐的组合

1.  保护 `main`：要求 PR + 至少一个批准 + CI 通过。
2.  对敏感目录（认证、CI/CD、基础设施）通过 CODEOWNERS 指定专属评审者。
3.  开启 “Dismiss stale approvals”，避免批准后又塞入未评审的改动。
4.  管理员也受规则约束，紧急情况使用有审计记录的绕过机制。

分支保护与 [GitHub
Flow](0810_Tools_Git_GithubFlow.md)、[代码评审流程与清单](0818_Tools_Git_ReviewChecklist.md)
配合，才能真正保证主干质量。

## Reference

  - [GitHub - About protected
    branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
  - [GitHub - About code
    owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
