-----

| Title     | Tools Git clean                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:39:02Z`                               |
| Updated @ | `2026-12-15T10:00:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/794) |

-----

# git clean

`git clean` 删除工作区中**未被跟踪**的文件和目录，用来把工作区恢复到干净状态，比如清理构建产物、测试残留。它删除的文件不在
Git 历史里，**无法通过 reflog 找回**，使用时要格外谨慎。

## 先预览再删除

``` bash
git clean -n          # dry run：只列出将被删除的文件
git clean -nd         # 含目录
```

确认列表无误后才执行：

``` bash
git clean -f          # 删除未跟踪文件
git clean -fd         # 同时删除未跟踪目录
git clean -fdx        # 连 .gitignore 忽略的文件也一并删除
git clean -fdX        # 只删除被忽略的文件
```

`clean.requireForce` 默认为 true，所以不加 `-f` 不会真正删除。

## 选项对照

| 选项             | 含义                       |
| -------------- | ------------------------ |
| `-n`           | 预演，不删除                   |
| `-f`           | 强制删除                     |
| `-d`           | 包含未跟踪目录                  |
| `-x`           | 同时清理被 `.gitignore` 忽略的文件 |
| `-X`           | **只**清理被忽略的文件            |
| `-i`           | 交互模式，逐项选择                |
| `-e <pattern>` | 排除某些文件                   |

``` bash
git clean -fd -e "*.local" -e config/dev.json
git clean -i
```

## 彻底还原工作区

放弃所有本地改动并回到最近提交的状态：

``` bash
git reset --hard HEAD     # 还原已跟踪文件的修改与暂存
git clean -fd             # 删除未跟踪文件
```

需要保留构建缓存时不要用 `-x`；需要全新构建时 `git clean -fdx` 最彻底。

## 子模块的特殊处理

嵌套的 Git 仓库（如子模块）默认不会被 `git clean -fd` 删除，需要两个 `-f`：

``` bash
git clean -ffd
```

## 注意事项

  - 一定要先 `-n`，尤其是带 `-x` 时，可能会删掉本地配置、`.env`、IDE 设置等。
  - 相对路径只作用于该路径：`git clean -fd build/`。
  - 只想暂时收起未跟踪文件，可用 [stash](0331_Tools_Git_stash.md) 的 `-u` 选项，而不是删除。

## Reference

  - [git-clean](https://git-scm.com/docs/git-clean)
