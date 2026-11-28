# Bryce Qian 的个人网站

一个仓库管理整个站点。根路径 `/` 通过 HTML 跳转到 `/blog/`，博客列表由 Jekyll 自动生成，文章地址为 `/blog/<slug>/`。

| 文件 | 用途 |
| --- | --- |
| `index.html` | 根路径入口。以后可以替换成个人主页，并链接到博客。 |
| `blog/index.html` | 博客列表 |
| `_posts/` | Markdown 博客文章 |
| `_layouts/`、`assets/site.css` | 页面模板和样式 |

## 在 WSL 里预览

建议放在 `~/sites/bryceqian.github.io`。在 Ubuntu WSL 里，如需安装 Ruby 和 Bundler，运行：

```sh
sudo apt update
sudo apt install ruby-full ruby-dev build-essential bundler libssl-dev pkg-config
```

在站点目录内运行：

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

在浏览器访问 <http://localhost:4000/>。

## 写文章

在 `_posts/` 新建 `YYYY-MM-DD-english-slug.md`，并在文件顶部填写 YAML：

```yaml
---
title: 文章标题
description: 文章简介
date: 2026-11-28 00:00:00 +0800
---
```

英文 slug 决定文章地址，建议发布后保留。

### 插入图片

文章图片放在 `assets/images/<文章名>/` 下，不要放在 `_posts/` 中。在 Markdown 中引用时使用站点资源路径，例如：

```markdown
![图片说明]({{ '/assets/images/uiuc-gemini/image.png' | relative_url }})
```

`relative_url` 会自动处理站点的 `baseurl` 设置。

## 发布到 GitHub Pages

目标仓库为 `BryceQian/bryceqian.github.io`。如需新建，在 GitHub 创建同名空仓库。使用 GitHub Free 时请选择 Public。

在站点目录内运行：

```sh
git init -b main
git add .
git commit -m "Initialize personal website"
git remote add origin https://github.com/BryceQian/bryceqian.github.io.git
git push -u origin main
```

打开仓库的 **Settings → Pages**，将 **Source** 设为 **Deploy from a branch**，选择 **main / (root)** 后保存。目标地址是 <https://bryceqian.github.io/>。
