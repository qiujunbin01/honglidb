# 红利低波策略实验室

线上地址：<https://honglidb.binbin.org/>

静态站点，由 Vite + React 构建。数据截至 2026-12-08，覆盖 2006–2026 全历史与 8 套策略。

## 部署

GitHub Pages，`main` 分支根目录。`CNAME` 为 `honglidb.binbin.org`，`404.html` 是 SPA 深链接回退页，`.nojekyll` 关闭 Jekyll 处理。HTTPS 由 GitHub Pages 自动签发并已强制启用。

## 更新

重新构建后，把 `dist` 内容同步到仓库根目录，更新 `404.html`，提交并推送。GitHub Pages 通常 1 分钟内重建。
