---
Title | Tools Vim Basic
-- | --
Created @ | `2026-11-30T19:38:43Z`
Updated @| `2026-11-30T19:38:43Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/490)

---
# Vim 基础

**Vim** 是几乎所有 Linux/Unix 机器上都有的**模式化文本编辑器**：不用鼠标，靠键盘组合高效编辑。服务器上改配置、远程 SSH 里写代码，会用 Vim 是基本技能。它的核心理念是：**把"移动"、"操作"、"对象"组合起来**，像说一门简短的语言。更详细的 Linux 侧用法见 [Vi](https://junxnone.github.io/linux/#/0039_Tools_Text_Vi)，配置见 [Vim 配置与插件](0491_Tools_Vim_Config.md)。

## 四种主要模式

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Insert: i a o 开始输入
    Insert --> Normal: Esc
    Normal --> Visual: v V Ctrl-v
    Visual --> Normal: Esc
    Normal --> Command: 冒号
    Command --> Normal: Enter 或 Esc
```

图中：Vim 启动后在 **Normal（普通）模式**——此时按键是**命令**而不是文字；按 `i` 进入 **Insert（插入）模式**才能输入文字，`Esc` 回到普通；`v` 进入 **Visual（可视）模式**选择文本；`:` 进入 **Command（命令行）模式**执行保存、搜索替换等命令。

| 模式 | 进入 | 用途 |
| -- | -- | -- |
| Normal | `Esc` / `Ctrl-[` | 移动、删除、复制、粘贴、撤销等一切命令 |
| Insert | `i a I A o O` | 输入文本 |
| Visual | `v`（字符）`V`（行）`Ctrl-v`（块） | 选区后再操作 |
| Command | `:` | 保存退出、替换、设置选项、外部命令 |

**最常见的入门困惑**：打开 Vim 后乱按键没反应或乱动——因为在 Normal 模式。**记住：先按 `Esc` 回到 Normal，然后 `:q!` 不保存退出、`:wq` 保存退出。**

## 生存必备

```text
vim file.txt        打开
i                   进入插入模式，开始输入
Esc                 回到普通模式
:w                  保存
:q                  退出（有改动时拒绝）
:wq  或  ZZ         保存并退出
:q!                 不保存强制退出
```

## 移动

| 键 | 作用 |
| -- | -- |
| `h j k l` | 左 下 上 右（也可用方向键） |
| `w` / `b` / `e` | 下一个词首 / 上一个词首 / 词尾 |
| `0` / `^` / `$` | 行首 / 行首第一个非空字符 / 行尾 |
| `gg` / `G` / `42G` | 文件头 / 文件尾 / 第 42 行 |
| `Ctrl-f` / `Ctrl-b` | 向下 / 向上翻页 |
| `Ctrl-d` / `Ctrl-u` | 向下 / 向上半页 |
| `%` | 跳到配对括号 |
| `{` / `}` | 上一个 / 下一个空行（段落） |
| `f<c>` / `t<c>` | 行内跳到字符 c / 字符 c 之前；`;` 重复 |
| `H M L` | 屏幕顶 / 中 / 底 |

## 编辑：操作符 + 动作

Vim 的威力在于**组合**：`操作符 + 动作/对象`。

| 操作符 | 含义 |
| -- | -- |
| `d` | 删除（delete，也是"剪切"） |
| `y` | 复制（yank） |
| `c` | 修改（change：删除并进入插入模式） |
| `>` / `<` | 增加 / 减少缩进 |
| `gU` / `gu` | 转大写 / 小写 |

| 组合 | 效果 |
| -- | -- |
| `dw` | 删除到下一个词首 |
| `d$` 或 `D` | 删除到行尾 |
| `dd` | 删除整行 |
| `3dd` | 删除 3 行 |
| `yy` / `yw` | 复制行 / 复制词 |
| `cw` | 修改一个词 |
| `ci"` | **修改引号内**的内容（`i` = inner 对象） |
| `da(` | 删除括号及其内容（`a` = around） |
| `dap` | 删除整个段落 |
| `>ip` | 缩进当前段落 |

