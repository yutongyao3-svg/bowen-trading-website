# 博文贸易网站

## 项目简介
这是一个博文贸易的销售网站，包含首页、产品列表页和管理后台。

## 文件结构
```
销售网站/
├── index.html          # 首页
├── products.html       # 产品列表页
├── admin.html          # 管理后台
├── image/              # 图片文件夹
│   ├── Agricultural products.png
│   ├── Auto parts.png
│   ├── Company Introduction Section1.png
│   ├── Company Introduction Section2.jpg
│   ├── Company Introduction Section3.jpg
│   ├── Company logo.jpg
│   ├── Daily necessities.png
│   ├── Electronic products.png
│   ├── Engineering components.png
│   ├── Medical products.png
│   ├── Office supplies.png
│   └── Other products.png
├── package.json        # 项目配置文件
└── README.md           # 项目说明文档
```

## 本地运行

### 方法一：使用 npm（推荐）

1. 确保已安装 Node.js
2. 在项目目录下运行：
   ```bash
   npm run dev
   ```
3. 在浏览器中打开 http://localhost:3000

### 方法二：使用 Python

```bash
# Python 3
python -m http.server 3000
```

### 方法三：使用 PHP

```bash
php -S localhost:3000
```

## 在线部署方案

### 方案一：GitHub Pages（免费）

1. 将项目推送到 GitHub 仓库
2. 进入仓库 Settings → Pages
3. 在 Source 中选择 main 分支和根目录
4. 点击 Save，几分钟后网站就会上线

### 方案二：Vercel（免费）

1. 访问 https://vercel.com
2. 导入 GitHub 仓库
3. 一键部署

### 方案三：Netlify（免费）

1. 访问 https://netlify.com
2. 拖拽项目文件夹到 Netlify 页面
3. 一键部署

### 方案四：使用 Cloudflare Pages（免费）

1. 访问 https://pages.cloudflare.com
2. 连接 GitHub 仓库
3. 部署上线

## 管理后台
- 访问 /admin.html
- 默认账号：admin
- 默认密码：admin123
