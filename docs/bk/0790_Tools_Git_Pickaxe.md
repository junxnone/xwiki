-----

| Title     | Tools Git Pickaxe                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:38:54Z`                               |
| Updated @ | `2026-12-15T10:00:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/790) |

-----

# 日志搜索 pickaxe

“某个函数是什么时候被删掉的？”“这个配置项是谁加进来的？”这类问题可以用 pickaxe
选项回答：它按**改动内容**搜索历史，而不是按提交信息。

## \-S：字符串出现次数变化

`git log -S<字符串>` 找出使该字符串**出现次数发生变化**的提交，即引入或删除它的提交：

``` bash
git log -S"parse_config" --oneline
git log -S"parse_config" -p -- src/        # 同时显示改动
git log -S"TODO" --all --oneline           # 所有分支
```

## \-G：正则匹配改动行

`-G<正则>` 找出**diff 中有行匹配该正则**的提交，包括只是修改了该行的情况：

``` bash
git log -G"timeout\s*=\s*\d+" --oneline
```

| 选项                   | 匹配对象         | 适用场景        |
| -------------------- | ------------ | ----------- |
| `-S`                 | 字符串出现次数是否变化  | 查某符号何时引入/删除 |
| `-G`                 | diff 行是否匹配正则 | 查某类改动，包括修改值 |
| `-S --pickaxe-regex` | `-S` 但字符串是正则 | 需要正则又只关心增减  |

两者的区别：把 `timeout = 5` 改成 `timeout = 10`，`timeout` 的出现次数没变，`-S`
看不到这次修改，`-G` 可以。

## \-L：追踪行或函数的历史

``` bash
git log -L :parse_config:src/config.c        # 一个函数的所有修改
git log -L 10,30:src/config.c                # 一段行范围
```

它会为每个相关提交输出这一段代码的 diff，是看懂一个函数演进过程的最直接方式。

## 缩小范围

  - 路径限定：`git log -S"foo" -- path/`
  - 时间限定：`--since=2024-01-01 --until=2024-06-30`
  - 作者限定：`--author=alice`
  - 只看第一次出现：`git log -S"foo" --reverse --oneline | head -1`

## 找到之后

用 [git show](0788_Tools_Git_show.md) 查看提交，用 [git
blame](0789_Tools_Git_blame.md) 看这一行现在的归属，必要时用
[bisect](0471_Tools_Git_bisect.md) 定位引入问题的提交。

## Reference

  - [Pro Git -
    Searching](https://git-scm.com/book/en/v2/Git-Tools-Searching)
  - [git-log](https://git-scm.com/docs/git-log)
