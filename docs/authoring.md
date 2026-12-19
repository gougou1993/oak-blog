---
title: 写作指南
nav_order: 6
layout: default
---

# 写作指南

## 新增一篇文档页

在 `docs/` 根目录新建一个 `.md` 文件，例如 `my-new-page.md`，写入 Front Matter：

```markdown
---
title: 我的新页面
nav_order: 9
layout: default
---

# 我的新页面

正文用 Markdown 书写。
```

- `title`：侧边导航显示的标题。
- `nav_order`：导航顺序，数字越小越靠前；不写则使用 `_config.yml` 中的默认值 99。
- `layout: default`：使用主题默认布局。

保存后本地刷新即可看到；推送到 `main` 后自动上线。

## 新增一篇博客文章

文章放在 `docs/_posts/`，文件名格式为 `YYYY-MM-DD-标题.md`：

```markdown
---
title: 欢迎来到 oak-blog
date: 2026-12-19
layout: post
categories: [notes]
nav_exclude: true
---

正文……
```

`nav_exclude: true` 让文章不直接出现在侧边导航里；文章会显示在[文章列表](blog.md)中，并进入 RSS 和站点地图。

> 注意：`categories` 会出现在文章 URL 中（例如 `/notes/2026/12/19/标题/`）。建议使用英文目录名，避免中文路径带来的编码问题；不需要分类时直接删掉这一行。

## 页面之间互相链接

推荐使用相对 Markdown 链接。站点启用了 `jekyll-relative-links` 插件，会自动把 `.md` 链接转换成正确的线上地址：

```markdown
[快速开始](quickstart.md)
```

不要手写 `/oak-blog/quickstart/`，否则仓库改名或本地预览时容易出错。

## 图片与附件

把图片放到 `docs/assets/images/`，在 Markdown 中引用：

```markdown
![示意图](assets/images/demo.png)
```

## 写作约定

- 一个页面只讲一个主题，标题层级不超过三级。
- 命令用代码块，并注明执行目录。
- 涉及线上地址时写成完整 URL 或 `<https://...>`，便于点击。
- 新增页面后，记得检查侧边导航顺序是否连续。
