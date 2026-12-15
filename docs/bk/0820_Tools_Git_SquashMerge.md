-----

| Title     | Tools Git SquashMerge                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:24Z`                               |
| Updated @ | `2026-12-15T10:01:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/820) |

-----

# Squash merge 与 Rebase merge

GitHub、GitLab 的 PR / MR 合并提供三种方式：**Merge commit**、**Squash and
merge**、**Rebase and merge**。它们决定了功能分支合入后主干上的历史长什么样。

## 三种合并方式

假设功能分支有三个提交 C1、C2、C3：

    main:    A ── B
    feature:       C1 ── C2 ── C3

| 方式               | 合并后的 main                  | 说明                |
| ---------------- | -------------------------- | ----------------- |
| Merge commit     | `A─B─────────M` 且保留 C1\~C3 | 产生合并提交，保留完整分支历史   |
| Squash and merge | `A─B─S`                    | 三个提交压成一个新提交 S     |
| Rebase and merge | `A─B─C1'─C2'─C3'`          | 逐个重放，提交哈希改变，无合并提交 |

## 对比

|              | Merge commit        | Squash        | Rebase merge  |
| ------------ | ------------------- | ------------- | ------------- |
| 主干历史         | 非线性，较嘈杂             | 线性，一个 PR 一个提交 | 线性，保留各提交      |
| 保留作者的细粒度提交   | 是                   | 否（压成一条）       | 是             |
| 撤销整个 PR      | 对合并提交 `revert -m 1` | `revert` 一个提交 | 需 revert 多个提交 |
| 分支上的 WIP 提交  | 全留在历史里              | 被隐藏           | 全留在历史里        |
| 对 bisect 友好度 | 一般                  | 好             | 取决于每个提交质量     |
| 哈希是否变化       | 不变                  | 新提交           | 全部改变          |

## 如何选择

  - **Squash**：功能分支里有大量 WIP、fixup 提交，希望 main 简洁，一个 PR = 一个提交。最适合 [GitHub
    Flow](0810_Tools_Git_GithubFlow.md) 和小 PR 团队。
  - **Rebase merge**：每个提交都已整理好、各自有意义，希望保留细粒度历史并保持线性。
  - **Merge commit**：需要保留分支结构，或多人协作的长期分支、发布分支之间的合并。

团队应**统一约定**，并在仓库设置中只开启想用的方式（`Settings → General → Pull Requests`）。

## 使用 squash 时的注意

1.  **PR 标题与描述要写好**：它们将成为最终的提交信息。GitHub 可设置默认使用 PR 标题与描述。
2.  **分支应当删除**：squash 之后原分支的提交与主干上的提交内容相同但哈希不同，继续在原分支上开发会产生冲突与重复。
3.  本地检测分支是否合并：`git branch --merged` 不再有效，见
    [删除与清理分支](0801_Tools_Git_BranchCleanup.md)。
4.  与 [Conventional Commits](0469_Tools_Git_ConventionalCommits.md)
    配合，需要要求 PR 标题符合规范。

## 命令行等价操作

``` bash
git switch main
git merge --squash feature       # 把改动放进暂存区，不自动提交
git commit -m "Add CSV export (#123)"

git merge --no-ff feature        # merge commit
git rebase main feature && git switch main && git merge --ff-only feature   # rebase merge
```

## Reference

  - [GitHub - About pull request
    merges](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges)
  - [Atlassian - Git merge strategy
    options](https://www.atlassian.com/git/tutorials/using-branches/merge-strategy)
