# alexxia.ccwu.cc — 个人静态站

由 dnshe 免费域名 + Cloudflare Pages 托管的零成本个人站。

## 板块
- `index.html` — 首页（导航 + 板块入口）
- `articles.html` / `article-sample.html` / `luofu-97.html` — 图文博客（列表 + 文章页）
- `gallery.html` — 摄影作品网格
- `images/` — 文章配图
- `style.css` / `app.js` — 全站共用样式与交互（明暗主题切换、移动端自适应）

## 部署
- Cloudflare Pages（Workers 静态资产）连本仓库自动部署；推送 `main` 即重新上线。
- 自定义域：`alexxia.ccwu.cc`（DNS 托管在 Cloudflare，NS: dante / kate）。

## 注意
- 2026-12-24 起移除「基金」版块，公开站不再发布任何投资/持仓相关内容；基金看板仅保留本地。
- `*.ccwu.cc` 免费子域在国内可能被运营商/反诈拦截；本站自身内容已正常，如遇拦截为域名级限制。
