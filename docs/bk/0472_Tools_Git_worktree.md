-----

| Title     | Tools Git worktree                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:25:35Z`                               |
| Updated @ | `2026-11-30T19:25:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/472) |

-----

# worktree

通常一个仓库只有**一个工作目录**，想同时看/改两个分支就得频繁 `stash` 与切换，或者再 `clone`
一份（浪费空间、对象不共享）。**`git worktree`**
让**同一个仓库拥有多个工作目录**，每个目录检出不同的分支，**共享同一个 `.git`
对象库**，创建几乎瞬间完成、占用很小。

## 结构

``` mermaid
flowchart TD
    G[".git 共享对象库 与 refs"] --> W1["主工作区 myproj 分支 main"]
    G --> W2["../myproj-hotfix 分支 hotfix/123"]
    G --> W3["../myproj-review 分支 pr-456"]
```

图中：三个目录同时存在、各自检出一个分支；它们共享同一份历史与对象，所以**不会重复下载**，在一处提交，其他 worktree
立刻能看到该分支的新提交。

## 基本用法

``` bash
git worktree add ../myproj-hotfix hotfix/123            # 在上一级创建目录，检出已有分支
git worktree add -b feature/x ../myproj-x main          # 新建分支 feature/x（基于 main）并检出到新目录
git worktree add --detach ../myproj-v1 v1.0             # 分离 HEAD 检出某标签，用于查看/编译旧版本
git worktree add ../myproj-pr origin/pr/456             # 检出某个远程分支
git worktree list                                       # 查看所有工作树
# /home/u/myproj        a1b2c3d [main]
# /home/u/myproj-hotfix 9f8e7d6 [hotfix/123]
git worktree remove ../myproj-hotfix                    # 删除（目录需干净）
git worktree remove --force ../myproj-hotfix            # 强制删除（有未提交改动）
git worktree prune                                      # 清理已被手动删除目录的记录
git worktree move ../myproj-x ../x-new                  # 移动
git worktree lock ../myproj-usb --reason "on USB"       # 锁定，防止被 prune
```

## 典型场景

| 场景                                    | 做法                                                                                                  |
| ------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **紧急修复**：正在开发，需要立刻修线上 bug             | `git worktree add ../hotfix main` → 在新目录修复提交，原目录的未提交改动**不受影响**（无需 [stash](0331_Tools_Git_stash.md)） |
| **评审 PR**：想跑一下别人的分支                   | 新 worktree 检出该分支，运行测试，用完删除                                                                          |
| **对比/编译多个版本**                         | 为 v1、v2 各开 worktree，并排运行                                                                            |
| **长时间编译**：在一个 worktree 编译，同时在另一个继续写代码 | 不会互相干扰构建目录                                                                                          |
| **并行 AI/脚本任务**                        | 每个任务独立 worktree，隔离工作区                                                                               |
| **发布构建**                              | 对 tag 建 worktree 干净构建，不受本地改动污染                                                                      |

## 规则与限制

1.  **同一个分支不能同时在两个 worktree 检出**（会破坏 HEAD/index 一致性）；需要时用 `--detach`
    或新建分支。
2.  每个 worktree 有**自己的工作区、暂存区（index）和 HEAD**，但共享分支、标签、对象、配置。
3.  子模块在 worktree 中支持有限（需分别初始化），见
    [submodule](0114_Tools_Git_submodule.md)。
4.  在一个 worktree 里 `git gc`、`fetch` 对所有 worktree 生效。
5.  目录删除请用 `git worktree remove`，直接 `rm -rf` 后需 `git worktree prune`。

## 底层

``` bash
ls .git/worktrees/                 # 每个附加 worktree 的元数据目录（HEAD、index、gitdir）
cat ../myproj-hotfix/.git          # 文件内容：gitdir: /home/u/myproj/.git/worktrees/myproj-hotfix
```

附加 worktree 的 `.git` 是一个**文件**（不是目录），指回主仓库的 `.git/worktrees/<名>`；HEAD 与
index 存放在那里。对象与 refs 在主 `.git` 下共享，原理见
[对象模型](0475_Tools_Git_Objects.md)、[refs 与
HEAD](0476_Tools_Git_Refs.md)。

## 与其他方式对比

| 方式                               | 磁盘占用    | 速度    | 隔离         | 备注                                        |
| -------------------------------- | ------- | ----- | ---------- | ----------------------------------------- |
| `git stash` + 切换分支               | 无       | 快     | 差（构建缓存会失效） | 适合短暂切换，见 [stash](0331_Tools_Git_stash.md) |
| 多次 `git clone`                   | 大（对象复制） | 慢     | 完全         | 对象不共享                                     |
| `git clone --shared/--reference` | 小       | 快     | 较好         | 依赖原仓库，易出问题                                |
| **`git worktree`**               | **小**   | **快** | 好          | 同仓库多分支并行首选                                |

## 常见问题

1.  **`fatal: 'main' is already checked out at ...`**：该分支已被另一个 worktree
    使用，换分支或 `--detach`。
2.  **IDE 打开多个 worktree**：每个目录当作独立项目打开即可；索引缓存各自独立。
3.  **删除后 `git worktree list` 仍有记录**：执行 `git worktree prune`。
4.  **构建产物目录互相影响**：每个 worktree 的 `build/` 在各自目录，互不影响；CMake out-of-source
    构建见 [CMake 概览](0053_Build_Cmake.md)。
5.  **大仓库每次切换分支很慢**：用 worktree 常驻多个分支，配合
    [sparse-checkout](0474_Tools_Git_SparseCheckout.md)。

## 相关文章

  - [stash](0331_Tools_Git_stash.md)
  - [branch](0115_Tools_Git_branch.md)
  - [sparse-checkout](0474_Tools_Git_SparseCheckout.md)
  - [refs 与 HEAD](0476_Tools_Git_Refs.md)
