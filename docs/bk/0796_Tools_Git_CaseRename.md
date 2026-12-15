-----

| Title     | Tools Git CaseRename                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:39:05Z`                               |
| Updated @ | `2026-12-15T10:00:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/796) |

-----

# 大小写敏感与文件重命名

Linux 文件系统区分大小写，而 Windows、macOS 默认不区分（但会保留大小写）。Git
内部总是区分的，这个差异会在跨平台协作和重命名文件时引发各种怪异问题。

## 现象

  - 在 Linux 上提交了 `Readme.md` 和 `README.md` 两个文件，到 Windows
    检出时互相覆盖，工作区出现“幻影改动”。
  - 在 Windows 把 `foo.c` 改名成 `Foo.c`，`git status` 显示没有变化。
  - 文件在分支间切换时，大小写不同的路径反复冲突。

## 配置：core.ignorecase

``` bash
git config core.ignorecase        # Windows、macOS 上 init 时通常为 true
```

当它为 true 时，Git 比较工作区文件名时忽略大小写，因此纯大小写的重命名不会被识别。

## 正确地只改大小写

使用 `git mv`，它会同时更新索引：

``` bash
git mv foo.c Foo.c
# 若提示 destination exists，分两步：
git mv foo.c tmp.c
git mv tmp.c Foo.c
git commit -m "Rename foo.c to Foo.c"
```

不要在资源管理器里改名再 `git add`。

## 重命名文件并保留历史

``` bash
git mv old/path.c new/path.c
git commit -m "Move path.c"
```

Git 不记录“重命名”，而是在查看历史时**根据内容相似度推断**。因此：

  - 重命名最好**单独一次提交**，不要同时大幅修改内容，否则相似度过低会被识别成“删除 + 新增”。
  - 查看历史时跟踪重命名：`git log --follow -- new/path.c`，`git blame` 默认会跟随。

## 处理大小写冲突

已有两个仅大小写不同的文件，需要在区分大小写的环境里处理：

``` bash
git ls-files | sort -f | uniq -di          # 找出大小写冲突的路径
git rm --cached Readme.md                  # 保留其中一个，移除另一个
```

## 避免问题的约定

  - 文件与目录统一使用小写字母（及 `-`、`_`）。
  - CI 里加一个在 Linux 上检查大小写冲突的步骤。
  - 不要依赖大小写区分文件，即使你的系统支持。

相关的假改动问题见 [换行符与权限造成的假改动](0848_Tools_Git_FalseDiff.md)。

## Reference

  - [git-mv](https://git-scm.com/docs/git-mv)
  - [core.ignorecase](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coreignoreCase)
