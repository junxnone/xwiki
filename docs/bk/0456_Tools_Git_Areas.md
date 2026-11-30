-----

| Title     | Tools Git Areas                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:19:42Z`                               |
| Updated @ | `2026-11-30T19:19:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/456) |

-----

# 工作区 暂存区 仓库

理解 Git 的第一步是理解**三个区域**以及文件在它们之间的流动。Git
用"暂存区"这一中间层，让你**精确挑选**哪些改动进入下一次提交。后续的
[add 与
commit](0457_Tools_Git_Basic.md)、[reset](0460_Tools_Git_reset.md)、[restore](0462_Tools_Git_restore.md)
都是在这三个区域之间搬运内容。

## 三个区域

``` mermaid
flowchart LR
    W["工作区 Working Tree 磁盘上看得见的文件"] -->|"git add"| I["暂存区 Index Staging Area 下一次提交的快照草稿"]
    I -->|"git commit"| H["本地仓库 Repository .git 目录 已提交的历史"]
    H -->|"git checkout 或 switch 或 restore"| W
    I -->|"git restore --staged"| W
    H -->|"git push"| R["远程仓库 Remote"]
    R -->|"git fetch 或 pull"| H
```

图中：

  - **工作区**：你在编辑器里修改的文件。
  - **暂存区（index）**：位于 `.git/index`，记录"**下一次提交将包含什么**"。`git add`
    把工作区的当前内容放入暂存区。
  - **本地仓库**：`.git` 目录中的对象数据库，保存所有已提交的历史（对象结构见
    [对象模型](0475_Tools_Git_Objects.md)）。
  - 箭头表示命令的方向；`push`/`fetch`/`pull` 在本地仓库与远程之间同步。

## 文件的四种状态

| 状态              | 含义            | 如何进入        |
| --------------- | ------------- | ----------- |
| Untracked（未跟踪）  | 新文件，Git 还不管理  | 创建文件        |
| Unmodified（未修改） | 与最近一次提交一致     | `commit` 之后 |
| Modified（已修改）   | 工作区变了，还没暂存    | 编辑已跟踪文件     |
| Staged（已暂存）     | 改动已放入暂存区，等待提交 | `git add`   |

表中状态可用 `git status` 查看，一个文件可以**同时**处于"已暂存"和"已修改"：先 `add`
后又改了一次，暂存区里是第一次的内容，工作区是最新的。

## 亲手观察

``` bash
git init demo && cd demo
echo "v1" > a.txt
git status -s                 # ?? a.txt          未跟踪
git add a.txt
git status -s                 # A  a.txt          已暂存
echo "v2" >> a.txt
git status -s                 # AM a.txt          暂存区是 v1，工作区是 v2
git diff                      # 工作区 与 暂存区 的差异 (v1 → v2)
git diff --staged             # 暂存区 与 最近提交 的差异
git commit -m "add a"         # 提交的是暂存区里的 v1，不含 v2
git status -s                 #  M a.txt          v2 仍未暂存
```

`git status -s` 两列字母：**左列 = 暂存区相对 HEAD**，**右列 =
工作区相对暂存区**（`A`/`M`/`D`/`?`）。三种 diff 对应三对比较，见 [git
diff](0277_Tools_Git_diff.md)：

| 命令                  | 比较         |
| ------------------- | ---------- |
| `git diff`          | 工作区 ↔ 暂存区  |
| `git diff --staged` | 暂存区 ↔ HEAD |
| `git diff HEAD`     | 工作区 ↔ HEAD |

## 暂存区的价值

``` bash
git add -p                    # 交互式逐块（hunk）选择：一个文件里只提交一部分改动
git add -u                    # 暂存所有已跟踪文件的修改与删除
git add -A                    # 暂存全部（含新文件）
git restore --staged a.txt    # 从暂存区撤出（工作区保留），见 restore
```

典型用法：一次改动混合了"修 bug"与"顺手重构"，用 `git add -p` 把它们拆成**两个干净的提交**，便于评审与回退，见
[提交信息规范](0469_Tools_Git_ConventionalCommits.md)。

## 常见问题

1.  **`git add` 后又改了文件，提交里有吗？** 没有，提交的是 `add` 时的内容；需要再次 `add`。
2.  **`git commit -a` 是什么？** 自动暂存所有已跟踪文件的修改再提交（**不含新文件**）。
3.  **暂存区在哪？** `.git/index` 二进制文件；`git ls-files --stage` 可列出，见
    [对象模型](0475_Tools_Git_Objects.md)。
4.  **为什么有暂存区？** 把"写代码"与"组织提交"分开，让提交更干净。
5.  **移除暂存文件**：见 [移除暂存文件](0119_Tools_Git_RMStageFile.md)。

## 相关文章

  - [init clone add commit](0457_Tools_Git_Basic.md)
  - [git diff](0277_Tools_Git_diff.md)
  - [reset](0460_Tools_Git_reset.md)
  - [restore 与 switch](0462_Tools_Git_restore.md)
