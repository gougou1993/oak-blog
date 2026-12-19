---
title: GitHub Actions 工作流
nav_order: 4
layout: default
---

# GitHub Actions 工作流

部署流程定义在 `.github/workflows/deploy.yml`，分为 **build** 和 **deploy** 两个 job。

## 触发条件

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```

- 推送到 `main` 自动触发。
- `workflow_dispatch` 允许在 Actions 页面手动点按钮触发。

## 权限与并发

```yaml
permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false
```

- `pages: write` + `id-token: write` 是 `deploy-pages` 用 OIDC 令牌发布所必需的最小权限。
- `concurrency` 保证同一时间只有一个部署在跑；**不取消**正在进行的部署，避免发布到一半被打断。

## build job

| 步骤 | 作用 |
|---|---|
| `actions/checkout@v7` | 拉取仓库代码 |
| `ruby/setup-ruby@v1` | 安装 Ruby 3.4.13，`bundler-cache: true` 会按 `docs/Gemfile.lock` 缓存 gems；`working-directory: docs` 指定依赖目录 |
| `actions/configure-pages@v6` | 初始化 Pages 环境，供后续部署步骤使用 |
| `bundle exec jekyll build` | 在 `docs` 目录下构建，产物输出到 `../_site`；`JEKYLL_ENV=production` 便于按环境做条件逻辑 |
| `actions/upload-pages-artifact@v5` | 把 `_site` 打包成 Pages 可识别的 artifact |

## deploy job

```yaml
deploy:
  needs: build
  environment:
    name: github-pages
    url: ${{ steps.deployment.outputs.page_url }}
  steps:
    - uses: actions/deploy-pages@v5
```

- `needs: build` 确保构建成功后才发布。
- `environment: github-pages` 会在 Actions 页面显示部署环境和访问链接。

## 为什么不用 `jekyll-build-pages` _action_

GitHub 官方的 `actions/jekyll-build-pages` 使用固定的 `github-pages` gem 集合，只能使用白名单内的插件和主题版本。本项目直接用项目自己的 `Gemfile` 构建，版本可控、可复现，也更容易在本地复现线上结果。

## 查看部署日志

仓库页面 → **Actions** → 点击最近一次 `Deploy Jekyll site to GitHub Pages` → 展开各步骤查看日志。常见问题见 [故障排查](troubleshooting.md)。
