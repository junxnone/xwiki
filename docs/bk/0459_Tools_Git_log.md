-----

| Title     | Tools Git log                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:19:58Z`                               |
| Updated @ | `2026-11-30T19:19:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/459) |

-----

# git log

`git log`
显示提交历史，是回答"**谁、什么时候、为什么改了这里**"的首选工具。它的选项非常多：格式、范围、过滤、图形化。掌握几个常用组合就能覆盖
90% 的需求。

## 基本用法

``` bash
git log                       # 完整历史，最新在前；q 退出
git log -5                    # 最近 5 条
git log --oneline             # 每条一行：短哈希 + 标题
git log --oneline --graph --all --decorate    # 带分支图、显示所有分支与标签
git log --stat                # 每次提交改动的文件与行数统计
git log -p                    # 显示每次提交的具体 diff
git log -p -2 file.c          # 某文件最近 2 次提交的 diff
```

`--oneline --graph --all --decorate` 常设为别名：`git config --global alias.lg
"log --oneline --graph --all --decorate"`，之后用 `git lg`。

## 提交图的读法

``` text
* a1b2c3d (HEAD -> feature) add login form
* 9f8e7d6 refactor auth
| * 5c4b3a2 (origin/main, main) hotfix: null check
|/
* 1a2b3c4 (tag: v1.0) release 1.0
```

``` mermaid
gitGraph
    commit id: "1a2b3c4 v1.0"
    branch feature
    commit id: "9f8e7d6 refactor"
    commit id: "a1b2c3d login"
    checkout main
    commit id: "5c4b3a2 hotfix"
```

图中：`*` 是一次提交；`|` 与 `/` 表示分支分叉与汇合；括号里是指向该提交的引用——`HEAD -> feature` 表示当前在
feature 分支，`origin/main` 是远程跟踪分支，`tag:` 为标签。自下而上看是时间由旧到新。

## 按范围筛选

| 写法                          | 含义                            |
| --------------------------- | ----------------------------- |
| `git log A..B`              | 在 B 中但不在 A 中的提交（"B 比 A 多了什么"） |
| `git log main..feature`     | feature 相对 main 的新提交          |
| `git log A...B`             | 两者**各自独有**的提交（对称差）            |
| `git log origin/main..HEAD` | 本地尚未推送的提交                     |
| `git log HEAD..origin/main` | 远程有而本地没有的提交（`fetch` 后）        |
| `git log v1.0..v2.0`        | 两个版本之间的提交，用于发布说明              |
| `git log -- path/file`      | 只看影响某路径的提交（`--` 防止与分支名混淆）     |
| `git log --follow file`     | 跟踪文件**改名**前的历史                |

## 按条件过滤

``` bash
git log --author="Alice"                  # 作者
git log --since="2 weeks ago" --until="2025-01-01"
git log --grep="fix" -i                   # 提交说明包含（-i 忽略大小写）
git log -S"functionName"                  # 改动中新增/删除了该字符串（pickaxe），定位引入点
git log -G"regex"                         # 改动行匹配正则
git log -L 10,30:file.c                   # 追踪某文件第 10–30 行的演变历史
git log --no-merges                       # 排除合并提交
git log --merges                          # 只看合并提交
git log --first-parent                    # 只沿主线（合并提交的第一父）看
git log --diff-filter=D --name-only       # 被删除的文件
```

`-S` 与 `-L` 是**考古利器**：找一行代码是谁、何时、在哪次提交里加入的，比 `blame` 更能看清演变，见 [git
bisect](0471_Tools_Git_bisect.md) 与 [git diff](0277_Tools_Git_diff.md)。

## 自定义输出格式

``` bash
git log --pretty=format:"%h %an %ad %s" --date=short
# a1b2c3d Alice 2025-03-01 add login form
git log --pretty=format:"%C(yellow)%h%Creset %C(green)%an%Creset %s %C(red)%d%Creset"
git log --pretty=oneline --abbrev-commit
git log --format="%H" -1                  # 完整哈希（脚本用）
git shortlog -sn                          # 按作者统计提交数
git shortlog -sn --since="1 year ago" --no-merges
```

| 占位符           | 含义                        |
| ------------- | ------------------------- |
| `%H` / `%h`   | 完整 / 短哈希                  |
| `%an` / `%ae` | 作者名 / 邮箱                  |
| `%ad` / `%ar` | 作者日期 / 相对时间（"3 days ago"） |
| `%s` / `%b`   | 标题 / 正文                   |
| `%d`          | 引用名（分支、标签）                |

## 与其他命令配合

``` bash
git show a1b2c3d                          # 查看某次提交的内容
git show HEAD~2:src/a.c                   # 查看某提交中的某文件
git blame -L 10,20 src/a.c                # 每行最后修改者
git reflog                                # 本地引用移动历史，见 reflog
git log --stat --oneline v1.0..v2.0 > changes.txt     # 生成变更清单
```

## 常见问题

1.  **`git log` 卡住不退出**：分页器，按 `q`；不想分页 `git --no-pager log` 或 `git
    config core.pager cat`。
2.  **看不到某分支的提交**：默认只显示当前分支可达的提交，用 `--all`。
3.  **文件改名后历史断了**：用 `--follow`。
4.  **中文乱码**：终端与 `i18n.logOutputEncoding` 设为 UTF-8。
5.  **日志太长**：结合 `-n`、`--since`、`--author`、路径过滤。
6.  **找不到被删除的提交**：用 [reflog](0463_Tools_Git_reflog.md)。

## 相关文章

  - [reflog 找回提交](0463_Tools_Git_reflog.md)
  - [git diff](0277_Tools_Git_diff.md)
  - [bisect](0471_Tools_Git_bisect.md)
  - [refs 与 HEAD](0476_Tools_Git_Refs.md)
