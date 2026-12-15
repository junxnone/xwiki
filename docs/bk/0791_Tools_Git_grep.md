-----

| Title     | Tools Git grep                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:38:56Z`                               |
| Updated @ | `2026-12-15T10:00:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/791) |

-----

# git grep

`git grep` 在**已被 Git 跟踪的文件**中搜索文本。它比系统 `grep -r` 快（直接读索引与对象库），默认自动跳过
`.git` 目录、未跟踪文件和 `.gitignore` 里的内容，还能直接搜索历史版本。

## 基本用法

``` bash
git grep "parse_config"                # 工作区已跟踪文件
git grep -n "parse_config"             # 显示行号
git grep -i "todo"                     # 忽略大小写
git grep -w "main"                     # 全词匹配
git grep -c "TODO"                     # 每个文件的匹配数
git grep -l "TODO"                     # 只列文件名
git grep -e "foo" --and -e "bar"       # 同一行同时含 foo 和 bar
```

## 限定范围

``` bash
git grep "foo" -- '*.c' '*.h'          # 只搜指定文件类型
git grep "foo" -- src/ ':!src/vendor'  # 排除目录（pathspec 排除）
git grep --untracked "foo"             # 也搜未跟踪文件
git grep --cached "foo"                # 搜暂存区
```

## 搜索历史版本

把**提交或标签**放在模式之后即可：

``` bash
git grep "parse_config" v1.0
git grep "parse_config" HEAD~10 -- src/
git grep "parse_config" $(git rev-list --all)     # 所有历史（较慢）
```

输出会带上 `版本:路径:` 前缀，不需要检出那个版本。

## 上下文与函数

``` bash
git grep -n -C 3 "init"      # 前后各 3 行
git grep -p "init"           # 显示所在函数名
git grep -W "init"           # 输出整个函数
```

## 正则

默认是基本正则，`-E` 使用扩展正则，`-P` 使用 Perl 兼容正则：

``` bash
git grep -E "(error|warn):\s+\d+"
git grep -P "(?<=TODO)\(\w+\)"
```

## 与其他搜索方式的比较

| 工具           | 搜索范围               | 特点                                             |
| ------------ | ------------------ | ---------------------------------------------- |
| `git grep`   | 已跟踪文件与任意版本         | 无需检出，尊重 Git 的范围                                |
| `grep -r`    | 目录下所有文件            | 会扫到 `.git`、构建产物                                |
| `ripgrep`    | 目录，尊重 `.gitignore` | 最快，但不能搜历史版本                                    |
| `git log -S` | 历史中改动的内容           | 找“何时引入”，见 [pickaxe](0790_Tools_Git_Pickaxe.md) |

## Reference

  - [git-grep](https://git-scm.com/docs/git-grep)
