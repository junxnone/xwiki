-----

| Title     | Programing Package pnpm                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:05:19Z`                               |
| Updated @ | `2026-11-30T20:05:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/522) |

-----

# pnpm

**pnpm**（performant npm）是一个**快速、节省磁盘**的 JavaScript 包管理器，与
[npm](0521_Programing_Package_npm.md)、[yarn](0178_Tools_yarn.md)
使用同一注册表与 `package.json`，但安装与依赖布局的实现不同：**内容寻址的全局存储 + 硬链接
+ 符号链接**。结果是：**安装快、磁盘占用小、依赖隔离严格**（杜绝幽灵依赖）。Vue、Vite、Next.js、Nuxt 等大型项目与许多
monorepo 采用它。

## 为什么省空间

``` mermaid
flowchart TD
    S["全局存储 pnpm store 内容寻址 每个文件只存一份"] -->|"硬链接"| A["项目 A node_modules 引用"]
    S -->|"硬链接"| B["项目 B node_modules 引用"]
    S -->|"硬链接"| C["项目 C node_modules 引用"]
```

图中：所有包的文件按**内容哈希**存放在**一个全局 store**（默认
`~/.local/share/pnpm/store`）；每个项目的 `node_modules`
通过**硬链接**指向 store 中的同一份文件。因此同一个版本的 `lodash`
无论被多少项目使用，**磁盘上只有一份**，安装时无需复制/下载，所以快。

对比 npm：

|                   | npm/yarn classic                  | **pnpm**                            |
| ----------------- | --------------------------------- | ----------------------------------- |
| 磁盘                | 每个项目完整复制依赖                        | 全局只存一份，**节省数倍空间**                   |
| 安装速度              | 复制文件                              | 硬链接，**更快**                          |
| `node_modules` 结构 | 扁平化（hoist），间接依赖也能被访问              | **严格嵌套 + 符号链接**，只能访问声明的依赖           |
| 幽灵依赖              | 存在（能 import 未声明的包）                | **不存在**（直接报错）                       |
| monorepo          | workspaces                        | **一流 workspaces**，`--filter` 过滤，速度快 |
| 锁文件               | `package-lock.json` / `yarn.lock` | `pnpm-lock.yaml`                    |

## node\_modules 结构

``` text
node_modules/
├── .pnpm/                                  # 真实包位置（虚拟 store）
│   ├── express@4.19.2/node_modules/
│   │   ├── express/                        # 硬链接自全局 store
│   │   └── body-parser -> ../../body-parser@1.20.2/node_modules/body-parser   # 符号链接到依赖
│   └── lodash@4.17.21/node_modules/lodash/
└── express -> .pnpm/express@4.19.2/node_modules/express    # 顶层只有 package.json 声明的包
```

项目代码只能 `require('express')`（直接依赖）；若 `require('body-parser')`（express
的依赖，未在自己 package.json 声明）会**报错**——这强制你声明所有用到的依赖，更正确，也避免因升级
express 导致依赖消失而出错。

## 安装与基本命令

``` bash
corepack enable && corepack prepare pnpm@latest --activate    # 推荐：Node 内置 corepack 管理版本
npm install -g pnpm                                           # 或用 npm 安装；winget/Scoop 见 winget
pnpm -v

pnpm init
pnpm install                         # 安装（简写 pnpm i）；CI 用 pnpm install --frozen-lockfile
pnpm add express                     # 添加依赖
pnpm add -D typescript vitest        # devDependencies
pnpm add -g typescript               # 全局
pnpm remove express
pnpm update ; pnpm update --latest   # 升级；interactive：pnpm up -i
pnpm run build ; pnpm build          # 运行脚本，run 可省略
pnpm dlx create-vite my-app          # 临时执行（类似 npx）
pnpm exec eslint .
pnpm why lodash                      # 为什么装了它
pnpm ls --depth 1
pnpm store status ; pnpm store prune # 管理全局 store，清理无引用的包
pnpm audit
pnpm outdated
```

命令与 npm 基本一一对应（`npm i` → `pnpm i`，`npm run` → `pnpm run`），迁移成本低：删除
`node_modules` 与 `package-lock.json`，`pnpm import`（从旧锁文件转换）或直接 `pnpm
install`。

## Monorepo（workspaces）

``` yaml
# pnpm-workspace.yaml
packages:
  - "packages/*"
  - "apps/*"
catalog:                                # 集中管理版本（pnpm 9.5+）
  react: ^18.3.0
  typescript: ~5.5.4
```

