-----

| Title     | Tools Github Pages Hugo                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:33:25Z`                               |
| Updated @ | `2026-12-01T01:33:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/567) |

-----

# Hugo

**Hugo** 是用 **Go
编写的静态站点生成器**，最大特点是**快**：数千个页面在不到一秒内构建完成，**单个二进制，零依赖**（无需
Ruby/Node/Python 环境）。适合博客、文档站、公司官网、作品集。内容用 Markdown 编写，用 **Go 模板**组织主题。与
[jekyll](0129_Tools_Github_Pages_jekyll.md)（Ruby）、[docsify](0130_Tools_Github_Pages_docsify.md)（免构建）、[MkDocs](0565_Doc_Tools_MkDocs.md)、[VitePress](0568_Tools_Github_Pages_VitePress.md)
同属静态站点方案，见 [GitHub Pages](0126_Tools_Github_Pages.md) 的部署。

## 安装与快速开始

``` bash
sudo snap install hugo --channel=extended        # 或 apt、brew install hugo、winget install Hugo.Hugo.Extended
hugo version                                     # 需要 "extended" 版本才能编译 SCSS（多数主题需要）

hugo new site mysite && cd mysite
git init
git submodule add https://github.com/adityatelange/hugo-PaperMod themes/PaperMod        # 主题，见 submodule
echo 'theme = "PaperMod"' >> hugo.toml
hugo new content posts/hello.md                  # 新建文章（基于 archetype 模板）
hugo server -D                                   # 本地预览（含草稿），http://localhost:1313，热重载
hugo                                             # 构建到 public/
hugo --minify --gc                               # 压缩并清理缓存（发布用）
```

主题管理可用 **Git submodule**（见 [submodule](0114_Tools_Git_submodule.md)）或
**Hugo Modules**（Go modules，`hugo mod init`）。

## 目录结构

``` text
mysite/
├── hugo.toml              # 站点配置（也可 yaml / json），见 TOML
├── content/               # 内容（Markdown）
│   ├── _index.md          # 首页/分区页
│   └── posts/hello.md
├── layouts/               # 覆盖主题的模板
├── static/                # 原样复制到站点根（图片、CNAME、robots.txt）
├── assets/                # 经 Hugo Pipes 处理（SCSS、JS 打包、指纹）
├── data/                  # 数据文件（json/yaml/toml），模板中使用
├── archetypes/            # 新建内容的模板
├── themes/                # 主题
└── public/                # 构建输出（不提交，见 .gitignore）
```

## 配置与内容

``` toml
# hugo.toml
baseURL = "https://docs.example.com/"
languageCode = "zh-cn"
defaultContentLanguage = "zh-cn"
title = "我的站点"
theme = "PaperMod"
paginate = 10

[params]
  author = "Alice"
  ShowReadingTime = true

[markup.highlight]
  style = "github"
  lineNos = false
[markup.goldmark.renderer]
  unsafe = true                        # 允许 Markdown 中的原始 HTML

[menu]
  [[menu.main]]
    name = "文章"
    url = "/posts/"
    weight = 10
```

配置语法见 [TOML](0558_Doc_TOML.md)。文章头部是 **front matter**（YAML/TOML/JSON）：

``` markdown
---
title: "我的第一篇文章"
date: 2025-03-01T10:00:00+08:00
draft: false
tags: ["hugo", "docs"]
categories: ["教程"]
summary: "简介"
---

正文使用 Markdown，见 [GFM 扩展语法](0556_Doc_Markdown_GFM.md)。
```

## 模板与 Shortcode

``` text
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ range .Pages }}
    <article><a href="{{ .RelPermalink }}">{{ .Title }}</a> <time>{{ .Date.Format "2006-01-02" }}</time></article>
  {{ end }}
{{ end }}
```

| 概念             | 说明                                                                                                                 |
| -------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Go 模板**      | `{{ .Title }}`、`{{ range }}`、`{{ if }}`、`{{ partial "x.html" . }}`                                                 |
| **布局查找顺序**     | 按内容类型/分区/页面类型寻找 `layouts/` 下的模板，站点覆盖优先于主题                                                                          |
| **Shortcode**  | 在 Markdown 中调用的模板片段：`{{< youtube id >}}`、`{{< figure src="a.png" >}}`、自定义 `layouts/shortcodes/`                    |
| **Taxonomy**   | tags/categories，自动生成列表页                                                                                            |
| **多语言**        | `content/zh/`、`content/en/`，`[languages]` 配置                                                                       |
| **Hugo Pipes** | 处理 SCSS/JS/图片（缩放、转换 WebP）、指纹缓存                                                                                     |
| **渲染钩子**       | `layouts/_default/_markup/render-image.html` 自定义链接/图片/标题渲染                                                         |
| 图表/公式          | Mermaid、KaTeX 通过 shortcode/render hook 集成，见 [Mermaid](0242_Doc_Mermaid.md)、[数学公式 LaTeX](0555_Doc_Markdown_Math.md) |

