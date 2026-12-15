-----

| Title     | Tools Git show                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:38:50Z`                               |
| Updated @ | `2026-12-15T09:59:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/788) |

-----

# git show

`git show` 用来查看 Git 对象的内容：对提交显示信息与改动，对标签显示标签信息，对 tree 和 blob 则显示目录或文件内容。

## 查看提交

``` bash
git show                    # 最近一次提交（HEAD）
git show a1b2c3d            # 指定提交
git show HEAD~2             # 上上次提交
git show main~3^2           # 合并提交的第二个父提交
git show --stat HEAD        # 只看改动文件统计
git show --name-only HEAD   # 只列文件名
git show -s --format=%B HEAD    # 只要提交信息
```

默认输出提交的作者、日期、信息，以及相对其父提交的 diff。合并提交默认显示合并结果相对各父提交的组合 diff（combined
diff）。

## 查看某个版本的文件

格式 `<提交>:<路径>`：

``` bash
git show HEAD~5:src/main.c            # 五次提交前的文件内容
git show v1.0:README.md > old.md      # 导出某标签处的文件
git show main:docs/                   # 列出目录内容
```

这是不切换分支、不改动工作区查看历史文件的最便捷方式。暂存区的版本用 `git show :path`。

## 查看标签

``` bash
git show v1.0.0
```

附注标签（annotated tag）会先显示标签的作者、日期、说明，再显示所指向的提交；轻量标签直接显示提交。

## 常用格式选项

| 选项               | 作用                  |
| ---------------- | ------------------- |
| `--stat`         | 每个文件的增删行数           |
| `--name-status`  | 文件名及状态（A/M/D/R）     |
| `--format=<fmt>` | 自定义输出，如 `%h %an %s` |
| `-w`             | 忽略空白差异              |
| `--color-words`  | 单词级差异               |

## 与 log、diff 的区别

  - `git log -p` 显示一段历史里每个提交的改动，`git show` 通常只看**一个**对象。
  - `git diff A B` 比较两个对象，`git show A` 等价于比较 A 与其父提交。

## Reference

  - [git-show](https://git-scm.com/docs/git-show)
