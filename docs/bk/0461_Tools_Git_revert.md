-----

| Title     | Tools Git revert                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:20:08Z`                               |
| Updated @ | `2026-11-30T19:20:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/461) |

-----

# git revert

`git revert`
通过**新增一个提交**来抵消某次历史提交的改动。原提交仍留在历史中，因此**不改写历史**，适合撤销**已经推送、已被他人拉取**的提交。与之对应的
[reset](0460_Tools_Git_reset.md) 则是直接移动分支指针。

## 基本用法

``` bash
git revert a1b2c3d              # 创建新提交，内容是 a1b2c3d 的反操作；打开编辑器写说明
git revert HEAD                 # 撤销最近一次提交
git revert HEAD~2               # 撤销倒数第三个提交
git revert --no-edit a1b2c3d    # 使用默认说明 "Revert "原标题""
git revert -n a1b2c3d           # --no-commit：只在工作区与暂存区应用反向改动，不自动提交
git revert A..B                 # 撤销一个范围（每个提交生成一个反向提交）
git revert -n A..B && git commit -m "Revert feature X"    # 合并成一个反向提交
```

``` mermaid
flowchart LR
    A["A"] --> B["B 引入 bug"] --> C["C"] --> D["D 反向提交 Revert B"]
    style D fill:#ffd
```

图中：历史 `A→B→C` 中 B 有问题；`git revert B` 在末尾追加 D，D 的内容恰好**撤销 B 的改动**。B 与 C
仍在历史里，已拉取的同事 `pull` 后自然得到 D，不会产生冲突式的"历史被改写"。

## 撤销合并提交

合并提交有两个父，必须用 `-m` 指定"保留哪一条线"：

``` bash
git revert -m 1 <merge-commit>    # 保留第一父（通常是主线 main），撤销被合并进来的分支改动
```

注意：**撤销合并后，该分支的提交仍被视为已合并**。以后想**再次合并**同一分支，Git
会认为"已经合并过"而什么也不做。解决办法：先**revert
掉那个 revert 提交**（恢复改动），再继续开发，见 [merge 与冲突解决](0464_Tools_Git_merge.md)。

## 冲突处理

``` bash
git revert a1b2c3d
# 若后续提交又改了同一处，出现冲突：
git status                        # 找到冲突文件，手工解决
git add 文件
git revert --continue             # 完成
git revert --abort                # 放弃本次 revert
```

## revert、reset、restore 选择

| 目标                   | 选择                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------ |
| 撤销**已推送**的提交         | **revert**                                                                           |
| 撤销**本地未推送**的提交并整理历史  | [reset](0460_Tools_Git_reset.md) 或 [交互式 rebase](0466_Tools_Git_InteractiveRebase.md) |
| 只想把某个文件恢复为旧版本        | [restore](0462_Tools_Git_restore.md)                                                 |
| 想从历史中**彻底抹除**（如泄露密钥） | 改写历史工具（filter-repo），并轮换密钥                                                            |

## 常见场景

``` bash
# 线上刚发布的提交引起故障，快速回滚（保留历史、可审计）
git revert --no-edit <bad-commit>
git push origin main

# 撤销一个功能的多次提交，只留一个反向提交
git revert -n feature-start^..feature-end
git commit -m "Revert feature X: causes regression in Y"

# 撤销 revert（"撤销撤销"）
git revert <revert-commit>
```

## 提交说明建议

revert 提交应说明**为什么回退**与**后续计划**，便于日后追踪：

``` text
Revert "Add caching layer"

This reverts commit a1b2c3d.

Reason: cache invalidation causes stale reads in checkout (ISSUE-123).
Will be re-landed after the invalidation logic is fixed.
```

## 常见问题

1.  **revert 后想重新引入改动**：对那个 revert 提交再 revert 一次，或 `cherry-pick` 原提交，见
    [cherry-pick](0465_Tools_Git_CherryPick.md)。
2.  **revert 多个提交的顺序**：从新到旧，Git 对 `A..B` 范围默认按此顺序处理，减少冲突。
3.  **revert 合并提交报 `is a merge but no -m option`**：加 `-m 1`。
4.  **revert 与 `git checkout <旧提交> -- 文件`
    的区别**：后者只恢复文件内容并不生成反向语义，且需要自己提交。
5.  **公共分支能用 reset 吗**：不应该，会改写他人已有的历史。

## 相关文章

  - [reset](0460_Tools_Git_reset.md)
  - [restore 与 switch](0462_Tools_Git_restore.md)
  - [reflog 找回提交](0463_Tools_Git_reflog.md)
  - [merge 与冲突解决](0464_Tools_Git_merge.md)