**文本对象**：`iw`（词）、`i"`/`i'`、`i(`/`ib`、`i{`/`iB`、`it`（HTML 标签）、`ip`（段落）；`i` 不含分隔符，`a` 含分隔符。数字前缀表示重复次数。

| 其他编辑键 | 作用 |
| -- | -- |
| `x` / `X` | 删除光标处 / 前一个字符 |
| `p` / `P` | 在光标后 / 前粘贴 |
| `u` / `Ctrl-r` | 撤销 / 重做 |
| `.` | **重复上一次修改**（极其强大） |
| `r<c>` | 替换单个字符 |
| `J` | 合并下一行 |
| `~` | 切换大小写 |
| `o` / `O` | 在下/上方新开一行并进入插入 |
| `A` / `I` | 行尾 / 行首开始插入 |

## 搜索与替换

```text
/pattern        向下搜索；n 下一个，N 上一个
?pattern        向上搜索
*  /  #         搜索光标下的单词（向下/向上）
:noh            取消高亮
:%s/old/new/g           全文替换所有 old 为 new
:%s/old/new/gc          每处替换前确认
:10,20s/a/b/g           只替换 10~20 行
:s/\<foo\>/bar/         \< \> 匹配整词
:g/pattern/d            删除所有匹配行
:g/^$/d                 删除所有空行
```

替换使用正则，见 [正则表达式](https://junxnone.github.io/linux/#/0227_Tools_Text_Regex)、sed 对比。

## 多文件、窗口与标签

```text
:e other.txt        编辑另一个文件
:ls                 缓冲区列表；:b2 切到第 2 个；:bn / :bp 下一个/上一个
:sp file / :vs file 水平 / 垂直分屏；Ctrl-w h/j/k/l 切换；Ctrl-w c 关闭
:tabnew file        新标签页；gt / gT 切换
:r file             把文件内容插入当前位置
:r !date            插入命令输出
:!make              执行外部命令
:w !sudo tee %      忘记 sudo 时保存只读文件
```

## 寄存器、标记与宏

| 功能 | 命令 |
| -- | -- |
| 命名寄存器 | `"ayy` 复制到寄存器 a，`"ap` 从 a 粘贴；`"+y` 复制到系统剪贴板（需 `+clipboard`） |
| 标记 | `ma` 设标记 a，`'a` 跳回；`''` 回到上次位置 |
| **宏** | `qa` 开始录制到 a → 操作 → `q` 结束；`@a` 回放；`10@a` 重复 10 次 |
| 列块编辑 | `Ctrl-v` 选列 → `I` 插入文本 → `Esc`，所有行同时生效（批量加注释前缀） |
| 缩进 | `>>`、`<<`、`=`（自动缩进）、`gg=G` 整文件重排 |

## 学习路径

```bash
vimtutor            # 内置 30 分钟交互教程，强烈建议完成
:help               # 内置帮助；:help w、:help text-objects
```

建议：先熟悉**移动与 `d/c/y` + 对象**，再逐步加入搜索、宏、分屏；不要一开始追求插件，见 [Vim 配置与插件](0491_Tools_Vim_Config.md)。

## 常见问题

1. **退不出 Vim**：`Esc`，然后 `:q!`。
2. **粘贴时缩进错乱**：`:set paste` 后再粘贴，完毕 `:set nopaste`；或用 `"+p`。
3. **中文乱码**：`:set encoding=utf-8 fileencodings=utf-8,gbk`。
4. **误按 `Ctrl-s` 终端卡住**：`Ctrl-q` 解除（终端流控）。
5. **swap 文件警告**：上次异常退出留下 `.swp`；确认无其他实例后选择 (R)ecover 或 (D)elete。
6. **Vim 与 vi 区别**：`vi` 常是精简版；`vim` 功能完整，也可使用 Neovim。

## 相关文章

- [Vim 配置与插件](0491_Tools_Vim_Config.md)
- [VS Code](0299_Windows_VSCode.md)
- [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)
- [Git 配置](0112_Tools_Git_config.md)

