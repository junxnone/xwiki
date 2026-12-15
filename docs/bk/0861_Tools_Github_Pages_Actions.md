-----

| Title     | Tools Github Pages Actions                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:25Z`                               |
| Updated @ | `2026-12-15T10:02:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/861) |

-----

# Actions 部署 Pages

GitHub Pages 除了“从分支目录发布”，还支持用 **GitHub Actions**
构建并发布。适合需要构建步骤的静态站点（Hugo、VitePress、Astro、Jekyll
自定义插件、MkDocs 等）。基础介绍见 [GitHub Pages](0126_Tools_Github_Pages.md)。

## 两种发布来源

|          | Deploy from a branch                               | GitHub Actions  |
| -------- | -------------------------------------------------- | --------------- |
| 构建       | 只支持 Jekyll 或纯静态文件                                  | **任意构建工具**      |
| 产物位置     | 仓库的分支（根或 `/docs`）                                  | 工作流上传的 artifact |
| 构建结果是否提交 | 需要把产物提交到仓库                                         | 不污染仓库           |
| 适合       | 简单站点、[docsify](0130_Tools_Github_Pages_docsify.md) | 需要构建的站点         |

启用：`Settings → Pages → Build and deployment → Source: GitHub Actions`。

## 标准工作流

``` yaml
name: Deploy Pages
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci && npm run build
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist           # 构建输出目录

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

要点：

  - `permissions` 必须包含 `pages: write` 与 `id-token: write`，用于 OIDC 验证部署。
  - 构建与部署拆成两个 job，部署 job 绑定 `github-pages` 环境。
  - `concurrency` 避免同时部署互相冲突。
  - `upload-pages-artifact` 的路径要与构建工具的输出目录一致（Hugo 为 `public`、VitePress 为
    `docs/.vitepress/dist`、MkDocs 为 `site`）。

## 常见站点的构建步骤

| 工具        | 构建命令                 | 输出目录                   |
| --------- | -------------------- | ---------------------- |
| Hugo      | `hugo --minify`      | `public`               |
| VitePress | `npm run docs:build` | `docs/.vitepress/dist` |
| MkDocs    | `mkdocs build`       | `site`                 |
| Jekyll    | `jekyll build`       | `_site`                |

可参考
[Hugo](0567_Tools_Github_Pages_Hugo.md)、[VitePress](0568_Tools_Github_Pages_VitePress.md)、[Jekyll](0129_Tools_Github_Pages_jekyll.md)。

## 子路径与 base URL

项目站点的地址是 `https://<user>.github.io/<repo>/`，构建工具需要配置 base：

  - VitePress：`base: '/repo/'`
  - Hugo：`--baseURL "${{ steps.pages.outputs.base_url }}/"`
  - 使用自定义域名时，base 变为 `/`，见 [自定义域名与
    HTTPS](0566_Tools_Github_Pages_CustomDomain.md)。

## 常见问题

| 现象                              | 原因 / 处理                                                                                           |
| ------------------------------- | ------------------------------------------------------------------------------------------------- |
| 部署 job 报权限错误                    | 缺少 `pages: write` / `id-token: write`                                                             |
| 部署 job 报 environment protection | `github-pages` 环境限制了可部署分支，检查 Environments 设置                                                      |
| 样式、脚本 404                       | base 路径配置错误，见上                                                                                    |
| 页面不更新                           | 浏览器或 CDN 缓存；确认 Actions 运行成功                                                                       |
| 看不出哪里错                          | 见 [Debug](0266_Tools_Github_Pages_Debug.md) 与 [Actions 调试与排错](0872_Tools_Github_actions_Debug.md) |

## 定时与手动发布

增加 `schedule`（重新抓取外部数据）与 `workflow_dispatch`（手动按钮）即可，触发条件见
[触发条件与事件](0869_Tools_Github_actions_Triggers.md)；加速构建可使用
[依赖缓存](0485_Tools_Github_actions_Cache.md)。

## Reference

  - [GitHub Docs - Using custom workflows with GitHub
    Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
  - [actions/deploy-pages](https://github.com/actions/deploy-pages)
