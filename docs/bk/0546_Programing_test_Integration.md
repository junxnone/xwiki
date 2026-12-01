-----

| Title     | Programing test Integration                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:07Z`                               |
| Updated @ | `2026-12-01T01:22:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/546) |

-----

# 集成测试与回归测试

**单元测试**验证一个函数/类，但软件出问题往往在**模块之间的连接**：接口约定不一致、配置错误、数据库迁移、真实网络行为、版本升级后旧功能损坏。**集成测试**验证多个组件协作，**回归测试**保证"改了新东西，没弄坏旧东西"。两者与单元测试共同构成测试体系。工具见
[pytest](0543_Programing_test_pytest.md)、[CTest](0547_Programing_test_CTest.md)、[googletest](0232_Programing_test_googletest.md)。

## 测试金字塔

``` mermaid
flowchart TD
    E["端到端 E2E 测试 少而慢 模拟真实用户 覆盖关键流程"] --> I["集成测试 中等 多个模块 真实依赖 数据库 队列 HTTP"]
    I --> U["单元测试 多而快 单个函数类 隔离依赖 用 mock"]
```

图中：**越往下越多、越快、越稳定、成本越低**；越往上越接近真实使用，但更慢、更脆弱、定位问题更难。典型比例约 **70% 单元 / 20%
集成 / 10% 端到端**，团队应根据架构（微服务更依赖集成/契约测试）调整。

