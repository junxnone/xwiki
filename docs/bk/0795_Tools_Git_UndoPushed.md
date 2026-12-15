-----

| Title     | Tools Git UndoPushed                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:39:03Z`                               |
| Updated @ | `2026-12-15T10:00:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/795) |

-----

# 撤销已推送的提交

提交一旦推送到共享仓库，就可能已被他人拉取。此时撤销的原则是：**不要改写共享历史，用新提交抵消旧提交**。只有在私有分支或确定无人依赖时，才考虑改写历史并强制推送。

## 方案一：revert（推荐，安全）

`git revert` 生成一个**反向的新提交**，历史保持完整，推送时无需强制：

``` bash
git revert <sha>             # 撤销单个提交
git revert A..B              # 撤销一段范围
git revert -m 1 <merge-sha>  # 撤销合并提交，-m 指定保留的父线
git push
```

    A ── B ── C ── C'(revert C)      C 的影响被抵消，历史不变

详见 [revert](0461_Tools_Git_revert.md)；撤销合并的细节见
[撤销合并](0803_Tools_Git_UndoMerge.md)。

## 方案二：reset + 强制推送（改写历史）

``` bash
git reset --hard <good-sha>
git push --force-with-lease origin <branch>
```

    修改前:  A ── B ── C ── D(origin/main)
    reset 后: A ── B                         C、D 被丢弃

风险：别人本地仍有 C、D，下次 pull 会产生冲突或把它们又推回来。必须**事先通知团队**，并让协作者执行 `git fetch` 后
`git reset --hard origin/<branch>`。

建议：

  - 用 `--force-with-lease` 而不是 `--force`，避免覆盖别人新推的提交。
  - 受保护的分支（main、release）通常禁止强制推送。

## 选择哪种方案

| 情形              | 推荐                                                           |
| --------------- | ------------------------------------------------------------ |
| 已合并到 main / 已发布 | `revert`                                                     |
| 个人功能分支，无人依赖     | `reset` / `amend` 后 `--force-with-lease`                     |
| 误推送了密钥等敏感数据     | 改写历史并**立即轮换密钥**，见 [清理泄露的密钥](0840_Tools_Git_LeakedSecrets.md) |
| 只想撤销最近一次、未被拉取   | `amend` 或 `reset` 后强制推送                                      |

## 误操作后的补救

撤销动作做错了，可以通过 [reflog](0463_Tools_Git_reflog.md)
找回旧提交，再选择合适方式恢复。远程分支被强制推送覆盖后，也可以从任何一个保留了旧历史的克隆里重新推回。

## Reference

  - [Pro Git - Undoing
    Things](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things)
  - [git-revert](https://git-scm.com/docs/git-revert)
