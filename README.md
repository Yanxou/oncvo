# 从 0 到 1 写出 ONCVO 安可屋

> 写给大一新生的第一份网页实战笔记。零基础、不装环境、不学框架，一台电脑 + 一个编辑器 + 一个浏览器就能做出完整网站。

---

## 写在前面：这门课要做什么

**终点**：做出一个叫「ONCVO 安可屋」的个人网站——四卷内容、能搜索、能收藏、能切中英文和白天黑夜、手机上也好看，而且**只用一个 `index.html` 文件**，双击就能打开，断网也能用。

**学完你会**：从空文件夹一步一步写出与仓库 `index.html` 一致的完整站点（1.25 MB / 约 8300 行 / 586 个站点 + 6 篇教程 + 1000 首诗 + 4352 个单词），知道每一段代码放在哪、为什么这么写，并能自己改内容、加功能。

**路线**：第 1–5 章打基础（HTML / CSS / JS / 数据驱动，其中第 5 章的小例子用来把原理跑通）；第 6–8 章搭完整骨架、加全部功能、备齐数据；**第 9 章是完整拼装清单**——四段结构、63 个函数、全部状态与视觉体系，照它组装就得到成品；第 10–12 章是踩坑、验收与进阶方向。每章都标了「在成品里搜哪个关键字能找到对应实现」，随时能对照。

**范围**：覆盖从 0 到 1 写出网站本身，**不包含部署**（把文件放到网上那一步不在本教程范围内）。语料许可见附录，重新分发时请保留。

**不需要的东西**（别被劝退）：

| 不需要 | 为什么 |
|---|---|
| 装 Node.js / Python / 任何依赖 | 纯静态网页，浏览器自己就能运行 |
| Vue / React / 打包工具 | 这个项目一行框架都没用 |
| 服务器、数据库、域名 | 双击本地文件就能看，没有后台 |
| 联网 | 字体、图片、数据全在文件里，无任何网络请求 |
| 英语基础 | 代码关键字是英文单词，但都是 `div`、`color` 这种，见几次就认识 |

---

## 第 0 章 先看终点：网站长什么样

先知道自己要做的是什么，学的时候才不会迷路。网站分成四卷，名字是故意取的武侠风：

| 板块 | 中文名 | 英文名 | 内容 |
|---|---|---|---|
| 网站分享 | 指浪诀 | Point the Waves | 586 个收录站点，20 个分类，每个一两句介绍 |
| 技术教程 | 渡浪诀 | Cross the Waves | 6 篇偏前端 / 静态站点的小教程 |
| 诗词分享 | 观浪诀 | Watch the Waves | 1000 首《全唐诗》绝句，每日一首 |
| 每日单词 | 拾浪诀 | Gather the Waves | 4352 词内嵌词库，每日三词一组 |

再加上这些功能：中英双语、全局搜索、收藏 / 已读、深浅主题、站点与教程分页、手机适配、「指浪」按钮（随机抽一个站点先弹介绍卡再决定去不去）、手机画 V 手势唤起同一个弹卡、内嵌 SVG 网站图标。

**三个关键设定**（后面每章都会回到它们）：

1. **单文件**：HTML、CSS、JS、数据全写在 `index.html` 里。
2. **零外部请求**：没有 CDN、没有远程字体、没有统计脚本，不用 `fetch()` 取数据。
3. **数据驱动**：内容是数组，页面是数组「渲染」出来的，加内容只改数据不改结构。

---

## 第 1 章 准备工具（10 分钟）

### 1.1 装一个代码编辑器

下载并安装 **Visual Studio Code**（免费）。装完打开，界面左边是文件列表，右边是编辑区，就这么简单。

> 用系统自带的记事本也能写网页，但 VS Code 会给代码上色、自动补全括号、标出错误，对新手省下大量时间。**不要用 Word / WPS 写网页**——它们会偷偷塞进格式字符，浏览器读不懂。

### 1.2 认识三个概念

| 概念 | 大白话 |
|---|---|
| 文件 / 文件夹 | 和平时一样，网页就是一个 `.html` 结尾的文本文件 |
| 扩展名 | 文件名最后那个点后面的部分。`.html` 让浏览器知道「这是网页」，`.txt` 就只是文本 |
| 编码 UTF-8 | 中文能正常显示的规则。VS Code 右下角能看到，默认就是 UTF-8，别改成别的 |

**常见坑**：Windows 默认「隐藏已知文件类型的扩展名」，你以为建了 `index.html`，实际是 `index.html.txt`，双击只会打开记事本。在文件资源管理器「查看」里勾上「文件扩展名」就能看到真相。

### 1.3 建工作台

在桌面或文档里新建一个文件夹，比如 `my-site`，用 VS Code 的「文件 → 打开文件夹」打开它。之后所有文件都放这里。

### 1.4 认识浏览器调试台

按 **F12**（或右键 → 检查）打开开发者工具。这一排里新手最常用两个：

- **Elements（元素）**：看页面实际的 HTML 结构，鼠标点一下就能看到对应的 CSS。
- **Console（控制台）**：代码报错会红字写在这里，也可以用 `console.log()` 自己打印东西。

> 记住这个组合：**F12 + Console**，遇到问题先看这里，比瞎猜快十倍。

---

## 第 2 章 第一行代码：让浏览器显示一句话

在 `my-site` 里新建 `index.html`，把下面内容**原样**敲进去（建议手敲，别复制，手感很重要）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>安可屋</title>
</head>
<body>
  <h1>你好，安可屋</h1>
  <p>这是我的第一个网页。</p>
