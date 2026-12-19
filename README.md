# oak-blog

[![Deploy](https://github.com/gougou1993/oak-blog/actions/workflows/deploy.yml/badge.svg)](https://github.com/gougou1993/oak-blog/actions/workflows/deploy.yml)

基于 **Jekyll + GitHub Actions + GitHub Pages** 的项目文档站。站点源码在 `docs/`，每次推送到 `main` 会自动构建并发布。

**在线地址：** <https://gougou1993.github.io/oak-blog/>

## 快速开始

```bash
cd docs
bundle install
bundle exec jekyll serve
```

浏览器打开 <http://localhost:4000/oak-blog/>。完整步骤见 [快速开始](docs/quickstart.md)。

## 目录结构

```text
├── .github/workflows/deploy.yml  # 自动构建 + 部署
├── docs/                         # Jekyll 站点源码与文档内容
│   ├── _config.yml               # 站点配置
│   ├── Gemfile / Gemfile.lock    # Ruby 依赖
│   ├── index.md                  # 文档首页
│   ├── _posts/                   # 博客文章
│   └── assets/css/               # 自定义样式
├── .ruby-version                 # Ruby 版本
└── README.md
```

## 文档索引

| 主题 | 说明 |
|---|---|
| [快速开始](docs/quickstart.md) | 本地启动与首次发布 |
| [文章](docs/blog.md) | 博客文章列表 |
| [Jekyll 结构与配置](docs/jekyll-setup.md) | 目录、`_config.yml`、Gemfile |
| [GitHub Actions 工作流](docs/github-actions.md) | 构建与部署流程逐项解释 |
| [GitHub Pages 部署](docs/github-pages.md) | 仓库设置、地址规则、自定义域名 |
| [写作指南](docs/authoring.md) | 新增页面、文章、链接与图片 |
| [本地开发与调试](docs/local-development.md) | 常用命令与模拟线上构建 |
| [故障排查](docs/troubleshooting.md) | 404、样式丢失、CI 失败等 |

## 发布流程

1. 在仓库 **Settings → Pages → Build and deployment** 中把 Source 设为 **GitHub Actions**（只需一次）。
2. 提交并推送到 `main`。
3. 在 **Actions** 页确认 `Deploy Jekyll site to GitHub Pages` 运行成功。
4. 访问 <https://gougou1993.github.io/oak-blog/> 验证。
