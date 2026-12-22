# 🪁 青翔未阔工作室官网

> 青翔未阔工作室的官方网站 —— 集资源下载、画廊、项目展示、团队介绍于一体，全静态页面，开箱即用，完美运行于 GitHub Pages。
>
> 可下载文件存储于 [Qxwk-Studio/Qxwk-Files](https://github.com/Qxwk-Studio/Qxwk-Files)，通过 GitHub API 动态读取。

## ✨ 功能一览

### 🌓 全站黑夜模式
- **9 个页面全部支持**：默认跟随系统深浅色自动切换，无白屏闪烁
- **手动切换**：导航栏太阳/月亮按钮一键切换，选择存 `localStorage` 记忆
- 深色适配覆盖全部页面元素：卡片、导航栏、按钮、错误提示、答题状态、GitHub 贡献图等

### 🏠 首页 (`index.html`)
- **全屏必应每日壁纸**：自动加载高清壁纸，毛玻璃欢迎区域 + 一言语录
- **项目概览**：照片堆叠展示工作室项目，支持触摸滑动切换
- **功能导航**：Qxwk 通行证、City Footprint（足迹地图）、一中大辞典、未阔月刊、画廊
- **在线工具**：班级教务系统、邮箱站、MC 服务器状态、易错点测试、Sails 今天工作了吗、更多工具
- **资源中心**：站内下载、站外下载（蓝奏云弹窗）、网址导航、关于我们、页面仓库
- **网站链接**：外部项目与合作站点直接展示

### 🧭 功能导航 (`functions/`)
- **一中大辞典** (`dictionary/index.html`) — 分类词条浏览，标题解锁验证；全校卷内置音乐播放器
- **未阔月刊** — 已迁至独立仓库 [Qxwk-Blog](https://github.com/Qxwk-Studio/Qxwk-Blog)（`blog.qxwkstudio.top`），纯静态站点（Cloudflare Workers 托管）；本站导航与卡片入口指向该站
- **画廊** (`gallery.html`) — 从 `Qxwk-Files/gallery` 目录动态读取图片；分类标签页、响应式图片网格、灯箱放大查看、键盘快捷键切换、禁止右键下载保护

### 🛠️ 工具页 (`tools/`)
- **MC 服务器状态** (`mc-status.html`) — 查询 Minecraft 服务器在线状态、MOTD、玩家列表，支持多 API 回退
- **易错点测试** (`26keys-quiz/index.html`) — 26键拼音输入法易错点测试，随机抽题、计时答题、结果回顾
- **Sails GitHub 状态** (`sails/index.html`) — 查询 StarsailsClover 的 GitHub 用户信息、贡献日历、仓库动态

### 📦 资源中心 (`resources/`)
- **下载中心** (`download.html`) — 通过 **GitHub API** 动态列出 [Qxwk-Files](https://github.com/Qxwk-Studio/Qxwk-Files) 仓库文件；多标签页支持，自动解析文件名日期并按倒序排列；展示文件类型、大小、修改日期，一键下载
- **域名使用统计** (`domains.html`) — 工作室当前使用的域名一览，含概览数字、站点卡片和状态检测
- **关于我们** (`about.html`) — 工作室介绍 + 一键邮件联系；团队卡片（摸鱼成员 / 特别贡献 / 域名赞助）

### 🛠️ 错误页面 (`404.html`)
- 仿 Cloudflare 风格错误页；实时 UTC 时钟同步

## 🔌 使用的 API 与服务

| 用途 | 接口地址 | 说明 |
|------|----------|------|
| 每日壁纸 | `bing.biturl.top` / `api.btstu.cn/bing` | 首页全屏背景（双 API 回退） |
| 一言 | `v1.hitokoto.cn` | 随机语录 |
| 访客计数 | `hitscounter.dev` | 页面底部统计 |
| UTC 时间 | `timeapi.io` | error 页实时时钟 |
| GitHub REST API | `api.github.com/users/{user}` / `repos` / `orgs` | 下载中心、画廊、Sails 状态 |
| GitHub GraphQL API | `api.github.com/graphql` | Sails 贡献日历 |

## 🧱 技术栈

- **纯原生**：HTML5 + CSS3 + JavaScript (ES6)
- **无依赖**：所有交互、弹窗、API 请求均在前端实现
- **响应式设计**：移动端适配（手机端卡片每排 2 个）、毛玻璃效果、平滑滚动
- **黑夜模式**：CSS 变量 + `data-theme` 属性驱动，跟随系统 `prefers-color-scheme` + 手动切换按钮（localStorage 记忆）
- **托管平台**：GitHub Pages（仓库根目录部署）

> **⚠️ 如果您 fork 了本项目**：部署前请务必将所有链接（计数器、下载链接、联系方式等）修改为您自己的地址，请勿直接使用原站链接。

## 🔧 自定义指南

**1. 添加/修改团队成员**
- 编辑 `about.html` 中的成员数组

**2. 修改蓝奏云下载链接**
- 编辑 `index.html` 中 `#downloadModal` 弹窗

**3. 增删外部项目 / 友情链接**
- 编辑 `index.html` 中 `#links-section` 的内容

**4. 更换一言 / 壁纸源**
- 壁纸：修改 `<img id="bgImage">` 的 src
- 一言：修改 `fetchSaying()` 中的 API 端点

**5. 添加画廊图片**
- 推送图片到 `Qxwk-Files/gallery/` 目录

**6. 修改主题配色**
- 浅色配色：编辑各页面 `<style>` 中 `:root` 的 CSS 变量（主色、背景、文字、边框等）
- 深色配色：编辑 `:root[data-theme="dark"]` 中的对应变量
- 主题切换逻辑在 `<head>` 内的内联脚本中，localStorage key 为 `theme`

---

🌐 在线演示：[https://home.qxwkstudio.top](https://home.qxwkstudio.top/)

📧 联系邮箱：QxwkStudio@outlook.com

版权所有 2026 青翔未阔工作室

---

## 📄 许可证

本项目采用 [GNU General Public License v3.0](LICENSE) 授权，许可证全文见仓库根目录的 [`LICENSE`](LICENSE)。

**附加条款**：如果你使用了本项目的代码，请通知作者一下下。当然，这不影响 GPLv3 赋予你的权利，但是这可以让我们庆祝一下（