</body>
</html>
```

保存，双击 `index.html`（或右键用浏览器打开），你会看到一句话和一个段落。恭喜，网页已经跑起来了。

**逐行解释**：

| 行 | 作用 |
|---|---|
| `<!DOCTYPE html>` | 告诉浏览器「按现代网页标准来读」，固定写法，第一行 |
| `<html lang="zh-CN">` | 整个网页的根，语言标成简体中文 |
| `<head>` | 「脑袋」，放不显示在页面上的设置 |
| `<meta charset="UTF-8">` | 指定编码，中文不乱码靠它 |
| `<meta name="viewport" ...>` | **手机适配的关键**：让页面宽度等于设备宽度、初始不缩放。少了这行，手机上会看到缩小的整版网页 |
| `<title>` | 浏览器标签页上的文字 |
| `<body>` | 「身体」，所有看得见的内容都写在这里 |
| `<h1>` / `<p>` | 一级标题 / 段落 |

**两个词要记住**：

- **标签**：`<h1>` 是开始标签，`</h1>` 是结束标签，成对出现，中间包着内容。
- **属性**：写在开始标签里的额外信息，如 `lang="zh-CN"`、`charset="UTF-8"`，格式是 `名字="值"`。

**从现在起，你的工作循环就是**：改代码 → 保存（Ctrl+S）→ 回浏览器刷新（F5）。看不到变化就先确认保存了、再 Ctrl+Shift+R 硬刷新（浏览器会缓存旧版）。这个循环一天会做几十次。

---

## 第 3 章 给网页穿衣服：CSS

### 3.1 CSS 写在哪

三种写法：**外部文件**、`<style>` 内嵌、标签上 `style="..."`。因为我们的目标是单文件，所以用 `<style>`，放在 `<head>` 里：

```html
<style>
  body { background: #FFFAF3; color: #342F3C; }
  h1 { color: #B4463C; }
</style>
```

一条 CSS 规则 = **选择器 + 一堆「属性: 值」**：`body` 选中 `<body>` 标签，大括号里说「背景奶油色、文字深灰」。

### 3.2 颜色与 CSS 变量

项目用的是一套温柔配色：

| 变量 | 颜色 | 用途 |
|---|---|---|
| `--paper` | `#FFFAF3` 奶油 | 背景 / 卡片 |
| `--pink` | `#F6C6D8` 柔粉 | 强调、选中态 |
| `--mint` | `#BCE7D6` 薄荷 | 点缀 |
| `--cinnabar` | `#B4463C` 朱砂 | 印章、序文标签 |
| `--ink` | 深色 | 正文 |

颜色不要到处写死，收进变量里：

```css
:root{
  --paper: #FFFAF3;
  --ink: #342F3C;
  --pink: #F6C6D8;
  --cinnabar: #B4463C;
}
.card{ background: var(--paper); color: var(--ink); }
```

`:root` 就是整个文档的根，`:` 开头的是自定义变量，用 `var(--名字)` 取用。改一处颜色，全站跟着变。

### 3.3 深浅主题：只换变量，不写两套样式

新手容易写「白天一套 CSS、黑夜一套 CSS」，其实只要**覆盖同名变量**：

```css
[data-theme="dark"]{
  --paper: #241F28;
  --ink: #F3EDE6;
}
```

配合一行 JS 切换：

```js
document.documentElement.dataset.theme = "dark";
```

组件里始终只写 `var(--paper)`，主题一换自动生效。**真实文件里搜** `applyTheme` / `syncThemeLabel` 能看到完整版（还带本地记忆）。

### 3.4 布局：flex 与 grid

- **flex**：一维排列，一排或一列。导航栏、按钮组用它。
- **grid**：二维网格，做卡片墙。

项目里站点卡片墙用的是这一行（新手看不懂没关系，先记住「列数自动算」）：

```css
.site-grid{
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 150px), 1fr));
  gap: 10px;
}
```

意思是：每列至少 150px，容器够宽就自动多塞几列，每列等宽；容器比 150px 还窄时退化成一列，**永远不会横向溢出**。这是手机适配最省心的一招。

### 3.5 响应式：@media

```css
@media (max-width:960px){
  .nav{ display:none; }      /* 窄屏藏起横向导航，换成菜单按钮 */
}
@media (max-width:640px){
  .form{ flex-direction:column; }
}
```

读作「当视口宽度 ≤960px 时，应用大括号里的规则」。项目主要用 960px 和 640px 两个断点。

> **一条新手必须知道的规则**：同样的选择器，**写在后面的赢**。第 10 章的坑表会再讲一次，本项目就被它坑过一次。

---

## 第 4 章 让网页动起来：JavaScript

### 4.1 <script> 与控制台

JS 写在 `<script>` 标签里，通常放在 `</body>` 前面（这样 HTML 已经加载完，才能找到元素）：

```html
<script>
  console.log("页面加载完了");
</script>
```

保存刷新，按 F12 看 Console，会打印出这句话。`console.log()` 是你最好的调试朋友。

### 4.2 四个基本语法

```js
const name = "安可屋";            // 常量：不再改的值
let count = 0;                    // 变量：可以改
const sites = ["MDN", "GitHub"];  // 数组：一串值，用 [0] 取第一个
const site = { id: 1, name: "MDN", cat: "web" };  // 对象：用 .名字 取属性

function greet(x){ return "你好，" + x; }   // 函数：一段可复用的代码
const html = `<h1>${greet(name)}</h1>`;    // 模板字符串：反引号包住，${} 里塞变量
```

本项目大量使用**数组 + 对象 + 模板字符串**，因为「把数据变成 HTML」就是它们的组合。

### 4.3 DOM 三板斧

DOM = 浏览器把 HTML 变成的一棵对象树，JS 靠它改页面：

```js
// 1. 找到元素
const grid = document.getElementById("site-grid");
// 2. 改内容
grid.innerHTML = "<p>新的内容</p>";
// 3. 监听事件
document.getElementById("theme-btn").addEventListener("click", () => {
  console.log("被点了");
});
```

`addEventListener("事件名", 函数)`：事件名常见的有 `click`（点击）、`input`（输入）、`keydown`（按键）、`resize`（窗口变化）、`touchstart/move/end`（手指触摸）。

### 4.4 一个必须养成的安全习惯：转义

把数据拼进 `innerHTML` 前，先转义特殊字符，否则内容里的 `<` 会被当成标签，页面错乱甚至有安全风险：

```js
function esc(s){
  return String(s).replace(/[&<>"']/g, c => ({
    "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;", "'":"&#39;"
  }[c]));
}
```

真实文件里搜 `function esc(` 就是这一份，所有渲染函数都走它。

---

## 第 5 章 最重要的思想：数据驱动

这是整个项目的地基，也是新手和「会写网页」的分水岭。

### 5.1 内容写成数组

不要把 586 个站点手写进 HTML，而是写成数据：

```js
const SITES = [
  { id:1, name:"MDN", host:"developer.mozilla.org",
    url:"https://developer.mozilla.org", cat:"web", icon:"M",
    zh:{ tag:"Web 技术文档", intro:"查 HTML、CSS、JS 的第一站。" },
    en:{ tag:"Web docs", intro:"The first stop for HTML, CSS and JS." } },
  // ... 后面还有 585 条
];
```

一条站点就是一个对象，`zh` / `en` 各放一套介绍，这样中英文切换不用写两份页面。

### 5.2 用渲染函数把数组变成 HTML

```js
function renderSites(){
  const grid = document.getElementById("site-grid");
  grid.innerHTML = SITES.map(s => `
    <div class="site-card" data-id="${s.id}">
      <span class="site-icon">${esc(s.icon)}</span>
      <a class="site-name" href="${esc(s.url)}" target="_blank" rel="noopener noreferrer">${esc(s.name)}</a>
      <p>${esc(s.zh.tag)}</p>
    </div>`).join("");
}
renderSites();
```

`SITES.map(...)` 把每条数据变成一段 HTML 字符串，`.join("")` 拼成一整块，一次塞进 `grid.innerHTML`。

### 5.3 一个能跑的完整小例子

把下面整段存成 `index.html` 双击打开，你会看到三张卡片——这就是整个网站的雏形：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>迷你安可屋</title>
<style>
  :root{ --paper:#FFFAF3; --ink:#342F3C; --pink:#F6C6D8; }
  body{ background:var(--paper); color:var(--ink); font-family:system-ui,sans-serif; padding:24px; }
  h1{ color:#B4463C; }
  .grid{ display:grid; grid-template-columns:repeat(auto-fill,minmax(min(100%,150px),1fr)); gap:10px; }
  .card{ background:#fff; border:1px solid var(--pink); border-radius:14px; padding:14px; }
  .card a{ color:var(--ink); font-weight:700; text-decoration:none; }
  .card p{ font-size:12px; opacity:.7; }
</style>
</head>
<body>
  <h1>迷你安可屋</h1>
  <div class="grid" id="grid"></div>
<script>
  const SITES = [
    { name:"MDN", url:"https://developer.mozilla.org", tag:"Web 技术文档" },
    { name:"GitHub", url:"https://github.com", tag:"代码托管" },
    { name:"ECDICT", url:"https://github.com/skywind3000/ECDICT", tag:"英汉词典" }
  ];
  function esc(s){ return String(s).replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c])); }
  document.getElementById("grid").innerHTML = SITES.map(s => `
    <div class="card">
      <a href="${esc(s.url)}" target="_blank" rel="noopener noreferrer">${esc(s.name)}</a>
      <p>${esc(s.tag)}</p>
    </div>`).join("");
</script>
</body>
</html>
```

**为什么这样好**：加第四个站点，只要在数组里加一行；改卡片样式，只改 CSS；两者互不干扰。项目里 586 条数据、1000 首诗都是靠这套办法管起来的。

> 真实文件里搜 `const SITES = [` / `function renderSites()` / `function bindCards` 看完整版。

---

## 第 6 章 搭出四卷骨架

有了数据驱动，页面结构就只是「壳」：

成品 `<body>` 里一共 76 个 `id`，骨架是下面这 8 个区块 + 3 个浮层。先把这层壳写完整，后面每章只往里填代码：

```html
<header class="site-header">
  <div class="header-inner">
    <a class="brand" ...>...</a>
    <nav id="nav">...</nav>                     <!-- 导航链接，窄屏由 #menu-btn 开合 -->
    <div class="header-actions">
      <button id="theme-btn">...</button>       <!-- 白天 / 黑夜 -->
      <button id="lang-zh">中</button><button id="lang-en">EN</button>
      <a class="header-cta">指浪</a>            <!-- 随机一站 -->
      <button id="menu-btn">...</button>
    </div>
  </div>
  <div id="reader-progress"><div id="reader-progress-fill"></div></div>
</header>

<section id="home">                              <!-- Hero：介绍 + 四个统计锚点 -->
  <div class="search-wrap">
    <input type="text" inputmode="search" id="search-input" ...>
    <button id="search-clear">...</button>
    <div id="search-results"></div>             <!-- 搜索下拉 -->
  </div>
  <div class="hero-stats">... 586 / 06 / 1000 / 4352 ...</div>
</section>

<section id="sites">          <!-- 卷一 指浪诀 -->
  <div id="site-filters"></div><div id="site-grid"></div><div id="site-pager"></div>
</section>
<section id="tutorials">      <!-- 卷二 渡浪诀 -->
  <div id="tut-filters"></div><div id="tut-grid"></div><div id="tut-pager"></div>
</section>
<section id="poems">          <!-- 卷三 观浪诀 -->
  <div id="poem-filters"></div>
  <div id="poem-stage">       <!-- 诗笺 -->
    <div id="poem-watermark"></div><div id="poem-preface"></div>
    <div id="poem-lines"></div><div id="poem-note"></div>
    <div id="poem-title">...<span id="poem-author"></span></div>
  </div>
  <div id="poem-list"></div>
</section>
<section id="words">          <!-- 卷四 拾浪诀 -->
  <div id="word-filters"></div><div id="word-stage"><div id="word-set"></div></div>
  <div id="word-list"></div>
</section>
<section id="about">...</section>               <!-- 卷五 关于 -->
<section id="contact">                          <!-- 卷六 联系 / 推荐站点 -->
  <form id="suggest-form"><input id="suggest-input"><div id="form-msg"></div></form>
</section>
<footer>...</footer>

<div id="modal"><div id="modal-card">...</div></div>         <!-- 详情弹层 -->
<div id="pick-modal"><div id="pick-card">...</div></div>     <!-- 指浪弹卡 -->
```

几个要点：

- 用**语义标签**（`header` / `section` / `footer`），比一堆 `<div>` 好读，也对屏幕阅读器友好。
- 每个 `id` 全页唯一，JS 靠 `getElementById` 找到它，CSS 靠 `#id` 选中它，链接靠 `href="#id"` 跳过去。76 个 id 的分组见第 9 章清单。
- 空容器（如 `#site-grid`）是故意留的：内容由 JS 在打开页面时填进去。
- 每个卷都有一组「`xxx-filters` + `xxx-grid` / `xxx-stage` + 翻页或列表」；卷三、卷四多了「诗笺 / 词笺」这个当日展示位。结构统一，后面写渲染函数时四卷可以互相照抄。

---

## 第 7 章 一个一个加功能

每节都是「思路 → 最小代码 → 为什么」，并给出真实文件里的定位关键字。

### 7.1 收藏：localStorage

浏览器自带一个小小的本地仓库，关掉浏览器也还在：

```js
localStorage.setItem("saved", JSON.stringify([1, 2, 3]));
const saved = new Set(JSON.parse(localStorage.getItem("saved") || "[]"));
```

项目把收藏的**条目 id** 存成数组，键名统一 `oncvo-v2-` 开头（如 `oncvo-v2-saved-sites`）。读取时按当前数据里的合法 id 过滤一遍，所以**删掉某个条目后，旧收藏自动失效但不会报错**。真实版搜 `safeStore` / `loadIds` / `toggleBookmarkByData`。

> `localStorage` 只能存字符串，所以存数组要 `JSON.stringify`，读回来要 `JSON.parse`。

### 7.2 中英双语：字典 + data-i18n

思路：所有界面文案收进一个字典，页面上只写「键名」：

```js
const I18N = {
  zh: { "nav.sites":"指浪诀", "pager.jump":"前往" },
  en: { "nav.sites":"Point the Waves", "pager.jump":"Go" }
};
let lang = "zh";
function t(key){ return I18N[lang][key] ?? key; }
```

```html
<span data-i18n="nav.sites">指浪诀</span>
```

切换语言时统一刷新：

```js
function setLang(next){
  lang = next;
  document.querySelectorAll("[data-i18n]").forEach(el => { el.innerHTML = t(el.dataset.i18n); });
}
```

还有 `data-i18n-ph`（输入框占位符）、`data-i18n-tip`（悬停提示 + 无障碍名）两种用法。`t()` 缺键时**原样显示键名**，这是故意的——一眼看出哪句漏翻。项目里中英各 163 个键，必须成对。真实版搜 `const I18N = {` / `function setLang`。

### 7.3 搜索：过滤 + 高亮

```js
const q = input.value.trim().toLowerCase();
const hits = SITES.filter(s => (s.name + s.zh.tag + s.en.tag).toLowerCase().includes(q));
```

项目把站点、教程、诗、词分成四组一起搜，下拉里点击结果会跳到对应条目。高亮有个讲究：**不要用 `innerHTML` + 正则替换**（会误伤标签和事件），项目用 `TreeWalker` 只改文本节点，把命中子串包进 `<mark class="hit-hl">`。真实版搜 `function runSearch()` / `function highlightTextNodes`。

**数据一多就要防抖**。一次搜索要遍历约 5900 条数据并重建整个下拉，每按一次键都跑一遍，手机上会明显卡顿。做法是「静默 120ms 再执行」：

```js
let searchDebounce = null;
const cancelSearchDebounce = () => { if(searchDebounce){ clearTimeout(searchDebounce); searchDebounce = null; } };
const runSearchNow = () => { cancelSearchDebounce(); runSearch(); };
input.addEventListener("input", () => {
  cancelSearchDebounce();
  searchDebounce = setTimeout(runSearch, 120);
});
```

但**别只加这一句就完事**：防抖会让结果比输入慢半拍，凡是要立刻读 `searchHits` 的地方都得先 `runSearchNow()` 同步，否则回车会跳到上一次查询的结果；`Esc`、清空按钮、点击搜索框外部则要先 `cancelSearchDebounce()`，否则下拉刚被关掉又被延时任务重新弹出来。项目里这四处都做了处理，搜 `runSearchNow` 能看到。

### 7.4 分页：按「行数」而不是固定条数

新手常写死「每页 20 条」，但宽屏一列能放 8 张卡、手机只能放 2 张，写死就会一边太空一边太挤。项目的办法：

```js
const SITE_ROWS_PER_PAGE = 6, ROWS_PER_PAGE = 4;
function pageSize(kind){
  const el = document.getElementById(kind === "site" ? "site-grid" : "tut-grid");
  const rows = kind === "site" ? SITE_ROWS_PER_PAGE : ROWS_PER_PAGE;
  return Math.max(rows, gridCols(el) * rows);   // 实测列数 × 行数
}
```

`gridCols()` 读 `getComputedStyle(grid).gridTemplateColumns` 展开后的轨道数，得到当前实际列数。**分页数完全由数据量自动决定**；窗口 resize 后 `reflowPages()` 重算并按当前页首条换算页码，不丢浏览位置。页码条由 `renderPager()` 生成，还支持输入页码直达（越界自动 clamp）。真实版搜 `function pageSize` / `function renderPager` / `function reflowPages`。

### 7.5 每日一首 / 每日三词：不需要服务器

怎么做到「每天换一条、刷新又不变」？用**日期取模**：

```js
function dayNumber(){
  const d = new Date();
  return Math.floor(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()) / 86400000);
}
const today = POEMS[dayNumber() % POEMS.length];
```

把本地日期换算成一个整数天数，除以总数取余就是下标。零请求、无需存储、跨天自动换；手动翻过之后用一个标记位记住「别再被自动覆盖」。单词是**每天三词一组**（`WORDS_PER_DAY = 3`），取的是组首词下标。真实版搜 `function dayNumber()` / `todayPoemIndex` / `todayWordIndex`。

### 7.6 弹层与「指浪」随机一站

弹层就是一个默认 `display:none` 的 `<div>`，加个 `.show` 类显示：

```js
function openPick(s){
  fillPick(s || SITES[Math.floor(Math.random() * SITES.length)]);
  document.getElementById("pick-modal").classList.add("show");
}
```

「指浪」的设计是**先弹介绍卡，由访问者决定要不要去**，不直接把人扔到外站。项目里站点卡片点整卡开介绍弹层，只有站名 / 网址是 `<a>` 直跳官网（记得加 `target="_blank" rel="noopener noreferrer"`）。真实版搜 `function openPick` / `function openModal`。

### 7.7 手机 V 手势：touch 事件

在页面空白处画一个 V 就唤起「指浪」：

```js
let pts = [];
document.addEventListener("touchstart", e => { pts = [{x:e.touches[0].clientX, y:e.touches[0].clientY}]; }, {passive:true});
document.addEventListener("touchmove",  e => { pts.push({x:e.touches[0].clientX, y:e.touches[0].clientY}); }, {passive:true});
document.addEventListener("touchend",   () => { /* 分析 pts 轨迹是不是 V */ }, {passive:true});
```

项目的判定：两笔纵向各 ≥60px、横向各 ≥40px 且同向、拐点在轨迹中段、时长 ≤1600ms、两次触发间隔 ≥2000ms 冷却；起点在链接 / 按钮 / 输入框上直接跳过，免得和点击冲突。`{passive:true}` 表示「我不拦截默认滚动」，手机才不会卡顿。真实版搜 `function enableVGesture`。

### 7.8 网站图标：内嵌 SVG data URI

标签页那个小图标不用单独文件，直接把 SVG 塞进 `<link>`：

```html
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E...%3C/svg%3E">
```

当前图案是「安可屋」的小屋：米白圆角底 + 薄荷绿屋顶 + 深灰墙体 + 朱砂小门。这样既保持单文件，又不产生额外请求。**标签页图标有缓存**，换了看不到新图时硬刷新或新开标签。

### 7.9 分类筛选、收藏与已读进度

分类条不是写死的按钮，也是数据渲染出来的：

```js
function renderSiteFilters(){
  const items = [["all", t("sites.all")], ["saved", t("sites.saved")], ...SITE_CATS.map(c => [c, t("cat."+c)])];
  document.getElementById("site-filters").innerHTML =
    items.map(([k,label]) => `<button class="chip" data-cat="${k}">${esc(label)}</button>`).join("");
}
```

点分类只改 `siteCat`、把 `sitePage` 重置为 1、再 `renderSites()`。收藏 / 已读是 5 组 `Set`，各自对应一个 `oncvo-v2-*` 的 localStorage 键，读写统一走 `loadIds` / `saveIds` / `toggleBookmarkByData` / `syncBookmarkUI`；教程额外有 `readTuts` 和 `updateProgress()` 驱动的阅读进度条（`#reader-progress-fill`）。**真实文件里搜** `renderSiteFilters` / `updateProgress` / `toggleBookmarkByData`。

### 7.10 Hero 锚点：一步到位跳内容区

原生 `<a href="#sites">` 配合 `.reveal`（`opacity:0` + 淡入）会出现「滚到位却先一片空白」。项目的 `jumpToContent(target, hash)` 先给目标及其内部 `.reveal` 加 `in` 并内联结束淡入，再算出落点（内容区顶部，距导航约 86px）滚动过去；`history.replaceState` 只在传 hash 时执行。**翻页、换首换组也复用它**，所以落点行为全站一致。配套 `heroJump(a)` 处理 Hero 四个统计锚点。**真实文件里搜** `function jumpToContent` / `function heroJump` / `function stepPoem` / `function stepWord`。

### 7.11 诗笺水印与整词缩放（两个「量出来再摆」的功能）

这两处不是写死数值，而是用 JS 读实际尺寸再定位：

- `alignWatermark(p)` 读诗笺、正文、水印三块的尺寸，按 `0.62` 系数算水印字号（手机上限 26px / 桌面 40px），让左右两列竖排繁体原帖贴着正文两侧；`resize` 时重算。
- `fitWordTerms()` 量词笺宽度，用 `transform:scale()` 把长单词整词缩到一行（避免 `collection` 被拆成 `collectio`+`n`），拉宽窗口时跟着变。

**真实文件里搜** `function alignWatermark` / `function fitWordTerms` / `.poem-watermark .wm-col`。水印四句高低错落的定稿参数见第 9 章视觉体系。

### 7.12 搜索落地与弹层「定位原文」

搜到结果点进去要落到具体条目：`gotoHit()` 关下拉、切分类、翻到该条所在页、滚动并高亮；高亮用 `highlightTextNodes()` 走 `TreeWalker` 包 `<mark class="hit-hl">`，不用正则替换 `innerHTML`。弹层的「定位原文」是**站内定位**（`viewSource()`），只有站点弹层另有「打开官网」外链。**真实文件里搜** `function gotoHit` / `function viewSource` / `function flashEl`。

### 7.13 打开页面时到底跑了什么

把前面的零件串起来，脚本末尾的初始化顺序大致是：读主题 → `applyTheme()` → 读语言 → `setLang()` → 各组 filters / grid / pager 的首次渲染 → `renderPoem()` / `renderWord()`（当日内容）→ 绑全局事件（菜单、搜索、弹层、resize、跨天检测）→ `enableVGesture()`。跨天用 `lastDayNumber` 与 `dayNumber()` 比较，变了就回到当日内容。**真实文件里搜** `const storedTheme` / `lastDayNumber` / `DOMContentLoaded`。

---

## 第 8 章 数据从哪来，怎么加内容

项目里共四张数据表，都是「对象数组」：

| 数组 | 数量 | 一条数据里有什么 |
|---|---|---|
| `SITES` | 586 | `id`、`name`、`host`、`url`、`cat`、`icon`、`zh`/`en` 的 `tag` + `intro` |
| `TUTS` | 6 | `id`、`cat`、`date`、`min`、`level`、`zh`/`en` 的 `title` + `excerpt` + `body[]` |
| `POEMS` | 1000 | `id`、`title`、`author`、`lines`（4 句）、繁体原帖 `titleT`/`authorT`/`linesT`、`authorPy`；可选 `zhNote` 等解读字段 |
| `WORDS` | 4352 | `id`、`w`（单词）、`p`/`q`（美 / 英音标）、`pos`（词性）、`m`（中文释义）、`c`（分类数组） |

**加一个站点的完整步骤**：

1. 打开 `index.html`，搜 `const SITES = [`，在数组末尾加一个对象，字段照上表填齐（`zh` 和 `en` 都要有）。
2. `cat` 用现有 20 个分类 slug 之一；要加新分类，得同时改 `SITE_CATS` 数组和双语字典里的 `cat.<新值>` 两条。
3. `id` 取当前最大值 +1，**别复用旧 id**（收藏是按 id 存的）。
4. 改 Hero 里硬编码的统计数 `586`（加教程 / 诗 / 词时同理改 `06` / `1000` / `4352`）。
5. 保存，硬刷新，看新卡片出来没有。

**两份 JSON 文件的真相**（最容易搞错的一点）：

`poems-data.json` 和 `words-data.json` **不是运行时数据源**，页面从来不读它们。它们是诗 / 词数据的独立副本，方便批量编辑和核对一致性。真正生效的是 `index.html` 里的 `const POEMS = [...]` 和 `const WORDS = [...]`。所以改诗 / 改词必须**两份同步**，改完可以用一小段脚本比对：

```python
import json, re
s = open("index.html", encoding="utf-8").read()
def arr(name):
    i = s.find("const %s = [" % name); j = s.find("\n];", i)
    return json.loads(s[s.find("[", i):j + 2])
print(arr("POEMS") == json.load(open("poems-data.json", encoding="utf-8")))
print(arr("WORDS") == json.load(open("words-data.json", encoding="utf-8")))
```

词库有许可约束，见附录。

---

## 第 9 章 完整拼装：把各章拼成一个 `index.html`

前面每章写的是零件，这章是**总装图**。按顺序做完，得到的就是仓库里那份 1.25 MB / 约 8300 行的成品。**本章不含部署**——双击打开、断网可用就是终点。

### 9.1 文件只有四段，顺序不能乱

| 段 | 内容 | 规模 |
|---|---|---|
| 1. `<head>` | `<meta charset="UTF-8">`、viewport meta、`<title>`、内嵌 SVG favicon 的 `<link>` | 几行 |
| 2. `<style>` | 40 个 CSS 变量 + 14 个分区样式 + 3 个媒体查询 | 约 700 行 |
| 3. `<body>` | 8 个区块 + 3 个浮层，共 76 个 `id`，大部分是空容器 | 约 200 行 |
| 4. `<script>` | 4 张数据表 + 双语字典 `I18N` + 63 个函数 + 事件绑定 + 初始化 | 约 7400 行（数据占大头） |

`<script>` 放 `</body>` 前；数据写在最前面，函数居中，事件绑定与初始化在最后。**不要拆成多文件**——单文件是这个项目的硬设定，断了网也能双击打开。

### 9.2 从 0 到 1 的里程碑（照做即可）

| 步 | 做什么 | 做完该看到什么 |
|---|---|---|
| 1 | 建文件夹、装 VS Code、新建 `index.html` | 空白文件 |
| 2 | 写 `<head>` + 最小 `<body>`（第 2 章） | 一句话 + 一个段落 |
| 3 | 写 `:root` 40 个变量、基础色与字体栈（第 3 章） | 奶油底、深色字 |
| 4 | 写完整 `<body>` 骨架，76 个 id 一次到位（第 6 章） | 空壳，F12 能看到结构 |
| 5 | 写 `<style>` 14 个分区（9.3 / 9.4） | 四卷版式、印章、竖排题签成形 |
| 6 | 写 3 个媒体查询（960 / 640 / reduced-motion） | 拉窄窗口自动变列、不横向溢出 |
| 7 | 写 `esc()` / `t()` / `safeStore` 等工具函数（第 4、7 章） | Console 无报错 |
| 8 | 写入 4 张数据表 + `I18N` 字典（9.8） | 数据就位，页面仍空 |
| 9 | 写 63 个函数（9.6 分模块抄写顺序） | 打开页面四卷有内容 |
| 10 | 绑事件、写初始化顺序（7.13） | 搜索、收藏、翻页、主题全部可用 |
| 11 | 按 9.9 功能对照表逐项点一遍 | 与成品行为一致 |
| 12 | 按 9.10 自检 + 第 11 章验收清单 | 收工 |

> 第 5 章那个迷你例子是第 2–9 步之前的「原理沙盒」：先在它上面把 `map + join + innerHTML` 跑通，再进总装，会顺很多。

### 9.3 CSS 完整分区清单

`<style>` 按这 14 个分区顺序写（注释标题可直接用）：

`Header` → `Hero` → `武侠点缀：朱砂印 / 竖排落款 / 卷次` → `通用筛选 / 进度` → `站点导航` → `教程` → `诗词` → `笺底繁体原帖` → `每日单词` → `About` → `推荐 / 联系` → `Footer` → `Modal` → `Responsive`

40 个变量分四类：

| 类别 | 变量 |
|---|---|
| 纸墨 / 文字 | `--cream` `--cream-2` `--paper` `--ink` `--ink-soft` `--ink-faint` `--body-ink` `--line` `--header-line` |
| 主题色 | `--pink` `--pink-soft` `--mint` `--mint-soft` `--cinnabar` `--cinnabar-soft` `--apricot` `--apricot-soft` `--lilac` `--lilac-soft` |
| 容器 / 状态 | `--canvas-bg` `--art-bg` `--glass` `--glass-solid` `--overlay` `--input-bg` `--input-border` `--letter-bg` `--letter-border` `--decor-blob` `--poem-wm` `--ok` `--bad` `--btn-bg` `--btn-fg` `--shadow` `--shadow-sm` |
| 尺寸 | `--maxw` `--radius-sm` `--chip-h` `--chip-gap` |

深浅主题靠 `[data-theme="dark"]` 覆盖同名变量，组件里只写 `var(--xxx)`。3 个媒体查询：`max-width:960px`（导航折起、三列诗/词列表、输入框 16px + `transform:scale(.78)`）、`max-width:640px`（间距、字号、单列）、`prefers-reduced-motion:reduce`（关动画）。

### 9.4 视觉体系：武侠风落在哪几行 CSS

| 元素 | 关键字 | 要点 |
|---|---|---|
| 朱砂印章 | `.hero-seal` | 朱砂底、反白字，`960px` 以下缩小位移 |
| 竖排题签 / 卷次 | `.eyebrow::after`、`.v-sign` | 中文「卷一…卷六」/ 英文 `VOL. I…VI` 两套规则必须一起改；`.v-sign` 窄屏隐藏 |
| 纸纹与玻璃 | `--glass` / `--cream-2` / 背景色块 | 吸顶栏半透明、卡片纸底 |
| 诗笺水印 | `.poem-watermark` / `.wm-col` | 繁体原帖竖排，左右各两句，`font-family` 以行楷 / 隶书 / 楷体回退，字号由 `alignWatermark()` 实测 |
| 水印四句错落 | `.wm-col span` | 位移挂在 `span`：第 1 句 `-16px`（最高）、第 3 句 `-6px`、第 2 句 `+4px`、第 4 句 `+16px`（最低）；**不是逐级下降**，第 3 句介于 1、2 之间，提示从右往左读。列本身只保留 `rotate(-5deg)` |
| 诗序 | `.poem-preface` | 不透明 `--paper` 纸底压住水印保可读 |
| 内嵌图标 | `data:image/svg+xml` | 米白圆角底 + 薄荷屋顶 + 深灰墙体 + 朱砂小门 |

### 9.5 HTML 完整结构：76 个 id 分组

| 组 | id |
|---|---|
| 全局 / 头 | `nav` `menu-btn` `theme-btn` `lang-zh` `lang-en` `reader-progress` `reader-progress-fill` |
| 搜索 | `search-input` `search-clear` `search-results` |
| 卷一 | `site-filters` `site-grid` `site-pager` |
| 卷二 | `tut-filters` `tut-grid` `tut-pager` |
| 卷三 | `poem-filters` `poem-stage` `poem-watermark` `poem-preface` `poem-lines` `poem-note` `poem-title` `poem-author` `poem-today` `poem-count` `poem-prev` `poem-next` `poem-random` `poem-save` `poem-render` `poem-list` |
| 卷四 | `word-filters` `word-stage` `word-set` `word-today` `word-count` `word-prev` `word-next` `word-random` `word-list` |
| 关于 / 联系 | `progress-fill` `progress-text` `suggest-form` `suggest-input` `form-msg` |
| 详情弹层 | `modal` `modal-card` `modal-close` `modal-save` `modal-badge` `modal-date` `modal-title` `modal-host` `modal-body` `modal-source` `modal-visit` `modal-end` |
| 指浪弹卡 | `pick-modal` `pick-card` `pick-close` `pick-badge` `pick-title` `pick-host` `pick-body` `pick-go` `pick-reroll` `pick-skip` `pick-end` |

### 9.6 JS 完整清单：63 个函数按模块写

| 模块 | 函数 |
|---|---|
| 工具 | `t` `esc` `safeStore` `readStore` `saveIds` `loadIds` `hay` `docBlocks` |
| 主题 / 语言 | `applyTheme` `syncThemeLabel` `setLang` |
| 收藏 / 进度 | `toggle` `savedSet` `saveKey` `bmLabel` `toggleBookmarkByData` `syncBookmarkUI` `syncModalSave` `updateProgress` |
| 日期 | `dayNumber` `todayPoemIndex` `todayWordIndex` `todayLabel` |
| 分页 | `gridCols` `pageSize` `reflowPages` `renderPager` |
| 卷一 / 卷二 | `renderSiteFilters` `renderSites` `renderTutFilters` `renderTuts` `bindCards` |
| 卷三 | `poemPool` `renderPoemFilters` `renderPoem` `alignWatermark` `stepPoem` |
| 卷四 | `wordPool` `renderWordFilters` `wordGroup` `fitWordTerms` `wordItemHTML` `renderWord` `showWord` `stepWord` |
| 弹层 | `siteGuideHTML` `poemModalHTML` `fillModal` `openModal` `closeModal` `flashEl` `viewSource` |
| 搜索 | `searchHay` `runSearch` `gotoHit` `highlightTextNodes` |
| 指浪 | `randomSite` `fillPick` `openPick` `closePick` |
| 导航 / 手势 | `jumpToContent` `heroJump` `enableVGesture` |

写的时候按「工具 → 状态 → 渲染 → 事件」的顺序，函数之间只依赖前面已定义的名字，就不会出现 `undefined`。

### 9.7 状态、常量与事件

| 类别 | 值 |
|---|---|
| 常量 | `WORDS_PER_DAY = 3`、`ROWS_PER_PAGE = 4`（渡浪诀）、`SITE_ROWS_PER_PAGE = 6`（指浪诀）、`TUT_CATS`、`WORD_CATS`、`MONTHS_EN` |
| 分类 / 页码状态 | `siteCat` `tutCat` `poemCat` `wordCat`、`sitePage` `tutPage`、`siteAnchor` `tutAnchor` `wordAnchor`、`lastSiteSize` `lastTutSize` |
| 当日标记 | `poemIsToday` `wordIsToday` `currentPoem` `lastDayNumber` `lastPoemObj` |
| 弹层 / 搜索状态 | `modalKind` `modalId` `pickSite` `searchHits` |
| 收藏集合 | `savedSites` `savedTuts` `savedPoems` `savedWords` `readTuts`（5 组 `Set`） |
| 其他 | `lang` `reflowTimer` `io`（IntersectionObserver） |

50 处 `addEventListener` 分散在：全局（菜单 / 主题 / 语言 / 搜索输入 / resize / 点击空白 / 键盘）、各卷渲染函数内（动态生成的卡片、chips、翻页按钮每次重建后重绑）、弹层与手势。动态元素用「重建后重新绑定」，或用 `document` 级委托（`focusout` 就是）。

### 9.8 数据与语料的完整准备

| 数据 | 量 | 从哪来 |
|---|---|---|
| `SITES` | 586 | 旧导航站 `bookmarks.json` 迁入，中英介绍逐条撰写；原 20 个中文分类映射为英文 slug，字典 `cat.<slug>` 中英各一条 |
| `TUTS` | 6 | 手写，偏前端 / 静态站点，含 `body[]` 段落与示例代码 |
| `POEMS` | 1000 | 《全唐诗》绝句，含繁体原帖字段与部分解读 |
| `WORDS` | 4352 | CodeVocab 三份词表去重合并，详见附录许可 |

`I18N.zh` / `I18N.en` 各 **163 个键**，必须成对；页面用 `data-i18n` / `data-i18n-ph` / `data-i18n-tip` 三种写法引用，`t()` 缺键时原样显示键名便于查漏。`poems-data.json` / `words-data.json` 是内嵌数组的**编辑与校验副本**，页面不读它们，改诗改词要两份同步（比对脚本见第 8 章）。

### 9.9 功能 → 实现 → 验收 对照表

| 功能 | 实现关键字 | 怎么验 |
|---|---|---|
| 四卷内容展示 | `renderSites` / `renderTuts` / `renderPoem` / `renderWord` | 打开页面四卷都有内容 |
| 分类筛选 / 收藏 / 已读 | `renderSiteFilters` / `toggleBookmarkByData` / `updateProgress` | 切分类、收藏后刷新仍在 |
| 分页 + 指定页跳转 | `pageSize` / `renderPager` / `reflowPages` | 窄到两列出现第 2 页，输页码直达 |
| 中英双语 | `I18N` / `setLang` / `data-i18n` | 切 EN 无键名残留 |
| 深浅主题 | `applyTheme` / `[data-theme="dark"]` | 两套配色都正常、刷新记忆 |
| 全局搜索 + 高亮 + 落地 | `runSearch` / `highlightTextNodes` / `gotoHit` | 搜中文诗显示中文题，点结果落到条目 |
| 详情弹层 / 定位原文 | `openModal` / `viewSource` | 三类弹层都能关窗并滚到条目 |
| 指浪随机一站 | `openPick` / `randomSite` | 先弹介绍卡，由访问者决定去不去 |
| 每日一首 / 每日三词 | `dayNumber` / `todayPoemIndex` / `todayWordIndex` | 刷新不变、跨天自动换 |
| Hero 统计锚点 | `jumpToContent` / `heroJump` | 点数字直达内容区、卷标题不露 |
| 诗笺水印 / 长词整词缩放 | `alignWatermark` / `fitWordTerms` | 多个宽度下水印不压正文、长词不拆行 |
| 手机 V 手势 | `enableVGesture` | 空白处画 V 唤起指浪，普通滚动不误触 |
| 吸顶导航 / 阅读进度 | `.site-header` / `updateProgress` | 滚动时进度条跟着走 |
| 零外部请求 | 全文件 | F12 Network 只有 `index.html` 本身 |

### 9.10 组装自检

- [ ] `<head>` 里 viewport meta 是 `width=device-width, initial-scale=1.0`，没有 `maximum-scale` / `user-scalable`
- [ ] `<style>` 是一个块、`<script>` 是一个块、都在 `index.html` 里
- [ ] F12 Console 无红字；Network 面板没有第二条例外请求
- [ ] `I18N.zh` 与 `I18N.en` 键数相同（163）
- [ ] 四张数据表与两份 JSON 副本一致（第 8 章脚本）
- [ ] 76 个 id 无重复；`#` 锚点都能跳到
- [ ] 325–640px 各档宽度不横向溢出；输入框聚焦不放大
- [ ] `prefers-reduced-motion` 开启时动画关闭

---

## 第 10 章 新手最常踩的坑

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 改了代码刷新没变化 | 浏览器缓存 | Ctrl+Shift+R 硬刷新；确认文件已保存 |
| 中文变成乱码 | 文件不是 UTF-8，或少了 `<meta charset="UTF-8">` | VS Code 右下角选 UTF-8，检查 meta |
| 代码突然全失效、Console 一片红 | 少了括号 / 引号，或用了中文标点 `，` `"` | 看 Console 报的第几行；代码里只用英文半角符号 |
| 双击打开是记事本 | 扩展名被隐藏，实际是 `index.html.txt` | 打开「文件扩展名」显示，重命名 |
| 手机上整页被缩小 / 输入框一点就放大还不缩回 | 少了 viewport meta；**iOS Safari 输入框 computed `font-size` <16px 时聚焦会自动放大，失焦后常不缩回** | 加 viewport meta；**根治办法就是让输入框计算字号 ≥16px**（iOS 只认这个值，桌面 DevTools 的手机模拟不触发，必须真机验）。想保住小巧视觉，用 `transform:scale()` 只缩渲染——**它不改变计算字号；`zoom` 会**，用 zoom 等于把判定值又降回 12.5px。也别指望 JS 改 viewport：放大发生在 `focus` 事件之前，新版 iOS 还会拦截异步改 meta。本项目在 960px 断点里给 `.pg-input` 设 16px + `transform:scale(.78)`，布局宽放大到 64px 再用负 margin 抵消偏移，视觉回到 12.5px / 50px |
| CSS 写了却没生效 | **同特异性的规则，后面的覆盖前面的** | 把新规则放到基础规则之后，或提高选择器精确度。本项目 960px 断点里的 16px 规则就特意放在 `.form input{ font-size:14px }` 之后 |
| 手机出现横向滚动条 | 某列宽写死、容器装不下 | 用 `auto-fill + minmax(min(100%,150px),1fr)` 让列数自适应 |
| 拼数据进页面后结构错乱 | 内容里有 `<` `&` 未转义 | 统一走 `esc()` |
| 页面一片空白但 Console 没报错 | JS 在元素加载前就执行了 | `<script>` 放 `</body>` 前，或等 `DOMContentLoaded` |
| 数据一多，搜索框打字发卡、下拉闪动 | 每按一次键就遍历全量数据并重建下拉 | 120ms 防抖；**并且**回车 / 清空 / Esc / 点外部要取消或立即执行延时任务，否则回车会跳到旧结果、下拉关了又被弹出来 |

> **调试顺序记住**：F12 → Console 看红字 → 回到报错行 → 改 → 保存 → 硬刷新。八成问题到这一步就解决了。

---

## 第 11 章 验收：怎么知道自己写对了

按顺序勾一遍：

- [ ] 双击 `index.html` 能打开，F12 Console 没有红字
- [ ] 改一行文字、保存、硬刷新，页面跟着变（说明工作循环通了）
- [ ] 在数组里加一条数据，页面多一张卡（说明数据驱动通了）
- [ ] 把窗口拉窄到手机宽度，卡片自动变少列、没有横向滚动条
- [ ] 点主题切换，白天 / 黑夜两套颜色都正常
- [ ] 切「中 / EN」，界面文案全部跟着换，没有出现 `nav.xxx` 这种键名
- [ ] 收藏一个条目、刷新页面，收藏还在
- [ ] 搜索一个关键词，下拉有结果、点进去能落到对应内容；连打一串字符不卡顿，回车落到的是当前输入的结果
- [ ] 数据多到一屏放不下时，翻页 / 输入页码都能跳
- [ ] 卷三每日一首、卷四每日三词，刷新不变、手动翻过也不会被自动覆盖
- [ ] 点站点卡片开介绍弹层、点站名或网址才直接跳官网；弹层「定位原文」能滚到条目并高亮
- [ ] 「指浪」弹卡给的是介绍卡而非直接跳外站；四个 Hero 统计数点一下直达内容区
- [ ] 中文搜诗默认中文题，只有命中英文题名才显示英文
- [ ] 诗笺水印左右错落不压正文；拉宽 / 缩窄窗口时长单词仍整词一行
- [ ] 手机在空白处画 V 能唤起指浪，普通滚动 / 对勾不误触
- [ ] F12 Network 里除 `index.html` 本身没有别的请求；`I18N.zh` / `en` 键数相同
- [ ] 手机上点输入框不会整页放大不缩回

想再稳一点，可以用一行命令检查 JS 语法（需要装 Node.js，可选）：

```bash
node --check _check.js
```

（`_check.js` 是把 `<script>` 里的内容单独抽出来的临时文件，抽法见第 8 章那段 Python 的思路，把内容写成文件即可。）

---

## 第 12 章 学完这些，下一步

你已经走完了最难的一段：从空文件夹到一个真的能用的网站。之后想继续深入，可以顺着这些方向：

- **拆文件**：把 CSS / JS / 数据拆成独立文件，理解浏览器怎么加载它们（也就明白本项目为什么坚持不拆）。
- **版本管理**：学会记录每次改动、随时回到上一版。
- **把自己的网页放到网上**：静态网页的发布方式很多，属于下一步的话题。
- **再学框架**：等你能徒手写出这个站，Vue / React 解决的是什么问题，你会一眼看懂。

但别急着跳。把第 5 章那个小例子改到顺手，比多看三个框架教程有用。

---

## 附录：词库来源与许可（重新分发本站点时请保留本节）

### 为什么是 4352 词

项目最终采用 **CodeVocab**（`github.com/wjt2018/codevocab`，MIT）的 `wordbooks/cet4.json` / `business.json` / `programmer.json`，按单词小写去重合并（跨分类的词收进多个分类），得到 **4352 词**：四级、商务、编程三类。`p`（美音）取 `phonetic_us`、`q`（英音）取 `phonetic`、`m` 取 `meaning`，只做去零宽字符与 trim，**不改写原文字面**。

| 内容 | 来源 | 许可 |
|---|---|---|
| 词表 / 分类 | CodeVocab `wordbooks/*.json` | MIT |
| 中文释义、英式音标 | ECDICT | MIT |
| 美式音标 | CMUdict | BSD 风格 |

选词库时**不要换成来源不明或 GPL 系词表**，会有许可风险。

### MIT 许可文本（CodeVocab）

```
MIT License

Copyright (c) 2026 CodeVocab authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

ECDICT 同为 MIT（随 CodeVocab 仓库附 `ECDICT-LICENSE.txt`）；CMUdict 为 BSD 风格许可（随仓库附 `CMUDICT-LICENSE.txt`）。**重新分发本站点时请保留本节**，以满足「保留版权与许可声明」的要求。
