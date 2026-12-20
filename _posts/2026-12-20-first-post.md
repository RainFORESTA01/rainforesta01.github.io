---
title: "我的第一篇博客：从零搭建 Chirpy"
date: 2026-12-20 15:00:00 +0800
categories: [建站记录, Jekyll] # 最多两级：主分类 -> 子分类
tags: [github-pages, chirpy, 博客] # 标签建议小写，用英文或拼音更利 URL
author: rainforesta01          # 可选，默认使用 _config.yml 里的作者
# description: "记录使用 GitHub Pages + Chirpy 搭建个人博客的过程。" # 可选，用于首页摘要和 SEO
# pin: true                      # 可选，设为 true 会把文章置顶
# toc: true                      # 可选，默认开启右侧目录
# comments: true                 # 可选，配置好评论区后开启

---

欢迎来到我的博客！这是我用 **GitHub Pages + Jekyll (Chirpy)** 搭建的第一篇文章。

## 一、常用文本排版

Chirpy 支持标准的 Markdown 语法，还自带了提示框（Prompt）样式：

> 普通引用文本。

> 这是一条 **提示（tip）** 样式的提示框。
{: .prompt-tip }

> 这是一条 **注意（warning）** 样式的提示框。
{: .prompt-warning }

## 二、代码块写法

在三个反引号后面加上语言名称（如 `bash`、`yaml`、`python`、`js`），会自动语法高亮并带复制按钮：

```bash
# 示例：检查本地环境
git status