``` json
// apps/web/package.json
{ "dependencies": { "@my/ui": "workspace:*", "react": "catalog:" } }
```

``` bash
pnpm install                                   # 在根目录一次安装所有包
pnpm -r build                                  # 递归在所有包中运行 build（按依赖拓扑顺序）
pnpm --filter @my/web build                    # 只构建指定包
pnpm --filter "...@my/ui" test                 # ui 及依赖它的包（影响范围）
pnpm --filter "[origin/main]" build            # 仅构建相对 main 有改动的包（配合 Git，见 git log 与范围）
pnpm -r --parallel dev
pnpm add lodash --filter @my/ui
```

`workspace:*` 协议让包之间**链接本地版本**，发布时自动替换为真实版本。monorepo 与 Git 的组合见
[sparse-checkout](0474_Tools_Git_SparseCheckout.md)，构建任务编排工具（Turborepo、Nx）常与
pnpm 一起使用。

## 配置

``` ini
# .npmrc（与 npm 共用，pnpm 有额外选项）
registry=https://registry.npmmirror.com
store-dir=~/.pnpm-store
shamefully-hoist=false          # true：模拟 npm 的扁平结构（兼容有问题的老包，不推荐）
public-hoist-pattern[]=*eslint*  # 只把某些包提升到顶层（工具包需要）
strict-peer-dependencies=false
auto-install-peers=true
link-workspace-packages=true
```

| 配置                      | 作用                                   |
| ----------------------- | ------------------------------------ |
| `shamefully-hoist`      | 把所有依赖提升到 `node_modules` 顶层，兼容不规范的包   |
| `public-hoist-pattern`  | 精确提升特定包（如 ESLint 插件需要被工具找到）          |
| `node-linker=hoisted`   | 使用传统扁平布局（兼容 React Native 等工具）        |
| `store-dir`             | 全局存储位置；必须与项目在**同一磁盘分区**才能硬链接，否则退化为复制 |
| `package-import-method` | `hardlink`/`clone`/`copy`            |

## CI 使用

``` yaml
- uses: pnpm/action-setup@v4          # 读取 packageManager 字段决定版本
- uses: actions/setup-node@v4
  with: { node-version: 20, cache: pnpm }
- run: pnpm install --frozen-lockfile  # 锁文件不一致则失败，类似 npm ci
- run: pnpm -r test && pnpm -r build
```

`packageManager` 字段（`"packageManager": "pnpm@9.12.0"`）配合 corepack
保证团队使用同一版本。缓存与矩阵见
[缓存依赖](0485_Tools_Github_actions_Cache.md)、[矩阵构建](0484_Tools_Github_actions_Matrix.md)。`pnpm-lock.yaml`
应提交到仓库，见 [.gitignore](0458_Tools_Git_ignore.md)。

## 与 npm/yarn 如何选择

| 场景                                         | 选择                                  |
| ------------------------------------------ | ----------------------------------- |
| 兼容性第一、简单项目、教学                              | npm                                 |
| 大量项目共存、磁盘紧张、CI 追求速度                        | **pnpm**                            |
| monorepo                                   | **pnpm**（或 yarn berry + workspaces） |
| 遗留项目依赖幽灵依赖                                 | npm，或 pnpm + `shamefully-hoist`     |
| 某些工具（旧 React Native、部分 Electron 打包）不兼容符号链接 | `node-linker=hoisted` 或 npm         |

## 常见问题

1.  **`Cannot find module 'xxx'`（迁移后）**：依赖了未声明的间接依赖（幽灵依赖）；把它加入
    `package.json`，或配置 hoist。
2.  **跨磁盘安装慢/占空间**：store 与项目不在同一分区，硬链接失败；设置 `store-dir` 到同一分区。
3.  **工具读不到符号链接**：某些工具不跟随符号链接，使用 `node-linker=hoisted`。
4.  **锁文件冲突**：合并后 `pnpm install` 重新解析，见 [merge
    与冲突解决](0464_Tools_Git_merge.md)。
5.  **想看 store 位置**：`pnpm store path`。
6.  **全局命令 `pnpm add -g` 提示 `ERR_PNPM_NO_GLOBAL_BIN_DIR`**：先 `pnpm
    setup` 并重启终端。

## 相关文章

  - [npm](0521_Programing_Package_npm.md)
  - [yarn](0178_Tools_yarn.md)
  - [缓存依赖](0485_Tools_Github_actions_Cache.md)
  - [sparse-checkout](0474_Tools_Git_SparseCheckout.md)
