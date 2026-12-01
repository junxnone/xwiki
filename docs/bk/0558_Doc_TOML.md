-----

| Title     | Doc TOML                                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:29:00Z`                               |
| Updated @ | `2026-12-01T01:29:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/558) |

-----

# TOML

**TOML（Tom's Obvious, Minimal
Language）**是一种**为配置文件设计**的数据格式：语义明确、读写直观、有注释、天然映射为哈希表（字典）。与
[YAML](0140_Doc_YAML.md)（缩进敏感、特性多、易出歧义）和 JSON（无注释、不适合手写）相比，TOML
更**简单且不易出错**，已成为
Python（`pyproject.toml`）、Rust（`Cargo.toml`）、Hugo、Poetry、Ruff
等工具的配置标准。

## 基本语法

``` toml
# 这是注释
title = "TOML 示例"                     # 字符串
count = 42                              # 整数
pi = 3.14159                            # 浮点
enabled = true                          # 布尔（小写）
released = 2025-03-01                   # 日期
updated = 2025-03-01T10:15:30+08:00     # 带时区的日期时间
colors = ["red", "green", "blue"]       # 数组
ports = [8000, 8001, 8002]
mixed = [1, "two", 3.0]                 # TOML 1.0 允许混合类型

[server]                                # 表（table），相当于字典
host = "localhost"
port = 8080

[server.tls]                            # 嵌套表：server 下的 tls
enabled = true
cert = "/etc/ssl/cert.pem"

[[products]]                            # 表数组（array of tables）：每个 [[ ]] 追加一个元素
name = "Hammer"
price = 9.9

[[products]]
name = "Nail"
price = 0.1
```

对应的 JSON 结构：`{"server": {"host":..., "tls": {...}}, "products": [{...},
{...}]}`。

| 元素      | 语法                                               | 说明                             |
| ------- | ------------------------------------------------ | ------------------------------ |
| 键值对     | `key = value`                                    | **键名区分大小写**；裸键只含 `A-Za-z0-9_-` |
| 字符串     | `"基本"`（支持转义）、`'字面'`（不转义）、`"""多行"""`、`'''多行字面'''` | 路径、正则用字面字符串 `'C:\path'`        |
| 整数      | `42`、`1_000_000`、`0xFF`、`0o755`、`0b1010`         | 下划线分隔提高可读性                     |
| 浮点      | `3.14`、`1e10`、`inf`、`nan`                        |                                |
| 布尔      | `true` / `false`                                 | **必须小写**                       |
| 日期时间    | `2025-03-01`、`10:15:30`、`2025-03-01T10:15:30Z`   | 一等公民类型                         |
| 数组      | `[1, 2, 3]`，可换行、末尾逗号                             |                                |
| 内联表     | `point = { x = 1, y = 2 }`                       | 单行小表                           |
| **表头**  | `[a.b.c]`                                        | 点号表示嵌套                         |
| **表数组** | `[[name]]`                                       | 重复出现表示列表元素                     |
| 点分键     | `a.b.c = 1`                                      | 等价于嵌套表                         |

## 在项目中的使用

### Python：pyproject.toml

``` toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "mypkg"
version = "1.0.0"
description = "Example"
requires-python = ">=3.10"
dependencies = ["requests>=2.31", "pydantic~=2.7"]

[project.optional-dependencies]
test = ["pytest", "pytest-cov"]

[project.scripts]
mycli = "mypkg.cli:main"

[tool.ruff]                       # 各工具在 [tool.*] 下共享同一个文件
line-length = 100
[tool.ruff.lint]
select = ["E", "F", "I"]

[tool.pytest.ini_options]
addopts = "-ra --strict-markers"
```

`pyproject.toml` 是 Python 项目的统一入口（PEP 518/621），见
[pip](0095_Programing_Python_pip.md)、[uv](0315_Programing_Python_Tools_uv.md)、[ruff](0550_Programing_Lint_ruff.md)、[pytest](0543_Programing_test_pytest.md)、[覆盖率](0545_Programing_test_Coverage.md)
的配置。

### Rust：Cargo.toml

``` toml
[package]
name = "myapp"
version = "0.3.0"
edition = "2021"

[dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }

[profile.release]
opt-level = 3
lto = true
```

### 其他

