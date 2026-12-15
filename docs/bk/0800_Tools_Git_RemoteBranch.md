-----

| Title     | Tools Git RemoteBranch                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:42Z`                               |
| Updated @ | `2026-12-15T10:00:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/800) |

-----

# 远程分支与跟踪分支

Git
里有三类容易混淆的分支：**本地分支**、**远程分支**（服务器上的分支）、**远程跟踪分支**（本地保存的、对远程分支状态的只读快照）。

## 远程跟踪分支

形如 `origin/main`，位于 `refs/remotes/origin/` 下。它们在你执行
`fetch`、`pull`、`push` 时由 Git 自动更新，**不能直接在上面提交**。

    服务器 origin:    main ──> C
                                  ↑ git fetch
    本地:      origin/main ──> C      (远程跟踪分支，只读)
               main        ──> B      (本地分支，落后一个提交)

``` bash
git branch -r              # 列出远程跟踪分支
git fetch origin           # 更新它们
git log main..origin/main  # 远程多了哪些提交
```

## 跟踪关系（upstream）

本地分支可以设置一个**上游分支**，之后 `git pull`、`git push`、`git status` 就知道对应哪个远程分支：

``` bash
git switch -c feature origin/feature         # 创建并自动跟踪
git switch feature                           # 若仅存在 origin/feature，自动建立跟踪
git push -u origin feature                   # 首次推送并设置上游
git branch -u origin/feature                 # 为现有分支设置上游
git branch --unset-upstream
git branch -vv                               # 查看每个分支的上游及领先/落后
```

`git status` 中看到的 “Your branch is ahead of 'origin/main' by 2 commits”
就来自这个跟踪关系。

## 推送到不同名字的远程分支

``` bash
git push origin local-name:remote-name
git push origin HEAD                      # 推送当前分支，同名
git push origin :old-branch               # 删除远程分支（等价 --delete）
```

默认推送行为由 `push.default` 决定，推荐 `simple`（Git 2.0 起的默认值）：只推送当前分支到同名上游分支。

## 清理失效的跟踪分支

远程分支被别人删除后，本地的 `origin/xxx` 仍然保留：

``` bash
git fetch --prune                 # 或 git remote prune origin
git config --global fetch.prune true
```

## 常见问题

| 现象                                 | 原因 / 处理                                 |
| ---------------------------------- | --------------------------------------- |
| `There is no tracking information` | 未设置上游，用 `git push -u` 或 `git branch -u` |
| 远程分支已删，本地仍显示                       | 执行 `git fetch --prune`                  |
| 看不到别人的新分支                          | 先 `git fetch`                           |
| `origin/main` 与线上不一致               | 跟踪分支只在 fetch 时更新，不是实时的                  |

更多关于 fetch 的细节见 [远程仓库 remote 与 push pull
fetch](0786_Tools_Git_Remote.md) 和 [fetch
refspec](0835_Tools_Git_Refspec.md)。

## Reference

  - [Pro Git - Remote
    Branches](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)
