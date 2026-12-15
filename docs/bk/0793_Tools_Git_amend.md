-----

| Title     | Tools Git amend                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:39:00Z`                               |
| Updated @ | `2026-12-15T10:00:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/793) |

-----

# commit --amend

`git commit --amend`
用来**修改最近一次提交**：补上漏掉的文件、修正提交信息、或调整作者。它实际上不是“修改”，而是用新的提交**替换**旧的提交。

## 常见用法

``` bash
# 1. 只改提交信息
git commit --amend -m "新的提交信息"
git commit --amend                  # 打开编辑器修改

# 2. 补上漏掉的改动，信息不变
git add forgotten.c
git commit --amend --no-edit

# 3. 修正作者信息
git commit --amend --reset-author
git commit --amend --author="Name <mail@example.com>"

# 4. 修改提交时间
git commit --amend --date=now
```

## 原理

    修改前:  A ── B ── C(HEAD)
    amend 后:  A ── B ── C'(HEAD)        C 变成无人引用的旧提交
                      \
                       C                 仍可通过 reflog 找到

C' 与 C 的父提交相同，但内容或信息不同，因此**哈希值不同**。原来的 C 并未立即消失，可通过 `git reflog` 找回，见
[reflog](0463_Tools_Git_reflog.md)。

## 重要原则：不要修改已推送的提交

提交一旦推送并被别人拉取，amend 会造成历史分叉：

  - 本地的 C' 与远程的 C 不是同一个提交，普通 `push` 会被拒绝。
  - 强行推送会让协作者的本地历史与远程不一致，需要他们手动处理。

仅在**私有分支、尚未被他人使用**时才 amend 后用 `git push --force-with-lease`。已共享的提交请用
[revert](0461_Tools_Git_revert.md) 追加修正。

## 修改更早的提交

amend 只能改最近一次。修改更早的提交需要交互式变基，见 [交互式
rebase](0466_Tools_Git_InteractiveRebase.md)：

``` bash
git commit --fixup <sha>
git rebase -i --autosquash <sha>^
```

## 撤销 amend

``` bash
git reflog                 # 找到 amend 之前的提交
git reset --soft HEAD@{1}  # 回到 amend 前
```

## Reference

  - [git-commit
    --amend](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt---amend)
  - [Pro Git - Changing the Last
    Commit](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History#_git_amend)