| 层级        | 范围             | 依赖                                          | 速度 | 发现的问题                                                                  |
| --------- | -------------- | ------------------------------------------- | -- | ---------------------------------------------------------------------- |
| **单元**    | 一个函数/类         | 全部替身，见 [mock](0544_Programing_test_mock.md) | 毫秒 | 逻辑错误                                                                   |
| **集成**    | 多个模块/服务边界      | 真实的数据库/文件/队列（常用容器）                          | 秒  | 接口、配置、序列化、SQL、事务                                                       |
| **契约**    | 服务之间的 API 约定   | 消费方与提供方各自验证                                 | 秒  | 接口漂移                                                                   |
| **端到端**   | 整个系统，从用户入口     | 完整环境                                        | 分钟 | 流程、部署、环境问题                                                             |
| **回归**    | 任何层级的已有测试集合    | —                                           | —  | 旧功能被新改动破坏                                                              |
| **冒烟**    | 最关键的几项，部署后快速验证 | 真实环境                                        | 分钟 | 构建/部署是否可用                                                              |
| **性能/压力** | 吞吐、延迟、资源       | 接近生产                                        | 长  | 性能回退，见 [基准测试](https://junxnone.github.io/linux/#/0129_Tools_Benchmark) |

## 集成测试怎么做

关键是**让真实依赖可控且隔离**：

``` python
# pytest + Testcontainers：每次测试起一个真实 PostgreSQL 容器
import pytest
from testcontainers.postgres import PostgresContainer
import sqlalchemy as sa

@pytest.fixture(scope="session")
def pg():
    with PostgresContainer("postgres:16") as c:              # 需要 Docker，见 Docker
        yield sa.create_engine(c.get_connection_url())

@pytest.fixture
def conn(pg):
    with pg.begin() as c:                                    # 每个测试在事务中，结束回滚，测试间互不影响
        yield c
        c.rollback()

@pytest.mark.integration
def test_create_user(conn):
    repo = UserRepo(conn)
    uid = repo.create("alice")
    assert repo.get(uid).name == "alice"                     # 真实 SQL、真实约束
```

| 手段                                    | 说明                                                                                                              |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Testcontainers** / `docker compose` | 为测试起真实数据库、Redis、Kafka；比 mock ORM 更可信，见 [Docker](https://junxnone.github.io/linux/#/0295_Linux_Container_Docker) |
| 内存/嵌入式替代                              | SQLite、H2、`fakeredis`（速度快，但行为与生产有差异）                                                                            |
| **测试数据管理**                            | 每个测试独立数据（工厂、fixture）、事务回滚或清理，避免共享状态                                                                             |
| **环境隔离**                              | 临时目录/数据库/端口随机分配，支持并行                                                                                            |
| **外部第三方**                             | 用沙箱环境或 mock server（WireMock、`responses`）                                                                        |
| **标记分层**                              | `@pytest.mark.integration`，CI 分阶段：先快速单元、再集成，见下                                                                  |
| CMake 项目                              | CTest 的 `LABELS` 与 `add_test` 区分，见 [CTest](0547_Programing_test_CTest.md)                                       |

## 回归测试

**每修复一个 bug，就加一个重现它的测试**——这个测试就成了永久的回归防线：

``` python
def test_issue_1234_empty_name_crashed():          # 命名引用缺陷编号
    assert parse_user("") is None                  # 曾经抛异常
```

回归套件的来源：

1.  **缺陷驱动**：每个线上 bug → 一个测试；
2.  **关键用户流程**：登录、下单、支付；
3.  **历史数据/录制回放**：生产请求录制后在新版本回放比对（Golden master / snapshot testing）；
4.  **版本兼容**：API 响应/数据格式、数据库迁移前后数据；
5.  **自动化二分定位**：测试失败时 `git bisect run pytest tests/test_x.py`
    找到引入问题的提交，见
    [bisect](0471_Tools_Git_bisect.md)。

<!-- end list -->

``` bash
git bisect start HEAD v1.4
git bisect run pytest -x tests/regression/test_issue_1234.py
```

**快照/黄金文件测试**：把输出保存为"期望文件"，之后比对，适合序列化格式、报表、CLI
输出：`pytest-snapshot`、`syrupy`、`approvaltests`，更新快照需人工评审 diff，见
[Code Review](0480_Tools_Github_CodeReview.md)。

## 在 CI 中分层运行

``` yaml
name: ci
on: [push, pull_request]
jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pytest -m "not integration and not e2e" -n auto --cov           # 快速反馈（< 5 分钟）
  integration:
    needs: unit
    runs-on: ubuntu-latest
    services:
      postgres: { image: "postgres:16", env: { POSTGRES_PASSWORD: pw }, ports: ["5432:5432"] }
    steps:
      - uses: actions/checkout@v4
      - run: pytest -m integration
  e2e:
    needs: integration
    if: github.ref == 'refs/heads/main'          # 只在主干/夜间运行
    runs-on: ubuntu-latest
    steps: [ { run: ./scripts/e2e.sh } ]
```

| 策略               | 说明                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------- |
| **快速反馈优先**       | 单元测试先跑，几分钟内给结果；慢测试放后面/夜间                                                                      |
| 并行与分片            | `pytest -n`、矩阵分片，见 [矩阵构建](0484_Tools_Github_actions_Matrix.md)                                |
| **失败重跑与隔离不稳定测试** | flaky 测试隔离、标记、限期修复，不要让团队习惯性重跑                                                                 |
| 测试报告/覆盖率上传       | 见 [测试覆盖率](0545_Programing_test_Coverage.md)、[构建产物与发布](0486_Tools_Github_actions_Artifacts.md) |
| 环境一致             | 容器化，见 [Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md)                              |
| 部署后冒烟            | 发布后跑少量关键请求，失败自动回滚                                                                             |

## 不稳定（flaky）测试

| 原因        | 对策                                                  |
| --------- | --------------------------------------------------- |
| 时序/睡眠等待   | 用**事件/轮询等待条件**而非固定 `sleep`                          |
| 共享状态、顺序依赖 | 独立数据、随机顺序运行（`pytest-randomly`）                      |
| 外部依赖不稳定   | 重试仅限网络层，或使用本地替身                                     |
| 时间/随机数    | 注入时钟与种子                                             |
| 并发竞争      | [ThreadSanitizer](0540_Programing_Debug_TSan.md) 排查 |
| 资源/端口冲突   | 临时端口、独占资源                                           |

## 常见问题

1.  **集成测试太慢**：复用容器（session 作用域）、事务回滚代替重建、并行、只在合并前运行。
2.  **该写集成测试还是 mock 单元测试**：业务逻辑用单元；**数据访问、序列化、外部接口**用集成测试，避免 mock
    掩盖真实问题。
3.  **回归测试越来越多越来越慢**：分层、筛选关键路径、并行化、按变更影响范围选测（Bazel/测试影响分析，见
    [Bazel](0515_Build_Bazel.md)）。
4.  **环境搭建复杂**：容器化 + 脚本一键启动（`make test-integration`，见 [Makefile
    规则](0505_Build_Make_Rules.md)）。
5.  **端到端测试脆弱**：只覆盖最关键的用户旅程；使用稳定选择器与等待策略（Playwright/Cypress）。

## 相关文章

  - [mock](0544_Programing_test_mock.md)
  - [CTest](0547_Programing_test_CTest.md)
  - [测试覆盖率 gcov lcov](0545_Programing_test_Coverage.md)
  - [测试概览](0231_Programing_test.md)
