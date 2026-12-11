# 从 0 到 1 写出 ONCVO 安可屋

> 写给大一新生的第一份网页实战笔记。零基础、不装环境、不学框架，一台电脑 + 一个编辑器 + 一个浏览器就能做出完整网站。

---

## 写在前面：这门课要做什么

**终点**：做出一个叫「ONCVO 安可屋」的个人网站——四卷内容、能搜索、能收藏、能切中英文和白天黑夜、手机上也好看，而且**只用一个 `index.html` 文件**，双击就能打开，断网也能用。

**学完你会**：知道网页是怎么由 HTML / CSS / JS 三块拼起来的；能自己从空文件夹写出一个能跑的网站；能看懂项目里那份 1.25 MB、约 8300 行的 `index.html` 是怎么长出来的。

**先说清楚一件事**：这份教程带你写出的是**能跑起来的缩小版**，并把每个功能背后的原理讲透。仓库里的 `index.html` 是同一套做法、加了真实数据（586 个站点、1000 首诗、4352 个单词）之后长到 8300 行的结果。教程每一步都会告诉你「在真实文件里搜哪个关键字能找到对应实现」，学完就能接着读真代码。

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

> **一条新手必须知道的规则**：同样的选择器，**写在后面的赢**。第 9 章会讲这个坑，本项目就被它坑过一次。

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

```html
<header class="site-header">   <!-- 吸顶导航栏：品牌、导航、主题 / 语言 / 指浪按钮 -->
  ...
</header>

<section id="home">            <!-- Hero：一句话介绍 + 四个统计数 -->
  ...
</section>

<section id="sites">           <!-- 卷一 指浪诀 -->
  <div id="site-filters"></div>  <!-- 分类条 -->
  <div id="site-grid"></div>     <!-- 卡片墙，由 renderSites() 填 -->
  <div id="site-pager"></div>    <!-- 分页条 -->
</section>

<section id="tutorials">...</section>  <!-- 卷二 -->
<section id="poems">...</section>      <!-- 卷三，内有 #poem-stage 诗笺 -->
<section id="words">...</section>      <!-- 卷四，内有 #word-stage 词笺 -->

<div id="modal"></div>          <!-- 详情弹层 -->
<div id="pick-modal"></div>     <!-- 「指浪」随机弹卡 -->
<footer>...</footer>
```

几个要点：

- 用**语义标签**（`header` / `section` / `footer`），比一堆 `<div>` 好读，也对屏幕阅读器友好。
- 每个 `id` 全页唯一，JS 靠 `getElementById` 找到它，CSS 靠 `#id` 选中它，链接靠 `href="#id"` 跳过去。
- 空容器（如 `#site-grid`）是故意留的：内容由 JS 在打开页面时填进去。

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

## 第 9 章 新手最常踩的坑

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

> **调试顺序记住**：F12 → Console 看红字 → 回到报错行 → 改 → 保存 → 硬刷新。八成问题到这一步就解决了。

---

## 第 10 章 验收：怎么知道自己写对了

按顺序勾一遍：

- [ ] 双击 `index.html` 能打开，F12 Console 没有红字
- [ ] 改一行文字、保存、硬刷新，页面跟着变（说明工作循环通了）
- [ ] 在数组里加一条数据，页面多一张卡（说明数据驱动通了）
- [ ] 把窗口拉窄到手机宽度，卡片自动变少列、没有横向滚动条
- [ ] 点主题切换，白天 / 黑夜两套颜色都正常
- [ ] 切「中 / EN」，界面文案全部跟着换，没有出现 `nav.xxx` 这种键名
- [ ] 收藏一个条目、刷新页面，收藏还在
- [ ] 搜索一个关键词，下拉有结果、点进去能落到对应内容
- [ ] 数据多到一屏放不下时，翻页 / 输入页码都能跳
- [ ] 手机上点输入框不会整页放大不缩回

想再稳一点，可以用一行命令检查 JS 语法（需要装 Node.js，可选）：

```bash
node --check _check.js
```

（`_check.js` 是把 `<script>` 里的内容单独抽出来的临时文件，抽法见第 8 章那段 Python 的思路，把内容写成文件即可。）

---

## 第 11 章 学完这些，下一步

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
