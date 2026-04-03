# 合肥AI评标监控平台 - 部署指南

## 🎯 快速部署到Vercel（推荐）

### 前置准备
1. 注册Vercel账号：https://vercel.com/signup
2. 推荐用邮箱或GitHub账号登录

---

## 📦 方式一：通过Vercel CLI部署（技术用户）

### 1. 安装Node.js
访问 https://nodejs.org/ 下载并安装LTS版本

### 2. 安装Vercel CLI
打开PowerShell，运行：
```bash
npm install -g vercel
```

### 3. 部署
进入dashboard目录：
```bash
cd c:\Users\Admin\WorkBuddy\20260320212150\hefei_tender_monitor\dashboard
vercel
```

按提示操作：
- 登录Vercel账户
- 选择"Continue with same configuration"
- 确认项目信息
- 等待部署完成

### 4. 获取访问地址
部署成功后，会显示一个URL，例如：
`https://hefei-tender-monitor-xxx.vercel.app`

---

## 📦 方式二：通过GitHub部署（推荐）

### 1. 注册GitHub账号
访问 https://github.com/signup

### 2. 创建新仓库
- 点击右上角 "+" → "New repository"
- 仓库名：`hefei-tender-monitor`
- 设为Public（或Private）
- 点击"Create repository"

### 3. 上传文件
**方式A：通过GitHub网页上传**
- 在仓库页面点击"uploading an existing file"
- 拖入整个 `dashboard` 文件夹（不包括文件夹本身）
- 只上传这些文件：
  - `index.html`
  - `files/` 整个文件夹
- 点击"Commit changes"

**方式B：通过Git命令行上传**
```bash
# 初始化Git
cd c:\Users\Admin\WorkBuddy\20260320212150\hefei_tender_monitor\dashboard
git init
git add .
git commit -m "Initial commit"

# 关联GitHub仓库（替换为你的仓库地址）
git remote add origin https://github.com/你的用户名/hefei-tender-monitor.git
git branch -M main
git push -u origin main
```

### 4. 在Vercel导入项目
1. 登录 Vercel：https://vercel.com
2. 点击"Add New..." → "Project"
3. 选择"Import Git Repository"
4. 选择刚才创建的GitHub仓库
5. 点击"Deploy"
6. 等待部署完成（约1分钟）

### 5. 获取访问地址
部署成功后，会显示：
`https://hefei-tender-monitor-你的用户名.vercel.app`

---

## 🔧 自定义域名（可选）

如果您有域名（如 `tender.chnja.net`）：

### 1. 在Vercel添加域名
1. 进入项目Settings → Domains
2. 输入域名：`tender.chnja.net`
3. 点击"Add"

### 2. 配置DNS解析
在域名解析处添加：
```
类型    主机记录    记录值
CNAME   @           cname.vercel-dns.com
```

---

## 📊 更新内容

部署后更新内容有两种方式：

### 方式一：更新代码
```bash
# 修改index.html后
git add .
git commit -m "Update data"
git push
```
Vercel会自动重新部署（约1分钟）

### 方式二：重新上传
- 在GitHub网页直接编辑 `index.html`
- 或通过Git命令行推送

---

## ⚠️ 注意事项

### 1. PDF文件大小
- Vercel免费版：单文件100MB以内，总项目1GB以内
- 如果PDF文件过大，建议：
  - 只保留最近30天的PDF
  - 或把PDF放到阿里云OSS等对象存储

### 2. 访问权限
- **Public项目**：任何人都能访问
- **Private项目**：只有您能访问（需在Vercel设置密码保护）

### 3. 数据更新
当前是静态网站，更新数据需要：
1. 手动运行Python脚本抓取数据
2. 更新 `index.html` 中的数据
3. 推送到GitHub触发自动部署

---

## 🚀 进阶：自动化部署

如果想实现完全自动化（每天自动抓取+自动部署）：

### 方案一：GitHub Actions
创建 `.github/workflows/auto-update.yml`：
```yaml
name: Auto Update
on:
  schedule:
    - cron: '0 10 * * 1-5'  # 周一到周五10:00
  workflow_dispatch:        # 手动触发

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run Python Script
        run: python main.py --pages 3
      - name: Update HTML
        run: python update_html.py
      - name: Commit and Push
        uses: stefanzweifel/git-auto-commit-action@v4
        with:
          commit_message: 'Auto update tender data'
```

### 方案二：Vercel Cron Functions
配置 `vercel.json`：
```json
{
  "crons": [
    {
      "path": "/api/update",
      "schedule": "0 10 * * 1-5"
    }
  ]
}
```

---

## 📞 需要帮助？

如果遇到问题，可以：
1. 查看Vercel文档：https://vercel.com/docs
2. 查看GitHub文档：https://docs.github.com
3. 联系我继续协助

---

## ✅ 部署成功后的效果

- 访问地址：`https://your-project.vercel.app`
- 自动HTTPS
- 全球CDN加速
- 团队成员可以通过URL直接访问
- 领导打开就能看到最新数据（更新后）

---

**祝您部署顺利！** 🎉