## 部署到 GitHub Pages

``` yaml
# .github/workflows/hugo.yml
name: Deploy Hugo
on: { push: { branches: [main] } }
permissions: { contents: read, pages: write, id-token: write }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { submodules: recursive, fetch-depth: 0 }     # 拉取主题子模块与 Git 信息
      - uses: peaceiris/actions-hugo@v3
        with: { hugo-version: "0.139.0", extended: true }
      - run: hugo --minify --baseURL "${{ steps.pages.outputs.base_url }}/"
      - uses: actions/upload-pages-artifact@v3
        with: { path: ./public }
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: { name: github-pages }
    steps: [ { uses: actions/deploy-pages@v4 } ]
```

| 注意         | 说明                                                                                                                                                   |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `baseURL`  | 必须与最终地址一致，否则资源路径错误；项目站点含仓库子路径，见 [自定义域名](0566_Tools_Github_Pages_CustomDomain.md)                                                                     |
| **CNAME**  | 放 `static/CNAME`                                                                                                                                     |
| 主题子模块      | `submodules: recursive`，见 [submodule](0114_Tools_Git_submodule.md)                                                                                   |
| 锁定 Hugo 版本 | 不同版本模板行为可能变化，CI 与本地一致                                                                                                                                |
| 部署目的地      | Pages / Netlify / Cloudflare Pages / Vercel / 自建，见 [GitHub Actions](0122_Tools_Github_actions.md)、[workflow 语法](0483_Tools_Github_actions_Syntax.md) |
| 缓存         | `resources/_gen` 缓存加速，见 [缓存依赖](0485_Tools_Github_actions_Cache.md)                                                                                   |

## 与其他静态站点生成器对比

| 工具                                                | 语言          | 构建速度   | 特点                    |
| ------------------------------------------------- | ----------- | ------ | --------------------- |
| **Hugo**                                          | Go          | **极快** | 单二进制、模板强大、主题多；模板语法略陡  |
| [jekyll](0129_Tools_Github_Pages_jekyll.md)       | Ruby        | 中      | GitHub Pages 原生支持，生态老 |
| [MkDocs](0565_Doc_Tools_MkDocs.md)                | Python      | 快      | 文档站首选，Material 主题     |
| [VitePress](0568_Tools_Github_Pages_VitePress.md) | Node        | 快      | 技术文档，Vue 组件           |
| Docusaurus                                        | Node/React  | 中      | React 生态文档/博客         |
| Astro / Next.js                                   | Node        | 中      | 现代内容站点/应用             |
| Zola / Eleventy                                   | Rust / Node | 快      | 轻量替代                  |
| [docsify](0130_Tools_Github_Pages_docsify.md)     | JS          | 无构建    | 运行时渲染，最简单，SEO 弱       |

## 常见问题

1.  **`Error: ... requires the extended version`**：安装 extended 版本（SCSS
    支持）。
2.  **页面不显示**：`draft: true`、日期是未来（`buildFuture`）、过期；`hugo server -D -F`。
3.  **主题没生效/空白**：子模块未拉取（`git submodule update --init
    --recursive`），`theme` 名与目录一致。
4.  **样式/图片 404**：`baseURL` 与部署路径不一致。
5.  **中文 URL/摘要**：`hasCJKLanguage = true` 改善字数与摘要。
6.  **文件改了不刷新**：`hugo server --disableFastRender`；缓存目录 `resources/`。
7.  **数据文件放哪**：`data/`，模板里 `site.Data.xxx`。

## 相关文章

  - [GitHub Pages](0126_Tools_Github_Pages.md)
  - [自定义域名](0566_Tools_Github_Pages_CustomDomain.md)
  - [MkDocs](0565_Doc_Tools_MkDocs.md)
  - [TOML](0558_Doc_TOML.md)
