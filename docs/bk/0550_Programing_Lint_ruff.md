-----

| Title     | Programing Lint ruff                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:27Z`                               |
| Updated @ | `2026-12-01T01:22:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/550) |

-----

# ruff

**ruff** 是用 **Rust 编写的极速 Python lint 与格式化工具**，一个工具替代
flake8、isort、pyupgrade、pycodestyle、pydocstyle、bandit（部分）、**black**（格式化）等——速度比它们快
10–100 倍（整个大型仓库不到 1 秒）。已被 pandas、FastAPI、Airflow 等项目采用。与
[pylint](0092_Programing_Python_Tools_pylint.md)、[yapf](0093_Programing_Python_Tools_yapf.md)、[bandit](0091_Programing_Python_Tools_bandit.md)
对应的职责，ruff 在一个二进制里完成大部分。

## 安装与基本使用

``` bash
pip install ruff            # 或 pipx install ruff / uv tool install ruff / brew install ruff，见 pip uv pipx
uv add --dev ruff
ruff --version

ruff check .                          # lint
ruff check . --fix                    # 自动修复可修复的问题
ruff check . --fix --unsafe-fixes     # 包含"不安全"修复（需审阅）
ruff check . --select E,F,I           # 临时选择规则
ruff check --watch .                  # 监视模式
ruff check --statistics .             # 统计各规则违规数量
ruff check --output-format=github .   # CI 注释格式（github/gitlab/json/sarif）
ruff rule E501                        # 查看规则说明
ruff format .                         # 格式化（兼容 black 风格）
ruff format --check --diff .          # 只检查并显示差异（CI）
```

## 配置（pyproject.toml）

``` toml
# pyproject.toml（推荐）；也可 ruff.toml
[tool.ruff]
line-length = 100
target-version = "py311"
extend-exclude = ["migrations", "build"]

[tool.ruff.lint]
select = [
  "E", "W",     # pycodestyle 错误与警告
  "F",          # pyflakes：未使用 import/变量、未定义名
  "I",          # isort：导入排序
  "B",          # flake8-bugbear：常见 bug
  "UP",         # pyupgrade：升级到新语法
  "S",          # flake8-bandit：安全
  "C4",         # 推导式优化
  "SIM",        # 简化
  "N",          # 命名规范
  "RUF",        # ruff 特有规则
]
ignore = ["E501"]                          # 行长交给格式化器
fixable = ["ALL"]

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]                      # 测试允许 assert
"__init__.py" = ["F401"]                   # 允许 re-export

[tool.ruff.lint.isort]
known-first-party = ["mypkg"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
```

配置格式见
[TOML](0558_Doc_TOML.md)。规则以**前缀**选择（`E`、`F401`、`ANN`），规则集对应各个已有工具的代码：

| 前缀      | 来源/含义                                                     |
| ------- | --------------------------------------------------------- |
| `E`/`W` | pycodestyle（风格）                                           |
| `F`     | Pyflakes（逻辑：未使用的导入、未定义名称）                                 |
| `I`     | isort（导入排序）                                               |
| `B`     | flake8-bugbear（常见陷阱，如可变默认参数 `def f(x=[])`）                |
| `UP`    | pyupgrade（用 `list[int]`、f-string、新式联合类型替换旧写法）             |
| `S`     | flake8-bandit 子集（安全：`eval`、硬编码密码、`subprocess shell=True`） |
| `N`     | pep8-naming                                               |
| `D`     | pydocstyle（文档字符串）                                         |
| `ANN`   | 类型注解检查                                                    |
| `PL`    | Pylint 规则子集                                               |
| `PT`    | pytest 风格，见 [pytest](0543_Programing_test_pytest.md)      |
| `RUF`   | ruff 自有规则                                                 |

## 示例

``` python
# bad.py
import os, sys                       # F401 未使用 / E401 多个 import 一行
def f(x, y=[]):                      # B006 可变默认参数
    if x == None:                    # E711 应使用 is None
        return eval(y)               # S307 使用 eval
    l = [i for i in range(10)]       # E741 歧义变量名；C416 不必要推导式
```

