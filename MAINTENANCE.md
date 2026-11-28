# 个人网站维护指南

适用于本仓库的 Jekyll 博客，工作目录为 `~/sites/bryceqian.github.io`。

## 站点与目录

- 网站：<https://bryceqian.github.io/>
- 博客列表：<https://bryceqian.github.io/blog/>
- 源码：<https://github.com/BryceQian/bryceqian.github.io>
- 发布记录：<https://github.com/BryceQian/bryceqian.github.io/actions>
- 发布设置：<https://github.com/BryceQian/bryceqian.github.io/settings/pages>

| 路径 | 用途 |
| --- | --- |
| `index.html` | 网站根入口，目前跳转到 `/blog/` |
| `blog/index.html` | 自动列出已发布的文章，无需手动添加文章链接 |
| `_posts/` | 文章 Markdown 文件 |
| `assets/images/` | 文章图片，建议每篇文章单独一个子目录 |
| `_layouts/default.html` | 全站框架、导航及页面头部信息 |
| `_layouts/post.html` | 文章模板 |
| `assets/site.css` | 布局、字体、明暗主题与图片样式 |
| `_config.yml` | 网站名称、网址、时区和文章链接规则 |
| `Gemfile` | 本地 Jekyll 依赖 |
| `_site/` | 自动生成的网页，不直接编辑或提交 |

## 日常更新流程

开始编辑前，确认终端位于站点目录。如果需要同步另一台电脑或 GitHub 网页上的修改，先保存本地修改，再拉取：

```bash
cd ~/sites/bryceqian.github.io
git status
git pull --ff-only
```

修改文章或样式后，启动预览：

```bash
bundle exec jekyll serve
```

打开 <http://localhost:4000/>。保持终端运行，保存文章后刷新浏览器即可查看更新。按 `Ctrl+C` 停止服务。修改 `_config.yml` 后需要重启预览。

确认内容无误后，在另一个终端构建并发布：

```bash
cd ~/sites/bryceqian.github.io
bundle exec jekyll build
git status
git diff
git add _posts assets
git commit -m "Update blog post"
git push origin main
```

上面的 `git add` 适用于文章和图片；若修改了模板、配置或文档，也要把对应文件加入提交。新文件内容可直接在编辑器中检查。

推送后，进入仓库的 **Actions** 查看 `pages build and deployment`。发布成功后再打开网站；若仍显示旧内容，可用 `Ctrl+F5` 强制刷新。

## 新建文章

在 `_posts/` 新建 `YYYY-MM-DD-english-slug.md`，例如 `2026-11-29-study-notes.md`：

```markdown
---
title: 我的学习笔记
description: 用一句话介绍文章内容。
date: 2026-11-29 10:00:00 +0800
tags: [学习笔记]
---

这里是开头。

## 第一个小节

这里是正文。
```

日期改成实际发布日期。站点时区为 `Asia/Shanghai`，`+0800` 对应北京时间。文件名末尾的英文 slug 决定网址：上述文章地址为 `/blog/study-notes/`。文章发布后尽量保持 slug 不变，避免已有链接失效。标题可以单独修改。

正文从二级标题 `##` 开始，页面模板会自动显示文章标题和日期。

### 草稿与未来文章

暂不想在网站显示的文章，可以在顶部 YAML 中加入：

```yaml
published: false
```

本地查看这些文章时使用 `bundle exec jekyll serve --unpublished`。日期晚于当前时间的文章默认也不会显示，可用 `bundle exec jekyll serve --future` 预览。日期到达后仍需触发一次新的构建，网站不会定时自行更新。

草稿若推送到公开仓库，源码仍可被访问；`published: false` 只控制网页展示。

## 插入链接

文章中的外部网址使用 Markdown 链接，并附上以下属性，使其在新标签页打开：

```markdown
[链接名称](https://example.com/){:target="_blank" rel="noopener noreferrer"}
```

## 插入图片

将图片放到 `assets/images/<文章英文名>/`，例如：

```text
assets/images/study-notes/example.png
```

在文章中引用：

```markdown
![图片说明]({{ '/assets/images/study-notes/example.png' | relative_url }})
```

