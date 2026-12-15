-----

| Title     | Tools Git BranchCleanup                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:44Z`                               |
| Updated @ | `2026-12-15T10:00:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/801) |

-----

# 删除与清理分支

功能分支合并后留在仓库里会越积越多，既让 `git branch` 的输出难以阅读，也容易让人误在过期分支上继续工作。养成合并后即清理的习惯。

## 删除本地分支

``` bash
git branch -d feature/foo        # 仅当已合并时才删除（安全）
git branch -D feature/foo        # 强制删除，包括未合并的提交
```

`-d` 会检查该分支是否已合并到当前分支或其上游；未合并的提交被 `-D` 删除后，只能靠
[reflog](0463_Tools_Git_reflog.md) 找回。

## 删除远程分支

``` bash
git push origin --delete feature/foo
git push origin :feature/foo              # 旧写法
```

GitHub / GitLab 的合并设置里通常有 “合并后自动删除分支” 选项，建议开启。

## 清理本地的过期引用

``` bash
git fetch --prune                  # 删除已在远程消失的 origin/* 跟踪分支
git remote prune origin
git config --global fetch.prune true   # 之后每次 fetch 自动清理
```

## 批量清理已合并的分支

``` bash
# 列出已合并到 main 的本地分支（排除 main 与当前分支）
git branch --merged main | grep -vE '^\*|main|develop'

# 删除它们
git branch --merged main | grep -vE '^\*|main|develop' | xargs -r git branch -d
```

使用 `squash merge` 或 `rebase merge` 时，原分支的提交不会出现在主干历史里，`--merged`
检测不到。此时可结合远程状态：

``` bash
git fetch --prune
git branch -vv | awk '/: gone]/{print $1}'      # 上游已被删除的本地分支
git branch -vv | awk '/: gone]/{print $1}' | xargs -r git branch -D
```

`: gone]` 表示上游分支已不存在，说明在远程已被合并并删除。

## 清理陈旧的远程分支

``` bash
# 按最后提交时间排序，找出长期不动的远程分支
git for-each-ref --sort=committerdate refs/remotes/origin \
  --format='%(committerdate:short) %(refname:short)'
```

确认无人使用后再删除，并先通知团队。

## 删错了怎么办

  - 本地分支：`git reflog` 找到分支最后的提交，`git branch <name> <sha>` 恢复。
  - 远程分支：从任意拥有该分支的克隆重新 `git push origin <name>`；GitHub 在 PR 页面有 “Restore
    branch” 按钮。

## Reference

  - [git-branch](https://git-scm.com/docs/git-branch)
  - [git-remote
    prune](https://git-scm.com/docs/git-remote#Documentation/git-remote.txt-emprunem)
