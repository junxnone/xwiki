-----

| Title     | Tools Git Recover                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:59Z`                               |
| Updated @ | `2026-12-15T10:01:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/847) |

-----

# 误删分支或提交后恢复

Git
的对象不会立即删除：提交、分支被“删掉”或“丢弃”后，多数情况下仍然在对象库里，只是没有引用指向它们。关键是**尽快**找到它们的哈希，并重新建立引用。

## 恢复的核心思路

    找到丢失提交的哈希  ──>  git branch <名字> <哈希>  ──>  恢复完成

主要的“线索来源”：

| 来源     | 命令                          | 适用                      |
| ------ | --------------------------- | ----------------------- |
| reflog | `git reflog`                | 本地做过的 HEAD / 分支移动       |
| 悬空对象   | `git fsck --lost-found`     | reflog 没有记录的提交          |
| 远程     | `git fetch`、`git ls-remote` | 远程仍有该分支                 |
| 他人克隆   | 同事的本地仓库                     | 本地与远程都丢了                |
| 托管平台   | PR 页面“Restore branch”       | GitHub / GitLab 的已合并 PR |

## 场景 1：误删本地分支

``` bash
git branch -D feature/x
# Deleted branch feature/x (was a1b2c3d).
```

删除时 Git 已经提示了哈希，直接恢复：

``` bash
git branch feature/x a1b2c3d
```

没有记下哈希：

``` bash
git reflog | grep feature/x
git reflog --all
```

## 场景 2：reset --hard 丢弃了提交

``` bash
git reflog
# 5f2a8e7 HEAD@{0}: reset: moving to HEAD~3
# c3d4e5f HEAD@{1}: commit: add feature
git reset --hard c3d4e5f            # 或 git branch rescue c3d4e5f
```

`reset --hard` 丢掉的是**已提交**的内容，可以靠 reflog
找回；**未提交**的修改（工作区、暂存区）已被覆盖，无法恢复。

## 场景 3：rebase / amend 搞坏了历史

``` bash
git reflog
# 找到 rebase 开始前的记录，如 HEAD@{8}: checkout: moving from ... 或 "rebase (start)" 之前一条
git reset --hard HEAD@{8}
```

变基前 Git 还会保存 `ORIG_HEAD`：`git reset --hard ORIG_HEAD`。见
[reflog](0463_Tools_Git_reflog.md)。

## 场景 4：误删远程分支

``` bash
git push origin feature/x                # 如果本地还有，直接重新推送
git push origin a1b2c3d:refs/heads/feature/x
```

本地没有，但同事有：让他推送。GitHub 上已合并的 PR 页面有 “Restore branch” 按钮。

## 场景 5：stash 被误删（drop / clear）

``` bash
git fsck --no-reflog | awk '/dangling commit/ {print $3}'      # 找悬空提交
git show <候选哈希>                                            # 查看内容，stash 提交有两个或三个父提交
git stash apply <哈希>
```

## 场景 6：未提交的文件被删除

  - 已经 `git add` 过：`git fsck --lost-found` 能在悬空 blob 里找到内容。
  - 从未 add：Git 无能为力，查看编辑器的本地历史（如 VS Code 的 Local History、JetBrains 的
    Local History）或系统回收站。

<!-- end list -->

``` bash
git fsck --lost-found
# 在 .git/lost-found/other/ 中查看悬空 blob
```

## 时间窗口

这些对象在 [gc](0830_Tools_Git_gc.md) 之前可恢复。默认的清理规则：

| 对象             | 默认保留 |
| -------------- | ---- |
| reflog 条目（可达）  | 90 天 |
| reflog 条目（不可达） | 30 天 |
| 不可达对象          | 2 周  |

所以**越早恢复越好**，不要在丢失之后立即运行 `git gc --prune=now`。

## 预防

  - 删除分支前确认已合并：优先使用 `git branch -d` 而不是 `-D`。
  - 强制推送使用 `--force-with-lease`。
  - 重要的实验先建分支或推送到远程，哪怕只是临时备份。
  - 破坏性操作之前，先 `git branch backup` 做个标记。

检查对象库是否损坏见 [gc 与 fsck 检查](0839_Tools_Git_fsck.md)。

## Reference

  - [Pro Git - Data
    Recovery](https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery)
  - [git-reflog](https://git-scm.com/docs/git-reflog)
