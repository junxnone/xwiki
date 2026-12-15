-----

| Title     | Tools Git Plumbing                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:20Z`                               |
| Updated @ | `2026-12-15T10:01:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/831) |

-----

# plumbing 与 porcelain 命令

Git
的命令分为两层：\*\*porcelain（瓷器）\*\*是面向用户的高级命令，\*\*plumbing（管道）\*\*是底层、稳定、适合脚本调用的原子命令。Git
最初就是一组 plumbing 工具，porcelain 是后来包在外面的友好界面。

## 对比

|    | porcelain                                | plumbing                                                                        |
| -- | ---------------------------------------- | ------------------------------------------------------------------------------- |
| 目标 | 日常使用                                     | 脚本、工具、内部实现                                                                      |
| 输出 | 面向人，格式可能随版本变化                            | 机器可读，保持稳定                                                                       |
| 例子 | `add`、`commit`、`checkout`、`log`、`status` | `hash-object`、`cat-file`、`update-index`、`write-tree`、`rev-parse`、`for-each-ref` |
| 粒度 | 一条命令完成一个用户意图                             | 一条命令只做一小件事                                                                      |

例如一次 `git commit`，在底层大致等于：

    git add file     = hash-object -w（写 blob） + update-index（更新索引）
    git commit       = write-tree（由索引生成 tree） + commit-tree（生成提交） + update-ref（移动分支）

## 常见的 plumbing 命令

| 类别 | 命令                                                    | 作用               |
| -- | ----------------------------------------------------- | ---------------- |
| 对象 | `hash-object`                                         | 计算或写入对象          |
|    | `cat-file`                                            | 查看对象类型与内容        |
|    | `ls-tree`                                             | 列出 tree 内容       |
|    | `write-tree`、`commit-tree`                            | 创建 tree / commit |
| 索引 | `update-index`、`ls-files`                             | 操作与查看暂存区         |
| 引用 | `update-ref`、`symbolic-ref`、`for-each-ref`、`show-ref` | 管理分支、标签、HEAD     |
| 修订 | `rev-parse`、`rev-list`、`merge-base`                   | 解析与遍历修订          |
| 传输 | `fetch-pack`、`send-pack`、`upload-pack`、`receive-pack` | 协议层              |
| 维护 | `fsck`、`gc`、`pack-objects`、`repack`                   | 对象库管理            |

示例（具体用法见 [常用底层命令](0832_Tools_Git_PlumbingCmds.md)）：

``` bash
git rev-parse HEAD                       # 当前提交的完整哈希
git rev-parse --show-toplevel            # 仓库根目录
git rev-parse --abbrev-ref HEAD          # 当前分支名
git for-each-ref --format='%(refname:short) %(objectname:short)' refs/heads
git cat-file -p HEAD                     # 美化打印提交内容
```

## 什么时候用 plumbing

**在脚本里不要解析 porcelain 的输出**，应使用 plumbing 或稳定的格式选项：

``` bash
# 脆弱：依赖 git status 的人类输出
git status | grep modified

# 稳定：使用 porcelain 选项或 plumbing
git status --porcelain=v1
git diff --quiet; echo $?          # 0 无改动，1 有改动
git diff-index --quiet HEAD --
```

`--porcelain` 选项让某些高级命令（`status`、`blame`、`push`）输出稳定的机器可读格式。

## 学习价值

理解 plumbing 有助于：

  - 弄清 `.git` 目录里各文件的含义，见 [对象模型](0475_Tools_Git_Objects.md)。
  - 排查异常状态，如手工修复损坏的引用或索引。
  - 编写自己的 Git 工具和钩子。

## Reference

  - [Pro Git - Plumbing and
    Porcelain](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)
  - [git(1) - Low-level
    commands](https://git-scm.com/docs/git#_low_level_commands_plumbing)
