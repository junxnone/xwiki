-----

| Title     | Tools Git Encoding                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:39:10Z`                               |
| Updated @ | `2026-12-15T10:00:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/798) |

-----

# 中文路径与编码

Git 默认会把非 ASCII 字符的文件名显示为八进制转义，终端中看到的是
`"\344\270\255\346\226\207.txt"`，而不是中文。提交信息的编码、Windows
控制台的代码页也会引起乱码。

## 中文文件名显示为转义

``` bash
git config --global core.quotepath false
```

`core.quotepath=false` 让 Git 直接输出 UTF-8 字符，`git status`、`git diff`
等就能正常显示中文路径。

## 提交信息的编码

Git 以 **UTF-8** 保存提交信息。显示时按 `i18n.logOutputEncoding` 转码：

``` bash
git config --global i18n.commitEncoding utf-8
git config --global i18n.logOutputEncoding utf-8
```

Windows 的 cmd / PowerShell 默认代码页是 GBK（936），用 Git Bash 或 Windows Terminal
配合 UTF-8 可避免 `git log` 乱码。临时切换代码页：

``` cmd
chcp 65001
```

## 文本文件内容的编码

Git 不关心文件内容的编码，只按字节比较。常见问题：

  - 同一项目里混用 GBK 与 UTF-8，diff 中出现乱码。
  - 可以在 `.gitattributes` 中指定查看 diff 时的编码：

<!-- end list -->

    *.txt  working-tree-encoding=GBK
    *.c    text eol=lf

`working-tree-encoding` 使得工作区是 GBK、仓库里存储 UTF-8。团队更推荐统一为 UTF-8。

## 不同系统间的路径规范化

macOS 文件系统把文件名存为 NFD 形式（分解形式），Linux/Windows 多是 NFC：

``` bash
git config --global core.precomposeunicode true     # macOS 默认
```

否则带重音字符或某些中文的文件在 macOS 与其他系统间会显示为已修改或重复文件。

## 建议

  - 仓库文件名尽量使用 ASCII；必须用中文时保证所有成员设置 `core.quotepath false`。
  - 编辑器、终端、仓库内容统一使用 UTF-8。
  - 路径过长时 Windows 会报错，可启用 `git config --global core.longpaths true`。

## Reference

  - [git-config
    core.quotepath](https://git-scm.com/docs/git-config#Documentation/git-config.txt-corequotePath)
  - [gitattributes -
    working-tree-encoding](https://git-scm.com/docs/gitattributes#_working_tree_encoding)
