-----

| Title     | Programing Package npm                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:05:13Z`                               |
| Updated @ | `2026-11-30T20:05:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/521) |

-----

# npm

\*\*npm（Node Package Manager）\*\*是 **Node.js
的默认包管理器**，也是世界上最大的软件包注册表（registry，超过
200 万个包）。前端工程、Node 服务、构建工具、命令行工具（TypeScript、ESLint、Prettier、Vite）都用 npm
安装。同类工具有 [yarn](0178_Tools_yarn.md) 与
[pnpm](0522_Programing_Package_pnpm.md)，三者共享 npm 注册表与 `package.json` 格式。

## 安装 Node 与 npm

``` bash
node -v ; npm -v
# 推荐用版本管理器，避免系统包过旧与全局权限问题
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash     # nvm
nvm install --lts && nvm use --lts
# 其他：fnm、volta、asdf；Windows 可用 winget install OpenJS.NodeJS.LTS，见 winget
corepack enable                          # 启用 yarn/pnpm（Node 内置）
```

## package.json

``` json
{
  "name": "my-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "test": "vitest run",
    "lint": "eslint .",
    "prepare": "husky"
  },
  "dependencies":    { "express": "^4.19.2" },
  "devDependencies": { "typescript": "~5.5.4", "vite": "^5.4.0", "eslint": "^9.0.0" },
  "engines": { "node": ">=20" },
  "packageManager": "npm@10.8.2"
}
```

| 字段                      | 说明                          |
| ----------------------- | --------------------------- |
| `dependencies`          | **运行时**依赖，发布后使用者也会安装        |
| `devDependencies`       | **开发**依赖（编译、测试、lint），不随发布安装 |
| `peerDependencies`      | 要求使用者自己提供的依赖（插件、框架）         |
| `optionalDependencies`  | 安装失败也不阻塞                    |
| `scripts`               | 命令别名，`npm run <名>`          |
| `engines`               | 声明所需 Node 版本                |
| `bin`                   | 命令行入口                       |
| `main`/`exports`/`type` | 包的入口与模块类型（CJS/ESM）          |
| `files`                 | 发布时包含的文件                    |

## 常用命令

``` bash
npm init -y                           # 创建 package.json
npm install                           # 安装全部依赖（简写 npm i）
npm install express                   # 安装并写入 dependencies
npm install -D typescript             # 安装到 devDependencies
npm install lodash@4.17.21            # 指定版本；@latest / @next / @^4
npm install -g typescript             # 全局安装（命令行工具）；更推荐 npx 或项目内安装
npm uninstall express
npm update                            # 在语义化版本范围内升级
npm outdated                          # 查看过期依赖
npm ls                                # 依赖树；npm ls lodash 查某个包被谁引入
npm run build                         # 执行 scripts
npm test ; npm start                  # test/start 可省略 run
npx eslint .                          # 临时执行包里的命令（不用全局安装）
npm exec -- vite build
npm ci                                # 严格按 package-lock.json 安装（CI 推荐）
npm audit ; npm audit fix             # 安全漏洞检查与修复
npm publish --access public           # 发布包
npm view react versions --json        # 查看注册表信息
npm config get registry ; npm config set registry https://registry.npmmirror.com    # 切换镜像
```

## 版本号与锁文件

语义化版本（SemVer）`主.次.修订`：**破坏性变更升主版本，新增功能升次版本，修复升修订版本**。`package.json`
里的前缀决定允许的升级范围：

| 写法             | 允许范围                     | 例                  |
| -------------- | ------------------------ | ------------------ |
| `4.19.2`       | 精确版本                     | 只装 4.19.2          |
| `~4.19.2`      | 只升**修订**（补丁）             | `>=4.19.2 <4.20.0` |
| `^4.19.2`      | 升**次版本**及修订（不跨主版本）**默认** | `>=4.19.2 <5.0.0`  |
| `*` / `latest` | 任意                       | 不推荐                |
| `>=1.2 <2`     | 范围                       | —                  |

**`package-lock.json`** 记录依赖树**每个包的精确版本与完整性哈希**，保证"今天装和半年后装结果一致"：

  - **必须提交**到仓库（应用项目），见 [.gitignore](0458_Tools_Git_ignore.md)；
  - 本地开发用 `npm install`，**CI/生产用 `npm ci`**（严格按锁文件、更快、不修改锁文件）；
  - 锁文件冲突在合并时处理：删除并 `npm install` 重新生成，或使用合并驱动，见 [merge
    与冲突解决](0464_Tools_Git_merge.md)。

## node\_modules 与依赖解析

``` mermaid
flowchart TD
    P["项目 package.json"] --> N["node_modules 扁平化 hoisting"]
    N --> A["express 4"]
    N --> B["lodash 4"]
    A --> C["依赖 lodash 4 共享顶层 lodash"]
    D["另一个包 需要 lodash 3"] --> E["嵌套的 node_modules lodash 3"]
```

