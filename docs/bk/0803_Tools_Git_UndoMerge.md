-----

| Title     | Tools Git UndoMerge                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:48Z`                               |
| Updated @ | `2026-12-15T10:00:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/803) |

-----

# 撤销合并

合并之后发现有问题，需要撤销。方式取决于**合并是否已推送**：未推送可以直接回退，已推送则应使用 `revert`。

## 合并尚未提交（正在冲突中）

``` bash
git merge --abort            # 放弃本次合并，回到合并前
```

## 合并已提交，但未推送

``` bash
git reset --hard ORIG_HEAD   # 回到合并之前
# 或
git reset --hard HEAD~1      # 合并提交的第一个父提交
```

`ORIG_HEAD` 是 Git 在合并、reset、rebase 等危险操作前自动保存的位置。如果 `ORIG_HEAD` 已被覆盖，用
[reflog](0463_Tools_Git_reflog.md) 查找合并前的提交。

## 合并已经推送：revert 合并提交

``` bash
git revert -m 1 <merge-commit>
```

合并提交有两个父提交，需要用 `-m` 告诉 Git **保留哪条线**：

``` 
        D ── E  feature
       /     \
  A ── B ── C ── M   main        M 的父提交：1 = C(main)，2 = E(feature)
```

`-m 1` 表示保留 main 一侧（即撤销 feature 带来的改动），这几乎总是你想要的。revert 之后产生新提交
M'，历史保持完整。

## 重要陷阱：再次合并被撤销的分支

revert 只是撤销了**改动内容**，Git 仍然认为 feature 的提交已经合并过。之后 feature 修复完毕再合并时，之前被
revert 的那部分改动**不会重新进来**。

解决办法是先撤销这次 revert：

``` bash
git revert <revert-commit>      # 把 M' 也 revert 掉，改动重新出现
git merge feature               # 再合并 feature 的后续修复
```

或者对 feature 分支做变基 / 创建新分支重做提交，使这些提交拥有新的哈希。

## 选择哪种方式

| 情况                   | 做法                           |
| -------------------- | ---------------------------- |
| 冲突中途想放弃              | `git merge --abort`          |
| 已提交未推送               | `git reset --hard ORIG_HEAD` |
| 已推送、他人可能已拉取          | `git revert -m 1 <merge>`    |
| 合并后又有新提交，只想去掉合并带来的改动 | `git revert -m 1`，不要 reset   |

通用的撤销思路见 [撤销已推送的提交](0795_Tools_Git_UndoPushed.md)。

## Reference

  - [Pro Git - Undoing
    Merges](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging#_undoing_merges)
  - [How to revert a faulty
    merge](https://git-scm.com/docs/howto/revert-a-faulty-merge)
