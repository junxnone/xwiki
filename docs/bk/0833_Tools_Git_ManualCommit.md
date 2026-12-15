-----

| Title     | Tools Git ManualCommit                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:24Z`                               |
| Updated @ | `2026-12-15T10:01:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/833) |

-----

# 手工构造一个提交

不使用 `git add` 和 `git commit`，仅用底层命令创建一个提交。这个练习能直观地展示：**提交 = 一个指向目录树的对象 +
元数据**，分支只是一个保存哈希的文件。

准备一个空仓库：

``` bash
git init manual && cd manual
```

## 步骤 1：写入文件内容（blob）

``` bash
echo 'version 1' | git hash-object -w --stdin
# 83baae61804e65cc73a7201a7252750c76066a30     记为 BLOB1
```

## 步骤 2：登记到暂存区

``` bash
git update-index --add --cacheinfo 100644 83baae61804e65cc73a7201a7252750c76066a30 test.txt
git ls-files --stage
# 100644 83baae61804e65cc73a7201a7252750c76066a30 0 test.txt
```

## 步骤 3：由暂存区生成 tree

``` bash
git write-tree
# d8329fc1cc938780ffdd9f94e0d364e0ea74f579     记为 TREE1
git cat-file -p d8329f
# 100644 blob 83baae61804e65cc73a7201a7252750c76066a30    test.txt
```

## 步骤 4：创建 commit

``` bash
echo 'first commit' | git commit-tree d8329f
# fdf4fc3344e67ab068f836878b6c4951e3b15f3d     记为 C1
```

此时提交对象已存在，但**还没有任何分支指向它**，`git log` 看不到：

``` bash
git cat-file -p fdf4fc
# tree d8329fc1cc938780ffdd9f94e0d364e0ea74f579
# author ... 
# committer ...
#
# first commit
```

## 步骤 5：让分支指向它

``` bash
git update-ref refs/heads/main fdf4fc3344e67ab068f836878b6c4951e3b15f3d
git log --oneline
# fdf4fc3 first commit
```

`update-ref` 本质上是把哈希写入 `.git/refs/heads/main` 文件：

``` bash
cat .git/refs/heads/main
# fdf4fc3344e67ab068f836878b6c4951e3b15f3d
```

## 创建第二个提交

``` bash
echo 'version 2' | git hash-object -w --stdin           # BLOB2
git update-index --cacheinfo 100644 <BLOB2> test.txt
git write-tree                                           # TREE2
echo 'second commit' | git commit-tree <TREE2> -p fdf4fc # -p 指定父提交
git update-ref refs/heads/main <新提交>
```

    C1 ── C2 ◄── main
     │      │
    TREE1  TREE2

## 与日常命令对应

| 手工步骤                                        | 日常命令                   |
| ------------------------------------------- | ---------------------- |
| `hash-object -w` + `update-index`           | `git add`              |
| `write-tree` + `commit-tree` + `update-ref` | `git commit`           |
| 修改 `refs/heads/*`                           | `git branch` / 提交时自动移动 |

## 为什么值得做一次

  - 理解 `HEAD`、分支名、提交都只是**指向哈希的名字**。
  - 理解 Git 的历史是由不可变对象构成的有向图，见 [对象模型](0475_Tools_Git_Objects.md) 与 [refs
    HEAD 与 detached HEAD](0476_Tools_Git_Refs.md)。
  - 排查异常时，知道如何用 plumbing 手工修复引用或找回对象，见
    [误删分支或提交后恢复](0847_Tools_Git_Recover.md)。

各命令的细节见 [cat-file hash-object
update-index](0832_Tools_Git_PlumbingCmds.md)。

## Reference

  - [Pro Git - Git
    Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)
  - [git-commit-tree](https://git-scm.com/docs/git-commit-tree)
