-----

| Title     | Tools Github Pages VitePress                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:33:31Z`                               |
| Updated @ | `2026-12-01T01:33:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/568) |

-----

# VitePress

**VitePress** 是基于 **Vite 与 Vue**
的**静态站点生成器**，专为**技术文档**设计（Vue、Vite、Pinia、Vitest
等官方文档均使用它）。特点：**极快的开发热更新**、构建产物是预渲染 HTML + 轻量 SPA、默认主题简洁美观、可用 **Vue
组件**扩展 Markdown。与
[MkDocs](0565_Doc_Tools_MkDocs.md)（Python）、[Hugo](0567_Tools_Github_Pages_Hugo.md)（Go）、[docsify](0130_Tools_Github_Pages_docsify.md)（免构建）同属文档站方案。

## 快速开始

``` bash
npm add -D vitepress                         # 或 pnpm add -D vitepress，见 npm / pnpm
npx vitepress init                           # 交互式初始化：目录、标题、主题
```

``` json
// package.json
{ "scripts": { "docs:dev": "vitepress dev docs", "docs:build": "vitepress build docs", "docs:preview": "vitepress preview docs" } }
```

``` bash
npm run docs:dev                             # 开发服务器 http://localhost:5173，热更新
npm run docs:build                           # 构建到 docs/.vitepress/dist
npm run docs:preview                         # 预览构建产物
```

``` text
docs/
├── .vitepress/
│   ├── config.mts            # 站点配置（TS）
│   ├── theme/index.ts        # 自定义主题扩展（可选）
│   └── dist/                 # 构建输出
├── public/                   # 静态资源（原样复制，含 CNAME、favicon）
├── index.md                  # 首页（layout: home）
├── guide/
│   ├── getting-started.md
│   └── config.md
└── api/index.md
```

## 配置：config.mts

``` ts
import { defineConfig } from 'vitepress'

export default defineConfig({
  title: 'MyLib',
  description: '文档站点',
  lang: 'zh-CN',
  base: '/mylib/',                      // 部署在子路径时必填（项目站点）；自定义域名则为 '/'
  cleanUrls: true,
  lastUpdated: true,                    // 使用 Git 提交时间（构建需完整历史 fetch-depth: 0）
  markdown: { math: true, lineNumbers: true },   // 数学公式与代码行号
  themeConfig: {
    logo: '/logo.svg',
    nav: [
      { text: '指南', link: '/guide/getting-started' },
      { text: 'API', link: '/api/' },
      { text: 'v1.2', items: [{ text: '更新日志', link: '/changelog' }] },
    ],
    sidebar: {
      '/guide/': [
        { text: '入门', items: [
            { text: '快速开始', link: '/guide/getting-started' },
            { text: '配置', link: '/guide/config' },
        ] },
      ],
    },
    socialLinks: [{ icon: 'github', link: 'https://github.com/example/mylib' }],
    search: { provider: 'local' },                 // 内置本地全文搜索（离线），或 Algolia
    editLink: { pattern: 'https://github.com/example/mylib/edit/main/docs/:path', text: '编辑此页' },
    outline: { label: '本页目录', level: [2, 3] },
  },
})
```

| 配置                            | 说明                                                                                                                              |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `base`                        | **站点基础路径**；用 GitHub 项目站点（`user.github.io/repo/`）必须设为 `'/repo/'`，自定义域名则 `'/'`，见 [自定义域名](0566_Tools_Github_Pages_CustomDomain.md) |
| `themeConfig.nav` / `sidebar` | 顶部导航与侧边栏（可按路径分组）                                                                                                                |
| `search.provider`             | `local`（MiniSearch，免费离线）、`algolia`                                                                                              |
| `lastUpdated`                 | 显示最后更新时间（需 Git 历史）                                                                                                              |
| `markdown`                    | 行号、数学、代码主题、`config(md)` 添加 markdown-it 插件                                                                                       |
| `head`                        | 注入 `<head>` 标签（统计、字体）                                                                                                           |
| `vite`                        | 透传 Vite 配置（别名、插件）                                                                                                               |
| `srcExclude` / `rewrites`     | 排除文件 / 路由重写                                                                                                                     |

## Markdown 增强

```` markdown
---
title: 快速开始
outline: deep
---

# 快速开始

::: tip 提示
自定义容器：tip / info / warning / danger / details。
:::

::: code-group
```bash [npm]
npm install mylib
```
```bash [pnpm]
pnpm add mylib
```
:::

```ts{2,4-5}
// 高亮指定行
const a = 1   // [!code highlight]
const b = 2   // [!code ++]
const c = 3   // [!code --]
```

<<< @/snippets/demo.ts{2}          <!-- 导入外部文件作为代码块 -->

行内公式 $E=mc^2$；Emoji :tada:；[[toc]]

<script setup>
import MyChart from './components/MyChart.vue'
</script>
<MyChart :data="[1,2,3]" />          <!-- 直接使用 Vue 组件 -->
````

