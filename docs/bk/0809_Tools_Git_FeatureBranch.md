-----

| Title     | Tools Git FeatureBranch                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:03Z`                               |
| Updated @ | `2026-12-15T10:00:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/809) |

-----

# 功能分支工作流

功能分支工作流（Feature Branch
Workflow）规定：**每一个新功能或修复都在独立的分支上开发**，完成并通过评审后再合入主干。主干始终保持可发布状态。

## 流程

    main:     A ───── B ──────────── M ──── (合并)
                       \            /
    feature/x:          C ── D ── E          PR 评审、CI 通过

``` bash
git switch main
git pull
git switch -c feature/user-export        # 1. 从最新主干创建分支
# ... 开发、提交 ...
git push -u origin feature/user-export   # 2. 推送并开 Pull Request
# 3. 评审、修改、CI 通过
# 4. 合并到 main（merge / squash / rebase，见团队约定）
git switch main && git pull
git branch -d feature/user-export        # 5. 清理分支
```

## 关键点

  - **从最新主干切出**，避免基于过时代码开发。
  - **一个分支一个目的**，范围小、评审快。
  - **尽早推送**：即使没完成，也可以开 Draft PR 获取早期反馈。
  - 开发期间定期同步主干：

<!-- end list -->

``` bash
git fetch origin
git rebase origin/main        # 或 git merge origin/main
```

  - 合并前确保 CI 通过、评审通过。

## 与其他工作流的区别

| 工作流                                          | 分支结构                                | 复杂度    |
| -------------------------------------------- | ----------------------------------- | ------ |
| [集中式](0808_Tools_Git_CentralizedWorkflow.md) | 只有 main                             | 最低     |
| 功能分支                                         | main + 短期特性分支                       | 低      |
| [GitHub Flow](0810_Tools_Git_GithubFlow.md)  | 功能分支 + PR + 随时部署 main               | 低      |
| [Git Flow](0467_Tools_Git_Flow.md)           | main/develop/feature/release/hotfix | 高      |
| [Trunk Based](0468_Tools_Git_TrunkBased.md)  | 极短分支，频繁合入主干                         | 依赖强 CI |

功能分支工作流是 GitHub Flow 与 Git Flow 的共同基础。

## 常见问题

  - **分支存活过久**：合并时冲突巨大。建议把大功能拆成多个可独立合入的小 PR，并用特性开关隐藏未完成的功能。
  - **主干被破坏**：设置分支保护，要求 PR 与 CI 通过，见
    [分支保护与代码所有者](0813_Tools_Git_Codeowners.md)。

## Reference

  - [Atlassian - Git Feature Branch
    Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
