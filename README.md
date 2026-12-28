# x-unlock-page · 三步解锁页模板

**把资源变成关注的单页模板。** 访客粘贴一条 X 帖子链接、关注你的账号，资源链接（或文件）才会打开。单文件、零依赖、改几行配置就能用。

> A one-page "follow to unlock" template for X creators. Visitors paste a link to one of your posts, follow your account, and only then does your resource open. Single file, zero dependencies, edit a few lines of config and deploy.

作者 / Author: [@oAdam新新](https://x.com/0xkillcoin)

**在线演示 / Live demo: https://x-unlock-page-demo.vercel.app**（链接版，浅蓝波浪风格，解锁后跳作者主页）

![浅蓝波浪 wave](preview/link-wave.png) ![深色像素 pixel](preview/link-pixel.png) ![暖纸 paper](preview/link-paper.png) ![极简白 minimal](preview/link-minimal.png)

## 原理 / How it works

1. **粘贴帖子链接** — 访客把你任意一条帖子的链接粘进来（页面带「快速获取」按钮直达你的门帖），把人带回你的帖子互动。
2. **关注账号** — 点按钮去 X 关注你，回来后自动识别完成。
3. **解锁** — 打开你的资源链接，或同目录的 Markdown 文件。

资源不直接贴在帖子里，就不会被随手搬走；每条帖子配一个解锁页，流量沉淀成关注。

## 两个版本 / Two variants

| 版本 | 目录 | 解锁后 | 适合 |
|---|---|---|---|
| 链接版 | [`link/`](link/index.html) | 跳转到目标链接 | 有现成资源链接（网盘、文档、注册入口、合集页） |
| 文件页版 | [`file/`](file/index.html) | 打开同目录 `note.md` | 内容是 Markdown / 文本（教程、提示词、清单） |

选型一句话：**有目标链接用链接版，有文件内容用文件页版。**

## 快速开始 / Quick start

### 一键部署（推荐）

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/iiiiiiiiiiiiiKK/x-unlock-page)

> 部署后在 Vercel 里把根目录指向 `link/` 或 `file/`，或直接把对应目录的 `index.html`（文件页版连同 `note.md`）拖到任意静态托管（Vercel / Netlify / GitHub Pages / Cloudflare Pages）。

### 手动使用

1. 下载 `link/index.html`（或 `file/` 整个目录）。
2. 打开文件，改最上面 **CONFIG 配置区** 里的值（见下表），其余代码不用动。
3. 部署到任意静态托管，拿到链接发到你的帖子里。

## 配置说明 / Configuration

配置区在 `index.html` 文件最上方，中文注释，改值即可：

| 配置项 | 说明 | 示例 |
|---|---|---|
| `handle` | 你的 X 账号 handle（不带 @），访客要关注的账号 | `"yourname"` |
| `displayName` | 显示名 | `"Your Name"` |
| `avatar` | 头像图片链接，留空自动用首字母圆标 | `""` |
| `quickPost` | 「快速获取」跳到的帖子链接（一般放发资源的那条） | `"https://x.com/yourname/status/123"` |
| `target` | 解锁目标：链接版填资源链接，文件页版填 `note.md` | `"https://example.com/..."` |
| `title` / `titleAccent` | 主标题前半段 / 强调色后半段 | `"开启"` / `"好礼。"` |
| `subtitle` | 副标题说明 | `"粘贴帖子链接，在 X 上关注，链接即会打开。"` |
| `theme` | 风格（见下） | `"wave"` |
| `defaultLang` | 默认语言 `zh` / `en` / `es` / `fr` / `hi` | `"zh"` |
| `showCredit` | 页脚署名开关 | `true` |

## 风格 / Themes

改 `theme` 一个值切换，四套内置：

- `wave` — 浅蓝波浪（默认）：浅蓝渐变波浪 + 毛玻璃卡片
- `pixel` — 深色像素：深蓝夜空、粗边框硬阴影、金黄强调，游戏感
- `paper` — 暖纸：米白纸面、衬线标题、朱红点缀
- `minimal` — 极简白：白底细线、黑白按钮

## 实测细节 / Battle-tested details

这套模板来自作者自己长期运营的解锁页，以下坑都已经修好在里面：

- **X 内置浏览器适配**：`100svh` + 矮窗口紧凑布局，工具栏占高时底部不被遮
- **长按粘贴**：剪贴板被 webview 拦截时给出长按提示；`input` / `change` / `paste` 三通道识别，长按粘贴不触发事件也能认
- **键盘不遮挡**：聚焦输入框自动滚到可见区；输入框 16px 防 iOS 自动缩放
- **三步等高**：卡片高度固定、导航钉底，切步不跳动
- **五种语言**：中文 / English / Español / Français / हिन्दी，页面上可切换
- **进度记忆**：localStorage / sessionStorage / window.name 三重兜底，关掉重开不丢进度

## 免责声明 / Disclaimer

本模板只是一个页面工具。使用者对自己通过本页面分发的内容、链接和行为负全部责任，请确保你分发的内容合法、你有权分发，并遵守 X 及你所用托管平台的规则。作者不对任何滥用行为负责。

This template is just a page tool. You are fully responsible for the content, links, and conduct you distribute through it. Make sure your content is lawful, that you have the right to share it, and that you follow the rules of X and your hosting provider. The author is not responsible for any misuse.

## 协议 / License

[MIT](LICENSE) © oAdam新新 (KK)。随便用、随便改，保留协议声明即可。页脚署名可通过 `showCredit` 关闭，愿意保留的话作者会很开心。
