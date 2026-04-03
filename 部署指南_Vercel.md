# Vercel部署指南 - 合肥AI评标监控平台

## 方案优势

### 为什么选择Vercel？
1. **自动配置MIME类型** - 无需手动配置，Vercel自动识别所有文件类型
2. **自动HTTPS** - 免费SSL证书，全球CDN加速
3. **零配置部署** - 上传即可，无需复杂配置
4. **全球CDN** - 访问速度快，无论用户在哪里
5. **自动缓存优化** - 智能缓存策略，提升性能
6. **PDF在线预览** - 完美支持PDF在线预览，不会触发下载

## 部署步骤

### 方式一：通过Vercel控制台部署（推荐，最简单）

1. **注册/登录Vercel**
   - 访问：https://vercel.com/signup
   - 使用GitHub、GitLab或邮箱注册

2. **新建项目**
   - 点击"Add New" → "Project"
   - 点击"Upload a file or folder"
   - 选择文件夹：`c:\Users\Admin\WorkBuddy\20260320212150\hefei_tender_monitor\deploy_package`
   - 点击"Upload"

3. **配置项目**
   - Project Name: `hefei-tender-monitor`（可自定义）
   - Framework Preset: `Other`
   - Root Directory: `./`
   - 点击"Deploy"

4. **等待部署**
   - 部署时间约30-60秒
   - 部署成功后，Vercel会提供一个免费域名（如：`https://hefei-tender-monitor.vercel.app`）

5. **访问网站**
   - 点击提供的域名，即可访问网站
   - 直接打开首页，无下载提示
   - 点击PDF直接在线预览

### 方式二：通过Vercel CLI部署

1. **安装Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **登录Vercel**
   ```bash
   vercel login
   ```

3. **部署**
   ```bash
   cd c:\Users\Admin\WorkBuddy\20260320212150\hefei_tender_monitor\deploy_package
   vercel
   ```

4. **按提示操作**
   - 是否创建新项目？→ Yes
   - 项目名称？→ hefei-tender-monitor
   - 是否覆盖已有项目？→ No
   - 是否添加到团队？→ No

5. **等待部署完成**
   - Vercel会输出访问URL

## 部署后的配置

### 1. 自定义域名（可选）
- 进入项目设置 → Domains
- 添加自定义域名（如：`tender.yourdomain.com`）
- 按照提示配置DNS

### 2. 环境变量（无需）
本项目是纯静态网站，无需环境变量

### 3. 自动部署（可选）
如果将代码推送到GitHub，Vercel可以自动部署：
- 连接GitHub仓库
- 每次push自动重新部署

## 更新网站内容

### 方式一：重新上传
1. 修改本地`index.html`
2. 进入Vercel控制台
3. 点击"Redeploy"按钮
4. 或删除项目后重新上传

### 方式二：使用Git（推荐）
1. 将代码推送到GitHub
2. Vercel自动检测并重新部署

### 方式三：通过Vercel CLI
```bash
cd deploy_package
vercel --prod
```

## 功能验证

部署完成后，请测试：

1. ✅ 访问域名直接打开首页（无下载）
2. ✅ 点击PDF直接在线预览（无下载提示）
3. ✅ 搜索功能正常
4. ✅ 筛选功能正常
5. ✅ 图表显示正常
6. ✅ 手机浏览器访问正常

## 与COS对比

| 功能 | Vercel | 腾讯云COS |
|------|--------|-----------|
| 配置复杂度 | ⭐ 简单 | ⭐⭐⭐ 复杂 |
| MIME类型 | ✅ 自动配置 | ❌ 需手动配置 |
| HTTPS | ✅ 自动 | ✅ 支持 |
| CDN | ✅ 全球加速 | ✅ 国内加速 |
| PDF预览 | ✅ 完美支持 | ⚠️ 需配置 |
| 免费额度 | 100GB/月 | 50GB/月 |
| 部署速度 | ⚡ 快（30秒） | ⚡ 快（30秒） |

## 常见问题

### Q: Vercel免费吗？
A: 免费版包含：
- 100GB带宽/月
- 无限项目
- 全球CDN
- 自动HTTPS
- 自定义域名

### Q: 如何更新网站？
A: 推荐使用Git，自动部署。也可以手动重新上传。

### Q: PDF还是下载？
A: Vercel自动配置MIME类型，PDF会直接在线预览，不会下载。

### Q: 支持自定义域名吗？
A: 支持，免费版可添加自定义域名。

### Q: 访问速度快吗？
A: Vercel使用全球CDN，国内访问也很快。

## 技术支持

- Vercel文档：https://vercel.com/docs
- Vercel社区：https://vercel.com/community

---

**部署完成后，您将获得一个完美的静态网站，无需任何配置！** 🚀
