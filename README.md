# 小储云发卡商城网站

一个具有**现代科技透明玻璃风格**的发卡商城官方网站，包含授权介绍和代理开通两个核心页面。

## 📁 文件结构

```
xcy/
├── index.html          # 首页
├── 授权.html           # 授权介绍页面
├── 代理.html           # 代理开通页面
├── css/
│   └── style.css       # 主样式表（玻璃态设计系统）
├── js/
│   └── main.js         # 交互脚本
├── logo.png            # 网站Logo
├── log.png             # 浏览器图标（favicon备用）
├── 授权.png            # 授权相关图片（可选使用）
├── 代理开通.png        # 代理相关图片（可选使用）
└── README.md           # 本文件
```

## ✨ 设计特点

- **玻璃态设计**：采用 backdrop-filter blur 实现磨砂玻璃效果
- **深色渐变背景**：深紫到深蓝的渐变，配合浮动光斑动画
- **动态粒子**：轻量级 Canvas 粒子连线效果
- **响应式布局**：完美适配 PC、平板、手机
- **流畅动画**：滚动入场动画、悬停光效、按钮波纹
- **无障碍友好**：语义化 HTML、ARIA 标签

## 🚀 部署到 GitHub Pages

### 方法一：直接推送（推荐）

1. 在 GitHub 创建一个新的仓库（例如 `xiaochuyun-website`）

2. 打开终端（PowerShell 或 Git Bash），进入项目目录：
   ```bash
   cd C:\Users\daozun\Desktop\xcy
   ```

3. 初始化 Git 并推送：
   ```bash
   git init
   git add .
   git commit -m "Initial commit - 小储云发卡商城网站"
   git branch -M main
   git remote add origin https://github.com/你的用户名/xiaochuyun-website.git
   git push -u origin main
   ```

4. 在 GitHub 仓库页面：
   - 进入 **Settings** → **Pages**
   - 在 **Build and deployment** 下，Source 选择 **Deploy from a branch**
   - Branch 选择 **main**，文件夹选择 **/(root)**
   - 点击 **Save**

5. 几分钟后，您的网站将发布在：
   ```
   https://你的用户名.github.io/xiaochuyun-website/
   ```

### 方法二：使用 GitHub Desktop

1. 下载并安装 [GitHub Desktop](https://desktop.github.com/)
2. 将 `xcy` 文件夹拖入 GitHub Desktop
3. 填写 Commit 信息，点击 "Commit to main"
4. 点击 "Publish repository" 创建新仓库
5. 在 GitHub 仓库的 Settings → Pages 中启用 GitHub Pages

## 📝 自定义内容

### 修改域名

在部署前，请将所有 HTML 文件中的 `https://your-domain.com/` 替换为您的实际域名，以确保 canonical URL 和 Open Graph URL 正确指向您的网站。

### 修改联系方式

在 `授权.html` 和 `代理.html` 的底部，找到联系按钮，将 `mailto:mydaozun@gmail.com` 替换为您的实际邮箱：

```html
<!-- 邮箱 -->
<a href="mailto:your-email@example.com" class="btn btn--secondary">在线咨询</a>

<!-- 在线客服（如添加 QQ/TG 等） -->
<a href="tencent://message/?uin=你的QQ号" class="btn btn--secondary">在线咨询</a>
```

### 修改购买链接

在 `index.html` 和 `授权.html` 中搜索 `https://52shop.cc.cd/product/79tian` 替换为您的实际购买页面地址。

### 图片资源

项目中可用的图片资源：
- `logo.png` - 网站Logo，用于导航栏和Open Graph分享
- `log.png` - 浏览器favicon备用图标
- `授权.png` - 授权相关图片，可在授权页面中使用
- `代理开通.png` - 代理相关图片，可在代理页面中使用

### 修改价格

在 `授权.html` 和 `代理.html` 中找到对应的价格数字进行修改：
```html
<div class="pricing-card__price">¥199<span>/年</span></div>
```

### 修改文案

所有文案都在 HTML 文件中，直接编辑对应的文字内容即可。

## 🎨 CSS 变量（主题定制）

在 `css/style.css` 顶部可以修改主题变量：

```css
:root {
  --primary: rgba(99, 102, 241, 0.9);    /* 主色调 */
  --accent: rgba(236, 72, 153, 0.8);     /* 强调色 */
  --glass-blur: 20px;                     /* 玻璃模糊度 */
}
```

## 📱 页面说明

| 页面 | 文件名 | 说明 |
|------|--------|------|
| 首页 | `index.html` | 展示品牌、核心特性、域名授权和搭建服务价格 |
| 授权介绍 | `授权.html` | 域名授权详情、搭建服务说明 |
| 代理开通 | `代理.html` | 代理商/授权商开通、代理升级说明 |

## 🔧 技术栈

- 纯 HTML5 + CSS3 + JavaScript（ES6+）
- 无外部依赖，无需构建工具
- 使用 Intersection Observer API 实现滚动动画
- CSS 变量实现主题系统
- Flexbox + CSS Grid 响应式布局

## 📄 许可证

仅供小储云发卡商城使用。

---

**小储云发卡商城** — 专业稳定的自动化发卡平台