不要把图片放在 `_posts/`，也不要使用电脑上的绝对文件路径。文件名大小写须与引用完全一致。建议使用简短英文名，并在上传截图前处理不希望公开的个人信息。

图片会自动按正文宽度缩小、保持比例。替换图片后若浏览器仍显示旧图，可强制刷新；也可以换一个新文件名并更新文章引用。

## 调整外观

编辑 `assets/site.css`：

- `.masthead-inner, .content`：全站内容区，目前上限为 `64rem`，默认字体下约为 1024px。
- `.prose`：文章正文，目前上限为 `60rem`，默认字体下约为 960px。
- `.prose img`：图片尺寸。
- `:root`：浅色主题颜色；`prefers-color-scheme: dark` 中的变量控制深色主题。

调整后分别检查桌面和手机宽度下的标题、图片、导航与代码块，避免横向溢出。

## 删除文章与撤销修改

删除 `_posts/` 下对应的 Markdown 文件后，博客列表会在下次构建时自动更新。删除不再被其他文章引用的图片是可选的。

提交删除时使用 `git add -u`，再提交并推送：

```bash
git add -u
git diff --cached --stat
git commit -m "Remove outdated post"
git push origin main
```

若已发布的某次修改需要整体撤销，先保证工作区干净，再查看提交记录：

```bash
git status
git log --oneline -5
```

找到需要撤销的提交后，执行 `git revert 提交哈希`，按提示完成新的撤销提交，再执行 `git push origin main`。该方式保留历史，不需要强制推送。如果只想修正某个段落，直接编辑并提交即可。

## 新电脑安装环境

在 Ubuntu / WSL 中安装系统依赖：

```bash
sudo apt update
sudo apt install -y git ruby-full ruby-dev build-essential bundler libssl-dev pkg-config
mkdir -p ~/sites
cd ~/sites
git clone https://github.com/BryceQian/bryceqian.github.io.git
cd bryceqian.github.io
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

如果已经存在本地仓库，直接进入原目录，不要重复克隆。推送需要 GitHub 认证；若安装了 GitHub CLI，可以运行 `gh auth login`，再运行 `gh auth setup-git`。

依赖装好后，日常预览只需运行 `bundle exec jekyll serve`。修改 `Gemfile` 后再运行 `bundle install`。无需将 `vendor/bundle/` 或 `_site/` 上传到仓库。

## 常见问题

| 现象 | 检查与处理 |
| --- | --- |
| `openssl/ssl.h` 缺失或 OpenSSL 扩展编译失败 | 运行 `sudo apt install -y libssl-dev pkg-config`，然后重新运行 `bundle install` |
| `Could not find ...` 依赖错误 | 在含有 `Gemfile` 的站点目录运行 `bundle install` |
| 图片不显示 | 检查是否位于 `assets/images/`，路径和大小写是否一致，构建后的 `_site/assets/images/` 是否有对应文件 |
| 新文章不显示 | 检查文件名、顶部 YAML、日期是否在未来，以及是否设置了 `published: false` |
| 本地端口 4000 已占用 | 停止旧预览，或使用 `bundle exec jekyll serve --port 4001` 并访问对应端口 |
| 本地正常，线上未更新 | 确认提交已推到 `main`，再检查 Actions 中的构建和部署结果 |
| `git push` 被拒绝或提示远端有新提交 | 先保留本地修改，运行 `git pull --rebase`；如有冲突，解决后再推送，不要直接强制覆盖 |
| GitHub Pages 构建失败 | 打开失败的 Actions 记录查看具体报错；先确认本地 `bundle exec jekyll build` 能通过 |

## 发布配置

当前使用 GitHub Pages 从分支发布：**Settings → Pages → Deploy from a branch → main → /(root)**。日常推送源码即可，由 GitHub 构建 Jekyll 网站。

保留 `_config.yml` 中的 `url: https://bryceqian.github.io` 和 `baseurl: ""`。如果以后改成项目子路径或自定义域名，再同步修改配置。不要添加 `.nojekyll`，当前文章需要由 Jekyll 渲染。

维护指南本身通过 `_config.yml` 的 `exclude` 排除，不生成网站页面，可在仓库中阅读。

官方说明：[配置 GitHub Pages 发布源](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。
