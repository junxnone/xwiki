-----

| Title     | Tools Git merge                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:24:51Z`                               |
| Updated @ | `2026-11-30T19:24:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/464) |

-----

# merge 与冲突解决

`git merge`
把另一个分支的历史**合并**到当前分支。大多数合并自动完成；当两边**改了同一处**时产生**冲突**，需要人工决定保留什么。理解合并的类型和冲突标记，是协作开发的基本功。分支基础见
[branch](0115_Tools_Git_branch.md)。

## 两种合并

``` mermaid
flowchart TD
    subgraph FF["Fast-forward 快进"]
        A1["main: A - B"] --> A2["feature: A - B - C - D"] --> A3["合并后 main 直接前移到 D 无新提交"]
    end
    subgraph TW["三方合并"]
        B1["main: A - B - E"] --> B2["feature: A - B - C - D"] --> B3["合并产生新的合并提交 M 有两个父 E 和 D"]
    end
```

图中：

  - **快进**：当前分支是目标分支的**直接祖先**时，Git 只需把指针前移，不产生新提交，历史呈一条直线。
  - **三方合并**：两条分支各自有新提交（已分叉），Git 用**共同祖先 B、当前分支 E、对方分支 D**
    三个版本做合并，生成一个**合并提交 M**（两个父）。

<!-- end list -->

``` bash
git switch main
git merge feature             # 能快进则快进，否则三方合并
git merge --no-ff feature     # 禁止快进，始终生成合并提交（保留"这里合并了一个功能"的痕迹）
git merge --ff-only feature   # 只允许快进，否则报错（保证线性历史）
git merge --squash feature    # 把 feature 的所有改动压成一次改动放进暂存区，自己再提交（不产生合并关系）
git merge --abort             # 合并出现冲突时放弃，回到合并前
```

## 冲突是怎么产生的

两个分支都改了**同一文件的同一区域**，或一边改了另一边删了，Git 无法自动判断：

``` bash
git merge feature
# Auto-merging app.py
# CONFLICT (content): Merge conflict in app.py
# Automatic merge failed; fix conflicts and then commit the result.
git status                    # Unmerged paths: both modified: app.py
```

文件内被插入冲突标记：

``` text
<<<<<<< HEAD
timeout = 30        # 当前分支（main）的版本
=======
timeout = 60        # 被合并分支（feature）的版本
>>>>>>> feature
```

| 标记                            | 含义                    |
| ----------------------------- | --------------------- |
| `<<<<<<< HEAD` 到 `=======`    | 当前分支（你所在的分支）的内容       |
| `=======` 到 `>>>>>>> feature` | 被合并进来的分支的内容           |
| 标记本身                          | 必须**全部删除**，保留你最终想要的内容 |

## 解决步骤

``` bash
# 1. 查看冲突文件
git status
git diff --name-only --diff-filter=U

# 2. 编辑文件：决定保留哪边、或两者结合，删除 <<<< ==== >>>> 标记
#    也可用图形工具：
git mergetool                  # 调用配置的合并工具（meld、vscode、beyond compare）

# 3. 标记为已解决并完成合并
git add app.py
git commit                     # 合并提交；说明默认已填好（Merge branch 'feature'）
# 若是 rebase 过程中的冲突则 git rebase --continue

# 快速取某一方的整个文件
git checkout --ours   app.py   # 采用当前分支版本
git checkout --theirs app.py   # 采用对方版本
git add app.py
```

在 `merge` 中 **ours = 当前分支，theirs = 被合并分支**；在 `rebase` 中**含义相反**（ours = 被
rebase 到的目标，theirs = 你正在重放的提交），这是常见陷阱，见
[rebase](0274_Tools_Git_Rebase.md)。

## 让冲突更容易看懂

``` bash
git config --global merge.conflictStyle zdiff3     # 冲突中同时显示共同祖先版本
git merge feature
```

``` text
<<<<<<< HEAD
timeout = 30
||||||| 共同祖先
timeout = 10
=======
timeout = 60
>>>>>>> feature
```

看到"祖先是 10，我改成 30，对方改成 60"，更容易判断意图。`git log --merge -p 文件` 可查看导致冲突的两边提交。

## 合并策略与选项

``` bash
git merge -X ours feature      # 冲突块自动采用我方（只影响冲突部分，非冲突改动仍合并）
git merge -X theirs feature
git merge -s ours feature      # 策略 ours：形式上合并但完全保留我方内容（常用来"标记已处理"）
git merge -X ignore-space-change feature     # 忽略空白差异造成的冲突
git config --global rerere.enabled true      # 记住冲突解决方式，下次相同冲突自动应用
```

## 合并后的验证与撤销

``` bash
git log --oneline --graph -10       # 查看合并后的图，见 git log
git diff HEAD^1 HEAD                # 合并相对主线带来了什么
# 刚合并还没推送，想撤销：
git reset --hard ORIG_HEAD          # ORIG_HEAD 是合并前的位置，见 reset
# 已推送则用：
git revert -m 1 <merge-commit>      # 见 revert
```

## 减少冲突的习惯

1.  **小步频繁合并/同步主线**：长期分支冲突最多，`git pull --rebase` 或定期 `merge main` 到功能分支。
2.  **提交粒度小**，一个提交一件事。
3.  **团队约定代码格式**（格式化统一），避免因空白/重排造成的冲突，见
    [提交信息规范](0469_Tools_Git_ConventionalCommits.md)。
4.  **避免多人同时大改同一文件**，沟通分工。
5.  二进制文件冲突无法合并，只能选一边，考虑 [Git LFS](0473_Tools_Git_LFS.md) 加锁。

## 常见问题

1.  **合并冲突解决错了怎么办**：未提交时 `git merge --abort` 或 `git checkout -m 文件`
    重新生成冲突标记；已提交用 [reflog](0463_Tools_Git_reflog.md)。
2.  **`git pull` 冲突**：pull = fetch + merge，同样处理，或 `git pull --rebase`。
3.  **文件在两边被重命名**：Git 能检测重命名，若冲突手动选择最终路径。
4.  **标记没删干净就提交**：用 `git diff --check` 或 CI 检查 `<<<<<<<`。

## 相关文章

  - [cherry-pick](0465_Tools_Git_CherryPick.md)
  - [交互式 rebase 整理提交](0466_Tools_Git_InteractiveRebase.md)
  - [rebase](0274_Tools_Git_Rebase.md)
  - [revert](0461_Tools_Git_revert.md)
