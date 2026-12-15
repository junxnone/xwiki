-----

| Title     | Tools Git rerere                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:50Z`                               |
| Updated @ | `2026-12-15T10:00:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/804) |

-----

# rerere 重用冲突解决

rerere 是 **re**use **re**corded **re**solution 的缩写，让 Git
记住你**如何解决过某个冲突**，下次遇到完全相同的冲突时自动应用同样的解决方案。

## 适用场景

  - 长期存在的功能分支反复 rebase 到主干：每次重放同一批提交都会遇到相同的冲突。
  - 先试合并、再丢弃、之后又真正合并。
  - 维护多个发布分支，需要把同一修复反复合并。

## 启用

``` bash
git config --global rerere.enabled true
git config --global rerere.autoupdate true     # 自动把解决结果 add 到暂存区
```

启用后无需任何额外操作。

## 工作过程

1.  发生冲突时，Git 把冲突内容（两侧的冲突块）记录到 `.git/rr-cache/`，以冲突内容的哈希命名。
2.  你解决冲突并提交后，Git 记录“解决后的内容”。
3.  之后遇到**相同**的冲突，Git 自动应用已记录的解决，并提示：

<!-- end list -->

    Resolved 'src/main.c' using previous resolution.

``` bash
git rerere status       # 当前记录了解决方案的文件
git rerere diff         # 查看当前自动解决的内容
git rerere forget path  # 忘记某个文件的记录，重新手动解决
git rerere gc           # 清理过旧的记录
```

## 例子：反复变基

``` bash
git rebase main          # 第一次：手动解决冲突并 continue
# 主干又有新提交后重新变基
git rebase main          # 第二次：相同冲突已被自动解决
```

不需要再次打开冲突文件，只需确认结果后继续。

## 注意事项

  - **自动解决不等于正确**：结果仍是旧的选择，务必检查 `git diff`，特别是 `autoupdate` 打开时。
  - 记录是**本地**的，不会随仓库共享；团队想共享可以把 `.git/rr-cache` 同步出来，但并不常见。
  - 解决方案按冲突内容匹配，上下文稍有变化就会失配，需要重新解决。
  - 想放弃错误的记录：`git rerere forget <path>`，然后 `git checkout -m <path>`
    恢复冲突标记重解。

## 与合并策略的关系

rerere 是“记住手动决策”，而 `-X ours/theirs` 是“事先规定偏向”，二者可以组合使用，见 [merge
策略](0802_Tools_Git_MergeStrategy.md)。

## Reference

  - [Pro Git - Rerere](https://git-scm.com/book/en/v2/Git-Tools-Rerere)
  - [git-rerere](https://git-scm.com/docs/git-rerere)
