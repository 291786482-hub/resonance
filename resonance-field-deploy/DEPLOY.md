# 共振域 Resonance Field - 部署指南

## 🚀 快速部署（3分钟）

### 方式一：Vercel（推荐）

1. **访问 Vercel**
   ```
   https://vercel.com
   ```

2. **导入项目**
   - 点击 "Add New Project"
   - 选择 "Import Git Repository" 或 "Upload"
   - 上传 `h5/` 目录

3. **自动部署**
   - Framework Preset: 选择 "Other"
   - 点击 Deploy
   - 等待 1-2 分钟

4. **获得域名**
   ```
   https://resonance-field-xxxxx.vercel.app
   ```

### 方式二：阿里云OSS（国内访问快）

1. **创建OSS Bucket**
   - 登录 https://oss.console.aliyun.com/
   - 创建 Bucket: `resonance-field-web`
   - 地域: 华东1(杭州)
   - 权限: 公共读

2. **开启静态网站托管**
   - 进入 Bucket → 基础设置 → 静态页面
   - 默认首页: `index.html`
   - 默认404页: `index.html`

3. **上传文件**
   - 上传 `h5/` 目录下所有文件到OSS根目录

4. **访问网站**
   ```
   https://resonance-field-web.oss-cn-hangzhou.aliyuncs.com
   ```

### 方式三：自有服务器

```bash
# 上传文件到服务器
scp -r h5/ root@your-server:/var/www/resonance-field/

# Nginx配置
server {
    listen 80;
    server_name resonance-field.com;
    root /var/www/resonance-field/h5;
    index index.html;
    
    # SPA路由支持
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

## 📁 部署文件清单

```
h5/
├── index.html          # 入口文件
├── assets/
│   ├── index-xxx.js    # 主逻辑
│   └── index-xxx.css   # 样式
└── static/
    └── logo.png        # 图标
```

总大小: ~316KB

## 🔧 自定义域名（可选）

### Vercel绑定域名
1. 在Vercel控制台选择项目
2. Settings → Domains
3. 添加你的域名
4. 按提示配置DNS

### 阿里云绑定域名
1. 进入OSS Bucket → 传输管理 → 域名管理
2. 添加自定义域名
3. 配置CNAME记录
4. 开启HTTPS（免费证书）

## 📊 部署验证清单

- [ ] 首页正常加载（四维选择器显示）
- [ ] 选择组合后点击生成，进入播放页
- [ ] 音频正常播放（测试2-3条不同音频）
- [ ] 免责声明弹窗显示（首次访问）
- [ ] 手机端适配正常
- [ ] 分享功能正常（如有）

## 🚨 常见问题

**Q: 音频无法播放？**
A: 检查OSS音频文件是否存在，URL是否正确

**Q: 页面空白？**
A: 检查浏览器控制台是否有JS错误，可能是路由问题

**Q: 手机端样式错乱？**
A: 清除浏览器缓存，或使用无痕模式测试

## 📝 部署后配置

1. **更新DNS**（如使用自定义域名）
2. **配置HTTPS**（强制SSL）
3. **设置监控**（可用Vercel Analytics或百度统计）
4. **提交搜索引擎**（百度/Google收录）

## 🎯 上线后第一件事

打开网站，选择：
- 我想 **睡眠**
- 我在 **床上**  
- 我有 **15分钟**
- 强度 **中等**

点击「生成我的专属频率」，戴上耳机，验证音频正常播放。

**共振域，正式上线！**
