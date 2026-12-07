# Fawei's Blog

运营人 Fawei 的工作总结与读书笔记 · <https://faweizhao26.github.io/>

Hugo 站点，使用 [OINK](https://oink.pgsty.com/) 主题（`v1.8.0`，git submodule，锁定 tag）。

## 本地预览

```bash
hugo server          # 开发预览（noindex、不上报统计）
```

需要 Hugo 0.170+（OINK 1.6+ 为纯 CSS 主题，无需 extended 版）。

## 生产构建

```bash
hugo --cleanDestinationDir --gc --minify --printPathWarnings --environment production
```

## 结构速览

| 路径 | 作用 |
| --- | --- |
| `content/posts/` | 文章（`type: blog` 外壳），四个子栏目：ai / community / read / others |
| `data/home/{zh-cn,en}.yaml` | 首页分区数据（头像 + 简介 + 入口） |
| `data/footer/{zh-cn,en}.yaml` | 页脚栏目 |
| `assets/covers/` | 文章封面（PNG，1200×630，og:image 兼容） |
| `assets/css/project.css` | 站点自有样式（OINK 只压缩不编译，纯 CSS） |
| `layouts/_partials/hooks/head-end.html` | Umami 统计注入（仅生产构建） |
| `static/images/` | 正文配图（自托管，不经第三方图床） |

## 双语

中文默认（无前缀），英文在 `/en/`。译文文件与原文同目录，扩展名前加 `.en`。

## 发布

推送 `master` 即触发 GitHub Actions 构建并部署到 GitHub Pages。

## 评论

giscus（GitHub Discussions），配置见 `hugo.yaml` 的 `params.comments`。
