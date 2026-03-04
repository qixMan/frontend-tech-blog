# Frontend Tech Blog

一个现代简洁的前端技术博客静态站点，专注于前端工程化与性能优化。

## 📁 文件结构

```
frontend-tech-blog/
├── index.html              # 主页面文件
├── css/
│   └── style.css          # 主样式表
├── js/
│   └── main.js            # JavaScript 交互脚本
├── images/                # 图片资源目录 (可添加图片)
└── README.md              # 项目说明文档
```

## 🚀 GitHub Pages 部署步骤

### 方法 1: 通过 GitHub 网页界面部署

1. **创建 GitHub 仓库**
   - 登录 [GitHub](https://github.com)
   - 点击右上角 "+" → "New repository"
   - 输入仓库名称，例如 `frontend-tech-blog`
   - 选择 "Public" (公开仓库才能免费使用 GitHub Pages)
   - 点击 "Create repository"

2. **上传文件到仓库**
   - 在仓库页面点击 "Add file" → "Upload files"
   - 拖拽或选择 `frontend-tech-blog` 文件夹中的所有文件
   - 点击 "Commit changes"

3. **启用 GitHub Pages**
   - 进入仓库的 "Settings" (设置)
   - 左侧菜单点击 "Pages"
   - "Source" 下拉菜单选择 "Deploy from a branch"
   - "Branch" 选择 "main" (或 "master")
   - 点击 "Save"

4. **等待部署完成**
   - 约 1-5 分钟后，页面上方会显示访问链接
   - 格式: `https://你的用户名.github.io/frontend-tech-blog/`

### 方法 2: 通过 Git 命令行部署

```bash
# 1. 进入项目目录
cd /path/to/frontend-tech-blog

# 2. 初始化 Git 仓库
git init

# 3. 添加所有文件
git add .

# 4. 提交更改
git commit -m "Initial commit: Frontend Tech Blog"

# 5. 添加远程仓库 (替换 YOUR_USERNAME 为你的 GitHub 用户名)
git remote add origin https://github.com/YOUR_USERNAME/frontend-tech-blog.git

# 6. 推送到 GitHub
git push -u origin main

# 7. 然后在 GitHub 设置中启用 Pages (参考方法1的第3步)
```

### 方法 3: 使用 GitHub Actions 自动部署

在项目根目录创建 `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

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
        uses: actions/configure-pages@v4
      
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: '.'
      
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## 📝 内容概览

### 文章 1: Web 端 vs Electron 端硬件信息获取能力对比

- CPU 信息获取 (核心数、实时占用)
- 内存信息获取 (系统内存、JS 堆内存)
- 电池信息获取
- GPU 与磁盘信息
- 能力对比表格与代码示例

### 文章 2: 前端包体积优化核心思路

- **三维度拆分法**:
  - 📦 业务维度: 路由/组件级别 Code Splitting
  - ⚙️ 技术维度: Vendor 拆分、Tree Shaking
  - ⏱️ 时间维度: 关键路径优化、懒加载策略
- Webpack 配置示例
- 性能预算与监控工具
- 优化检查清单

## 🎨 特性

- ✅ 现代简洁的设计风格
- ✅ 完全响应式布局 (移动端友好)
- ✅ 代码高亮 (Highlight.js)
- ✅ 代码复制功能
- ✅ 平滑滚动导航
- ✅ 返回顶部按钮
- ✅ 暗色模式支持 (prefers-color-scheme)
- ✅ 打印样式优化

## 🔧 本地预览

直接在浏览器中打开 `index.html` 即可预览:

```bash
# 使用 Python 简易服务器 (可选)
cd frontend-tech-blog
python3 -m http.server 8000
# 访问 http://localhost:8000
```

或使用 VS Code 的 Live Server 插件。

## 📄 License

MIT License - 自由使用和修改

## 🙏 致谢

- [Highlight.js](https://highlightjs.org/) - 代码高亮
- [Inter Font](https://rsms.me/inter/) - 字体
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/) - 代码字体
