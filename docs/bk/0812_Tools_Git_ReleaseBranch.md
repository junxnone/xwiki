-----

| Title     | Tools Git ReleaseBranch                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:08Z`                               |
| Updated @ | `2026-12-15T10:00:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/812) |

-----

# 发布分支与热修复

当软件有明确的发布节奏、需要同时维护多个版本，或发布前需要一段稳定期时，会引入**发布分支（release
branch）**。线上出现紧急问题时，再通过\*\*热修复（hotfix）\*\*快速修复并发布。

## 发布分支

在准备发布时，从主干切出 `release/x.y`：

    main:        A ── B ── C ── D ── E ── F
                            \
    release/1.4:             R1 ── R2(仅 bug 修复) ── tag v1.4.0

  - 主干继续开发下一个版本的新功能。
  - 发布分支只接收**缺陷修复和发布相关的改动**（版本号、文档、变更日志）。
  - 稳定后打标签，如 `v1.4.0`，并部署。
  - 发布分支上的修复需要**回合到主干**，避免后续版本丢失这个修复。

<!-- end list -->

``` bash
git switch -c release/1.4 main
# ... 修复 ...
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin release/1.4 v1.4.0
```

## 热修复

线上版本（如 v1.4.0）发现严重缺陷，不能等下一个正常发布：

``` bash
git switch -c hotfix/1.4.1 v1.4.0       # 从线上版本的标签切出
# 修复并提交
git tag -a v1.4.1 -m "Hotfix 1.4.1"
git push origin hotfix/1.4.1 v1.4.1
```

然后把同一个修复带回主干和仍在维护的其他发布分支：

``` bash
git switch main
git cherry-pick <fix-sha>              # 或 git merge hotfix/1.4.1
```

挑选单个提交的方法见 [cherry-pick](0465_Tools_Git_CherryPick.md)。

## 修复先合主干再回溯（推荐）

很多团队采用“**主干优先（upstream first）**”：缺陷先在 `main` 修复，再 cherry-pick
到各发布分支。这样不会出现“发布分支有修复，主干没有”的遗漏。

``` bash
git switch main
# 提交修复 abc123
git switch release/1.4
git cherry-pick -x abc123          # -x 在提交信息中记录来源
```

## 命名与版本

  - 发布分支：`release/1.4`、`release/2025.03`。
  - 标签：`v1.4.0`、`v1.4.1`，版本号规则见 [语义化版本与 Tag
    策略](0814_Tools_Git_SemVer.md)。

## 与工作流的关系

[Git Flow](0467_Tools_Git_Flow.md) 把 release 与 hotfix 作为标准分支类型；[GitHub
Flow](0810_Tools_Git_GithubFlow.md) 与 [Trunk
Based](0468_Tools_Git_TrunkBased.md) 则默认没有长期发布分支，只在需要维护旧版本时才临时创建。

## Reference

  - [Atlassian - Gitflow
    Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
  - [Trunk Based Development - Release
    branches](https://trunkbaseddevelopment.com/branch-for-release/)
