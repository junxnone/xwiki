-----

| Title     | Tools Git Compare                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:38:58Z`                               |
| Updated @ | `2026-12-15T10:00:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/792) |

-----

# 比较两个分支或两个提交

比较不同版本之间的差异是日常工作中最常见的需求：评审前看分支改了什么、发布前看两个版本间的变化、排查回归时看两个提交的区别。核心命令是 `git
diff`，配合 `..` 与 `...` 两种范围写法。

## 比较两个提交 / 分支

``` bash
git diff A B                 # A 到 B 的变化
git diff main feature
git diff v1.0 v2.0 --stat
git diff HEAD~3 HEAD -- src/ # 只看某目录
```

`git diff A B` 与 `git diff A..B` 等价，都是直接比较两个快照的内容。

## 两个点与三个点

``` 
        C──D   feature
       /
  A──B──E──F   main
```

| 写法                        | 含义                       | 本例结果      |
| ------------------------- | ------------------------ | --------- |
| `git diff main feature`   | 两端点快照直接比较                | F 与 D 的差异 |
| `git diff main...feature` | **共同祖先 B** 到 feature 的差异 | C、D 引入的改动 |

三个点的写法回答的是“**这个分支做了什么**”，与 PR 页面显示的内容一致，评审时更常用：

``` bash
git diff origin/main...HEAD
```

`git log` 里两者的含义不同：`main..feature` 表示在 feature 而不在 main
中的提交（C、D），`main...feature` 表示只在一边的提交（C、D、E、F）。

``` bash
git log --oneline main..feature      # feature 比 main 多了哪些提交
git log --oneline feature..main      # main 比 feature 多了哪些提交
git log --left-right --oneline main...feature
```

## 常用输出形式

``` bash
git diff --stat main...feature         # 每个文件增删行数
git diff --name-only main...feature    # 只列文件名
git diff --name-status main...feature  # 带状态 A/M/D/R
git diff --shortstat
git diff -w                            # 忽略空白
git diff --word-diff                   # 单词级
```

## 比较文件在不同版本中的内容

``` bash
git diff v1.0:src/a.c v2.0:src/a.c
git diff HEAD~1 -- path/to/file
```

## 与远程比较

``` bash
git fetch origin
git diff main origin/main          # 本地与远程的差异
git diff origin/main...main        # 本地领先了什么
```

在 GitHub 网页上也可以直接比较，见 [比较 branch 与
commit](0236_Tools_Github_Compare.md)；差异输出本身的细节见 [git
diff](0277_Tools_Git_diff.md)。

## Reference

  - [git-diff](https://git-scm.com/docs/git-diff)
  - [gitrevisions](https://git-scm.com/docs/gitrevisions)
