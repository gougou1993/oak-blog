---
title: 文章
nav_order: 9
layout: default
---

# 文章

这里列出所有博客文章。文章存放在 `docs/_posts/`，文件名格式为 `YYYY-MM-DD-标题.md`。

{% for post in site.posts %}
## [{{ post.title }}]({{ post.url | relative_url }})

- 发布日期：{{ post.date | date: '%Y-%m-%d' }}

{{ post.excerpt | strip_html | strip_newlines | truncate: 160 }}

[阅读全文]({{ post.url | relative_url }})

---
{% endfor %}

{% if site.posts.size == 0 %}
目前还没有文章。可以参考[写作指南]({{ '/authoring/' | relative_url }})新建第一篇。
{% endif %}
