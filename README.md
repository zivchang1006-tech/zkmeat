zk-selection/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── index.html
├── about.html
├── products.html
├── brands.html
├── news.html
├── contact.html
│
├── assets/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── video/
│
├── sitemap.xml
└── robots.txt
建立 GitHub Actions

建立：

.github/workflows/deploy.yml

內容：

name: Deploy Website

on:
  push:
    branches:
      - main

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Upload Artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: .

      - name: Deploy
        id: deployment
        uses: actions/deploy-pages@v4
GitHub Pages 設定

進入你的 GitHub Repository：

Settings
→ Pages

Build and deployment：

Source:
GitHub Actions

儲存。

上傳網站
git init

git add .

git commit -m "Initial Website"

git branch -M main

git remote add origin https://github.com/你的帳號/zk-selection.git

git push -u origin main
自動產生網址

假設帳號：

zkselection

Repository：

zk-selection

部署完成後網址：

https://zkselection.github.io/zk-selection/
自訂網域（推薦）

例如：

www.zkselection.com

在 Repository 根目錄新增：

CNAME

內容：

www.zkselection.com

GitHub Pages 會自動綁定。

SEO 必備檔案
robots.txt
User-agent: *
Allow: /

Sitemap: https://www.zkselection.com/sitemap.xml
sitemap.xml
<?xml version="1.0" encoding="UTF-8"?>

<urlset
xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">

<url>
<loc>https://www.zkselection.com/</loc>
</url>

<url>
<loc>https://www.zkselection.com/about.html</loc>
</url>

<url>
<loc>https://www.zkselection.com/products.html</loc>
</url>

<url>
<loc>https://www.zkselection.com/brands.html</loc>
</url>

<url>
<loc>https://www.zkselection.com/contact.html</loc>
</url>

</urlset>
