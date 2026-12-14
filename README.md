# 雯雯雯's personal artifacts (claude)

雯雯雯的 Claude 作品存档：个人作品集网站的视觉改进建议、Pearl Studio 首页设计稿，以及按建议重做的新版网站。

Wenwen's personal artifacts made with Claude: portfolio visual refinement notes, a Pearl Studio home page mockup, and a redesigned version of the site.

## 新版网站在线预览 / Live preview

**https://a15382323097-boop.github.io/wenwen-personal-artifacts-claude/site-redesign/preview.html**

手机和电脑都可以直接打开。这是预览版，尚未部署到正式网站。

## 内容 / Contents

| 文件 | 说明 |
|---|---|
| `site-redesign/index.html` | 新版网站正式版，用于部署到 wenwen-studio 网站。读取网站上的 `/data/works.json` 和 `/assets/originals/` 原图，只能在该网站上运行 |
| `site-redesign/preview.html` | 新版网站在线预览版。作品数据写在页面内，图片从正式网站加载，可通过上方 GitHub Pages 链接浏览 |
| `design-notes.md` | 视觉改进建议文档：配色（三个方案）、视觉层次、字体、动效、文案与性能 |
| `pearl-studio-preview/Main.dc.html` | 浅色 Pearl Studio 方向的首页设计稿源文件 |
| `pearl-studio-preview/canvas.json` | 设计稿画布的布局索引 |

## 新版网站改了什么

- **配色**：Pearl Studio 珍珠浅紫底、深梅色文字；背景会随当前作品的主色轻微变化。
- **首屏**：一张可点开的全息卡，彩虹镀膜和高光随鼠标或手机倾斜流动。
- **作品集**：保留“轮播”和“星球”两种浏览方式，按系列筛选。
- **全息闪卡**：可翻面查看背面故事，提供虹彩、玻璃、素面三种质感和镀膜强度调节。
- **细节**：去掉 emoji 图标、链接箭头和全大写标签，标题改用 ZCOOL XiaoWei 字体。

## Claude 在线版本 / Claude artifacts

- 建议文档：https://claude.ai/artifact/KpcVMhLdNePWLwkqyp6VaG
- 首页设计稿：https://claude.ai/artifact/4NgX7zB8p6N9oujoy4DYBy

这两个链接默认仅作者本人可见。 Both links are private to the author unless shared.

`Main.dc.html` 依赖 Claude 设计画布的运行时（`support.js`），不能直接用浏览器打开；请通过上面的链接查看。

## 正式网站

主站（目前未改动）：https://wenwen-studio.wenwen-art.workers.dev/
