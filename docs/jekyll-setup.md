---
title: Jekyll 结构与配置
nav_order: 3
layout: default
---

# Jekyll 结构与配置

## 目录结构

站点源码全部位于仓库的 `docs/` 目录：

```text
docs/
├── _config.yml              # 站点全局配置
├── Gemfile / Gemfile.lock   # Ruby 依赖与锁定版本
├── index.md                 # 文档首页
├── quickstart.md            # 普通文档页
├── _posts/                  # 博客文章（文件名带日期）
├── assets/css/just-the-docs-default.scss  # 自定义样式（覆盖主题同名文件）
└── _site/                   # 构建产物（已忽略，不入库）
```

构建时，工作流执行 `bundle exec jekyll build --destination ../_site`，把产物输出到仓库根目录的 `_site/`，再交给 GitHub Pages 发布。

## `_config.yml` 逐项说明

| 字段 | 作用 |
|---|---|
| `title` / `description` | 站点标题与描述，会被 SEO 插件使用 |
| `theme: just-the-docs` | 使用文档主题，提供搜索框、侧边导航、目录 |
| `url` | 站点协议与域名，不含子路径 |
| `baseurl` | 子路径。项目页地址是 `域名/仓库名/`，所以这里是 `/oak-blog` |
| `markdown: kramdown` | Markdown 解析器 |
| `highlighter: rouge` | 代码高亮 |
| `permalink: pretty` | 页面输出为 `/页面名/`，而不是 `/页面名.html` |
| `plugins` | `jekyll-feed`（RSS）、`jekyll-seo-tag`（SEO 标签）、`jekyll-sitemap`（站点地图） |
| `search_enabled` | 打开 just-the-docs 的站内搜索 |
| `heading_anchors` | 给标题生成锚点，便于分享链接 |
| `color_scheme: light` | 浅色配色，对应 `assets/css/style.scss` 中的导入 |
| `defaults` | 给所有页面设置默认 `layout` 和靠后的 `nav_order` |
| `exclude` | 构建时不复制这些开发文件 |

## 关于 baseurl 的两个坑

1. **本地访问地址带子路径**：因为 `baseurl: /oak-blog`，本地服务地址是 `http://localhost:4000/oak-blog/`，不是根路径。
2. **仓库改名要同步改**：如果仓库名不再是 `oak-blog`，必须同时修改 `baseurl`，否则线上页面会 404 或样式丢失。

## 依赖说明（Gemfile）

- `jekyll ~> 4.4`：静态站点生成器本体。
- `just-the-docs ~> 0.9`：文档主题。
- `jekyll-feed` / `jekyll-seo-tag` / `jekyll-sitemap`：增强插件。
- `jekyll-relative-links`：把正文中的相对 `.md` 链接转换成实际页面地址，否则会出现 `href="xxx.md"` 导致 404。
- `webrick`：Ruby 3.x 起不再是默认 gem，本地 `jekyll serve` 需要显式声明。
- `bigdecimal`：Ruby 3.4 起不再是默认 gem，Liquid 依赖它，不声明会导致构建失败。

修改 Gemfile 后必须重新生成锁文件：

```bash
cd docs
bundle install
```
