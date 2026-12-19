---
title: GitHub Pages 部署
nav_order: 5
layout: default
---

# GitHub Pages 部署

## 一句话流程

推送到 `main` → GitHub Actions 构建 Jekyll → 上传 artifact → Pages 发布 → 访问 <https://gougou1993.github.io/oak-blog/>。

## 仓库设置（只需一次）

1. 打开仓库 **Settings**。
2. 左侧进入 **Pages**。
3. 在 **Build and deployment** 区域，把 **Source** 设为 **GitHub Actions**。
4. 保存后无需其他改动；后续部署完全由工作流接管。

> 不要把 Source 设成 “Deploy from a branch / `/docs`”。那种模式由 GitHub 自己构建 Jekyll，会绕过本项目的工作流和 Gemfile。

## 地址与 baseurl 的关系

| 项目 | 值 |
|---|---|
| 用户名 | `gougou1993` |
| 仓库名 | `oak-blog` |
| 用户级域名 | `https://gougou1993.github.io` |
| 项目页地址 | `https://gougou1993.github.io/oak-blog/` |
| Jekyll `baseurl` | `/oak-blog` |

`baseurl` 必须等于项目页地址中域名之后的部分。填错会导致 CSS/JS 404 或页面跳转错误。

## 自定义域名（可选）

如果以后要绑定自己的域名：

1. 在仓库根目录添加 `CNAME` 文件，内容为域名，例如 `blog.example.com`。
2. 在域名服务商处添加一条指向 `gougou1993.github.io` 的 CNAME 记录。
3. 把 `_config.yml` 的 `url` 改为 `https://blog.example.com`，并把 `baseurl` 改为空字符串 `''`。
4. 在 Pages 设置里勾选 **Enforce HTTPS**。

## 发布后验证清单

- [ ] Actions 最近一次运行是绿色
- [ ] 首页、侧边导航、搜索框都能正常显示
- [ ] 点击任意文档页地址正确（带 `/oak-blog/` 前缀）
- [ ] 提交新的 Markdown 后，线上内容在 1–2 分钟内更新
