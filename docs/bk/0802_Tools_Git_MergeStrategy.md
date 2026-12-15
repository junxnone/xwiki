-----

| Title     | Tools Git MergeStrategy                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:46Z`                               |
| Updated @ | `2026-12-15T10:00:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/802) |

-----

# merge 策略 ours theirs

“策略（strategy）”与“策略选项（strategy option）”决定 Git 如何合并两条历史、如何处理冲突，很容易与 `ours`
/ `theirs` 的不同含义混淆。

## 合并策略 -s

``` bash
git merge -s <strategy> <branch>
```

| 策略          | 说明                                  |
| ----------- | ----------------------------------- |
| `ort`       | 默认策略（Git 2.33+），两个分支的三方合并，处理重命名，速度快 |
| `recursive` | 旧的默认策略，`ort` 的前身                    |
| `resolve`   | 简化的三方合并，较少使用                        |
| `octopus`   | 一次合并多于两个分支，遇到冲突即停止                  |
| `ours`      | **丢弃对方的所有改动**，保留当前分支内容，但记录为已合并      |
| `subtree`   | 把一个仓库作为子树合并                         |

## `-s ours` 与 `-X ours` 的区别

这是最常见的混淆：

``` bash
git merge -s ours  feature     # 策略：完全忽略 feature 的内容
git merge -X ours  feature     # 策略选项：正常合并，仅在冲突时偏向当前分支
```

|       | `-s ours`           | `-X ours`    |
| ----- | ------------------- | ------------ |
| 非冲突部分 | **不合入** feature 的改动 | 正常合入         |
| 冲突部分  | 保留当前分支              | 保留当前分支       |
| 合并提交  | 有，两个父提交             | 有，两个父提交      |
| 用途    | 记录“已合并”但抛弃对方        | 自动解决冲突并倾向某一方 |

`-s ours` 的典型用途是让一个废弃分支在历史上“被合并”，以免它再次被合并进来。

## 策略选项 -X

``` bash
git merge -X ours feature          # 冲突时用当前分支的
git merge -X theirs feature        # 冲突时用 feature 的
git merge -X ignore-space-change feature
git merge -X patience feature      # 使用 patience 差异算法
git merge -X rename-threshold=70 feature
```

`-X theirs` 只对**冲突的块**生效，同一文件里不冲突的改动仍会按正常方式合并，所以结果可能是两边的混合，使用前务必检查。

## 按文件选择某一方

对个别冲突文件，直接取某一边：

``` bash
git checkout --ours   -- path/to/file     # 取当前分支的版本
git checkout --theirs -- path/to/file     # 取被合并分支的版本
git add path/to/file
```

注意：**rebase 期间 ours / theirs 的含义是反的**：`ours` 指被变基到的目标分支，`theirs`
指正在重放的你自己的提交。合并冲突的基本处理见
[merge](0464_Tools_Git_merge.md)。

## 使用建议

  - 优先手动解决冲突，把 `-X` 当作确有把握时的快捷方式。
  - 合并后用 `git diff HEAD^1` 检查与当前分支原内容的差别。
  - 长期重复解决同一冲突，可用 [rerere](0804_Tools_Git_rerere.md) 记住解决方案。

## Reference

  - [Pro Git - Advanced
    Merging](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging)
  - [git-merge - MERGE
    STRATEGIES](https://git-scm.com/docs/git-merge#_merge_strategies)
