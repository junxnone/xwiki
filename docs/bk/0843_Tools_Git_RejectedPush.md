-----

| Title     | Tools Git RejectedPush                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:52Z`                               |
| Updated @ | `2026-12-15T10:01:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/843) |

-----

# 拒绝推送 non-fast-forward

最常见的推送错误：

    ! [rejected]        main -> main (non-fast-forward)
    error: failed to push some refs to 'github.com:org/repo.git'
    hint: Updates were rejected because the tip of your current branch is behind
    hint: its remote counterpart.

意思是：远程分支上有**你本地没有的提交**，如果直接覆盖，那些提交就会丢失，Git 因此拒绝。

## 原因

    远程 main:   A ── B ── C ── D        ← 别人推送了 D
    本地 main:   A ── B ── C ── E        ← 你在 C 之后做了 E
    
    D 与 E 分叉了。推送 E 要求 main 从 D 变成 E，D 会丢失。

fast-forward 指的是：新位置是旧位置的**后代**，指针只需向前移动。这里不是，所以被拒绝。

## 解决方案一：先拉取再推送（最常用）

``` bash
git pull --rebase origin main     # 把 E 重放到 D 之后：A─B─C─D─E'
git push origin main
```

或使用合并：

``` bash
git pull origin main              # 产生合并提交
git push origin main
```

选择取决于团队约定，见 [rebase 与 merge
的选择](0805_Tools_Git_RebaseVsMerge.md)。有冲突时，解决后
`git add` 并 `git rebase --continue`（或完成合并提交）。

## 先看看远程发生了什么

``` bash
git fetch origin
git log --oneline main..origin/main        # 远程多了哪些
git diff main...origin/main                # 远程改了什么
```

## 解决方案二：强制推送（谨慎）

如果你**确实要用本地的历史覆盖远程**（例如刚在私有分支上 rebase 或 amend）：

``` bash
git push --force-with-lease origin feature
```

`--force-with-lease` 只在远程分支仍然是你上次 fetch 时的状态才覆盖，否则拒绝。比 `--force` 安全：

|             | `--force`      | `--force-with-lease` |
| ----------- | -------------- | -------------------- |
| 远程有你没见过的新提交 | 覆盖，**他人的工作丢失** | 拒绝                   |
| 适用          | 几乎不用           | 改写自己私有分支后            |

不要对 `main` 等共享分支强制推送；受保护的分支通常也禁止这样做，见
[分支保护](0813_Tools_Git_Codeowners.md)。

## 其他类似的拒绝

| 错误信息                                            | 原因                  | 处理             |
| ----------------------------------------------- | ------------------- | -------------- |
| `remote rejected ... protected branch`          | 分支保护禁止直接推送          | 通过 PR 合入       |
| `remote rejected ... pre-receive hook declined` | 服务端钩子拒绝（格式、大文件、密钥等） | 看提示信息，按规则修正    |
| `rejected ... fetch first`                      | 同 non-fast-forward  | 先 fetch / pull |
| `rejected ... tag already exists`               | 本地标签与远程冲突           | 用不同标签名，不要随便覆盖  |
| `refusing to update checked out branch`         | 向非裸仓库当前分支推送         | 推送到裸仓库，或换分支    |

## 预防

  - 开始工作前先 `git pull --rebase`。
  - 配置 `pull.rebase true` 或 `pull.ff only`，避免意外的合并提交。
  - 在自己的功能分支上工作，减少与别人直接冲突。
  - 认证类错误见 [推送失败与认证问题](0844_Tools_Git_PushAuth.md)。

## Reference

  - [Pro Git - Pushing to a
    Remote](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
  - [git-push
    --force-with-lease](https://git-scm.com/docs/git-push#Documentation/git-push.txt---force-with-leaseltrefnamegt)