| 场景                                           | 文件                                                    |
| -------------------------------------------- | ----------------------------------------------------- |
| Hugo 站点                                      | `hugo.toml`，见 [Hugo](0567_Tools_Github_Pages_Hugo.md) |
| Ruff/Black/isort/mypy                        | `pyproject.toml`                                      |
| Poetry                                       | `pyproject.toml` 的 `[tool.poetry]`                    |
| Cargo/Rustup                                 | `Cargo.toml`、`rust-toolchain.toml`                    |
| Netlify                                      | `netlify.toml`                                        |
| Alacritty、Starship、Helix 等终端工具               | 各自 `.toml`                                            |
| Gitea/Sentry 的 `config.toml`、`gitleaks.toml` | 服务/工具配置                                               |

## 读写 TOML

``` python
# Python 3.11+ 内置只读；写入用 tomli-w
import tomllib
with open("pyproject.toml", "rb") as f:            # 必须二进制模式
    cfg = tomllib.load(f)
print(cfg["project"]["name"])

import tomli_w
with open("out.toml", "wb") as f:
    tomli_w.dump({"server": {"port": 8080}}, f)
# 需要保留注释与格式的修改：tomlkit
```

``` bash
# 命令行：yq 也支持 TOML；dasel、taplo
pip install taplo ; taplo fmt pyproject.toml ; taplo check
npm install -g @taplo/cli
```

| 语言         | 库                                                       |
| ---------- | ------------------------------------------------------- |
| Python     | `tomllib`（3.11 内置，只读）、`tomli`、`tomli-w`、`tomlkit`（保留注释） |
| Rust       | `toml`、`toml_edit`                                      |
| Go         | `BurntSushi/toml`、`pelletier/go-toml`                   |
| JavaScript | `smol-toml`、`@iarna/toml`                               |
| C++        | `toml++`（tomlplusplus）                                  |
| CMake 里使用  | 可通过脚本/`cmake_parse`，一般不用                                |

## 与 JSON、YAML、INI 对比

| 维度     | TOML     | YAML                                                          | JSON     | INI  |
| ------ | -------- | ------------------------------------------------------------- | -------- | ---- |
| 注释     | ✔ `#`    | ✔                                                             | ✘        | ✔    |
| 可读/手写  | **好**    | 好（但缩进易错）                                                      | 差（引号逗号多） | 好    |
| 数据类型   | 丰富（含日期）  | 丰富                                                            | 基础       | 仅字符串 |
| 嵌套深层结构 | 一般（表头冗长） | **好**                                                         | 好        | 差    |
| 歧义     | **很少**   | 较多（`no`→false、缩进）                                             | 极少       | 方言多  |
| 适用     | **配置文件** | 配置/数据/K8s/CI，见 [GitHub Actions](0122_Tools_Github_actions.md) | API 数据交换 | 简单配置 |

选择建议：**工具配置选 TOML**；复杂嵌套的数据/清单（CI、K8s）仍用 YAML；机器间交换用 JSON。

## 常见陷阱

1.  **布尔必须小写**：`True`/`yes` 无效；
2.  **表重复定义**：同一个 `[server]` 出现两次会报错，嵌套表要么完整定义，要么用点分键；
3.  **键顺序与表头**：根级键值必须写在**所有表头之前**，否则会被当成上一个表的键；
4.  **数组元素类型**：1.0 前要求同类型，现已放宽，但保持一致更清晰；
5.  **日期没有引号**：`2025-03-01` 是日期类型，写成 `"2025-03-01"` 才是字符串；
6.  **Windows 路径**：用字面字符串 `'C:\Users\x'` 或转义；
7.  **内联表不能换行**（1.0），复杂的用普通表；
8.  **与 YAML 混淆**：不用冒号，用 `=`；字符串必须加引号。

## 常见问题

1.  **`tomllib` 读取报错 `TypeError: File must be opened in binary mode`**：用
    `open(..., "rb")`。
2.  **想修改 TOML 并保留注释**：用 `tomlkit`，而不是 `tomli-w`（丢失注释）。
3.  **版本差异**：TOML 1.0 于 2021 年发布；1.1 增加换行内联表等。
4.  **与环境变量/多环境**：TOML 本身没有变量替换，由应用实现。
5.  **格式化与校验**：`taplo fmt`/`taplo check`，可加入
    [hooks](0470_Tools_Git_hooks.md)、[EditorConfig](0552_Programing_Format_EditorConfig.md)
    统一风格。

## 相关文章

  - [YAML](0140_Doc_YAML.md)
  - [ruff](0550_Programing_Lint_ruff.md)
  - [pip](0095_Programing_Python_pip.md)
  - [Hugo](0567_Tools_Github_Pages_Hugo.md)
