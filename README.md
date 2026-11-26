# KarryStar.github.io · 考研学习站导航主页

江西农业大学 27 考研专业课学习站的引导主页，托管于 GitHub Pages 根域名 **https://karrystar.github.io/**，导航到各科目子站：

| 站点 | 地址 | 仓库 |
|---|---|---|
| 815 农业推广学 | https://karrystar.github.io/815-agri-extension/ | [815-agri-extension](https://github.com/KarryStar/815-agri-extension) |
| 341 农业知识综合三 | https://karrystar.github.io/341-agri-comprehensive/ | [341-agri-comprehensive](https://github.com/KarryStar/341-agri-comprehensive) |
| （预留第三个站点） | — | — |

## 安装为应用（PWA）

- **iPhone / iPad**：用 **Safari** 打开主页，点「分享」→「添加到主屏幕」。iOS 不提供安装提示，主页底部会给出一条可关闭的操作指引。
- **安卓 / 电脑**：Chrome / Edge 打开主页时会出现「安装」按钮（`beforeinstallprompt`），也可在浏览器菜单里选「安装应用」。
- 应用覆盖主页与全部子站（manifest `scope: /`），离线缓存由根站 `sw.js` 提供。子站页面也会注册它，从子站链接直接进入同样能离线。
- 应用内没有浏览器后退按钮，子站侧边栏顶部有「返回主页 / 切换学习站」入口。

## 新增子站步骤

1. 新建仓库 `<name>`，push 静态站点，开启 Pages（Deploy from branch → main / root）
2. 在 `index.html` 的 `.grid` 里复制一张 `site-card` 卡片，改名称、描述与 `href="/<name>/"`
3. 子站 `index.html` 底部注册根站 `/sw.js`（`scope: "/"`），离线缓存才会生效；侧边栏的 `.hub` 一排放上「返回主页」与其它学习站的入口
4. push 后主页自动更新

纯静态单页，无构建、无依赖。
