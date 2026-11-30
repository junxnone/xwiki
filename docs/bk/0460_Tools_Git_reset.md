-----

| Title     | Tools Git reset                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:20:03Z`                               |
| Updated @ | `2026-11-30T19:20:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/460) |

-----

# git reset

`git reset` 把**当前分支指针（HEAD）移动到另一个提交**，并按模式决定是否同时改动**暂存区**和**工作区**。它是 Git
里最容易误解、也最危险的命令之一；先搞清楚三个区域（见 [工作区 暂存区
仓库](0456_Tools_Git_Areas.md)），三种模式就一目了然。

## 三种模式

``` mermaid
flowchart LR
    subgraph G["reset 到目标提交"]
    S["--soft 只移动 HEAD"] --> M["--mixed 默认 移动 HEAD 并重置暂存区"] --> H["--hard 移动 HEAD 重置暂存区 并 覆盖工作区"]
    end
```

图中：从左到右影响范围**逐级扩大**：`--soft` 只动 HEAD；`--mixed` 还重置暂存区；`--hard`
连工作区文件也覆盖。

| 模式            | HEAD / 分支 | 暂存区   | 工作区       | 典型用途                    |
| ------------- | --------- | ----- | --------- | ----------------------- |
| `--soft`      | 移动        | 保留    | 保留        | 撤销提交但保留暂存，**合并多个提交为一个** |
| `--mixed`（默认） | 移动        | 重置为目标 | 保留        | 撤销提交与暂存，改动留在工作区重新整理     |
| `--hard`      | 移动        | 重置为目标 | **覆盖为目标** | **丢弃**所有未提交与已撤销的改动      |

`--hard` 会**丢失工作区未提交的改动**（Git 无法找回，因为它们从未被提交）；已提交的内容仍可通过
[reflog](0463_Tools_Git_reflog.md) 找回。

## 演示

``` bash
# 假设历史：A - B - C（HEAD 在 C）
git reset --soft HEAD~1      # HEAD 回到 B；C 的改动仍在暂存区，可直接重新 commit
git reset HEAD~1             # (--mixed) HEAD 回到 B；C 的改动在工作区，未暂存
git reset --hard HEAD~1      # HEAD 回到 B；C 的改动被彻底丢弃
git reset --hard origin/main # 本地分支强制与远程一致（丢弃本地提交与改动）
```

`HEAD~1` 表示 HEAD 的上一个提交，`HEAD~3` 上三个，`HEAD^2` 是合并提交的第二个父，见 [refs 与
HEAD](0476_Tools_Git_Refs.md)。

## 取消暂存（reset 路径）

``` bash
git reset HEAD file.txt      # 把 file.txt 从暂存区撤出，工作区不变（等价 git restore --staged）
git reset                    # 取消全部暂存
```

带路径的 `reset` **不移动 HEAD**，只让暂存区中该路径恢复为 HEAD 的版本；新版本更推荐 `git restore
--staged`，见 [restore 与
switch](0462_Tools_Git_restore.md)、[移除暂存文件](0119_Tools_Git_RMStageFile.md)。

## 常见场景

| 场景                | 命令                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| 刚提交，发现漏了文件        | `git add 文件 && git commit --amend --no-edit`（或 `reset --soft HEAD~1` 后重提）                               |
| 把最近 3 个提交压成 1 个   | `git reset --soft HEAD~3 && git commit -m "合并"`（更灵活见 [交互式 rebase](0466_Tools_Git_InteractiveRebase.md)） |
| 提交到了错误的分支         | `git branch 新分支`（保留提交）→ `git reset --hard HEAD~1` 回退原分支 → 切到正确分支                                        |
| 放弃所有本地修改与提交，对齐远程  | `git fetch && git reset --hard origin/main`                                                             |
| 回退到某个旧版本重新开始      | `git reset --hard <commit>`                                                                             |
| 撤销 `reset --hard` | `git reflog` 找到之前的 HEAD，再 `git reset --hard HEAD@{1}`                                                   |

## reset 与 revert 的区别

|        | reset              | revert                                       |
| ------ | ------------------ | -------------------------------------------- |
| 做什么    | **移动分支指针**，历史被"抹掉" | **新增一个反向提交**，历史保留                            |
| 改写历史   | 是                  | 否                                            |
| 已推送的提交 | **不应使用**（需强推，影响他人） | **应使用**，安全                                   |
| 适合     | 本地未推送的整理           | 公共分支上撤销，见 [revert](0461_Tools_Git_revert.md) |

规则：**已经推送并被别人拉取的提交，不要用 reset 回退**，用 revert。

## 安全习惯

``` bash
git status                      # reset --hard 前先确认没有想保留的未提交改动
git stash                       # 先暂存，见 stash；之后随时取回
git branch backup-before-reset  # 打个备份分支，出错能回去
git reflog                      # 误操作后用它找回
git reset --keep HEAD~1         # 更安全的 hard：若有冲突的本地改动则拒绝
```

## 常见问题

1.  **`reset --hard` 后改动没了怎么办？** 已提交的用
    [reflog](0463_Tools_Git_reflog.md) 找回；从未提交的工作区改动通常无法恢复（编辑器的本地历史可能有）。
2.  **`reset` 后 `push` 被拒绝**：历史被改写，需要 `git push
    --force-with-lease`——**仅限私有分支**。
3.  **`HEAD~` 与 `HEAD^` 区别**：单亲提交相同；合并提交上 `^2` 取第二父，`~2` 是祖父。
4.  **`reset` 与 `checkout`/`restore` 区别**：`reset` 移动分支指针；`restore`
    只改文件，不移动指针。

## 相关文章

  - [revert](0461_Tools_Git_revert.md)
  - [restore 与 switch](0462_Tools_Git_restore.md)
  - [reflog 找回提交](0463_Tools_Git_reflog.md)
  - [stash](0331_Tools_Git_stash.md)
