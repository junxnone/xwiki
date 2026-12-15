-----

| Title     | Tools Github Packages                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:23Z`                               |
| Updated @ | `2026-12-15T10:02:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/860) |

-----

# GitHub Packages

GitHub Packages 是 GitHub 提供的**包与容器镜像托管服务**，与仓库、权限、Actions 紧密集成，支持多种包管理器。

## 支持的类型

| 类型                 | 注册表地址                     |
| ------------------ | ------------------------- |
| 容器镜像（OCI / Docker） | `ghcr.io`                 |
| npm                | `npm.pkg.github.com`      |
| Maven / Gradle     | `maven.pkg.github.com`    |
| NuGet              | `nuget.pkg.github.com`    |
| RubyGems           | `rubygems.pkg.github.com` |

Python（PyPI）、Rust（Cargo）、Go 等通常发布到各自的官方注册表。容器镜像使用 **GitHub Container
Registry（ghcr.io）**，是目前最常用的部分。

## 容器镜像 ghcr.io

### 登录

``` bash
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin
```

令牌需要 `write:packages` 权限（读取用 `read:packages`），见 [Personal Access
Token](0307_Tools_Github_Token.md)。

### 推送与拉取

``` bash
docker build -t ghcr.io/owner/app:1.0.0 .
docker push ghcr.io/owner/app:1.0.0
docker pull ghcr.io/owner/app:1.0.0
```

镜像名必须是**全小写**。

### 在 Actions 中发布

``` yaml
name: publish
on:
  push:
    tags: ["v*"]
permissions:
  contents: read
  packages: write
jobs:
  image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/metadata-action@v5
        id: meta
        with:
          images: ghcr.io/${{ github.repository }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

使用内置的 `GITHUB_TOKEN`，不需要额外令牌；需在工作流中声明 `packages: write`，语法见 [workflow
语法](0483_Tools_Github_actions_Syntax.md)。

## npm 包

`.npmrc`：

    @owner:registry=https://npm.pkg.github.com
    //npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}

``` bash
npm publish         # package.json 的 name 必须是 @owner/name，并带有 repository 字段
```

## 权限与可见性

  - 包默认继承关联仓库的可见性与权限，也可单独设置公开/私有。
  - 在包的设置页可**关联仓库**，使 Actions 的 `GITHUB_TOKEN` 获得推送权限。
  - 公开包的**下载免费**；私有包有存储与流量额度，超出收费。

## 版本与清理

  - 用 [语义化版本](0814_Tools_Git_SemVer.md) 作为标签，避免只使用 `latest`。
  - 为每次构建保留不可变标签（提交 SHA），便于回滚和追溯。
  - 定期清理旧版本，可用 `actions/delete-package-versions` 或在界面中设置保留策略。

## 与 Releases 的区别

|      | Releases         | Packages                    |
| ---- | ---------------- | --------------------------- |
| 内容   | 二进制附件、变更说明，面向人下载 | 供包管理器自动安装的制品                |
| 使用方式 | 浏览器 / curl 下载    | `docker pull`、`npm install` |
| 版本关联 | Git 标签           | 包版本                         |

人工下载使用 [Releases 与
Assets](0481_Tools_Github_Releases.md)；与构建产物（临时、供工作流内部传递）相关的见
[artifacts](0486_Tools_Github_actions_Artifacts.md)。

## Reference

  - [GitHub Docs - GitHub Packages](https://docs.github.com/en/packages)
  - [GitHub Docs - Working with the Container
    registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
