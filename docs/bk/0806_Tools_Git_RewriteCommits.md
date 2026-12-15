-----

| Title     | Tools Git RewriteCommits                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:54Z`                               |
| Updated @ | `2026-12-15T10:00:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/806) |

-----

# 拆分 合并 重排提交

提交历史写得整齐，评审和回溯都会轻松很多。交互式变基提供了合并（squash）、重排和拆分提交的能力。基础用法见 [交互式
rebase](0466_Tools_Git_InteractiveRebase.md)，本文聚焦“拆、合、排”三种整理动作。

## 起手

``` bash
git rebase -i HEAD~5          # 整理最近 5 个提交
git rebase -i main            # 整理相对 main 的所有提交
```

编辑器里每行一个提交（**最旧的在最上**），行首指令决定如何处理。

| 指令       | 作用              |
| -------- | --------------- |
| `pick`   | 保留              |
| `reword` | 保留改动，修改提交信息     |
| `edit`   | 在此提交处暂停，可修改或拆分  |
| `squash` | 合入上一个提交，合并信息    |
| `fixup`  | 合入上一个提交，丢弃本提交信息 |
| `drop`   | 删除该提交           |

## 重排

直接在编辑器里**调换行的顺序**即可：

    pick a1 Add parser
    pick b2 Fix typo in README
    pick c3 Parser: handle empty input

改为：

    pick a1 Add parser
    pick c3 Parser: handle empty input
    pick b2 Fix typo in README

调换后的提交若互相依赖可能冲突，需要手动解决后 `git rebase --continue`。

## 合并

    pick a1 Add parser
    squash c3 Parser: handle empty input
    fixup d4 wip

`squash` 会让你编辑合并后的信息，`fixup` 直接沿用上一个提交的信息。与 `git commit --fixup` 配合更高效，见
[fixup 与 autosquash](0466_Tools_Git_InteractiveRebase.md)。

## 拆分

把指令改为 `edit`，到达该提交时：

``` bash
git reset HEAD^                  # 撤销提交，改动回到工作区
git add -p src/a.c               # 选取部分内容暂存
git commit -m "Part 1: refactor"
git add src/b.c
git commit -m "Part 2: add feature"
git rebase --continue
```

`git add -p` 可以按块（hunk）选择，`s` 键能把大块继续拆小。

## 注意与恢复

  - **只整理还没有分享的提交**；已推送的分支整理后需要强制推送，并通知协作者。
  - 过程出错：`git rebase --abort`；已完成又后悔：用
    [reflog](0463_Tools_Git_reflog.md) 找回整理前的提交。
  - 整理完成后用 `git range-diff main@{1} main` 或 `git diff ORIG_HEAD HEAD`
    确认**最终内容没变**，只有提交的划分变了。

## Reference

  - [Pro Git - Rewriting
    History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
  - [git-rebase](https://git-scm.com/docs/git-rebase)