图中：npm 把依赖**扁平化（hoist）**到顶层
`node_modules`，版本兼容的共享一份；**不兼容的版本才嵌套**在子目录。这节省空间，但带来**幽灵依赖**（代码能
`require` 到没有声明的间接依赖）问题，[pnpm](0522_Programing_Package_pnpm.md)
用不同的结构解决。

  - `node_modules` **不要提交**（体积大且可由锁文件重建）；
  - 磁盘占用：每个项目一份；monorepo 用 **workspaces**：`"workspaces":
    ["packages/*"]`，`npm install -w packages/app`；
  - 模块解析：Node 从当前目录向上逐级查找 `node_modules`。

## 脚本与生命周期

``` json
{ "scripts": {
    "prebuild": "rimraf dist",
    "build": "tsc",
    "postbuild": "echo done",
    "prepare": "husky"             // npm install 后自动运行（常用于安装 Git 钩子）
} }
```

`pre<名>`/`post<名>` 自动在前后运行；`prepare` 常用于初始化 [Git
hooks](0470_Tools_Git_hooks.md)（husky）。`npm run` 会把 `node_modules/.bin`
加入 PATH，所以脚本里可直接调用本地安装的命令。

## 安全与供应链

| 风险                      | 措施                                                                |
| ----------------------- | ----------------------------------------------------------------- |
| 已知漏洞                    | `npm audit`，Dependabot 自动 PR（见 [GitHub 概览](0259_Tools_Github.md)） |
| 恶意包/抢注名字（typosquatting） | 核对包名、下载量、维护者；使用 `--ignore-scripts` 安装不信任的包                        |
| 安装脚本执行任意代码              | `npm config set ignore-scripts true`，必要时再手动                       |
| 依赖混淆（私有包名被公共仓库同名替代）     | 使用作用域包 `@company/pkg` 并配置 registry                                |
| 发布者账号被盗                 | 启用 2FA；发布使用 **provenance**（`npm publish --provenance`，CI 中构建来源证明） |
| 锁文件被篡改                  | 评审锁文件变更、使用 `npm ci`                                               |

CI 示例：

``` yaml
- uses: actions/setup-node@v4
  with: { node-version: 20, cache: npm }      # 自动缓存，见 缓存依赖
- run: npm ci && npm test && npm run build
```

见 [GitHub
Actions](0122_Tools_Github_actions.md)、[缓存依赖](0485_Tools_Github_actions_Cache.md)。

## 私有仓库与镜像

``` ini
# .npmrc（项目或用户根目录）
registry=https://registry.npmmirror.com
@mycorp:registry=https://npm.pkg.github.com          # 作用域包走 GitHub Packages
//npm.pkg.github.com/:_authToken=${NPM_TOKEN}        # 用环境变量，不要提交 token
save-exact=true                                       # 安装时固定精确版本
engine-strict=true
```

| 注册表                 | 用途                                                 |
| ------------------- | -------------------------------------------------- |
| npmjs.com           | 官方公共仓库                                             |
| GitHub Packages     | 私有/组织包，见 [Releases](0481_Tools_Github_Releases.md) |
| Verdaccio           | 自建轻量私有仓库与缓存代理                                      |
| Artifactory/Nexus   | 企业级                                                |
| 国内镜像（npmmirror、腾讯云） | 加速，可能有同步延迟                                         |

## 与 pip、yarn、pnpm 对比

| 工具                                                                                  | 生态      | 特点                               |
| ----------------------------------------------------------------------------------- | ------- | -------------------------------- |
| **npm**                                                                             | Node/JS | 默认自带，兼容性最佳                       |
| [yarn](0178_Tools_yarn.md)                                                          | JS      | 早期提速（并行、锁文件）；Berry 版 PnP         |
| [pnpm](0522_Programing_Package_pnpm.md)                                             | JS      | **内容寻址全局存储 + 硬链接**，节省空间，严格依赖隔离，快 |
| [pip](0095_Programing_Python_pip.md)/[uv](0315_Programing_Python_Tools_uv.md)       | Python  | 类似职责，见对应文章                       |
| [vcpkg](0518_Programing_Package_vcpkg.md)/[Conan](0519_Programing_Package_Conan.md) | C/C++   | 系统级库                             |

## 常见问题

1.  **`EACCES` 全局安装权限错误**：不要 `sudo npm i -g`；用 nvm、或 `npm config set
    prefix ~/.npm-global`。
2.  **安装很慢/失败**：换镜像、检查代理（见 [Git 代理](0113_Tools_Git_config_proxy.md)
    的代理思路，`npm config set proxy`）、清缓存 `npm cache clean
    --force`。
3.  **`ERESOLVE unable to resolve dependency tree`**：peer 依赖冲突；升级相关包，或
    `--legacy-peer-deps`（权宜）。
4.  **本地正常 CI 失败**：用 `npm ci`、固定 Node 版本（`.nvmrc`/`engines`）。
5.  **`node_modules` 损坏**：删除后 `npm ci` 重装。
6.  **全局包 vs 项目内**：工具放 `devDependencies`，用 `npx` 或脚本调用，保证团队版本一致。

## 相关文章

  - [pnpm](0522_Programing_Package_pnpm.md)
  - [yarn](0178_Tools_yarn.md)
  - [GitHub Actions](0122_Tools_Github_actions.md)
  - [缓存依赖](0485_Tools_Github_actions_Cache.md)
