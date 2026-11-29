-----

| Title     | Programing Shell RoadMap                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:22Z`                               |
| Updated @ | `2026-11-29T16:05:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/334) |

-----

# [Shell RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/xwiki/0334_Programing_Shell_RoadMap.md&base=https://junxnone.github.io/xwiki/%23)

## 1 入门

  - 认识 Shell
      - [x] [Shell 概览](/0079_Programing_Shell)
      - [x] [Linux
        Shell](https://junxnone.github.io/linux/#/0134_Tools_Shell)
      - [ ] 终端 Shell 与命令行的区别
      - [ ] sh bash zsh fish 对比
      - [ ] 登录 Shell 与交互式 Shell
  - 环境
      - [x] [Git Bash](/0256_Tools_Git_Bash)
      - [x]
        [bashrc](https://junxnone.github.io/linux/#/0102_Linux_bashrc)
      - [x] [Shell
        快捷键](https://junxnone.github.io/linux/#/0135_Tools_Shell_hotkey)
      - [x]
        [history](https://junxnone.github.io/linux/#/0049_Tools_history)
      - [ ] 环境变量与 PATH
      - [ ] profile 与 bashrc 加载顺序
      - [ ] WSL 中的 Bash
  - 命令基础
      - [ ] 命令格式与选项
      - [ ] man 与 --help
      - [ ] 内建命令与外部命令 type
      - [ ] 命令执行退出码 $?
      - [x] [CRLF 与 LF](/0145_X_CRLF)

## 2 语法基础

  - 脚本结构
      - [ ] shebang
      - [ ] 执行权限与运行方式
      - [ ] source 与子 Shell
      - [x] [注释](/0105_Programing_Shell_comment)
  - 变量
      - [ ] 变量定义与引用
      - [ ] 单引号 双引号 转义
      - [ ] export 与环境变量
      - [ ] 只读变量与 unset
      - [ ] 特殊变量 $$ $\! $\_
  - 扩展
      - [ ] 参数扩展 ${var:-default}
      - [ ] 字符串截取与替换
      - [ ] 命令替换 $()
      - [ ] 算术扩展 $(( ))
      - [ ] 花括号扩展
      - [ ] 通配符 glob
  - 输入输出
      - [ ] 标准输入输出与错误
      - [ ] 重定向 \> \>\> 2\>&1
      - [ ] here document
      - [ ] 管道
      - [ ] 进程替换 \<()
      - [ ] read
      - [ ] printf 与 echo

## 3 流程控制

  - 条件
      - [x] [if 判断](/0102_Programing_Shell_if)
      - [ ] test 与 \[ \]
      - [ ] \[\[ \]\] 与正则匹配
      - [ ] 文件测试 -f -d -e
      - [ ] 字符串与数值比较
      - [ ] && 与 || 短路
  - 分支
      - [x] [case](/0103_Programing_Shell_case)
      - [ ] select 菜单
  - 循环
      - [x] [for](/0101_Programing_Shell_for)
      - [ ] while
      - [ ] until
      - [ ] break 与 continue
      - [ ] 遍历文件与行

## 4 函数与参数

  - 函数
      - [x] [函数](/0100_Programing_Shell_Function)
      - [ ] local 局部变量
      - [ ] 返回值与输出
      - [ ] 函数库与 source
  - 参数
      - [x] [参数](/0106_Programing_Shell_ARG)
      - [ ] $@ 与 $\* 的区别
      - [ ] shift
      - [ ] getopts
      - [ ] 长选项解析
  - 数据结构
      - [ ] 索引数组
      - [ ] 关联数组
      - [ ] 数组遍历与切片

## 5 文本与文件处理

  - 文件
      - [x] [读取文件](/0104_Programing_Shell_ReadFile)
      - [ ] while read 逐行读取
      - [ ] IFS
      - [ ] find 与 -exec
      - [ ] 临时文件 mktemp
  - 文本工具
      - [x] [正则表达式](/0206_Programing_regex)
      - [x]
        [grep](https://junxnone.github.io/linux/#/0025_Tools_Text_grep)
      - [x]
        [sed](https://junxnone.github.io/linux/#/0027_Tools_Text_sed)
      - [x]
        [awk](https://junxnone.github.io/linux/#/0052_Tools_Text_awk)
      - [x] [xargs](https://junxnone.github.io/linux/#/0022_Tools_xargs)
      - [ ] cut sort uniq
      - [ ] tr
      - [ ] jq 处理 JSON

## 6 健壮性与调试

  - 错误处理
      - [x] [错误检查](/0107_Programing_Shell_ErrorCheck)
      - [ ] set -e
      - [ ] set -u
      - [ ] set -o pipefail
      - [ ] trap 与清理
      - [ ] 退出码约定
  - 调试
      - [ ] set -x
      - [ ] bash -n 语法检查
      - [ ] PS4 调试输出
      - [ ] ShellCheck
  - 规范
      - [ ] Google Shell Style Guide
      - [ ] 引号与空格陷阱
      - [ ] 可移植性 POSIX sh
      - [ ] shfmt 格式化

## 7 实践

  - 用例
      - [x] [Shell UseCase](/0108_Programing_Shell_UseCase)
      - [x] [Shell Tips](/0305_Programing_Shell_Tips)
      - [ ] 日志与时间戳
      - [ ] 锁文件与单实例
      - [ ] 并行执行 & 与 wait
      - [ ] 定时任务 crontab
  - 进程
      - [ ] 后台任务与 jobs
      - [ ] nohup
      - [ ] 信号与 kill
      - [ ] 超时 timeout
  - 交互
      - [ ] 颜色输出
      - [ ] 进度显示
      - [ ] 用户确认与输入

## 8 Windows 脚本

  - Batch
      - [x] [Batch 批处理](/0230_Windows_batch)
      - [x] [Batch for 循环](/0229_Windows_batch_for)
      - [ ] 变量与 setlocal
      - [ ] 延迟变量扩展
      - [ ] if 与 errorlevel
      - [ ] call 与 goto
  - PowerShell
      - [ ] cmdlet 与管道对象
      - [ ] 变量与类型
      - [ ] 条件与循环
      - [ ] 函数与参数
      - [ ] 执行策略
      - [ ] 模块
      - [ ] PowerShell 7 跨平台
