-----

| Title     | Tools Git DiffMergeTool                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:09Z`                               |
| Updated @ | `2026-12-15T09:59:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/782) |

-----

# 差异与合并工具配置

Git 默认用文本的 unified diff 展示差异，用冲突标记处理合并。配置外部的图形化 diff / merge
工具后，可以并排比较、三方合并，处理复杂冲突会直观得多。

## 编辑器

提交信息、交互式 rebase 等场景使用的编辑器由 `core.editor` 指定：

``` bash
git config --global core.editor "code --wait"      # VS Code
git config --global core.editor "vim"
git config --global core.editor "nano"
```

`--wait` 让命令等待编辑器窗口关闭后再继续，GUI 编辑器必须加。

## 配置 diff 工具

``` bash
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff "$LOCAL" "$REMOTE"'
git config --global difftool.prompt false
```

使用：

``` bash
git difftool                 # 对工作区改动
git difftool --staged
git difftool main..feature
```

## 配置 merge 工具

``` bash
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait "$MERGED"'
git config --global mergetool.keepBackup false
```

出现冲突后：

``` bash
git mergetool
```

三方合并涉及四个文件：

| 变量        | 含义          |
| --------- | ----------- |
| `$BASE`   | 双方共同祖先版本    |
| `$LOCAL`  | 当前分支版本      |
| `$REMOTE` | 被合并分支的版本    |
| `$MERGED` | 最终结果文件（需保存） |

## 常见工具

| 工具             | 平台                  | 配置名       |
| -------------- | ------------------- | --------- |
| VS Code        | 全平台                 | 自定义 `cmd` |
| Beyond Compare | Win / macOS / Linux | `bc`      |
| Meld           | Linux / Win         | `meld`    |
| KDiff3         | 全平台                 | `kdiff3`  |
| vimdiff        | 全平台                 | `vimdiff` |

Beyond Compare 配置示例：

``` bash
git config --global diff.tool bc
git config --global merge.tool bc
git config --global mergetool.bc.trustExitCode true
```

`git difftool --tool-help` 可以列出本机已识别的工具。

## 提高冲突可读性

``` bash
git config --global merge.conflictstyle zdiff3
```

`zdiff3`（Git 2.35+）会在冲突块里同时显示共同祖先的内容，更容易判断双方改动意图。

## Reference

  - [git-difftool](https://git-scm.com/docs/git-difftool)
  - [git-mergetool](https://git-scm.com/docs/git-mergetool)
