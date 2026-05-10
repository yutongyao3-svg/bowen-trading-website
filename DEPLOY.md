# GitHub Pages 部署指南

## 前置准备

确保你已经有一个 GitHub 账号。

## 步骤 1：创建 GitHub 仓库

1. 访问 <https://github.com/new>
2. 仓库名称可以是：bowen-trading-website（或其他你喜欢的名称）
3. 选择 Public（公开）
4. 点击 "Create repository"

## 步骤 2：初始化 Git 并推送代码

在项目文件夹（d:\Trae CNproject\1\销售网站）中打开命令行，执行以下命令：

```bash
# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 提交更改
git commit -m "Initial commit: 博文贸易网站"

# 关联远程仓库（将 YOUR_USERNAME 替换为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/bowen-trading-website.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

## 步骤 3：启用 GitHub Pages

1. 进入你的 GitHub 仓库页面
2. 点击右上角的 "Settings"（设置）
3. 在左侧菜单中找到 "Pages"（页面）
4. 在 "Build and deployment" 部分：
   - Source（来源）选择 "Deploy from a branch"
   - Branch（分支）选择 "main"
   - 文件夹选择 "/ (root)"
5. 点击 "Save"（保存）

## 步骤 4：等待部署完成

GitHub Pages 需要几分钟时间来部署网站。部署完成后，你会看到类似这样的提示：
"Your site is live at <https://YOUR_USERNAME.github.io/bowen-trading-website/>"

## 其他免费部署方案

### Vercel 部署

1. 访问 <https://vercel.com>
2. 使用 GitHub 账号登录
3. 点击 "Add New Project"
4. 选择你的 bowen-trading-website 仓库
5. 点击 "Deploy"

### Netlify 部署

1. 访问 <https://netlify.com>
2. 使用 GitHub 账号登录
3. 点击 "Add new site" → "Import an existing project"
4. 选择你的仓库
5. 点击 "Deploy site"

### Cloudflare Pages 部署

1. 访问 <https://pages.cloudflare.com>
2. 使用 GitHub 账号登录
3. 点击 "Create a project" → "Connect to Git"
4. 选择你的仓库
5. 点击 "Save and Deploy"

## 更新网站

当你修改了网站内容后，只需：

```bash
git add .
git commit -m "Update website"
git push
```

GitHub Pages 会自动重新部署！
