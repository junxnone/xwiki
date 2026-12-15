-----

| Title     | Tools Git DetachedHEAD                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:56Z`                               |
| Updated @ | `2026-12-15T10:01:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/845) |

-----

# detached HEAD 状态

“detached HEAD”（游离 HEAD）是指 `HEAD`
不再指向某个分支，而是**直接指向一个提交**。此时新提交不属于任何分支，切换走之后容易丢失。理解它的关键是先理解
HEAD 是什么，见 [refs HEAD 与 detached HEAD](0476_Tools_Git_Refs.md)。

## 如何进入

``` bash
git checkout a1b2c3d          # 切换到某个提交
git checkout v1.0.0           # 切换到标签
git checkout origin/main      # 切换到远程跟踪分支
git switch --detach HEAD~3
```

Git 会给出提示：

    You are in 'detached HEAD' state. You can look around, make experimental
    changes and commit them, and you can discard any commits you make in this
    state without impacting any branches by switching back to a branch.

另外，变基（rebase）和二分（bisect）过程中也会暂时处于这种状态。

## 状态示意

    正常:         HEAD ──> main ──> C
    detached:     HEAD ─────────────> B          （main 仍然指向 C）

在 detached HEAD 上提交 D：

``` 
              A ── B ── C ◄── main
                    \
                     D ◄── HEAD       D 没有任何分支引用
```

## 在 detached HEAD 上做了提交，如何保存

在切换走之前，**为它创建分支**：

``` bash
git switch -c rescue            # 或 git branch rescue
```

已经切走了？用 reflog 找回：

``` bash
git reflog
# a1b2c3d HEAD@{1}: commit: my experiment
git branch rescue a1b2c3d
```

`reflog` 默认保留 90 天（可达）/ 30 天（不可达），超过后会被 [gc](0830_Tools_Git_gc.md) 清理，见
[reflog](0463_Tools_Git_reflog.md)。

## 离开 detached HEAD

``` bash
git switch main                 # 回到分支（没有保存的提交会被提示丢失风险）
git switch -                    # 回到上一个位置
```

如果切换时 Git 警告 “you are leaving N commits behind”，**务必先建分支**。

## 什么时候有用

  - 查看历史版本、编译某个旧版本：`git checkout v1.2.0`。
  - 做临时实验，不满意就丢弃。
  - CI 里按提交哈希或标签检出代码（`actions/checkout` 经常是 detached 状态）。
  - `git bisect`、`git rebase` 的内部过程。

## 常见困惑

| 现象                                              | 说明                                                                              |
| ----------------------------------------------- | ------------------------------------------------------------------------------- |
| `git branch` 显示 `* (HEAD detached at a1b2c3d)`  | 当前未在任何分支上                                                                       |
| 想在 CI 里推送却报 `You are not currently on a branch` | CI 检出的是 detached HEAD，需要 `git push origin HEAD:refs/heads/main` 或先 `git switch` |
| 提交后找不到                                          | 没有分支引用，用 `reflog` 找回                                                            |
| 想让某个分支指向当前位置                                    | `git branch -f main HEAD` 或 `git switch -C main`                                |

## 避免意外进入

使用 `git switch` 比 `git checkout` 更安全：`git switch <提交>` 会拒绝，必须加
`--detach` 才会进入此状态。

## Reference

  - [Pro Git - Reset
    Demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified)
  - [git-switch
    --detach](https://git-scm.com/docs/git-switch#Documentation/git-switch.txt---detach)
