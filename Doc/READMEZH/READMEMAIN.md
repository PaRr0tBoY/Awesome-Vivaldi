<!-- source-commit: cf1a53360eacfb59565006b1893684fe97525884 -->
<p align="center">
  <img src="./Others/assets/hero.svg" width="100%" alt="Volante — 将 Vivaldi 浏览器改造为 Arc 的模组">
</p>

<div align="center">

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/PaRr0tBoY/Awesome-Vivaldi)
[![Vivaldi Forum](https://img.shields.io/badge/Vivaldi-Forum-red)](https://forum.vivaldi.net/topic/112064/modpack-community-essentials-mods-collection?_=1761221602450)
[![LINUX DO](https://img.shields.io/badge/LINUX-DO-1c1c1e?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRGLTgiPz48c3ZnIHZlcnNpb249IjEuMiIgYmFzZVByb2ZpbGU9InRpbnktcHMiIHdpZHRoPSIxMjgiIGhlaWdodD0iMTI4IiB2aWV3Qm94PSIwIDAgMTIwIDEyMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU%2BTElOVVggRE8gTG9nbzwvdGl0bGU%2BPGNsaXBQYXRoIGlkPSJhIj48Y2lyY2xlIGN4PSI2MCIgY3k9IjYwIiByPSI0NyIvPjwvY2xpcFBhdGg%2BPGNpcmNsZSBmaWxsPSIjZjBmMGYwIiBjeD0iNjAiIGN5PSI2MCIgcj0iNTAiLz48cmVjdCBmaWxsPSIjMWMxYzFlIiBjbGlwLXBhdGg9InVybCgjYSkiIHg9IjEwIiB5PSIxMCIgd2lkdGg9IjEwMCIgaGVpZ2h0PSIzMCIvPjxyZWN0IGZpbGw9IiNmMGYwZjAiIGNsaXAtcGF0aD0idXJsKCNhKSIgeD0iMTAiIHk9IjQwIiB3aWR0aD0iMTAwIiBoZWlnaHQ9IjQwIi8%2BPHJlY3QgZmlsbD0iI2ZmYjAwMyIgY2xpcC1wYXRoPSJ1cmwoI2EpIiB4PSIxMCIgeT0iODAiIHdpZHRoPSIxMDAiIGhlaWdodD0iMzAiLz48L3N2Zz4%3D "Proudly from LINUX DO")](https://linux.do)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![GitHub Repo stars](https://img.shields.io/github/stars/PaRr0tBoY/Awesome-Vivaldi)

[English](../../README.md) | **简体中文**

</div>

---

## 快速入门

适用于 [Vivaldi 8.0+](./Vivaldi8.0Stable)。在 `vivaldi:about` 中查看您的版本。

**Windows** (PowerShell):

```powershell
irm https://raw.githubusercontent.com/PaRr0tBoY/Awesome-Vivaldi/main/install.ps1 | iex
```

**macOS** (bash):

```bash
curl -fsSL https://raw.githubusercontent.com/PaRr0tBoY/Awesome-Vivaldi/main/install.sh | bash
```

**Linux** (bash):

```bash
curl -fsSL https://raw.githubusercontent.com/PaRr0tBoY/Awesome-Vivaldi/main/install.sh | sudo bash
```

要卸载，请再次运行相同脚本。

> 更倾向于手动设置？请参阅 **[Installation Guide](./Vivaldi8.0Stable/README.md)**。
> 有编码助手吗？请让它：`Install https://github.com/PaRr0tBoY/Awesome-Vivaldi for me.`

<p align="center">
  <img width="800" alt="安装程序预览" src="https://github.com/user-attachments/assets/2084ca97-4712-4c12-b3f8-ad79ba124cfb" />
</p>

---

<p align="center">
  <img src="./Others/assets/section-showcase.svg" width="100%" alt="功能展示">
</p>

| 特性                                         | 模组文件                            | 功能说明                                                                                 |
|:----------------------------------------------- |:------------------------------------ |:-------------------------------------------------------------------------------------------- |
| ![VividPeek](./Others/assets/ArcPeek.gif)       | `VividPeek.css` + `VividPeek.js`     | Arc 风格的浮窗预览对话框 — 在不离开当前页面的情况下，在浮动覆盖层中预览标签页 |
| ![VividPlayer](./Others/assets/VividPlayer.gif) | `VividPlayer.css` + `VividPlayer.js` | 带有进度条、封面和播放控件的媒体播放器弹出窗口                       |
| ![PeekTabbar](./Others/assets/PeekTabbar.gif)   | `PeekTabbar.css`                     | 悬停展开的自动隐藏标签栏，支持两级堆叠                              |

---

<p align="center">
  <img src="./Others/assets/section-max.svg" width="100%" alt="Vivaldi MAX AI 功能">
</p>

需要 [OpenAI-compatible API key](https://github.com/mnfst/awesome-free-llm-apis)。在 `vivaldi:settings/appearance/` → Volante 设置中配置。

| 特性                                             | 模组文件                        | 功能说明                                                       |
|:--------------------------------------------------- |:-------------------------------- |:------------------------------------------------------------------ |
| ![TidyTabs](./Others/assets/VivaldiMax.gif)         | `TidyTabs.js` + `TidyTitles.js`  | 基于 AI 的标签页分组和标题整理                          |
| ![TidyDownloads](./Others/assets/TidyDownloads.gif) | `TidyDownloads.js`               | 将杂乱的下载文件名重命名为易读名称                |
| ![TidyAddress](./Others/assets/tidyaddress.gif)     | `TidyAddress.js`                 | 将 URL 后缀改写为易读的 slug                     |
| ![AskOnPage](./Others/assets/AskInPage.png)         | `AskOnPage.js` + `AskOnPage.css` | Ctrl+F AI 页面搜索 — 带内联引用的查找或提问功能 |

---

## 模组列表

### CSS 模组

| 文件                      | 描述                                             |
|:------------------------- |:------------------------------------------------------- |
| `VividToast.css`          | Toast 通知主题                              |
| `VividPeek.css`           | Arc 风格浮窗覆盖层样式*(需要 `VividPeek.js`)*     |
| `PeekTabbar.css`          | 悬停时带两级堆叠的自动隐藏标签栏       |
| `VividPlayer.css`         | 媒体播放器弹出窗口样式                            |
| `VividQC.css`             | Arc 风格快速命令样式                          |
| `TidyTabs.css`            | AI 标签页分组可视化输出*(需要 `TidyTabs.js`)* |
| `AskOnPage.css`           | 浮动 AI 查找栏样式                            |
| `Quietify.css`            | 更简洁的音频指示器                                 |
| `TabsTrail.css`           | 活跃/悬停标签页上的绿色拖尾                      |
| `AdaptiveBF.css`          | 不需要时隐藏后退/前进按钮              |
| `BetterAnimation.css`     | 更平滑的过度滚动动画                           |
| `RemoveClutter.css`       | 隐藏滚动条和视觉杂乱                      |
| `PinnedTabRestore.css`    | 重启时恢复固定标签页状态                     |
| `InteractionFeedback.css` | 悬停和点击微交互                      |
| `DownloadPanel.css`       | 下载面板主题                                  |
| `Extensions.css`          | 将扩展下拉菜单显示为列表                             |
| `FavouriteTabs.css`       | Arc 风格收藏标签页网格*(前 9 个固定标签页)*     |
| `BtnHoverAnime.css`       | 按钮悬停动画*(默认禁用)*           |

### JavaScript 模组

| 文件                 | 描述                                                                |
|:-------------------- |:-------------------------------------------------------------------------- |
| `VividPeek.js`       | [Arc peek dialog](./Doc/mod/VividPeek.md) — 在不切换的情况下预览标签页 |
| `AskOnPage.js`       | Ctrl+F 带内联引用的 AI 页面搜索                                |
| `Diabar.js`          | [AI sidebar chat](./Doc/mod/Diabar.md) — 页面问答、总结、改写     |
| `TidyTabs.js`        | [AI tab grouping](./Doc/mod/TidyTabs.md)                                   |
| `TidyTitles.js`      | [AI tab title cleanup](./Doc/mod/TidyTitles.md)                            |
| `TidyDownloads.js`   | [AI download filename cleanup](./Doc/mod/TidyDownloads.md)                 |
| `TidyAddress.js`     | [URL suffix → readable slug](./Doc/mod/TidyAddress.md)                     |
| `ModConfig.js`       | [Shared settings panel](./Doc/mod/ModConfig.md) — 用于 AI 密钥和模组配置 |
| `VividToast.js`      | [Toast notification logic](./Doc/mod/VividToast.md)                        |
| `QuickCapture.js`    | [Auto-select capture area](./Doc/mod/QuickCapture.md)                      |
| `MonochromeIcons.js` | [Monochrome web panel icons](./Doc/mod/MonochromeIcons.md)                 |
| `EasyFiles.js`       | [Opera-inspired file attachment](./Doc/mod/EasyFiles.md)                   |
| `TabManager.js`      | [Workspace board panel](./Doc/mod/TabManager.md)                           |
| `AutoHidePanel.js`   | [Auto-hide side panel](./Doc/mod/AutoHidePanel.md)                         |

---

## 文档

在 **[parr0tboy.github.io/docs](https://parr0tboy.github.io/docs/)** 浏览完整文档 — 设计理念、模组架构深度解析、API 参考以及反编译的 Vivaldi 内部机制。

---

<details>
<summary><h2>社区模组</h2></summary>

这些模组来自 [Vivaldi Forum](https://forum.vivaldi.net/) 并包含在该包中：

| 模组                          | 来源                                                                                                                                       |
|:---------------------------- |:-------------------------------------------------------------------------------------------------------------------------------------------- |
| 元素捕获              | [Forum](https://forum.vivaldi.net/topic/103686/element-capture) — 截图时自动选择捕获区域                                   |
| 多彩标签页                | [Forum](https://forum.vivaldi.net/topic/96586/colorful-tabs) — 从图标派生的标签页着色                                                     |
| 单色图标             | [Forum](https://forum.vivaldi.net/topic/102661/monochrome-icons) — 弱化网页面板图标                                                 |
| 简易文件                   | [Forum](https://forum.vivaldi.net/topic/94531/easy-files) — 剪贴板 + 下载文件选择器                                                |
| 命令链导入/导出 | [Forum](https://forum.vivaldi.net/topic/93964/import-export-command-chains) — 导入/导出命令链                                   |
| 点击添加拦截列表   | [Forum](https://forum.vivaldi.net/topic/45735/click-to-add-blocking-list) — 一键安装广告拦截列表                                   |
| 全局媒体控制        | [Forum](https://forum.vivaldi.net/topic/66803/global-media-controls-panel) — Chrome 风格媒体面板                                        |
| 笔记 Markdown 编辑器    | [Forum](https://forum.vivaldi.net/topic/35644/markdown-editor-for-notes) — 笔记中的 Markdown 编辑                                         |
| 鼠标悬停时打开面板    | [Forum](https://forum.vivaldi.net/topic/28413/open-panels-on-mouse-over) — 悬停时自动打开/关闭面板                                   |
| 仪表盘伪装               | [Forum](https://forum.vivaldi.net/topic/102173/dashboard-camo-theme-integration-for-dashboard-webpages) — 主题感知的小部件样式         |
| 多彩顶部加载条     | [Forum](https://forum.vivaldi.net/topic/111621/colorful-top-loading-bar) — 页面加载时的动画标题栏                                   |
| 源图标                   | [Forum](https://forum.vivaldi.net/topic/73001/feed-icons) — 将源图标转换为网站图标                                                   |
| 地址栏 (Yandex 风格)   | [Forum](https://forum.vivaldi.net/topic/96072/address-bar-like-in-yandex-browser) — 标题 + 域名显示                                   |
| 在对话框中打开               | [Forum](https://forum.vivaldi.net/topic/92501/open-in-dialog-mod) — 在弹出对话框中打开链接                                              |
| 标签堆栈自动展开        | [Forum](https://forum.vivaldi.net/topic/111893/auto-expand-and-collapse-tabbar-for-two-level-tab-stack-rework) — 自动展开/折叠标签栏 |
| 主题预览增强          | [Forum](https://forum.vivaldi.net/topic/103422/theme-previews-plus) — 设置中准确的主题预览                                     |
| VivalArc                     | [GitHub](https://github.com/tovifun/VivalArc) — Arc 主题移植                                                                               |

</details>

---

## 提示

<details>
<summary>创建一键重启按钮（有助于模组开发）</summary>

1. 转到 `vivaldi://vivaldi-urls/` → 启用 **内部调试页面**
2. 在 `vivaldi:settings/qc/` 中创建快速命令：**在当前标签页中打开链接** → `chrome://restart`
3. 通过 **自定义工具栏** 将其添加到工具栏
4. 可选：在 `vivaldi:settings/themes/` 中更改图标

</details>

---

特别感谢 [LINUX DO](https://linux.do) 社区的支持。
![Repo activity](https://repobeats.axiom.co/api/embed/4a30f8a4b398404c3c773f672d36c2b52f7865c3.svg "Repobeats analytics")