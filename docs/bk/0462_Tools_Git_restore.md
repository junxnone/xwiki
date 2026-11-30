-----

| Title     | Tools Git restore                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:20:13Z`                               |
| Updated @ | `2026-11-30T19:20:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/462) |

-----

# restore 与 switch

早期 `git checkout` 一个命令身兼数职：**切换分支**、**恢复文件**、**创建分支**、**分离
HEAD**，容易混淆也容易误操作。Git 2.23 起把它拆成两个语义清晰的命令：**`git
switch`**（只管分支）与 **`git restore`**（只管文件）。新项目建议直接使用它们。

## 对应关系

| 目的              | 旧写法（checkout）                  | 新写法                                 |
| --------------- | ------------------------------ | ----------------------------------- |
| 切换分支            | `git checkout dev`             | `git switch dev`                    |
| 创建并切换           | `git checkout -b feat`         | `git switch -c feat`                |
| 切回上一个分支         | `git checkout -`               | `git switch -`                      |
| 切换到某提交（分离 HEAD） | `git checkout a1b2c3d`         | `git switch --detach a1b2c3d`       |
| 丢弃工作区改动         | `git checkout -- file`         | `git restore file`                  |
| 撤出暂存区           | `git reset HEAD file`          | `git restore --staged file`         |
| 从某提交取文件         | `git checkout a1b2c3d -- file` | `git restore --source=a1b2c3d file` |

表中旧写法仍然可用，但 `checkout` 同一命令既改指针又改文件，所以最容易**误删未提交的改动**。

## git restore

``` bash
git restore file.txt                  # 丢弃工作区对 file.txt 的修改，恢复为暂存区/HEAD 版本 ⚠不可恢复
git restore .                         # 丢弃所有工作区修改 ⚠
git restore --staged file.txt         # 把 file.txt 从暂存区撤出，工作区保留（取消 git add）
git restore --staged --worktree file.txt   # 同时撤暂存并丢弃工作区修改，回到 HEAD
git restore --source=HEAD~2 file.txt  # 从两个提交之前取该文件的版本放进工作区
git restore --source=main -- src/     # 从 main 分支取整个目录
git restore -p file.txt               # 交互式逐块决定恢复哪些改动
```

``` mermaid
flowchart LR
    H["HEAD 最近提交"] -->|"restore --staged 或 reset"| I["暂存区"]
    I -->|"restore"| W["工作区"]
    H -->|"restore --source=HEAD --worktree"| W
```

图中：`restore` 的数据流向是"**从右到左取回**"：默认用暂存区内容覆盖工作区；加 `--staged` 用 HEAD
覆盖暂存区；`--source` 指定从哪个提交取。三个区域的含义见 [工作区 暂存区
仓库](0456_Tools_Git_Areas.md)。

**⚠ `git restore 文件` 会直接覆盖工作区、无法撤销**（那些改动从未提交过），执行前先用 `git diff` 确认，或用
[stash](0331_Tools_Git_stash.md) 暂存。

## git switch

``` bash
git switch main                       # 切换到已有分支
git switch -c feature/login           # 创建并切换（基于当前 HEAD）
git switch -c hotfix origin/main      # 基于远程分支创建并切换
git switch --track origin/dev         # 创建跟踪远程 dev 的本地分支（通常 switch dev 即可自动跟踪）
git switch -                          # 回到上一个分支
git switch --detach v1.0              # 分离 HEAD 查看旧版本，见 refs 与 HEAD
git switch -C feature                 # 强制创建（若已存在则重置到当前位置）
git switch --discard-changes main     # 切换并丢弃本地修改 ⚠
```

切换分支时若本地有**与目标分支冲突的未提交改动**，Git
会拒绝并提示；处理方式：提交、[stash](0331_Tools_Git_stash.md)，或带上改动（`-m`
合并方式切换，较少用）。分支管理见 [branch](0115_Tools_Git_branch.md)。

## 找回与恢复文件的常见场景

``` bash
# 1. 误改了文件，想恢复成上次提交的样子
git restore app.py

# 2. 误 add 了不该提交的文件
git restore --staged secrets.env

# 3. 想看某文件两周前的内容并取回
git log --oneline -- app.py
git restore --source=a1b2c3d app.py

# 4. 误删了文件（还没提交删除）
git restore deleted.txt

# 5. 已提交了删除，想找回
git restore --source=HEAD~1 deleted.txt

# 6. 看旧版本代码但不想动分支
git switch --detach v1.0       # 看完 git switch - 回来
```

## 常见问题

1.  **`restore` 后改动不见了**：这是预期——它覆盖工作区；找不回时检查编辑器本地历史。
2.  **`switch` 报 `Your local changes would be overwritten`**：先
    `stash`/提交，再切换。
3.  **旧 Git 没有 `switch/restore`**：升级到 2.23+ 或继续使用 `checkout`。
4.  **`restore` 与 `reset` 区别**：`reset` 移动分支指针（可带路径），`restore` 永远只改文件，见
    [reset](0460_Tools_Git_reset.md)。
5.  **`HEAD detached`**：`switch --detach` 或 `switch <tag>`
    的结果，新提交要建分支保存，见 [refs 与
    HEAD](0476_Tools_Git_Refs.md)。

## 相关文章

  - [reset](0460_Tools_Git_reset.md)
  - [revert](0461_Tools_Git_revert.md)
  - [branch](0115_Tools_Git_branch.md)
  - [stash](0331_Tools_Git_stash.md)
