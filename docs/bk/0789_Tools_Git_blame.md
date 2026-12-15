-----

| Title     | Tools Git blame                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:38:52Z`                               |
| Updated @ | `2026-12-15T09:59:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/789) |

-----

# git blame 追溯代码来源

`git blame` 逐行标注一个文件里**每一行最后是由哪个提交、哪位作者修改的**，常用来弄清某段代码的来龙去脉。名字叫
blame，目的是找到上下文，而不是追责。

## 基本用法

``` bash
git blame src/main.c
git blame -L 40,60 src/main.c        # 只看 40~60 行
git blame -L :parse_args src/main.c  # 按函数名定位
git blame v1.0 -- src/main.c         # 看某个版本时的归属
```

输出每行形如：

    a1b2c3d4 (Alice 2024-03-02 10:21:07 +0800 42)   int n = parse(argc, argv);

依次是提交哈希、作者、时间、行号和内容。

## 忽略无关的改动

格式化、重命名这类提交会把大量行“抢”到自己名下，掩盖真正的作者。

``` bash
git blame -w src/main.c      # 忽略空白变化
git blame -M src/main.c      # 识别同一文件内移动的行
git blame -C src/main.c      # 识别从其他文件复制/移动来的行
git blame -C -C -C src/main.c   # 更激进地跨文件追溯
```

对一次性的批量格式化提交，可以把它登记到忽略列表：

``` bash
echo "<format-commit-sha>" >> .git-blame-ignore-revs
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

GitHub 的 blame 页面会自动读取仓库根目录的 `.git-blame-ignore-revs`。

## 顺着历史继续追

发现某行来自一个重构提交时，通常要看**它之前**是谁写的：

``` bash
git blame a1b2c3d^ -- src/main.c      # 从该提交的父提交开始再 blame
```

或者对该行直接查历史：

``` bash
git log -L 42,42:src/main.c           # 追踪一行的演变
git log -L :parse_args:src/main.c     # 追踪一个函数的演变
```

## 配合其他工具

  - 想知道**某个字符串何时被引入或删除**，用 [pickaxe](0790_Tools_Git_Pickaxe.md)（`git log
    -S`）。
  - 找到提交后用 [git show](0788_Tools_Git_show.md) 查看完整改动与说明。
  - 图形化：VS Code 的 GitLens、GitHub 网页上的 Blame 视图。

## Reference

  - [git-blame](https://git-scm.com/docs/git-blame)
  - [git-log
    -L](https://git-scm.com/docs/git-log#Documentation/git-log.txt--Lltstartgtltendgtltfilegt)
