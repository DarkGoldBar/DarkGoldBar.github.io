# DarkGoldBar 博客

[![部署到 GitHub Pages](https://github.com/DarkGoldBar/DarkGoldBar.github.io/actions/workflows/hugo.yml/badge.svg)](https://github.com/DarkGoldBar/DarkGoldBar.github.io/actions/workflows/hugo.yml)

[heigo.cc](https://heigo.cc) 是用 Hugo 和 LoveIt 构建的个人博客，包含代码笔记、历史文章和网页工具。

## 代码导航

| 要改什么 | 从哪里找 |
| --- | --- |
| 域名、站名、菜单、主题参数 | [`config.toml`](config.toml) |
| 代码文章与署名 | [`content/posts/code/`](content/posts/code/)，作者和链接在各篇开头的 `author`、`authorLink` |
| 历史文章 | [`content/posts/ljh/`](content/posts/ljh/) |
| 文章布局与样式 | [`layouts/posts/single.html`](layouts/posts/single.html)、[`assets/css/_page/_single.scss`](assets/css/_page/_single.scss) |
| 应用页面和访问排行 | [`content/lab/`](content/lab/)、[`layouts/lab/`](layouts/lab/)。五子棋和二维码工具的脚本、样式在 [`assets/`](assets/) |
| 评论和访问计数 | [`static/js/comment.3.js`](static/js/comment.3.js)，文章入口在 [`layouts/partials/comment.html`](layouts/partials/comment.html) |
| 后台编辑字段 | [`static/admin/config.yml`](static/admin/config.yml) |
| 构建与部署 | [`.github/workflows/hugo.yml`](.github/workflows/hugo.yml)。推送到 `main` 后由 GitHub Actions 部署 |

站点自定义模板在 `layouts/`，主题原始模板在 LoveIt 子模块的 `themes/LoveIt/layouts/`。

## 本地预览

使用部署工作流锁定的 **Hugo Extended 0.114.0**。

```bash
git submodule update --init --recursive
hugo server
```

打开 `http://localhost:1313/`。预览草稿时使用 `hugo server -D`。
