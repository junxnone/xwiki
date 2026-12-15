-----

| Title     | Tools Git FalseDiff                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:50:01Z`                               |
| Updated @ | `2026-12-15T10:01:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/848) |

-----

# 换行符与权限造成的假改动

明明什么都没改，`git status` 却显示一大堆文件被修改；`git diff` 打开发现整个文件每一行都不同，或者只显示 “old
mode 100644 / new mode 100755”。这些通常是**换行符**或**文件权限**造成的“假改动”。

## 症状与原因

| 症状                                | 可能原因             |
| --------------------------------- | ---------------- |
| 整个文件每行都被改，肉眼看不出区别                 | CRLF / LF 换行符不同  |
| diff 里行尾有 `^M`                    | 文件里带有 `\r`（CRLF） |
| 只显示 `old mode ... new mode ...`   | 文件权限（可执行位）被改变    |
| 切换分支后很多文件变成已修改                    | 换行符转换规则不一致       |
| 在 Windows 与 WSL / Docker 间共享目录时出现 | 两个系统对权限、换行处理不同   |

## 排查

``` bash
git diff --stat
git diff | head -20                       # 看是否 old mode / new mode
git diff --ignore-space-at-eol --stat     # 忽略行尾空白后是否消失 → 换行符问题
git diff -w --stat                        # 忽略所有空白
git ls-files --eol                        # 查看每个文件在索引与工作区的换行符
```

`git ls-files --eol` 的输出形如 `i/lf w/crlf attr/text=auto eol=crlf
file.txt`：`i/` 是索引中的换行风格，`w/` 是工作区的。

## 换行符问题的处理

### 1\. 统一用 .gitattributes（推荐）

在仓库根目录提交：

    * text=auto
    *.sh   text eol=lf
    *.bat  text eol=crlf
    *.png  binary

这让**所有人的行为一致**，不依赖各自的本地配置。

### 2\. 修复已有文件

``` bash
git add --renormalize .
git status
git commit -m "Normalize line endings"
```

### 3\. 本地配置

| 平台            | 建议                                                      |
| ------------- | ------------------------------------------------------- |
| Windows       | `git config --global core.autocrlf true`（检出 CRLF，提交 LF） |
| macOS / Linux | `git config --global core.autocrlf input`（提交时转 LF，检出不改） |

更多背景见 [CRLF 与 LF](0145_X_CRLF.md) 和
[行尾无换行](0120_Tools_Git_NoNewline.md)。

## 权限问题的处理

``` bash
git config core.fileMode false       # 忽略权限位变化
git diff --summary                   # 列出模式变化
git ls-files -s | awk '$1=="100755"' # 仓库中的可执行文件
```

在 Windows、挂载盘、WSL 访问 Windows 文件时常见。要让文件真的可执行，用 `git update-index
--chmod=+x`。详见 [文件权限与 filemode](0797_Tools_Git_filemode.md)。

## 其他“看不见”的差异

| 类型         | 检测与处理                                                                |
| ---------- | -------------------------------------------------------------------- |
| 行尾空白       | `git diff --check`；编辑器去除尾随空白                                         |
| 文件编码 / BOM | 统一 UTF-8，见 [中文路径与编码](0798_Tools_Git_Encoding.md)                     |
| 文件名大小写     | 见 [大小写敏感与文件重命名](0796_Tools_Git_CaseRename.md)                        |
| 工具自动格式化    | 统一 EditorConfig / 格式化配置，见 [提交前检查](0827_Tools_Git_PreCommitChecks.md) |

## 暂时清掉假改动

如果确认只是行尾 / 权限造成：

``` bash
git stash          # 或
git restore .      # 丢弃工作区改动（注意会丢掉真实改动）
```

不要在没弄清的情况下直接 `git add .` 提交，这会把整仓库的换行符一起“改”掉，造成巨大且无意义的 diff。

## Reference

  - [gitattributes - text](https://git-scm.com/docs/gitattributes#_text)
  - [GitHub - Configuring Git to handle line
    endings](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings)
