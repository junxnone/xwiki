-----

| Title     | Tools IDE PyCharm                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:59Z`                               |
| Updated @ | `2026-11-30T19:38:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/493) |

-----

# PyCharm

**PyCharm** 是 JetBrains 的 **Python
IDE**，核心卖点是**深度代码理解**：跨文件的类型推断、安全重构、集成的虚拟环境/包管理、调试器、测试运行、Jupyter、数据库与
Web 框架（Django、Flask、FastAPI）支持。有两个版本：\*\*Community（免费，开源）\*\*与
**Professional（付费，含 Web、数据库、科学计算、远程开发等）**；近年两个版本统一为一个安装包，按订阅解锁专业功能。

## 项目与解释器

PyCharm 的所有功能依赖**项目解释器（Interpreter）**：它决定补全、检查、运行、调试使用哪一个 Python 与哪些包。

``` mermaid
flowchart LR
    P["项目 目录"] --> I["解释器 Interpreter"]
    I --> V["虚拟环境 venv uv Conda Poetry Pipenv"]
    I --> R["远程 SSH Docker WSL"]
    I --> S["系统 Python 不推荐"]
    V --> K["已安装的包 用于 补全 检查 运行 调试"]
```

图中：每个项目绑定一个**解释器**，通常是该项目专属的**虚拟环境**，也可以是远程主机、Docker、WSL
中的解释器；编辑器根据其中已安装的包进行补全与类型分析。

``` text
Settings → Project → Python Interpreter → Add Interpreter
  - Virtualenv（新建 venv）/ Existing（已有）
  - Conda / Poetry / Pipenv / uv
  - On SSH / On Docker / On WSL
```

虚拟环境与包管理见
[pip](0095_Programing_Python_pip.md)、[uv](0315_Programing_Python_Tools_uv.md)、[pipx](0330_Programing_Python_Tools_pipx.md)、[Conda](0073_Tools_Conda.md)。

## 主要功能

| 功能                  | 说明                                                                                                                                       |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 智能补全与类型推断           | 理解 typing、dataclass、第三方库；`Ctrl+Space`、`Ctrl+Shift+Space`（类型感知补全）                                                                         |
| **重构**              | Rename（`Shift+F6`）、Extract Method/Variable、Change Signature、Move——同时更新引用与字符串/注释                                                          |
| **检查（Inspections）** | 未使用变量、PEP 8、类型不匹配、潜在 bug；`Alt+Enter` 快速修复；集成 [ruff](0550_Programing_Lint_ruff.md)、[pylint](0092_Programing_Python_Tools_pylint.md)、mypy  |
| 格式化                 | 内置格式化器；可配置 Black、isort、[yapf](0093_Programing_Python_Tools_yapf.md)、Ruff；"Reformat Code" `Ctrl+Alt+L`                                    |
| **调试器**             | 断点（条件、日志）、评估表达式、变量视图、多线程/异步、**远程调试**，见 [Python Debug](0321_Programing_Python_Debug.md)、[pdb 与 ipdb](0303_Programing_Python_Tools_pdb.md) |
| 测试                  | pytest、unittest、doctest；侧边绿色运行按钮；失败重跑、覆盖率，见 [pytest](0543_Programing_test_pytest.md)                                                     |
| 科学计算                | Jupyter 笔记本（见 [Jupyter](0163_Tools_Jupyter.md)）、变量查看器、DataFrame 视图、Matplotlib 图（Pro）                                                     |
| Web 与数据库            | Django/Flask/FastAPI 模板、DB 工具、HTTP 客户端、REST 调试                                                                                           |
| 版本控制                | 图形化 Git：提交、分支、合并冲突三栏、行级 blame，见 [Git 概览](0111_Tools_Git.md)、[merge 与冲突解决](0464_Tools_Git_merge.md)                                       |
| 远程开发                | SSH 解释器、Gateway、Docker Compose；部署同步                                                                                                      |
| Profiler            | cProfile 可视化、火焰图，见 [FlameGraph](0285_Doc_FlameGraph.md)                                                                                  |
| AI                  | AI Assistant（补全、解释、生成提交信息）                                                                                                               |

## 常用快捷键

