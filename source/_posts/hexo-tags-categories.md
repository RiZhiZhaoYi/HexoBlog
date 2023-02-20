---
title: hexo中tags与categories的使用方法
tags: [hexo]
categories:
  - hexo
mathjax: true
comment: true
date: 2023-01-04 18:06:02
---

## tags

单个标签

```yaml
tags: hexo
```



一篇文章可以有多个标签

```yaml
tags: [hexo, html]
# 或者
tags: 
	- hexo
	- html
```

## categories

将文章归类到 hexo 分类下
```yaml
categories: hexo
```

将文章归类到 hexo/deploy 分类下

```yaml
categories:
	- hexo
	- deploy
# 或者
categories: [hexo, deploy]
```

将文章归类到 hexo、deploy、前端/html 这三个分类下

```yaml
categories: 
	- [hexo]
	- [deploy]
	- [前端,html]
```

