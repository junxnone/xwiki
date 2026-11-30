-----

| Title     | Tools Git InteractiveRebase                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:25:02Z`                               |
| Updated @ | `2026-11-30T19:25:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/466) |

-----

# 交互式 rebase 整理提交

提交历史是给**人读**的。开发过程中常有"WIP"、"fix
typo"、"再改一下"这类零碎提交；合并之前把它们**整理**成清晰、可评审的提交序列，是一种好习惯。**`git
rebase -i`（交互式变基）**可以对一段历史做**合并（squash）、重排、改说明、拆分、删除**。基础的 rebase 概念见
[rebase](0274_Tools_Git_Rebase.md)。

> **规则**：只整理**尚未推送/未被他人使用**的提交；已推送的公共历史改写会给协作者带来麻烦。

## 启动

``` bash
git rebase -i HEAD~4              # 整理最近 4 个提交
git rebase -i main                # 整理当前分支相对 main 的所有提交
git rebase -i --root              # 从第一个提交开始
```

打开编辑器，列出提交（**最旧在最上**，与 `git log` 相反）：

``` text
pick a1b2c3d add login form
pick 9f8e7d6 wip
pick 5c4b3a2 fix typo in login
pick 1a2b3c4 add logout

# Commands:
# p, pick   = 使用提交
# r, reword = 使用提交，但修改说明
# e, edit   = 使用提交，停下来修改内容（可拆分）
# s, squash = 合并到上一个提交，保留并合并说明
# f, fixup  = 合并到上一个提交，丢弃本提交说明
# d, drop   = 删除提交
# x, exec   = 运行命令
```

修改每行开头的命令，保存退出，Git 按新计划重放提交。

``` mermaid
flowchart LR
    A["原历史 login wip fix-typo logout"] -->|"rebase -i 修改计划"| B["新历史 login 合并了 wip 与 fix-typo 然后 logout"]
```

图中：`wip` 与 `fix typo` 被 `fixup` 到 `login` 中，历史由 4 个提交变成 2
个干净提交；每个新提交的**哈希都会改变**（因为父提交变了）。

## 常见操作

``` text
# 1. 合并零碎提交
pick a1b2c3d add login form
fixup 9f8e7d6 wip
fixup 5c4b3a2 fix typo in login
pick 1a2b3c4 add logout

# 2. 重排顺序：直接调换行的位置（可能产生冲突）
# 3. 修改说明：把 pick 改为 reword，保存后会逐个让你编辑说明
# 4. 删除提交：改为 drop 或删除该行（删除所有行 = 取消 rebase）
# 5. 拆分提交：改为 edit，停下后：
```

``` bash
# 拆分一个提交（停在 edit 的提交上）
git reset HEAD^                  # 撤销该提交，改动回到工作区，见 reset
git add -p src/a.c && git commit -m "refactor a"
git add -p src/b.c && git commit -m "feat b"
git rebase --continue
```

## fixup 与 autosquash：更省事的流程

先正常提交，事后针对某个旧提交做"修复提交"，再自动归并：

``` bash
git commit --fixup a1b2c3d             # 创建提交 "fixup! add login form"
git commit --squash a1b2c3d            # 创建 "squash! ..."，合并时保留说明
git rebase -i --autosquash main        # 自动把 fixup!/squash! 提交排到对应提交下并设置动作
git config --global rebase.autoSquash true    # 默认开启
```

流程：评审意见修改 → `git commit --fixup <原提交>` → 推送前 `rebase -i --autosquash`
整理，评审记录清晰。

## 过程控制

``` bash
git rebase --continue              # 解决冲突/编辑完后继续
git rebase --skip                  # 跳过当前提交
git rebase --abort                 # 放弃，回到开始前
git rebase --edit-todo             # 重新编辑计划
git reflog                         # 搞砸了：找到 rebase 前的 HEAD，git reset --hard 回去，见 reflog
```

冲突解决同合并，见 [merge 与冲突解决](0464_Tools_Git_merge.md)；注意 rebase 中 ours/theirs
含义互换。

## 整理后推送

``` bash
git push --force-with-lease          # 改写了已推送到自己分支的历史，需强推
```

**`--force-with-lease`** 在远程分支被别人更新过时拒绝推送，比 `--force`
安全；只对**自己的功能分支**使用，不要强推 `main`，见 [Git
Flow](0467_Tools_Git_Flow.md)、[Trunk
Based](0468_Tools_Git_TrunkBased.md)。

## 整理的目标

| 好的提交序列               | 说明                                                 |
| -------------------- | -------------------------------------------------- |
| 每个提交**自洽**，能编译、测试通过  | 便于 `bisect`，见 [bisect](0471_Tools_Git_bisect.md)   |
| 一个提交一个逻辑改动           | 评审者易读                                              |
| 说明准确                 | 遵循 [提交信息规范](0469_Tools_Git_ConventionalCommits.md) |
| 没有 WIP、调试代码、无意义"fix" | 合并前清理                                              |

## 常见问题

1.  **编辑器里提交顺序相反**：最旧在上，符合重放顺序。
2.  **整理后丢了提交**：`reflog` 找回。
3.  **`squash` 与 `fixup` 区别**：squash 保留并合并说明供编辑；fixup 直接丢弃本条说明。
4.  **rebase 含合并提交**：默认会"拍平"，要保留用 `--rebase-merges`。
5.  **想整理但提交已推送并有人基于它开发**：不要整理，改用 [revert](0461_Tools_Git_revert.md)
    或新增提交。

## 相关文章

  - [rebase](0274_Tools_Git_Rebase.md)
  - [reflog 找回提交](0463_Tools_Git_reflog.md)
  - [提交信息规范 Conventional Commits](0469_Tools_Git_ConventionalCommits.md)
  - [cherry-pick](0465_Tools_Git_CherryPick.md)
