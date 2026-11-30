-----

| Title     | Tools Git CherryPick                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:24:57Z`                               |
| Updated @ | `2026-11-30T19:24:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/465) |

-----

# cherry-pick

`git cherry-pick`
把**其他分支上的某个（或某几个）提交**"摘"过来，在当前分支上**重放为新提交**（内容相同、哈希不同）。适合只想要某个修复、不想合并整个分支的场景，如把
main 上的 hotfix 同步到发布分支。

## 基本用法

``` bash
git switch release/1.0
git cherry-pick a1b2c3d              # 把 a1b2c3d 的改动应用为当前分支的新提交
git cherry-pick a1b2c3d 9f8e7d6      # 多个提交，按给出顺序
git cherry-pick A^..B                # 范围 A 到 B（含 A 与 B）
git cherry-pick -n a1b2c3d           # --no-commit：只应用改动到工作区/暂存区，不自动提交（可合并多个再一起提交）
git cherry-pick -x a1b2c3d           # 在提交说明末尾追加 "(cherry picked from commit a1b2c3d)"，便于追溯
git cherry-pick -e a1b2c3d           # 编辑提交说明
git cherry-pick -m 1 <merge>         # 摘合并提交，需指定保留的父
```

``` mermaid
flowchart LR
    subgraph main
        A["A"] --> B["B"] --> F["F 修复"] --> G["G"]
    end
    subgraph release
        A2["A"] --> B2["B"] --> F2["F' 摘取的修复 新哈希"]
    end
    F -.->|"cherry-pick F"| F2
```

图中：`release` 分支只想要 main 上的修复 F，不要 G；`cherry-pick F` 在 release 上生成
**F'**（内容相同、哈希不同，父提交不同）。它与 F 是**两个独立提交**，Git 不记录它们之间的关系（除非用 `-x`
在说明里留痕）。

## 冲突处理

``` bash
git cherry-pick a1b2c3d
# error: could not apply a1b2c3d... 说明
git status                           # 找冲突文件，解决方法同合并
git add 文件
git cherry-pick --continue           # 继续
git cherry-pick --skip               # 跳过这个提交（序列中）
git cherry-pick --abort              # 放弃整个 cherry-pick，回到操作前
```

冲突解决细节见 [merge
与冲突解决](0464_Tools_Git_merge.md)；因为摘取的提交依赖前面的改动（上下文不同），冲突比合并更常见。

## 典型场景

| 场景             | 做法                                                                        |
| -------------- | ------------------------------------------------------------------------- |
| **发布分支回移修复**   | 在 main 修复，`cherry-pick -x` 到 release 与 stable 分支（Linux 内核 stable 即如此）     |
| 提交在错误分支        | 在正确分支 `cherry-pick` 它，再回错误分支 `reset` 掉，见 [reset](0460_Tools_Git_reset.md) |
| 拆出独立改动         | 从功能分支把通用的重构提交摘到 main 先合入                                                  |
| 找回丢失的提交        | 在 [reflog](0463_Tools_Git_reflog.md) 中找到哈希再 cherry-pick                   |
| 复用别人 fork 里的提交 | `git fetch 其他远程` 后 cherry-pick                                            |

## 注意事项与替代

  - **产生重复提交**：之后合并这两个分支时，同样的改动出现两次提交，Git
    通常能识别内容相同而不冲突，但历史图会让人困惑；cherry-pick
    应当**谨慎使用**，长期并行的分支优先用合并。
  - **依赖前序提交**：被摘提交若依赖未摘的提交，会编译失败或冲突，需一并摘取。
  - **查看哪些提交还没被摘**：

<!-- end list -->

``` bash
git cherry -v release main           # 列出 main 有而 release 没有（按补丁内容比较）的提交，+ 表示未应用，- 表示已应用
git log --cherry-pick --left-right --oneline main...release     # 对称差中忽略内容相同的提交
```

  - **整个分支的移植**用 [rebase --onto](0274_Tools_Git_Rebase.md) 更合适：`git
    rebase --onto 新基 旧基 分支`。
  - 撤销已摘取的提交：[revert](0461_Tools_Git_revert.md)。

## 常见问题

1.  **`cherry-pick` 一个合并提交报错**：需要 `-m 1` 指明主线父。
2.  **摘取后提交说明里没有来源**：加 `-x`；回移到公开分支时建议总是加。
3.  **想一次摘取一整个功能分支的提交**：`git cherry-pick main..feature`，或改用
    `merge`/`rebase`。
4.  **报 `The previous cherry-pick is now empty`**：该改动已存在于当前分支，`git
    cherry-pick --skip`，或 `--allow-empty`。
5.  **作者信息**：cherry-pick 保留**原作者**，提交者变成你。

## 相关文章

  - [merge 与冲突解决](0464_Tools_Git_merge.md)
  - [交互式 rebase 整理提交](0466_Tools_Git_InteractiveRebase.md)
  - [reflog 找回提交](0463_Tools_Git_reflog.md)
  - [Git Flow](0467_Tools_Git_Flow.md)
