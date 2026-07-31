<p align="center">🇨🇳 中文简体&nbsp; | &nbsp;<a title="English" href="README_en.md">🇬🇧 English</a></p>

<p align="center"><img src="static/images/favicon.png" width="64" height="64" alt="FlatPaper logo"></p>

# FlatPaper for Hugo

FlatPaper 是一个面向个人写作的 Hugo 主题：柔和纸面、扁平插画、便签、胶带条，以及在桌面和移动端都尽量安静的阅读界面。

本主题移植自 [Homulilly/hexo-theme-flatpaper](https://github.com/Homulilly/hexo-theme-flatpaper)，样式与交互与原主题保持一致，配置方式改为 Hugo 习惯的写法。

## 截图

| 浅色模式 | 深色模式 |
| --- | --- |
| ![home light](images/home.webp) | ![home dark](images/home-dark.webp) |

| 文章页 | 代码块 |
| --- | --- |
| ![post](images/post.webp) | ![code](images/code.webp) |

| 首页开屏 | 移动端抽屉 |
| --- | --- |
| ![home hero](images/home-hero.webp) | <img src="images/mobile.webp" width="260" alt="mobile drawer"> |

## 安装

需要 Hugo **0.146.0** 或更高版本（推荐 extended 版）。

```bash
# 在你的 Hugo 站点内
git submodule add https://github.com/songtianlun/hugo-theme-flatpaper.git themes/flatpaper
```

在站点配置里启用主题：

```toml
theme = "flatpaper"
```

运行：

```bash
hugo server
```

打开 <http://localhost:1313>。

想直接看完整示例，可以把 `exampleSite/` 当作起点：

```bash
git clone https://github.com/songtianlun/hugo-theme-flatpaper.git
cd hugo-theme-flatpaper/exampleSite
hugo server --themesDir ../.. --theme hugo-theme-flatpaper
```

## 目录约定

```
content/
├── posts/                  文章（任意 section 名都可以）
│   └── hello-world.md
├── archives/_index.md      归档页    type = "archives"
├── about.md                独立页面
├── links.md                友链页    type = "links"
├── guestbook.md            留言板    type = "guestbook"
└── moments.md              朋友圈    type = "friends-feed"
data/
└── links.yaml              友链数据
```

- **文章**：section 里的普通页面。默认把所有 section 都当作文章目录；只想收录部分目录时设置 `params.mainSections`。
- **独立页面**：站点根目录下的页面（如 `content/about.md`），两栏布局，不显示随机文章栏。
- **分类 / 标签页**：由 Hugo 自动生成于 `/categories/` 与 `/tags/`，无需建文件。想自定义标题就建 `content/tags/_index.md`。

## 配置

主题的全部默认值写在 [`hugo.toml`](hugo.toml) 里，配有逐项注释；站点配置里只需要写想改的部分。下面是最常用的几项。

```toml
[params]
  author = "你的名字"
  # 主题色：orange | purple | sakura | blue | pink | green | black
  color = "green"
  # 首页轮播置顶，最多 4 篇，可用 slug / 路径 / 标题匹配
  featured = ["hello-world"]

  [params.profile]
    role = "日常记录"
    bio = "介绍一下自己。"
    avatar = "/images/avatar.jpg"
    [params.profile.social]
      GitHub = "https://github.com/yourname"
      Email = "mailto:you@example.com"

  # 代码块外观：simple | dark | sand | light
  [params.code]
    theme = "simple"
  # 提示块外观：flat | simple | modern | sticky | disabled
  [params.note]
    style = "sticky"
```

导航使用 Hugo 原生菜单，图标写在 `params.icon` 里：

```toml
[[menu.main]]
  name = "归档"
  url = "/archives/"
  weight = 1
  [menu.main.params]
    icon = "archive"
```

图标名优先匹配 Lucide，其次 Font Awesome Free 6；需要指定时可写 `fa-brands:github`、`fa-solid:heart`。构建时只会把用到的图标打进 `/icons.svg`。

如果你在 Markdown 里直接写 HTML，需要在站点配置中开启：

```toml
[markup.goldmark.renderer]
  unsafe = true
```

## 写作

### 封面图

按 `cover` → `thumbnail` → `image` → `banner` → 正文第一张图的顺序解析，都没有时使用内置插画。

```yaml
---
title: 周末散步
date: 2026-05-16
cover: /images/walk.jpg
---
```

### 提示块

```markdown
{{< note warning "注意事项" >}}
提供标题时，note 会渲染为可折叠的 disclosure。
{{< /note >}}
```

类型：`default` `primary` `success` `info` `warning` `danger`（也接受 `tip` / `note` / `caution` / `important` 别名）。

也可以直接用 GitHub 的 alert 语法，效果相同：

```markdown
> [!TIP]
> 这段会渲染成同样的提示块。
```

### 标签页

```markdown
{{< tabs "包管理器" >}}
{{< tab "npm" >}}
npm install
{{< /tab >}}
{{< tab "pnpm" >}}
pnpm install
{{< /tab >}}
{{< /tabs >}}
```

第二个参数指定默认展开第几个（从 1 开始），传 `-1` 则全部折叠。

### 友链

`data/links.yaml`：

```yaml
- class_name: 友情链接
  class_desc: 一些有趣的博客
  link_list:
    - name: Homulilly
      link: https://homulilly.com/
      avatar: https://homulilly.com/images/avatar.jpg
      descr: 一个博客
      rss: https://homulilly.com/atom.xml
```

构建时会根据配置了 `rss` 的友链生成 `/friend.json`，可直接填进 [Friend-Circle-Lite](https://github.com/willow-god/Friend-Circle-Lite) 的 `spider_settings.json_url`。

朋友圈页面在 front matter 里引用 FCL 生成的 `all.json`：

```yaml
---
title: 朋友圈
type: friends-feed
comments: false
fcl_all_json: https://raw.githubusercontent.com/OWNER/REPO/page/all.json
---
```

## 功能

- **纸面视觉系统**：柔和卡片、虚线边框、胶带装饰、CSS 插画回退，以及低对比度阅读界面。
- **响应式骨架**：首页 / 列表页三栏，文章页两栏，移动端切换为侧栏抽屉；窄屏顶栏只保留菜单、站点标题、搜索与明暗切换。
- **主题色与深色模式**：七种主题色，主题色存 cookie、深色模式存 `localStorage`，都在绘制前恢复，不闪屏。
- **精选轮播**：最多置顶四篇，支持箭头、圆点、键盘操作、自动播放与悬停 / 聚焦暂停。
- **首页开屏**：可选的全屏开屏，支持随机背景图、可拖动贴纸与自定义快捷链接。
- **文章体验**：粘性 TOC 与滚动高亮、上一篇 / 下一篇、相关文章、评论跳转 / 分享按钮、自定义赞赏按钮、返回顶部。
- **代码块 UI**：语言徽标、复制 / 折叠、四套代码主题、行号单击高亮与双击复制。
- **搜索**：顶栏放大镜或 `Ctrl/Cmd + K` 打开，索引是独立的 `/flatpaper-search.json`，首次打开时才拉取，结果用 `<mark>` 高亮关键词。
- **内置页面**：归档、分类、标签、友链、留言板、朋友圈、404。
- **多语言界面**：内置简体中文与英文，按站点语言选择并回退到 `zh-CN`。
- **可选集成**：Twikoo、Artalk、Fancybox、Umami、Google Analytics 4、AdSense、Google Fonts、自定义 HTML 注入与 RSS 链接。

## 与 Hexo 版的差异

移植过程中只有这些地方按 Hugo 的习惯做了调整，其余配置项同名同义：

| Hexo 版 | Hugo 版 |
| --- | --- |
| `menu:` 配置项 | Hugo 原生 `[[menu.main]]`，图标写在 `[menu.main.params] icon` |
| `{% note %}` / `{% tabs %}` 标签 | `{{< note >}}` / `{{< tabs >}}` 短代码 |
| `:::` 容器语法 | GitHub alert 语法 `> [!TIP]`（Hugo 没有内容预处理钩子） |
| `source/_data/links.yml` | `data/links.yaml` |
| 主题配置在 `_config.flatpaper.yml` | 站点配置的 `[params]` 下 |

## 许可证

MIT。移植自 [Homulilly/hexo-theme-flatpaper](https://github.com/Homulilly/hexo-theme-flatpaper)（MIT）。图标版权见 [NOTICE.md](NOTICE.md)。
