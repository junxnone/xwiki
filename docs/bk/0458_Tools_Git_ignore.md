-----

| Title     | Tools Git ignore                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:19:52Z`                               |
| Updated @ | `2026-11-30T19:19:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/458) |

-----

# .gitignore

`.gitignore` 告诉 Git **哪些文件不要纳入版本控制**：编译产物、依赖目录、日志、IDE
配置、含密钥的本地配置。它只对**尚未被跟踪**的文件生效；已经提交过的文件需要先从索引中移除。基本操作见
[init clone add commit](0457_Tools_Git_Basic.md)。

## 语法规则

| 写法               | 含义                              |
| ---------------- | ------------------------------- |
| `*.log`          | 忽略所有 `.log` 文件（任意目录）            |
| `build/`         | 忽略名为 build 的**目录**（末尾 `/`）      |
| `/dist`          | 只忽略**仓库根目录**下的 dist（开头 `/` 锚定根） |
| `docs/*.tmp`     | 通配符 `*` 不跨目录                    |
| `**/cache`       | `**` 匹配任意层级目录                   |
| `!important.log` | **取反**：重新包含（前提：父目录没有被整体忽略）      |
| `# 注释`           | 注释行；空行被忽略                       |
| `file?.txt`      | `?` 匹配单个字符；`[abc]` 字符集          |
| `\#name`         | 以 `#` 或空格开头的文件名用反斜杠转义           |

规则**按顺序匹配，后面的覆盖前面的**；匹配基于相对于 `.gitignore` 所在目录的路径。

## 示例（C++ 与 Python 项目）

``` text
# 构建产物
build/
out/
*.o
*.so
*.exe

# Python
__pycache__/
*.pyc
.venv/
*.egg-info/

# IDE / 系统
.vscode/
.idea/
.DS_Store
Thumbs.db

# 日志与本地配置（含密钥）
*.log
.env
config.local.yaml

# 例外：保留占位文件
!build/.gitkeep
```

GitHub 提供各语言模板仓库 `github/gitignore`；`gitignore.io` 可按技术栈生成。

## 作用范围与优先级

``` mermaid
flowchart TD
    A["命令行指定 无"] --> B["仓库内各目录的 .gitignore 越深优先级越高"]
    B --> C["仓库专属 .git/info/exclude 不提交 本机私有"]
    C --> D["全局 core.excludesFile 例如 ~/.gitignore_global 个人通用"]
```

图中：优先级自上而下**递减**——子目录的 `.gitignore` 可覆盖上层；`.git/info/exclude`
语法相同但**不随仓库共享**，适合"只有我自己用的编辑器文件"；全局忽略文件用于所有仓库通用的系统/IDE
文件。

``` bash
git config --global core.excludesFile ~/.gitignore_global     # 配置全局忽略
echo ".idea/" >> ~/.gitignore_global
```

## 已被跟踪的文件如何忽略

`.gitignore` 对**已经提交过**的文件无效：

``` bash
git rm --cached secret.conf          # 从索引移除，保留工作区文件
git rm -r --cached build/            # 目录
echo "secret.conf" >> .gitignore
git commit -m "stop tracking secret.conf"
```

**注意**：这只让它"今后不再跟踪"，**历史里仍有该文件**；若包含密钥，需要清理历史并轮换密钥，见 [Git
配置](0112_Tools_Git_config.md) 与安全相关文章。

## 调试忽略规则

``` bash
git check-ignore -v path/to/file      # 显示是哪一条规则忽略了它：.gitignore:3:*.log  path/to/file
git status --ignored                  # 列出被忽略的文件
git ls-files -o -i --exclude-standard # 未跟踪且被忽略的文件
git add -f path/to/file               # 强制添加被忽略的文件（慎用）
git clean -fdX                        # 删除所有被忽略的文件（先 -n 预演，见 clean）
```

## 与 .gitattributes 的区别

`.gitignore` 决定**是否跟踪**；`.gitattributes` 决定**如何处理已跟踪文件**：换行符转换（`*
text=auto eol=lf`，见 [CRLF 与 LF](0145_X_CRLF.md)）、二进制标记、LFS 过滤（见 [Git
LFS](0473_Tools_Git_LFS.md)）、差异驱动。

``` text
# .gitattributes
* text=auto eol=lf
*.png binary
*.psd filter=lfs diff=lfs merge=lfs -text
```

## 常见问题

1.  **加了规则还是被跟踪**：文件已在索引中，执行 `git rm --cached`。
2.  **取反规则不生效**：父目录被忽略后，里面的文件无法单独取回；改为忽略目录内容 `build/*` 再 `!build/keep`。
3.  **目录结构要保留但内容忽略**：忽略内容并放 `.gitkeep`。
4.  **规则在 Windows 与 Linux 行为不一致**：路径分隔用
    `/`；大小写敏感性依赖文件系统（`core.ignorecase`）。
5.  **提交了 `.env` 里的密钥**：立即轮换密钥并清理历史，不要只加 `.gitignore`。

## 相关文章

  - [init clone add commit](0457_Tools_Git_Basic.md)
  - [工作区 暂存区 仓库](0456_Tools_Git_Areas.md)
  - [Git LFS](0473_Tools_Git_LFS.md)
  - [CRLF 与 LF](0145_X_CRLF.md)
