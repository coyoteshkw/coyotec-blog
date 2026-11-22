---
pubDatetime: 2026-11-22T21:20:20.000+08:00
title: 记录一次CF TG图床(CloudFlare ImgBed)更新
featured: false
draft: false
tags:
- 博客
- 部署
description: 图床就像一种幸福的烦恼
category: 折腾
---

> [!TIP] 什么是CloudFlare ImgBed?
> CloudFlare ImgBed 是一个支持 Docker 与 Serverless 部署的开源图床和文件托管方案，可将 Telegram、Discord、Cloudflare R2、S3 兼容存储、Hugging Face 和 WebDAV 等后端统一接入一个管理界面。项目提供上传、读取、目录与标签管理、身份认证、内容审查、HTTP API、WebDAV 和公开浏览等能力，适用于个人图床、网站资源管理和轻量文件分发。

我的[CloudFlare ImgBed](https://cfbed.sanyue.de/)是2025年部署的，用着一直没啥问题，就是没有自动WebP转换。今天发现新版更新了这个功能，于是尝试更新

官方提供了[文档](https://cfbed.sanyue.de/deployment/update.html)，但是上面的「自动更新」功能可能是给更近的版本使用的，我尝试Run workflow会报错，提示node版本过低

那就只能试试手动更新，在我的仓库中点击"Sync fork"，提示有至少500个不一样的commit?!可能是整理过提交树吧，但这差得也太多了

本地克隆备份后尝试在"Sync fork"中选择dismiss 500 commits，以这种方式更新到最新版。但很遗憾，虽然CloudFlare Pages显示部署成功，却无法打开页面。在环境变量中添加RESET_KEY后重新部署也无法进入后台，只好把整个仓库都重装了

我用的是TG作图床，备份的数据只是一份保存了图片元数据的json文件。ImgBed的TG Bot信息包括设置的认证密码都可以明文看，复制截图很方便

删除GitHub仓库，删除CF上对应的Pages，然后重新fork原项目、通过GitHub部署到Pages，根据[文档](https://cfbed.sanyue.de/deployment/pages.html)所述构建命令设置为`npm install`，构建输出目录设置为`/frontend-dist`，部署...绑定我已经创建过的KV数据库，绑定自定义域名，重新部署...然后...

我发现我的数据都还在，虽然不太明白为什么它们都还在，但太感动了

一场大型搬迁堂堂结束，喜提WebP

为了避免这种尴尬局面再现，在GitHub Action中启用`Upstream Sync`功能，这样上游有更新时下游会自动更新

![image.webp](https://img.055933.xyz/file/1795347482166_image.webp)
