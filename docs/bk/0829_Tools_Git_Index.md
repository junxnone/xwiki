-----

| Title     | Tools Git Index                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:16Z`                               |
| Updated @ | `2026-12-15T10:01:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/829) |

-----

# index 暂存区的结构

index（索引，也叫暂存区、cache）是介于工作区与仓库之间的一层。它存储着“**下一次提交将要包含的内容**”。物理上是
`.git/index` 这个二进制文件。概念层面见 [工作区 暂存区
仓库](0456_Tools_Git_Areas.md)，本文从底层看它存了什么。

## 它保存什么

index 是一个**按路径排序的文件条目列表**，每个条目记录：

| 字段                           | 含义                                  |
| ---------------------------- | ----------------------------------- |
| 路径名                          | 相对仓库根目录                             |
| 对象 ID                        | 文件内容对应的 blob 哈希                     |
| mode                         | 文件模式（100644、100755、120000…）         |
| stage                        | 合并阶段：0 正常，1/2/3 表示冲突的三个版本           |
| ctime / mtime                | 文件元数据变更时间、修改时间                      |
| dev / ino / uid / gid / size | 文件系统元数据，用于快速判断是否被修改                 |
| flags                        | 路径长度、assume-valid、skip-worktree 等标志 |

## 查看

``` bash
git ls-files --stage
# 100644 e69de29bb2d1d6434b8b29ae775ad8c2e48c5391 0 empty.txt
# 100644 ce013625030ba8dba906f756967f9e9ca394464a 0 a.txt

git ls-files --debug a.txt          # 含元数据（ctime、mtime、size…）
git ls-files -u                     # 只看未合并（冲突）条目
```

## 它如何提升速度

`git status` 需要判断哪些文件被修改。为避免每次都读取并哈希全部文件，Git 先比较文件的
`mtime`、`size`、`inode` 等元数据与 index 中记录的是否一致，不一致才重新计算哈希。这就是 “stat 缓存”
作用。

因此：

  - 大仓库 `status` 慢，往往是文件系统 `stat` 次数太多，见 [fsmonitor 与 untracked
    cache](0851_Tools_Git_FSMonitor.md)。
  - 执行 `git status` 偶尔会刷新 index 文件。

## 提交时发生什么

    工作区文件 ──git add──> blob 写入对象库，index 条目更新
                                       │
                                       ▼
                        git commit：由 index 生成 tree 对象，再生成 commit

`git commit` 实际上是调用 `write-tree`，把 index 转成 tree：

``` bash
git write-tree          # 输出根 tree 的哈希
```

所以**提交内容由 index 决定，而不是工作区**，这也是可以用 `git add -p` 精确选择提交内容的原因。

## 冲突时的 index

合并冲突的文件会有三个 stage 条目：

| stage | 内容            |
| ----- | ------------- |
| 1     | 共同祖先（base）    |
| 2     | 当前分支（ours）    |
| 3     | 被合并分支（theirs） |

``` bash
git ls-files -u
git show :1:file.txt     # 查看祖先版本
git show :2:file.txt     # ours
git show :3:file.txt     # theirs
```

解决冲突并 `git add` 后，stage 1/2/3 合并为 stage 0。

## 与索引相关的特殊标志

``` bash
git update-index --assume-unchanged file     # 假定未修改，不再检查（性能优化，易引起误会）
git update-index --skip-worktree file        # 告诉 Git 忽略本地对该文件的修改
git update-index --chmod=+x script.sh        # 直接修改模式位
```

它们的主要作用与风险见 [文件权限与 filemode](0797_Tools_Git_filemode.md)。

## 其他扩展

index 文件还包含若干**扩展**：目录树缓存（TREE，加速 `write-tree`）、未跟踪缓存（UNTR）、fsmonitor
标记（FSMN）、稀疏目录信息（sparse）等。

## Reference

  - [gitformat-index](https://git-scm.com/docs/gitformat-index)
  - [Pro Git - Git
    Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)
