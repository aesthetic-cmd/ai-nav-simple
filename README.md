# ai-nav-simple

最小可部署的 Hugo 静态导航站模板（卡片网格 + Fuse.js 客户端搜索），可直接部署到 Cloudflare Pages。

部署步骤（快速）
1. 在本地创建仓库并添加文件：
   git init
   git add .
   git commit -m "init ai-nav-simple"
2. 在 GitHub 建仓并 push（按 GitHub 指示添加远程并 push）。
3. 登录 Cloudflare → Pages → Create a project → 连接 GitHub → 选择仓库。
   - 如果不使用 Hugo 构建，可将 Build command 留空，Output directory 设置为 `.`（Cloudflare Pages 会直接部署静态文件）。
   - 若用 Hugo 构建：Framework preset = Hugo；Build command = `hugo`；Output directory = `public`
4. 部署后在 Pages 提供的 *.pages.dev 域名预览。
5. 绑定自有域：在 Cloudflare 添加站点并更换 nameservers，然后在 Pages 的 Custom domains 添加域名并验证。

配置
- 修改 config.toml 中的 baseURL 为你的域名。
- 编辑 data/tools.json 添加/修改条目。
- 样式在 static/styles.css，可自定义。