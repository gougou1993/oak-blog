---
title: 故障排查
nav_order: 8
layout: default
---

# 故障排查

## 线上页面 404

| 可能原因 | 处理 |
|---|---|
| Pages Source 不是 GitHub Actions | Settings → Pages → Source 改为 GitHub Actions |
| Actions 最近一次运行失败 | 打开 Actions 页查看失败步骤日志 |
| 仓库改名但 `baseurl` 没改 | 把 `_config.yml` 的 `baseurl` 改为 `/新仓库名` |
| 分支不是 `main` | 工作流只监听 `main`，确认推送到了正确的分支 |

## 页面能打开但样式 / 搜索丢失

- 浏览器开发者工具看 CSS/JS 请求是不是 404。
- 检查 `baseurl` 是否正确；本地应为 `/oak-blog`。
- 确认主题样式文件 `docs/assets/css/just-the-docs-default.scss` 存在且内容完整（它覆盖了主题同名文件）。
- 清掉缓存后重建：`rm -rf docs/.jekyll-cache docs/_site && cd docs && bundle exec jekyll build`。

## CI 构建失败

| 现象 | 处理 |
|---|---|
| `Could not find gem ...` | 本地执行 `bundle install` 并提交更新后的 `Gemfile.lock` |
| `Bundle completed` 之前报 Ruby 版本错 | 核对 `.ruby-version` 与工作流里的 `ruby-version: '3.4.13'` |
| `Permission denied` / `resource not accessible` | 确认工作流包含 `pages: write`、`id-token: write` 权限，且 Pages 已启用 |
| 部署 job 卡住或超时 | 在 Actions 页点 `Run workflow` 重试；仍失败则检查 Pages 设置 |

## 本地 `jekyll serve` 报错

- `cannot load such file -- webrick`：Gemfile 里加 `gem 'webrick'` 并 `bundle install`。
- `Address already in use - bind(2) for 127.0.0.1 port 4000`：端口被占用，换端口：`bundle exec jekyll serve --port 4001`。
- 页面不更新：停止服务，删除 `docs/.jekyll-cache` 后重启。

## 修改没生效

GitHub Pages 有缓存，推送后通常需要 1–2 分钟。超过 5 分钟仍没变化，去 Actions 页确认最新一次运行是否绿色，并检查提交是否包含你改的文件。
