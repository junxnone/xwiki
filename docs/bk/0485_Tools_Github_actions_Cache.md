-----

| Title     | Tools Github actions Cache                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:16Z`                               |
| Updated @ | `2026-11-30T19:38:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/485) |

-----

# 缓存依赖

CI
里每次运行都是一台**全新的虚拟机**，依赖（`node_modules`、`~/.cache/pip`、Maven/Cargo、编译中间文件）要重新下载安装，常占构建时间的一大半。\*\*缓存（cache）\*\*把这些目录保存起来，下次运行直接恢复，可以把几分钟的安装缩短到几秒。语法基础见
[workflow 语法](0483_Tools_Github_actions_Syntax.md)。

## actions/cache

``` yaml
- uses: actions/cache@v4
  id: cache
  with:
    path: |
      ~/.npm
      node_modules
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}     # 精确匹配的键
    restore-keys: |
      ${{ runner.os }}-node-                                                 # 未命中时按前缀回退到最近的缓存
- run: npm ci
  if: steps.cache.outputs.cache-hit != 'true'          # 命中则跳过安装（可选）
```

``` mermaid
flowchart TD
    S["job 开始"] --> K{"key 精确命中?"}
    K -->|"是"| R["恢复缓存 cache-hit true"]
    K -->|"否"| P{"restore-keys 前缀命中?"}
    P -->|"是"| R2["恢复最接近的旧缓存 cache-hit false"]
    P -->|"否"| N["无缓存 从头安装"]
    R2 --> B["运行构建"]
    N --> B
    R --> B
    B --> E["job 成功结束 post 步骤 若未精确命中 则保存新缓存"]
```

图中：缓存的核心是 **key**——精确命中直接用；没有命中则按 `restore-keys`
前缀找最近的旧缓存做**增量**（依赖大部分没变）；job
结束时若不是精确命中，会用新 key **保存**，所以依赖文件一变就产生新缓存。

| 要点             | 说明                                                   |
| -------------- | ---------------------------------------------------- |
| `key`          | 通常包含 OS、工具链版本、**依赖锁文件的哈希**（`hashFiles`），锁文件变化 → 新缓存  |
| `restore-keys` | 回退用的前缀列表，从上到下匹配                                      |
| `path`         | 要缓存的目录，可多个，支持通配                                      |
| 作用域            | 缓存按分支隔离：PR 可读取目标分支（如 `main`）的缓存，但不能读其他分支；主干上的缓存是最通用的 |
| 容量             | 每个仓库 10 GB 上限，超出按最近最少使用驱逐；7 天未访问被删除                  |
| 不可变            | 同一个 key 不能覆盖保存；要更新就换 key                             |
| 安全             | 不要缓存含密钥的目录；fork 的 PR 缓存不能污染主分支                       |

## 语言生态的内置缓存（最省事）

`setup-*` 动作自带缓存开关，免写 key：

``` yaml
- uses: actions/setup-node@v4
  with: { node-version: 20, cache: npm }              # 或 yarn / pnpm
- uses: actions/setup-python@v5
  with: { python-version: "3.12", cache: pip }        # pip / pipenv / poetry
- uses: actions/setup-java@v4
  with: { distribution: temurin, java-version: 21, cache: maven }   # gradle
- uses: actions/setup-go@v5
  with: { go-version: "1.23", cache: true }
- uses: Swatinem/rust-cache@v2                         # Rust：缓存 ~/.cargo 与 target
- uses: astral-sh/setup-uv@v5
  with: { enable-cache: true }                         # uv，见 uv 文章
```

对应的包管理器见
[pip](0095_Programing_Python_pip.md)、[uv](0315_Programing_Python_Tools_uv.md)、[npm](0521_Programing_Package_npm.md)、[pnpm](0522_Programing_Package_pnpm.md)。

## 缓存编译结果

C/C++ 项目缓存**编译产物**收益最大：

``` yaml
- uses: hendrikmuhs/ccache-action@v1.2          # ccache，见 ccache 加速
  with:
    key: ${{ matrix.os }}-${{ matrix.cxx }}
    max-size: 500M
- run: cmake -S . -B build -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache && cmake --build build
- run: ccache -s                                 # 打印命中率
```

对应 [ccache 加速](0517_Build_ccache.md)、[CMake
概览](0053_Build_Cmake.md)、[vcpkg](0518_Programing_Package_vcpkg.md)
的二进制缓存。Docker 镜像层缓存用 `docker/build-push-action` 的 `cache-from/cache-to:
type=gha`。

## 与 artifacts 的区别

|                | cache            | [artifacts](0486_Tools_Github_actions_Artifacts.md) |
| -------------- | ---------------- | --------------------------------------------------- |
| 目的             | **加速**：复用依赖/中间结果 | **传递/保存**：job 间传文件、保存构建结果                           |
| 保证             | 尽力而为，可能未命中       | 一定存在（保留期内）                                          |
| 跨 workflow 运行  | 是（按 key）         | 下载需指定 run                                           |
| 能否在 job 中传递给下游 | 不应依赖             | 是，用 download-artifact                               |
| 保留             | 7 天未访问删除         | 默认 90 天，可配置                                         |

**不要把缓存当作制品使用**：缓存可能随时丢失，流水线正确性不应依赖它。

## 管理与排错

``` bash
gh cache list                               # 列出仓库的缓存，见 gh CLI
gh cache delete <key>                       # 删除污染的缓存
gh cache delete --all
```

| 现象        | 原因                                                    |
| --------- | ----------------------------------------------------- |
| 总是未命中     | key 里含易变量（时间戳、`github.sha`）；锁文件每次都变；路径不一致             |
| 命中了但构建仍然慢 | 缓存的是下载目录而非安装结果；改缓存 `node_modules` 或使用 `npm ci` + 全局缓存 |
| 缓存过大、上传慢  | 只缓存必要目录，排除日志/测试数据；压缩较慢的使用 `zstd`                      |
| 旧缓存污染     | 在 key 前加版本前缀 `v2-`，改版即换新                              |
| 并发保存冲突    | 同一个 key 只有第一个保存成功，属正常                                 |
| 跨 OS 路径   | Windows 路径与 Linux 不同，key 带 `runner.os`                |

## 常见问题

1.  **缓存会保证最新依赖吗**：不会；锁文件变化才换 key。需要更新就更新锁文件或加版本前缀。
2.  **想在 PR 里读主分支缓存**：默认可读；PR 自己保存的缓存只在该 PR 可见。
3.  **GitLab 如何缓存**：`cache:` 关键字，用 `key:files`，见 [GitLab
    Runner](0482_Tools_Gitlab_Runner.md)、[GitLab
    CI/CD](0134_Tools_Gitlab_CICD.md)。
4.  **缓存与矩阵**：key 必须含矩阵变量，见 [矩阵构建](0484_Tools_Github_actions_Matrix.md)。

## 相关文章

  - [矩阵构建](0484_Tools_Github_actions_Matrix.md)
  - [构建产物与发布](0486_Tools_Github_actions_Artifacts.md)
  - [ccache 加速](0517_Build_ccache.md)
  - [GitHub Actions](0122_Tools_Github_actions.md)
