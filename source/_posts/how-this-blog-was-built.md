---
title: 本站是怎么搭起来的
date: 2026-12-09 21:40:00
tags: [Hexo, Fluid, 教程]
categories: [技术]
---

这篇记录本站的搭建方式，方便以后迁移或重装时照着做。

## 技术栈

| 项目 | 选择 |
| --- | --- |
| 静态站点 | Hexo 8 |
| 主题 | Fluid 1.9.9 |
| 托管 | GitHub Pages |
| 构建 | GitHub Actions |
| 写作 | HexoHub + Markdown |

## 本地命令

```bash
# 清理缓存
hexo clean

# 生成静态文件到 public/
hexo generate

# 本地预览 http://localhost:4000
hexo server
```

## 发布流程

1. 本地写作、`hexo server` 预览
2. 提交源码到 `main` 分支
3. GitHub Actions 自动执行 `npm ci` + `hexo generate`
4. 生成的静态文件发布到 GitHub Pages

> 因为构建在云端完成，仓库里不需要提交 `public/` 和 `node_modules/`。

## 之后要补的

- [ ] GA4 阅读量统计
- [ ] Giscus 评论
- [ ] 把已有笔记整理成系列文章