``` bash
$ ruff check bad.py
bad.py:1:8: F401 [*] `os` imported but unused
bad.py:2:7: B006 Do not use mutable data structures for argument defaults
bad.py:3:10: E711 [*] Comparison to `None` should be `cond is None`
bad.py:4:16: S307 Use of possibly insecure function; consider using `ast.literal_eval`
Found 7 errors.
[*] 4 fixable with the `--fix` option.
```

`[*]` 表示可自动修复。

## 编辑器与钩子集成

``` toml
# VS Code：安装 Ruff 扩展（charliermarsh.ruff），设置：
# "[python]": { "editor.defaultFormatter": "charliermarsh.ruff", "editor.formatOnSave": true,
#               "editor.codeActionsOnSave": { "source.fixAll.ruff": "explicit", "source.organizeImports.ruff": "explicit" } }
```

见 [VS Code
扩展与设置同步](0488_Tools_VSCode_Extensions.md)、[PyCharm](0493_Tools_IDE_PyCharm.md)（内置
Ruff 支持）、Neovim 的 LSP（`ruff server`）、[Vim
配置与插件](0491_Tools_Vim_Config.md)。

``` yaml
# .pre-commit-config.yaml：提交前自动检查并修复，见 hooks
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

``` yaml
# GitHub Actions
- uses: astral-sh/ruff-action@v1           # 默认 ruff check
- run: ruff format --check .
```

提交前钩子见
[pre-commit](0117_Tools_Git_precommit.md)、[hooks](0470_Tools_Git_hooks.md)；CI
见 [workflow 语法](0483_Tools_Github_actions_Syntax.md)。

## 与其他工具的迁移与对比

| 原工具                                              | ruff 的对应                           |
| ------------------------------------------------ | ---------------------------------- |
| flake8 + 插件                                      | `ruff check`（选择对应规则前缀）             |
| isort                                            | `I` 规则                             |
| black                                            | `ruff format`（\>99.9% 兼容 black 输出） |
| pyupgrade                                        | `UP` 规则                            |
| [pylint](0092_Programing_Python_Tools_pylint.md) | 部分覆盖（`PL`）；pylint 的跨文件分析仍更深但慢      |
| [bandit](0091_Programing_Python_Tools_bandit.md) | `S` 规则（子集）                         |
| [yapf](0093_Programing_Python_Tools_yapf.md)     | `ruff format` 风格不同（black 式）        |
| mypy/pyright                                     | **不替代**类型检查；`ty` 等是 Astral 的新类型检查器 |

| 对比   | ruff                    | flake8 + black + isort |
| ---- | ----------------------- | ---------------------- |
| 速度   | **极快**                  | 慢，需多个进程                |
| 配置   | 一处                      | 多个配置文件                 |
| 自动修复 | 丰富                      | 部分                     |
| 插件   | 内置主流规则，不支持第三方 Python 插件 | 生态庞大                   |

## 常见问题

1.  **规则太多不知开哪些**：从 `E,F,I,B,UP` 起步，逐步加入；`ruff check --statistics` 看影响。
2.  **与 black 并用**：可以，但用 `ruff format` 即可；两者混用要避免冲突（`E501` 忽略）。
3.  **某行需要忽略**：`# noqa: E501`；整文件 `# ruff: noqa:
    F401`；`per-file-ignores`。
4.  **`--fix` 改坏**：先提交再运行，审阅 diff，见 [git diff](0277_Tools_Git_diff.md)。
5.  **需要类型检查**：配合 mypy/pyright。
6.  **C/C++ 项目中的 Python 脚本**：同样适用；C++ 部分见
    [clang-format](0551_Programing_Format_clangformat.md)、[clang-tidy](0548_Programing_Lint_clangtidy.md)。

## 相关文章

  - [pylint](0092_Programing_Python_Tools_pylint.md)
  - [clang-format](0551_Programing_Format_clangformat.md)
  - [pytest](0543_Programing_test_pytest.md)
  - [EditorConfig](0552_Programing_Format_EditorConfig.md)
