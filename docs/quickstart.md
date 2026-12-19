---
title: 快速开始
nav_order: 2
layout: default
---

# 快速开始

## 前置条件

- Ruby 3.4（推荐用 rbenv / asdf 管理，版本见仓库根目录 `.ruby-version`）
- Bundler 2.x 或 4.x
- Git

可以用下面的命令确认环境：

```bash
ruby -v
bundle -v
jekyll -v
```

## 本地运行

```bash
# 1. 进入 Jekyll 站点目录
cd docs

# 2. 安装依赖（首次约 1–2 分钟）
bundle install

# 3. 启动本地服务
bundle exec jekyll serve
```

浏览器打开 <http://localhost:4000/oak-blog/>。

> 如果你把 `baseurl` 改成了空字符串，本地地址会变成 <http://localhost:4000/>。详见 [Jekyll 结构与配置](jekyll-setup.md)。

## 发布到线上

1. 在 GitHub 仓库 **Settings → Pages → Build and deployment** 中把 Source 设为 **GitHub Actions**（只需设置一次）。
2. 提交并推送到 `main`：

   ```bash
   git add .
   git commit -m "docs: 更新文档"
   git push origin main
   ```

3. 打开仓库 **Actions** 页，等待 `Deploy Jekyll site to GitHub Pages` 变绿。
4. 访问 <https://gougou1993.github.io/oak-blog/>。

也可以直接在 Actions 页面点 **Run workflow** 手动触发一次部署。
