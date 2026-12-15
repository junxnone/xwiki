-----

| Title     | Tools Git RebaseVsMerge                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:52Z`                               |
| Updated @ | `2026-12-15T10:00:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/805) |

-----

# rebase 与 merge 的选择

`merge` 与 `rebase`
都能把一个分支的改动整合到另一个分支，区别在于它们如何处理**历史**。没有绝对的优劣，关键在于场景和团队约定。

## 两者的结果

起点：

``` 
        C ── D   feature
       /
  A ── B ── E ── F   main
```

**merge**：保留两条历史，产生一个合并提交 M。

``` 
        C ── D
       /      \
  A ── B ── E ── F ── M   main
```

**rebase**：把 C、D 重放到 F 之后，生成新提交 C'、D'，历史呈一条直线。

``` 
  A ── B ── E ── F ── C' ── D'   feature
```

## 对比

|              | merge        | rebase       |
| ------------ | ------------ | ------------ |
| 历史形态         | 非线性，真实反映并行开发 | 线性、整洁        |
| 提交哈希         | 不变           | 被重写（新提交）     |
| 冲突处理         | 一次性解决        | 可能每个提交都要解决   |
| 追溯“何时合并”     | 有合并提交可查      | 无此信息         |
| 对已共享分支       | 安全           | **危险**，需强制推送 |
| `git bisect` | 合并提交使路径复杂    | 线性历史更易二分     |

## 选择原则

1.  **黄金法则：不要 rebase 已经推送并被他人使用的提交**。
2.  个人功能分支，想同步主干最新代码：`git rebase main`，保持分支干净。
3.  功能分支完成后合入主干：看团队约定，可用 merge（`--no-ff`）保留分支信息，也可用 squash / rebase
    merge，见 [Squash merge 与 Rebase
    merge](0820_Tools_Git_SquashMerge.md)。
4.  主干同步到长期分支（release、develop）：用 merge，不要 rebase。

## 常见的组合方式

``` bash
# 在功能分支上先变基，保持与主干同步
git switch feature
git fetch origin
git rebase origin/main

# 再快进式合入主干，历史是一条线
git switch main
git merge --ff-only feature
```

`pull` 默认是 fetch + merge，会在每次同步时产生多余的合并提交，可改为：

``` bash
git config --global pull.rebase true
```

## 冲突处理的差异

  - merge 的冲突一次解决，结果记录在合并提交里。
  - rebase 要逐个重放提交，同一处冲突可能反复出现，可用 [rerere](0804_Tools_Git_rerere.md) 缓解。
  - 变基出错可用 `git rebase --abort`，或通过 [reflog](0463_Tools_Git_reflog.md)
    回到变基之前。

具体命令见 [rebase](0274_Tools_Git_Rebase.md) 与
[merge](0464_Tools_Git_merge.md)。

## Reference

  - [Pro Git -
    Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
  - [Merging vs. Rebasing
    (Atlassian)](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