| 功能            | 语法                                                   | 说明                                                |
| ------------- | ---------------------------------------------------- | ------------------------------------------------- |
| 自定义容器         | `::: tip` … `:::`                                    | 提示/警告/折叠                                          |
| **代码分组**      | `::: code-group` + ` ```bash [标签] `                  | 多种安装方式切换，对比 [代码块与语法高亮](0554_Doc_Markdown_Code.md) |
| 行高亮/diff/聚焦   | `{2,4-5}`、`// [!code ++]`、`// [!code focus]`         | Shiki 转换器                                         |
| 导入代码片段        | `<<< @/path/file.ts#region`                          | 保持示例与源码同步                                         |
| 包含其他 Markdown | `<!--@include: ./part.md-->`                         | 复用内容                                              |
| 数学            | `markdown: { math: true }`（需 `markdown-it-mathjax3`） | 见 [数学公式 LaTeX](0555_Doc_Markdown_Math.md)         |
| Mermaid       | `vitepress-plugin-mermaid`                           | 见 [Mermaid](0242_Doc_Mermaid.md)                  |
| Vue 组件        | 页面内 `<script setup>`、组件目录                            | 交互式示例                                             |
| Front matter  | `layout: home/doc/page`、`hero`、`features`            | 页面类型与首页                                           |

## 部署（GitHub Pages）

``` yaml
# .github/workflows/deploy.yml
name: Deploy VitePress
on: { push: { branches: [main] } }
permissions: { contents: read, pages: write, id-token: write }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }                 # lastUpdated 需要
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }   # 见 缓存依赖
      - run: npm ci && npm run docs:build
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with: { path: docs/.vitepress/dist }
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: { name: github-pages }
    steps: [ { uses: actions/deploy-pages@v4 } ]
```

| 平台                              | 注意                                                                                           |
| ------------------------------- | -------------------------------------------------------------------------------------------- |
| **GitHub Pages**                | `base: '/仓库名/'`；Pages 设置选择 *GitHub Actions* 为来源，见 [GitHub Pages](0126_Tools_Github_Pages.md) |
| **自定义域名**                       | `docs/public/CNAME`，`base: '/'`，见 [自定义域名](0566_Tools_Github_Pages_CustomDomain.md)           |
| Netlify/Vercel/Cloudflare Pages | 构建命令 `npm run docs:build`，输出 `docs/.vitepress/dist`                                          |
| 子路径部署后链接 404                    | 检查 `base` 与内部链接是否使用相对路径/不带 `base` 的绝对路径                                                      |

工作流细节见 [workflow 语法](0483_Tools_Github_actions_Syntax.md)、[GitHub
Actions](0122_Tools_Github_actions.md)、[缓存依赖](0485_Tools_Github_actions_Cache.md)。

## 对比其他文档方案

| 方案                                            | 特点                      | 适合                |
| --------------------------------------------- | ----------------------- | ----------------- |
| **VitePress**                                 | Vue 组件、极快、SPA 体验、默认主题美观 | 前端/JS 项目文档，需要交互组件 |
| **Docusaurus**                                | React、版本化文档与博客、插件多      | React 生态大型文档      |
| [MkDocs Material](0565_Doc_Tools_MkDocs.md)   | Python、零 JS 配置、功能丰富     | Python/通用文档       |
| [Hugo](0567_Tools_Github_Pages_Hugo.md)       | 超快、模板强、多语言              | 博客、官网             |
| [Sphinx](0564_Doc_Tools_Sphinx.md)            | API 文档、PDF              | Python/C++ API    |
| [docsify](0130_Tools_Github_Pages_docsify.md) | 无构建                     | 轻量笔记（如本 wiki）     |
| Astro Starlight                               | Astro 生态文档              | 新兴                |

## 常见问题

1.  **构建后页面空白/资源 404**：`base` 与部署路径不匹配。
2.  **Node 版本过低**：VitePress 需要较新 Node（≥18），用 nvm 切换，见
    [npm](0521_Programing_Package_npm.md)。
3.  **本地搜索中文**：local search 默认分词对中文一般，可配置
    `miniSearch.options.tokenize`，或使用 Algolia。
4.  **Markdown 里的 `{{ }}` 被 Vue 当作插值**：用 `v-pre` 容器包裹：`::: v-pre`。
5.  **`lastUpdated` 都是同一时间**：CI 浅克隆，使用 `fetch-depth: 0`。
6.  **从 docsify/MkDocs 迁移**：Markdown 基本通用，调整侧边栏配置与容器语法，检查用
    [markdownlint](0557_Doc_Markdown_markdownlint.md)。

## 相关文章

  - [MkDocs](0565_Doc_Tools_MkDocs.md)
  - [Hugo](0567_Tools_Github_Pages_Hugo.md)
  - [自定义域名](0566_Tools_Github_Pages_CustomDomain.md)
  - [GitHub Pages](0126_Tools_Github_Pages.md)
