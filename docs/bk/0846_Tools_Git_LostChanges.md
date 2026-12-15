-----

| Title     | Tools Git LostChanges                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:57Z`                               |
| Updated @ | `2026-12-15T10:01:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/846) |

-----

# 合并后丢失改动

合并完成后发现某些代码“不见了”，是协作中令人焦虑的问题。多数情况下改动并没有真正丢失，而是**被冲突解决时覆盖、被错误的合并策略丢弃，或合并在了错误的分支上**。

## 先判断改动是否还在历史里

``` bash
git log --oneline --all -S"丢失的关键代码"       # 哪些提交引入或删除过它
git log --oneline --all -- path/to/file
git branch -a --contains <提交>                    # 哪些分支包含该提交
```

  - 提交在历史里但当前文件里没有：被后续提交或合并**覆盖**。
  - 提交根本不在当前分支：改动**没有被合并进来**。

## 常见原因

| 原因                           | 说明                                                   | 如何发现                                          |
| ---------------------------- | ---------------------------------------------------- | --------------------------------------------- |
| 冲突解决时误选                      | 选了 “ours” 或 “theirs” 整个文件，丢掉另一方改动                    | 对比合并提交与两个父提交                                  |
| `-X ours/theirs` 或 `-s ours` | 策略偏向一方，见 [merge 策略](0802_Tools_Git_MergeStrategy.md) | 查看合并时使用的命令                                    |
| 合并了错误的分支                     | 改动在另一条线上，从未合入                                        | `git branch --contains`                       |
| revert 过合并                   | 合并被撤销，再次合并时旧改动不再进入                                   | 见 [撤销合并](0803_Tools_Git_UndoMerge.md)         |
| 变基丢弃了提交                      | `rebase -i` 时 `drop`，或冲突时选错                          | 用 [reflog](0463_Tools_Git_reflog.md) 查看变基前的状态 |
| 强制推送覆盖了别人的提交                 | 远程历史被改写                                              | 在其他人的克隆里仍有旧提交                                 |
| 自动合并语义错误                     | 文本合并没有冲突，但逻辑上相互矛盾                                    | 靠测试发现                                         |

## 排查合并提交

对合并提交 M，比较它与两个父提交的差异：

``` bash
git show --cc M              # 组合 diff：只显示与两个父提交都不同的部分（冲突解决处）
git diff M^1 M               # 相对第一父提交（主线）的变化
git diff M^2 M               # 相对第二父提交（被合并分支）的变化
```

如果希望被合并分支的某些改动在 `M^2` 中有、`M` 中却没有，那就是在合并时被丢弃了。

## 找回改动

### 方法一：从原提交 cherry-pick

``` bash
git cherry-pick <丢失改动的提交>
```

### 方法二：只取回某个文件的某个版本

``` bash
git checkout <提交> -- path/to/file       # 整个文件回退到该版本，可能再次丢掉其他改动
git restore --source=<提交> -p -- path    # 交互选取部分块
```

### 方法三：重做合并

合并尚未推送时：

``` bash
git reset --hard ORIG_HEAD
git merge feature          # 这次更仔细地解决冲突
```

已推送时，在一个新分支上重做，再用 revert + 新合并修复，见
[撤销已推送的提交](0795_Tools_Git_UndoPushed.md)。

### 方法四：从引用日志与悬空对象找

``` bash
git reflog
git fsck --lost-found
```

见 [误删分支或提交后恢复](0847_Tools_Git_Recover.md)。

## 预防

  - 解决冲突时使用图形化三方合并工具，见 [差异与合并工具](0782_Tools_Git_DiffMergeTool.md)。
  - 开启 `merge.conflictstyle zdiff3`，冲突标记里能看到共同祖先。
  - 合并后先**构建并运行测试**，再推送。
  - 频繁同步主干，避免大范围冲突，见 [小步提交](0819_Tools_Git_SmallCommits.md)。
  - 开启 [rerere](0804_Tools_Git_rerere.md)，同样的冲突自动复用此前经过验证的解决。

## Reference

  - [Pro Git - Advanced
    Merging](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging)
  - [git-show - Combined diff
    format](https://git-scm.com/docs/git-diff#_combined_diff_format)
