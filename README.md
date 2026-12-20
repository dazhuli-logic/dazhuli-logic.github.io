# Dazhu Li academic website

这是一个可直接用于 GitHub Pages 的纯静态学术主页，使用 HTML 和 CSS 排版，保留了已有的百度统计代码和 Google Search Console 验证标签。

## 页面

- `index.html` — Home（About + News）
- `news.html` — 完整 News 列表；首页只保留最新五条
- `research.html` — Research（研究兴趣、发表、投稿及在研工作、资助项目）
- `teaching.html` — Teaching
- `talks.html` — Talks
- `students.html` — Students
- `activities.html` — Academic Service
- `dazhu-li-cv.pdf` — CV（顶部导航直接打开，可在浏览器中查看和下载）
- `cv.html` — 旧 CV 页面地址的兼容跳转
- `style.css` — 全站共用样式

`publications.html` 是旧地址的兼容跳转页，会自动转到 `research.html`。网站内容已根据 2026 年 12 月的 `cv-new.pdf` 更新。首页保留了办公地点变更的通知。更新新闻时，先在 `news.html` 顶部添加条目，再将最近五条同步至 `index.html`。

## 发布到 GitHub Pages

1. 在电脑上解压 ZIP，双击 `index.html` 即可预览。
2. 打开 GitHub 仓库，选择 **Add file → Upload files**。
3. 选中解压文件夹里面的所有文件并上传，确保 `index.html` 和 `research.html` 直接位于仓库最上层。
4. 提交到 `main` 分支。
5. 打开 **Settings → Pages**，将 Source 设为 **Deploy from a branch**，选择 `main` 和 `/(root)`。

## 已包含的附件

- `profile.jpg` — 首页个人照片
- `dazhu-li-cv.pdf` — 网站可查看、下载的英文 CV

以后替换照片或 PDF 时，保持这两个文件名不变，即可无需修改网页代码。
