# Antigravity（反重力）谷歌账号改区 & 登录排障教程

这是一个纯静态单页教程网站，托管于 GitHub Pages，无任何第三方构建依赖，自适应桌面端与移动端浏览器。

## 目录结构

- `index.html`：全部页面结构、样式与交互脚本（支持左侧导航栏搜索过滤、深浅色主题切换、手机端抽屉菜单、代码一键复制与返回顶部）。
- `.nojekyll`：空文件，用于告诉 GitHub Pages 直接提供静态文件，无需经过 Jekyll 处理。
- `README.md`：部署与维护说明。

## 部署到 GitHub Pages

### 方法 A：网页端直接上传（最简单）

1. 登录 GitHub，新建一个公开仓库（例如命名为 `antigravity-guide`）。
2. 在新仓库页面点击 **uploading an existing file**，把 `index.html` 和 `.nojekyll` 一起拖进去并提交（Commit changes）。
3. 进入仓库的 **Settings** → 左侧栏 **Pages**。
4. 在 **Build and deployment** → **Source** 中选择 **Deploy from a branch**。
5. Branch 选择 `main`，目录选择 `/ (root)`，点击 **Save**。
6. 等待 1~2 分钟后刷新 Pages 设置页，即可看到访问链接：`https://<你的用户名>.github.io/antigravity-guide/`。

### 方法 B：使用 Git 命令行推送

```powershell
cd C:\Users\孙睿\.gemini\antigravity\scratch\antigravity-region-guide
git init
git add index.html .nojekyll README.md
git commit -m "Initial commit: Antigravity region guide"
git branch -M main
git remote add origin https://github.com/<你的用户名>/antigravity-guide.git
git push -u origin main
```

推送完成后，同样到仓库 **Settings → Pages** 开启 `main` / `/ (root)` 部署即可。

## 如何修改或新增内容

打开 `index.html`：

1. 在 `<main class="main-content">` 中找到对应的 `<section class="doc-section" id="你的章节ID">` 进行修改，或复制一个 `<section>` 块作为新章节。
2. 在左侧导航 `<aside class="sidebar">` 的对应 `.nav-group` 下添加一行匹配锚点的菜单项：

```html
<li class="nav-item"><a class="nav-link" href="#你的章节ID">新问题标题</a></li>
```

3. 确保导航中的 `href="#..."` 与正文中 `<section id="...">` 保持一致即可。