| 快捷键                      | 功能          |
| ------------------------ | ----------- |
| `Shift` 两次               | 搜索一切        |
| `Ctrl+Shift+A`           | 查找动作        |
| `Ctrl+B` / `Alt+F7`      | 跳转声明 / 查找用法 |
| `Ctrl+Alt+Shift+T`       | 重构菜单        |
| `Shift+F6`               | 重命名         |
| `Ctrl+Alt+L`             | 格式化         |
| `Shift+F10` / `Shift+F9` | 运行 / 调试     |
| `Ctrl+Shift+F10`         | 运行当前文件/测试   |
| `Ctrl+/`                 | 注释          |
| `Alt+Enter`              | 意图与快速修复     |
| `Ctrl+Shift+F`           | 全项目搜索       |

## 调试与测试示例

``` python
# test_calc.py
import pytest
from calc import div

def test_div():
    assert div(6, 3) == 2

def test_div_zero():
    with pytest.raises(ZeroDivisionError):
        div(1, 0)
```

``` text
1. 打开文件：Run → Edit Configurations → + pytest（或直接点击测试函数旁的绿色三角形）
2. 在 div 函数内设置断点，右键测试 → Debug
3. 断点处：Variables 查看局部变量；Evaluate Expression（Alt+F8）执行任意表达式
4. 勾选 "Run with Coverage" 查看覆盖率，见 测试覆盖率
```

## 远程解释器

``` text
Settings → Python Interpreter → Add → On SSH → 输入主机/用户/密钥 → 选择服务器上的 Python/venv
路径映射：本地项目目录 ↔ 服务器目录（自动同步/部署）
```

对比 [Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md)：PyCharm 使用
**Gateway**，把 IDE 后端运行在服务器，更接近"本地体验"；也可使用 Docker/Compose 解释器获得一致环境。

## 配置与团队协作

  - 项目 `.idea/` 目录：提交 `codeStyles/`、`inspectionProfiles/` 等共享配置，忽略
    `workspace.xml`、`shelf/`，见 [.gitignore](0458_Tools_Git_ignore.md)；
  - `Settings → Editor → Code Style`：缩进、导入排序；遵循
    [EditorConfig](0552_Programing_Format_EditorConfig.md)；
  - **Settings Sync**/Backup：JetBrains 账号同步设置；
  - 导出/导入设置：`File → Manage IDE Settings → Export Settings`。

## 与 VS Code 对比

| 维度      | PyCharm                         | VS Code + Python 扩展                                        |
| ------- | ------------------------------- | ---------------------------------------------------------- |
| 开箱体验    | 完整 IDE，无需配置                     | 需要装扩展，见 [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md) |
| 重构与代码分析 | **更强、更准**                       | 一般（Pylance 已很好）                                            |
| 资源占用    | 较大（Java），启动慢                    | 轻量                                                         |
| 多语言     | 依赖 JetBrains 其他 IDE/插件          | 全部语言通吃                                                     |
| 远程/容器   | Gateway、Docker 解释器              | Remote SSH/Dev Containers 成熟                               |
| 费用      | Community 免费；Pro 付费             | 免费                                                         |
| 数据科学    | Pro 版 Notebook 与 DataFrame 视图完整 | Jupyter 扩展，见 [Jupyter](0163_Tools_Jupyter.md)              |

## 常见问题

1.  **提示 `No Python interpreter configured`**：`Settings → Python
    Interpreter` 添加解释器。
2.  **包已安装但 IDE 报 `unresolved reference`**：解释器选错；`File → Invalidate
    Caches`；包是命名空间包时需标记源根（Mark Directory as Sources Root）。
3.  **索引卡顿**：排除 `venv/`、`node_modules`、数据目录；增大内存；注意不要把虚拟环境放在项目里又不排除。
4.  **调试器很慢**：安装 Cython 加速扩展；关闭不必要的"Variables 自动展开"；使用条件断点。
5.  **测试运行器用成了 unittest**：`Settings → Tools → Python Integrated Tools →
    Default test runner` 选 pytest。
6.  **CLion 与 PyCharm 同时使用**：混合 C/Python 项目可用 CLion + Python 插件，见
    [CLion](0492_Tools_IDE_CLion.md)。

## 相关文章

  - [CLion](0492_Tools_IDE_CLion.md)
  - [pytest](0543_Programing_test_pytest.md)
  - [Python Debug](0321_Programing_Python_Debug.md)
  - [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)
