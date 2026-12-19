---
title: 本地开发与调试
nav_order: 7
layout: default
---

# 本地开发与调试

## 启动与停止

```bash
cd docs
bundle exec jekyll serve
```

- 默认地址：<http://localhost:4000/oak-blog/>
- 停止服务：在终端按 `Ctrl + C`。

## 常用命令

| 命令 | 作用 |
|---|---|
| `bundle install` | 安装 / 更新依赖，生成或刷新 `Gemfile.lock` |
| `bundle exec jekyll serve` | 启动本地服务，支持热重载 |
| `bundle exec jekyll serve --incremental` | 增量构建，大站点更快 |
| `bundle exec jekyll build --destination ../_site` | 只构建不启动服务，与 CI 行为一致 |
| `bundle exec jekyll build --drafts` | 把 `_drafts/` 中的草稿也构建出来 |

## 模拟线上构建

CI 使用 `JEKYLL_ENV=production`。本地可以这样复现线上结果：

```bash
cd docs
JEKYLL_ENV=production bundle exec jekyll build --destination ../_site
```

如果这条命令能成功，CI 的 build 步骤通常也不会失败。

## 草稿

未完成的文章可以放到 `docs/_drafts/`，文件名不需要日期：

```bash
bundle exec jekyll serve --drafts
```

定稿后再移动到 `_posts/` 并加上日期前缀。

## 关于 Gemfile.lock

- `Gemfile.lock` 需要提交到仓库，CI 用它保证依赖版本一致。
- 如果本地 Ruby 版本与锁文件不兼容，删除锁文件后重新 `bundle install`，但提交前请确认 CI 的 Ruby 版本（见 `.ruby-version`）。
