# ONCVO 安可屋 · 网站设计与维护说明

> 适用版本：2026-12-04 交付版（2026-12-04 晚间合并旧「指浪诀」导航站 586 条收录，并补齐 V 手势 / favicon / 水印错落 / Pages 部署）
> 交付物：`index.html`（单文件，约 1.25 MB / 约 8300 行）、`poems-data.json`（约 356 KB / 1000 首）、`words-data.json`（约 509 KB / 4352 词）
> 阅读对象：接手维护的人。不需要构建工具、不需要装依赖，一个文本编辑器 + 一个浏览器就够。
> **行号会漂移，不要照行号找**；统一用「定位关键字」在文件里搜索。
> **数据来源**：指浪诀板块的 586 条站点由旧导航站 `bookmarks.json` 迁入，每条中英介绍逐条撰写；原 20 个中文分类映射为英文 slug，字典键 `cat.<slug>` 中英各一条。

---

## 1. 这是什么

一个**纯静态单文件网站**，内容是四卷：

| 板块 | 中文名 | 英文名（定稿，勿改） | 内容 |
|---|---|---|---|
| 网站分享 | 指浪诀 | Point the Waves | 586 个收录站点，20 个分类，每个一两句介绍 |
| 技术教程 | 渡浪诀 | Cross the Waves | 6 篇偏前端 / 静态站点的小教程 |
| 诗词分享 | 观浪诀 | Watch the Waves | 1000 首《全唐诗》绝句，每日一首 |
| 每日单词 | 拾浪诀 | Gather the Waves | 4352 词内嵌词库，每日三词一组 |

站点定位是**轻量分享**：常用、有趣、好用的各类网站，有一些介绍就行。**不做**每个站点一页的「食用指南」（上手步骤 / 窍门 / 坑 / 适合与不适合 / 替代站点），这类内容已全部移除。

**卷号**（CSS `.eyebrow::after`，中英两套规则必须一起改）：指浪诀=卷一 / 渡浪诀=卷二 / 观浪诀=卷三 / **拾浪诀=卷四** / 关于=卷五 / 联系=卷六；英文对应 `VOL. I` … `VOL. VI`。曾漏掉 `#words` 的中文规则，导致「关于」错占卷四，别再漏。

外加：中英双语、全局搜索、收藏 / 已读 / 阅读进度、**站点与教程分页**、深浅主题、手机适配、武侠风视觉（印章、竖排题签、朱砂色）、以及「指浪」按钮——随机抽一个收录站，**先弹介绍卡片，由访问者决定是否前往**；手机端还可在页面空白处**手画一个 V 手势**唤起同一个「指浪」弹卡（见 2.11）；**站点卡片点整卡开介绍弹层、点站名标题或网址才直接跳官网**，不再有底部「看介绍 / 打开官网」按钮。站点图标（favicon）是内嵌的 SVG data URI，不请求外部文件（见 2.1）。

**不是什么**：不是博客系统，没有后台、没有数据库、没有登录、没有评论、没有跨设备同步、没有任何网络请求。联系表单只在页面内给一句反馈，不发送也不保存数据。单词模块也**不调用任何在线词典 API**。

---

## 2. 设计思路与硬性要求

这些是当初定的规矩，改之前请先理解「为什么」，否则很容易把站点改坏。

### 2.1 单文件 · 零外部请求

所有 HTML / CSS / JS / 数据都内嵌在 `index.html` 里。页面加载时：

- 无 CDN、无远程字体、无远程图片、无统计 / 追踪脚本
- 无 `fetch()` / `XMLHttpRequest` / `@import`
- 站点图标（favicon）是 `<head>` 里那行 `<link rel="icon" href="data:image/svg+xml,...">` 的**内嵌 SVG**（米白圆角底 + 薄荷屋顶 + 深灰墙体 + 朱砂小门，即「安可屋」的小屋图形），**不读任何 .ico / .svg 文件**。要换图标就改这行 data URI；别拆成外部文件，也别在浏览器里看到旧图标就以为没改——标签页 favicon 有缓存，强刷或新开标签才更新。
- 站点外链只是静态 `<a>`，**只有访问者点击才打开**，且统一带 `target="_blank" rel="noopener noreferrer"`

理由：双击 `index.html` 就能离线打开，丢到任意静态托管也能跑，不依赖第三方服务是否活着、不产生隐私外发。

> **`poems-data.json` 与 `words-data.json` 都不是运行时数据源**，页面从不读取它们。它们是诗 / 词数据的独立副本，供批量编辑和一致性校验用。真正生效的是 `index.html` 里的 `const POEMS = [...]` 与 `const WORDS = [...]`。这是最容易搞错的一点。

### 2.2 一切文案走双语字典

界面文案集中在 `I18N.zh` / `I18N.en`（各 163 个键，必须成对）。四种用法：

| 位置 | 写法 | 注入方式 |
|---|---|---|
| 静态 HTML | `data-i18n="键名"` | `innerHTML`（可带 `<br>`、`<em>` 等标签） |
| 输入框占位符 | `data-i18n-ph="键名"` | `placeholder` |
| 悬停提示 / 无障碍名 | `data-i18n-tip="键名"` | `title` + `aria-label` 一起写 |
| JS 动态文案 | `t("键名")` | 由渲染函数写入 |

`t()` 在缺键时会**原样显示键名**，这是故意的——一眼就能看出哪句漏翻了。内容数据（`SITES` / `TUTS`）也各自带完整的 `zh` / `en` 两个对象；`WORDS` 的释义是原词表自带的**中文**，英文界面下标签写作 `Chinese gloss`，不是英译。

### 2.3 本地交互的边界

收藏、已读、语言、主题存在浏览器 `localStorage`，键名固定为：

| 键 | 内容 |
|---|---|
| `oncvo-v2-saved-sites` | 收藏的站点 id 数组 |
| `oncvo-v2-saved-tuts` | 收藏的教程 id 数组 |
| `oncvo-v2-saved-poems` | 收藏的诗 id 数组 |
| `oncvo-v2-saved-words` | 收藏的词 id 数组 |
| `oncvo-v2-read-tuts` | 已读教程 id 数组 |
| `oncvo-lang` | `zh` / `en` |
| `oncvo-theme` | `light` / `dark` |

读的时候会按当前数据里的合法 id 白名单过滤（`loadIds`），所以**删掉某个条目后，旧收藏会自动失效但不报错**。首次访问主题跟随系统 `prefers-color-scheme`。

### 2.4 文案与命名的红线

- 关于区品牌引语是定稿，不要改写、不要引申词源：
  - 中文：`<em>安，可屋；安可，屋</em>。屋里，寻常日子慢慢过，顺手记下；再看时，光已不同。`
  - 英文：`At ease, it earns the name house; at ease and pleasing, it is a house.`（前半句保留原样，后面衔接也勿重写）
  - 不要解释成 encore /「再来一次」，不要提 ONC 之类的缩写来历。
- 四个功法名用「诀」，中文名与英文名见第 1 节表格，**不要用拼音**（`Zhi Lang Jue` 之类已弃用）。「拾浪诀」对应「每日单词」，不是「每日记单词」。
- 站点分享保持轻量：不要重新加回「食用指南 / 快速上手 / 进阶技巧 / 常见坑 / 替代站点」这类长文。
- 四卷用「诀」字辈并各自占一卷；加新板块要同步补卷号（中英两套 `::after`），不要让「关于」顺位错位。
- 考据不编造：可核的典故才写进解读，不确定就留字面或模糊意译，不下断言。
- 已被否掉的强调文案不要写回来：例如「避开课本里最常见的那些」。

### 2.5 诗词的规矩

- 1000 首冷门绝句，**正文简体**（`lines`），**繁体原帖**保留在 `titleT` / `authorT` / `linesT`，只用于笺底书法水印。
- 每日一首按本地日历日确定性选：`dayNumber() % 1000`，刷新不变、跨天自动换（每 60 秒检查一次）；手动翻过之后不再被自动覆盖。
- 三个筛选（全部 / 有解读 / 收藏）**统一显示 6 首窗口**，「上一首 / 下一首 / 随手一首」在**当前筛选池内**循环，否则后面的诗到不了。标签「有解读 · 60」是**解读总数**，不是展示条数。**这三个按钮（`stepPoem()` 与随手一首处理器）在 `renderPoem()` 后都会调 `jumpToContent("#poem-stage")` 滚回诗笺顶部**：工具条在诗笺下方，不滚的话换了首也看不见新内容；落点与 Hero 锚点一致（卷标题不露，见 2.10）。
- 解读逐首手写，不批量硬凑；没有 `zhNote` 的诗自动隐藏解读区。目前前 60 首配了解读。
- 作者拼音 `authorPy` 全 1000 首齐全；异体字保留原字形、读音依本字考订（如「张𧏖」→ `Zhāng Pín`）。
- 3 首带长诗序（#166 / #360 / #810）：`title` 完整原题一字不动，另加 `titleShort` + `preface`，页面显示短题 + 小字序文模块，完整原题在标题悬停时可查。其余长题（组诗编号、乐章名）**不拆**。

### 2.6 每日单词的规矩

- 词库 `WORDS` 内嵌，4352 条，`id` 1–4352 连续。字段见 5.4。
- **每天三词一组，不是一词**（`WORDS_PER_DAY = 3`）。`todayWordIndex()` 用 `dayNumber() % ceil(4352/3)` 取不重叠的组号再乘 3，返回**组首词索引**，约 1451 天一轮；`wordIsToday` 与 `poemIsToday` 各自独立，手动翻过的不被跨天覆盖。
- `wordAnchor` 是**组首词 id**（不是当前词 id）。`#word-set` 一次渲染 3 个 `.word-item`，在当前 `wordPool()` 池内从 anchor 起连续取 3 个（跨尾循环）；**每词自带独立书签**，工具条不再有统一收藏按钮。
- 「上一组 / 下一组」步进 `±WORDS_PER_DAY`，「随手一组」随机 anchor；下方 6 词窗口点某个词，就把它设为新组首词。切换分类时若 anchor 不在新池，自动落到池首。**这三个按钮（`stepWord()` 与随手一组处理器）在 `renderWord()` 后都会调 `jumpToContent("#word-stage")` 滚回词笺顶部**，否则换了组也看不见新词；落点与 Hero 锚点一致（卷标题不露，见 2.10）。搜索命中走 `showWord(id, true)` 的「精确到词 + 居中 + 高亮」，是另一套，别混用。
- 筛选（全部 / 四级 / 商务 / 编程 / 收藏）**统一显示 6 词窗口**，窗口以组首词为中心；组内三词在窗口里都会高亮（`group.some(...)`）。
- 一个词可以属于多个分类（`c` 是数组），所以四类之和大于 4352；分类标签与筛选标签共用字典键 `words.cet4` / `words.business` / `words.programmer`。
- 释义只有中文，来自原词表；**不要自行英译**。`p` 是美音、`q` 是英音，缺哪个就不渲染哪个（全库缺美音 7 条）。
- 词库有许可约束，见第 10 节；**不要**换成来源不明或 GPL 系词表。
- **搜索命中单词**走 `showWord(id, true)`：先把 `wordCat` 切回「全部」（命中词不在当前分类池时，否则会被池首词替换），再把该词设为组首，精确滚到它所在的 `.word-item`（`block:"center"`）并用 `.is-hit` 描边脉冲标出 2.4 秒；**不走详情弹层**（站点 / 教程 / 诗才走弹层）。6 词窗口内点词调用 `showWord(id)` 不带滚动。
- **命中字词高亮**：`highlightTextNodes(root, q)` 用 TreeWalker 只改文本节点、把命中子串包 `<mark class="hit-hl">`，不碰元素 / 属性 / 事件；搜索下拉、单词主笺、详情弹层三处由 `gotoHit(h, q)` 统一处理。配色用 `--cinnabar-soft` / `--cinnabar`（深浅两套都定义了）。
- **词笺宽度自适应，单词绝不从中间断行**：`.word-paper` 用 `width:min(100%,1000px)` 随容器变宽（旧版固定 `max-width:620px`，三栏每栏只剩约 147px）；`.wi-term` 是 `white-space:nowrap` + `word-break:normal`，**别加回 `word-break:break-word` / `overflow-wrap:anywhere`**，否则 `collection` 会被拆成 `collectio` / `n`。极长词由 `fitWordTerms()` 用 Range 量文本实际宽度、按可用宽度等比缩字号（下限 18px），短词保持原字号；`renderWord()` 末尾与 resize 防抖各调一次。

### 2.7 水印（最容易被改坏，单独说）

笺底是繁体原帖**竖排**书法，左右各两句，从右往左读仍是 1→2→3→4。几何规格是明确要求：

> **左水印列心 = 卡片左边界与诗句开头的中点；右水印列心 = 诗句结尾与右边界的中点。任意宽度下都保持这个关系。**

这个中点依赖「最宽诗句」的实际宽度（五言 / 七言不同），纯 CSS 表达不了，所以由 `alignWatermark()` 用 JS 实测三个量后计算：

```
band = (卡宽 - 最宽诗句宽) / 2          # 单侧可用带宽
fs   = clamp(22, 0.62 * band / (2 * 行高系数), cap)   # 字号随空间增大，手机 cap=26 / 桌面 cap=40
gap  = (卡宽 + 最宽诗句宽) / 2 - 水印列宽
```

配套行为：

- `resize` 时重算间距与字号；CSS 里的 `gap:140px` 只是**无 JS 时的兜底值**。
- 有 `preface` 时，序文会把正文下推，水印用 `translateY()` 改为与 `#poem-lines` **竖向齐平**；无序时维持整卡居中。
- 序文模块 `.poem-preface` 有不透明 `--paper` 纸底，用来压住水印保证可读；弹层内的 `.g-preface` 保持透明（弹层没有水印）。
- **四句要高低错开，但不是逐级下降**：DOM 里左列装第 3、4 句、右列装第 1、2 句（`wcol(wl.slice(2)) + wcol(wl.slice(0,2))`）。错位写在 `.wm-col span` 上而非列上（列只保留 `rotate(-5deg)`），用四个具体选择器分别定位：第 1 句 `translateY(-16px)`（最高）、第 3 句 `-6px`、第 2 句 `+4px`、第 4 句 `+16px`（最低）。即第 3 句比第 1 句低、比第 2 句高，读起来是从右往左的错落而非楼梯。**别改回整列的 `first-child`/`last-child` 平移**（那样 1、2 句同高，看不出逐句错落），也别做成 1→2→3→4 严格递减。位移挂在 `span` 上，不参与 `alignWatermark()` 的列宽 / 定位测量。

**已被否掉的两版，不要退回去**：`justify-content:center + 固定 gap`（宽度一大 gap 封顶就冻结，水印簇拥诗句）、`space-between + padding`（贴边，不居中）。

### 2.8 视觉

奶油 `#FFFAF3` + 柔粉 `#F6C6D8` + 薄荷 `#BCE7D6`，朱砂 `#B4463C` 作印章与序文标签；第四卷「拾浪诀」用 `--lilac` 作强调色（搜索分组与词签选中态），与前三卷的粉 / 薄荷 / 杏色区分。颜色全部收在 CSS 变量里：`:root` 是浅色，`[data-theme="dark"]` 覆盖同名变量，**两套的变量名必须一一对应**，组件只写 `var(--xxx)`，不要为深色另写覆盖规则。响应式断点 `960px` / `640px`（作用于 Hero、导航、教程、关于、联系、诗 / 词窗口、关于卡片等；**站点网格不设列数断点**，见 2.8），另有 `prefers-reduced-motion`。

**分页与分类目录**（指浪诀、渡浪诀的内容会一直增加，别改回一次性全铺）：

- **分页按行数自适应，不再用固定条数**：状态区两个常量 `SITE_ROWS_PER_PAGE = 6`（指浪诀）、`ROWS_PER_PAGE = 4`（渡浪诀）；每页容量 `pageSize(kind)` = 网格**当前实测列数 × 对应行数**（`gridCols()` 读 `getComputedStyle(grid).gridTemplateColumns` 展开后的轨道数，未布局时按容器宽 / 最小列宽 150px 估算）。列数由 `.site-grid` 的 `auto-fill` 随容器宽度连续变化，所以页大小是动态的：桌面 8 列 → 48 条/页（586 站约 13 页）；手机 2 列 → 12 条/页（约 49 页）；教程网格桌面 2 列 → 8 条/页（6 篇一页），窄屏 1 列 → 4 条/页（6 篇两页）。**分页数完全由数据量自动决定，不要写死条数。****「6 行放不下才进第 2 页」**即此意（指浪诀 6 行，渡浪诀仍是 4 行）。窗口 resize 后 `reflowPages()` 防抖重算，并按 `siteAnchor` / `tutAnchor`（当前页首条在筛选池里的下标）把页码换算到新页大小，不丢浏览位置。`sitePage` / `tutPage` 只存内存，切分类重置为 1，超范围时 `renderSites()` / `renderTuts()` 自动 clamp。
- **页码条**：`renderPager()` 统一生成。单页时只显示 `第 x / y 页 · 共 n 条`——**渡浪诀 6 篇教程看不到「上一页 / 下一页」不是坏了，就是因为只有一页**；多页才出现 `← 上一页` / `x / y` / `下一页 →` / **指定页跳转**（`.pg-input` 数字框 + `data-pg="go"` 的「前往 / Go」，输入框按回车同样生效）。越界值自动 clamp 到 `1..pages`，空值不动作；**翻页后一步到位落在内容区顶部（分类条），跳过卷标题与介绍**——`renderPager()` 的 `scrollTop()` 调 `jumpToContent("#site-filters" / "#tut-filters")`，与 Hero 统计锚点同一套落点（见 2.10），别改回 `sec.scrollIntoView()` 滚整节。字典键 `pager.jump` / `pager.jumpPh` 中英各一条。
- 站点卡片刻意做**小**：`padding:11px`、gap 7px、logo 28px、名 13px / 域名 9.5px / 简介 11px，`.site-tag` 两行截断（`-webkit-line-clamp:2`）。卡片底部**没有**「看介绍」「打开官网」按钮：**点整张卡片开介绍弹层**（`bindCards()` 恢复 `openModal(kind, id)`），**只有站名 `.site-name` 与网址 `.site-host` 是原生 `<a href=s.url target=_blank rel=noopener noreferrer>` 直接跳官网**（两处点击都 `stopPropagation`，不会同时弹层），`title` / `aria-label` 取 `sites.visit`；右上角书签同样 `stopPropagation`。站点介绍弹层由**卡片点击与搜索命中**两路进入（见 2.9），别再给卡片加回底部按钮。**列数由 `.site-grid` 上的 `repeat(auto-fill, minmax(min(100%, 150px), 1fr))` 自适应容器宽度、尽量多列**，gap 10px：150px 是卡片能舒展的最小宽度，两列阈值降到 `2*150 + 10 = 310px`，容器 ≥310px 就保持两列（真实手机 390 视口 `.wrap` 358px 稳稳两列）；`min(100%, 150px)` 保证容器比 150px 还窄时列宽退成 100%，**永不溢出**；`1fr` 让每列等宽均分。用 **`auto-fill` 而非 `auto-fit`**：分页最后一页可能只剩 1–2 张卡，`auto-fit` 会折叠空轨道把少数卡拉伸成超宽卡，`auto-fill` 保留空轨道、所有卡始终等宽。加新站点只加数据，分页会自动接管，不要再放大卡片。
- **不要写回固定列数 / 不要把最小列宽调大**：原来的 `repeat(2,1fr)` 里 `1fr` 下限是卡片 min-content（实测约 180px），两列 + 14px gap 至少要 ~372px；视口小于约 407px 时 `.wrap` 装不下，第 2 列右边被 `body{ overflow-x:hidden }` 裁掉且没有滚动条。固定 4/3/2 列断点同样会在断点之间的中间宽度出问题。曾把 min 值设成 200px，两列阈值 `2*200 + 14 = 414px`，窄屏**过早**掉成一列；现改 150px + gap 10px，阈值 310px，尽可能在窄宽度仍保留两列，除非实在放不下。`auto-fill + minmax(min(100%,150px),1fr)` 让列数连续自适应，任何宽度都不溢出。headless Edge 最小视口约 496px，测不到极窄区间，验证要用固定宽度容器模拟。
- 关于模块 4 张概览卡的图标底色全部走变量（`--pink-soft` / `--mint-soft` / `--apricot-soft` / `--lilac-soft`），深色主题在 `[data-theme="dark"]` 覆盖同名变量；**不要为第 3 / 4 张写死 `#FFF0DC` / `#EFE9FB`**，否则黑夜模式会出现两块刺眼的浅色底。
- `#site-filters` / `#tut-filters` 是**最多三行的换行目录**（`flex-wrap:wrap` + `max-height` 锁三行）：分类在一到三行内正常铺开、不出滚动条；超过三行才在原高度内纵向滚动（细滚动条），不会一行就横滑，手机端也不会被分类堆满屏幕。三行高度由 `--chip-h:34px` / `--chip-gap:8px` 算成 `calc(34px*3 + 8px*2 + 4px)` = 122px；chip 固定 `height:var(--chip-h)` 保证行高一致，四行起才滚动。`#poem-filters` / `#word-filters` 分类少，仍居中换行且不限高，**不要一并改**。
- 加新分类：`SITE_CATS` / `TUT_CATS` 数组追加，并在 `I18N` 补 `cat.*` / `tcat.*` 的中英两条；chip 与分页会自动适配。

### 2.9 搜索下拉的层叠 与 弹层「定位原文」

- **搜索下拉必须浮在所有卷之上**：Hero 与每一卷都用 `.wrap{ position:relative; z-index:1 }`，各自是独立的层叠上下文；DOM 靠后的卷（指浪诀…）会盖住向下溢出的 `.search-results`。所以单独写了 `#home > .wrap{ z-index:5; }`——高于所有卷(1)，仍低于 sticky header(50)、详情弹层(100)、阅读进度(120)。**别为了「统一」删掉它，也别把所有卷的 `.wrap` 一起抬高**（那只是把问题推给弹层 / 页头）。搜索结果越多下拉越高、越容易伸进第一卷，这条不能省；已用 `elementsFromPoint` 做过对照：把 z-index 退回 1 就复现遮挡。
- **诗词搜索标题优先中文**：`runSearch()` 的 `poems` 组标题函数返回 `(p.enTitle && (p.enTitle || "").toLowerCase().includes(q)) ? p.enTitle : (p.titleShort || p.title)`——默认显示中文短题，**只有查询词确实命中英文题名时才显示英文**，避免中文搜索结果里突然冒出英文。
- **弹层「打开官网」按钮不带箭头**：字典 `guide.visit` 中英分别是 `打开官网` / `Open site`（`↗` 已去掉）；按钮组里它与「定位原文」并排，一个去外部原站、一个站内定位。右上角收藏按钮 `.modal-save` 固定 `36×36`（svg 15px），移动端同尺寸，别缩回 16px。
- **弹层「定位原文」= 站内定位**：`viewSource()` 关掉浮层，切回「全部」并翻到该条所在页（站点 / 教程按该条在 `SITES` / `TUTS` 里的下标算 `Math.floor(idx / pageSize(...)) + 1`（页大小是动态值）），诗则把 `currentPoem` 设为该首并切回「全部」；最后 `scrollIntoView({ block:"center" })` + `flashEl()` 加 2.4 秒描边。**「打开官网」（`#modal-visit`，仅站点）与「定位原文」（`#modal-source`）并排在 `.modal-actions` 按钮组里**：前者去外部原站，后者站内定位，两者不冲突；教程 / 诗没有外部原文地址，所以只显示「定位原文」，统一指**回到页面里看这一条**。域名小字 `#modal-host` 也在按钮组里，hint 在下方 `.modal-hint`（`modal.sourceHint`）。按钮文案在 `modal.source` / `modal.sourceHint`，中英各一条；描边用 `outline` 动画，不改 `position` / `z-index` / 圆角。**站点卡片点击开介绍弹层，只有站名 / 网址是直接跳官网**；所以站点弹层由卡片点击与搜索命中两路进入，教程 / 诗同样由卡片与搜索两路进入。

### 2.10 内容区「一步到位」（Hero 锚点 / 分页翻页 / 换首换组共用）

- Hero 的 `586 / 06 / 1000 / 4352` 四项**都是 `<a class="stat-link">`**，不是纯展示数字：点一下直接落到对应卷的**内容区顶部**，跳过卷标题，不必再往下滑。落点依次为 `#site-filters`（分类条 + 站点卡）、`#tut-filters`（分类条 + 进度 + 教程卡）、`#poem-stage`（诗笺）、`#word-stage`（词笺）。导航里的「拾浪诀」等仍指向卷首 `#words` / `#sites`… 不变，两种入口各司其职。
- **唯一的落点函数是 `jumpToContent(target, hash)`（脚本末尾），三处入口共用，别各写一套**：① Hero 四个统计数 → `heroJump(a)` 薄封装，传 `href` 同时更新地址栏 hash；② 指浪诀 / 渡浪诀翻页（上一页 / 下一页 / 前往）→ `renderPager()` 的 `scrollTop()` 传 `#site-filters` / `#tut-filters`；③ 观浪诀 / 拾浪诀的「上一首 / 下一首 / 随手一首」「上一组 / 下一组 / 随手一组」→ `stepPoem()` / `stepWord()` 及两个随机处理器在 `renderPoem()` / `renderWord()` 之后传 `#poem-stage` / `#word-stage`。按钮类调用**不传 hash**，翻页 / 换首不会改地址栏；只有 Hero 锚点同步 hash。
- **`jumpToContent()` 不走原生 hash 跳转**。四个目标都是 `.reveal`（`opacity:0` + `.7s` 淡入），只靠 `<a href="#...">` + `scroll-behavior:smooth` 时，滚动到位后落点先是一片空白 / 半透明，要等 IntersectionObserver 触发或动一下滚轮才显形，观感正是「分类跳过了、要往上滚一下」。函数先给目标及其内部 `.reveal` 加 `in`、内联 `opacity:1 / transform:none / transition:none` 直接结束淡入，再算落点；`history.replaceState`（try/catch 包住）只在传入 hash 时执行，失败不影响滚动。`target` 可传选择器或元素。
- **落点按「卷标题底缘刚好被吸顶导航栏吃掉」动态求，不写死偏移**：`.sec-head` 底部与内容区顶部实测只差 **12px**（1440 / 1024 / 900 / 520 四档一致），留白一多（如 120px）标题就会从 75px 导航栏下露出约 33px。取 `y = min(卷标题底缘 - 导航栏高 + 1, 目标顶部 - 导航栏高 - 10)`：前者保证标题完全不露（+1px 防亚像素），后者保证内容区至少留 10px 呼吸；测量前先 `head.style.transform = "none"` 消除入场位移偏差。实测四档宽度 × 四个锚点：卷标题露出 **0px**、内容区 `top=86px`（距导航栏 11px）、从任意起点点击结果一致；分页翻页与诗 / 词换首换组在 1440 / 520 两档同样全部落在 `86px` 且触发一次滚动（见第 7 节验收）。
- CSS 里 `#site-filters,#tut-filters,#poem-stage,#word-stage{ scroll-margin-top:86px }` 与 `...reveal{ transform:none }` **只作无 JS 时的兜底，别删**（86 = 75px 导航栏 + 11px，正好吃掉那 12px 间距）。历史坑：最早写 90px 只剩 15px 余量，而 `.reveal` 的 `translateY(22px)` 入场位移在定位后消失会把目标再上推 22px，实际只剩 68px < 75px，正好被吸顶栏压住。
- hover 时数字转朱红、`small` 后淡入一个 `↗`；`:focus-visible` 有描边。四个链接与其余纯展示项视觉一致，只多一个可点提示。
- 提示语走 `data-i18n-tip` → `title` + `aria-label` 双语（`hero.s1Go` … `hero.s4Go`），由 `setLang()` 统一刷新；`data-i18n` / `data-i18n-ph` / `data-i18n-tip` 三者互不冲突。
- **点「中 / EN」只切语言，不承担定位**：`setLang()` 里没有任何 `scrollTo`。实测停在顶部时 `scrollY` 不变；停在词笺时目标仍对齐在 86px（浏览器 scroll anchoring 会自动补偿双语文本的高度差）。别把「点 EN 自动跳到单词」加回来。

### 2.11 手机端 V 手势 = 指浪

脚本末尾的 IIFE `enableVGesture()`（定位关键字 `/* ---------- 手机端 V 手势 → 指浪` ）给触屏 + 窄屏（宽度 ≤900px）注册 `touchstart/move/end/cancel` 监听：在页面空白处**手画一个 V**（先斜向下再斜向上，两笔水平方向一致），触发 `openPick()`，弹出与页头「指浪」按钮相同的随机一站介绍卡。

判定条件（都在函数里，改灵敏度认准这几个阈值）：两笔纵向各 ≥60px、横向各 ≥40px 且**同向**（`dx1*dx2 > 0`）、拐点在轨迹中段（25%–75%）、时长 ≤1600ms、两笔长度比 ≥0.45、水平位移比 ≥0.4；两次触发间隔 ≥2000ms 冷却。起点在链接 / 按钮 / 输入框等可交互元素上时直接跳过，避免与点击冲突；普通上下滚动、左右滑动、对勾都不满足条件。触发时若有焦点元素先 `blur()`，支持则 `navigator.vibrate(25)` 轻微震动。监听都是 `{ passive:true }`，不拦截默认滚动。

**不是「渡浪诀」**：手势唤起的是**指浪**（随机抽一个收录站），不是某个卷的导航。别把 `openPick()` 换成 `stepPoem()` 之类。桌面（无触屏 / 宽屏）不注册监听，行为不变。无头浏览器默认没有触屏，测试要先用 CDP `Emulation.setTouchEmulationEnabled` 开启触屏、设好设备尺寸并重载，否则误以为手势失效。

---

## 3. 文件地图

`index.html` 从上到下（**只列定位关键字，行号已作废**）：

| 区域 | 定位关键字（搜索这个） |
|---|---|
| CSS 变量（浅 / 深） | `:root{` / `[data-theme="dark"]{` |
| 诗笺与水印样式 | `.poem-paper{` / `.poem-watermark{` |
| 每日单词样式（词笺宽度 / 禁止拆词） | `.word-stage{` / `.word-paper{` / `.wi-term{` / `.word-set{` / `.word-chip{` |
| 分类三行目录 + 分页条 | `#site-filters,#tut-filters{` / `.pager{` |
| 响应式 | `@media (max-width:960px)` / `640px` |
| 页头导航 / CTA | `<header class="site-header">` |
| Hero（含硬编码统计数 586 / 06 / 1000 / 4352，四者均为内容区锚点） | `hero-stats` / `.stat-link` / `data-i18n-tip` |
| 四个板块 | `id="sites"` / `id="tutorials"` / `id="poems"` / `id="words"` |
| 详情弹层 / 指浪弹层 | `id="modal"` / `id="pick-modal"` |
| 双语字典 | `const I18N = {` |
| 站点数据 | `const SITE_CATS` / `const SITES = [` |
| 教程数据 | `const TUT_CATS` / `const TUTS = [` |
| 诗数据（内嵌，生效） | `const POEMS = [` |
| 词数据（内嵌，生效） | `const WORDS = [` |
| 工具 / 状态 / 每日种子 | `function t(key)` / `function dayNumber()` / `todayWordIndex` / `WORDS_PER_DAY` |
| 渲染 + 水印定位 | `function renderPoem()` / `function alignWatermark(p)` |
| 分页条 | `function renderPager(kind, total, page, pages)` |
| 每日单词渲染 / 整词缩放 | `function wordPool()` / `function wordGroup()` / `function renderWord()` / `function fitWordTerms()` |
| 收藏 | `function toggleBookmarkByData` |
| 弹层内容生成 | `function siteGuideHTML` / `poemModalHTML` |
| 弹层「定位原文」站内定位 | `id="modal-source"` / `function viewSource()` / `function flashEl` |
| 搜索下拉层叠 | `#home > .wrap{ z-index:5; }` / `.search-results{` |
| 搜索 | `function searchHay` / `function runSearch()` / `gotoHit` / `highlightTextNodes` |
| 主题 / 语言 / 指浪弹卡 | `function applyTheme` / `setLang` / `openPick` |
| 手机端 V 手势唤起指浪 | `function enableVGesture` / `手机端 V 手势 → 指浪` |
| 翻页 / 跨天 / 表单 / 滚动 | `function stepPoem` / `function stepWord` / `lastDayNumber` |
| 内容区一步到位（脚本末尾） | `function jumpToContent(target, hash)` / `function heroJump(a)` / `.hero-stats a.stat-link` 监听 |
| 初始化（最后执行） | `/* ---------- 初始化 ---------- */` |

`poems-data.json` 与 `words-data.json` 都是**单行紧凑 JSON 数组**，内容与内嵌数组逐字段一致。

---

## 4. 想改什么，去哪里（速查）

| 目的 | 改哪里 |
|---|---|
| 改一句界面文案 | `I18N.zh` 与 `I18N.en` 的同名键（两处都改） |
| 改输入框提示文字 | `data-i18n-ph` 对应的键 |
| 加一个界面文案 | `I18N.zh` / `I18N.en` 各加一键，再在 HTML 加 `data-i18n` 或 JS 里 `t()` |
| 加 / 改收录站点 | `const SITES = [`；分类先看 `SITE_CATS`；**只写 tag + intro 两句** |
| 加 / 改教程 | `const TUTS = [`；分类看 `TUT_CATS` |
| 加 / 改诗 | `index.html` 内嵌 `POEMS` **和** `poems-data.json`（两份同步） |
| 加 / 改单词 | `words-data.json` → 重建内嵌 `WORDS`（见 6.E） |
| 给某首诗配解读 | 该诗对象加 `enTitle` / `zhNote` / `enNote` / `render` 四字段 |
| 改功法名 | 字典键 `nav.*` / `*.title` / `search.*`，以及 Hero / About 正文里提到的名字 |
| 换配色 | `:root` 与 `[data-theme="dark"]` 的同名变量 |
| 调水印大小 / 深浅 | `.poem-watermark` 的 `--poem-wm`、`alignWatermark()` 的 `0.62` 与 `cap` |
| 调水印四句高低错落 | CSS `.poem-watermark .wm-col span:first-child` / `span:last-child` 的四条 `translateY`，见 2.7；别动列的 transform |
| 换网站图标（favicon） | `<head>` 里 `<link rel="icon" href="data:image/svg+xml,...">` 那一行，见 2.1 |
| 调 V 手势灵敏度 | `enableVGesture()` 里的 60 / 40 / 1600 / 2000 / 0.45 / 0.4 阈值，见 2.11 |
| 改「指浪」弹卡文案 | 字典键 `pick.*`；卡片正文自动取 `SITES[lang].tag / .intro`，无需单独维护 |
| 改每日选诗 / 选词规则 | `dayNumber()` / `todayPoemIndex()` / `todayWordIndex()` |
| 改每天几个词 | 状态区 `WORDS_PER_DAY`（3），同步改 `words.today` / `words.desc` / Hero 与 About 正文 |
| 改每页几行 | 状态区 `SITE_ROWS_PER_PAGE`（6，指浪诀）/ `ROWS_PER_PAGE`（4，渡浪诀）；每页条数 = 实测列数 × 对应行数，由 `pageSize()` 算出，不要手调固定条数 |
| 加分类 | `SITE_CATS` / `TUT_CATS` 追加 + 字典补 `cat.*` / `tcat.*` 中英两条；筛选条自动换行，超过三行才滚动 |
| 改「定位原文」的落点行为 | `function viewSource()`（切分类 / 算页码 / 滚动 / 描边都在这） |
| 改「定位原文」文案 | 字典 `modal.source` / `modal.sourceHint`（中英各一条） |
| 改卷号 | CSS `#sites … #contact .eyebrow::after` 与 `html[lang="en"]` 两套 |

---

## 5. 数据结构（加内容照着填）

### 5.1 `SITES`（当前 586 条，id 1–586）

**已精简**：原先的 `steps[]` / `tips[]` / `traps[]` / `fit` / `unfit` / `alt` 全部删除，弹层只渲染 `tag` + `intro` + 分类 + 前往按钮。

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 唯一数字。收藏按 id 存，别复用旧 id |
| `name` / `host` | 是 | 站名 / 纯域名（如 `developer.mozilla.org`） |
| `url` | 是 | 完整 https 链接；`target` 与 `rel` 由模板统一加，不要自己写 |
| `cat` | 是 | 必须属于 `SITE_CATS` 的 20 个 slug：`picks, media, productivity, storage, search, tinkering, utilities, visual, software, games, devices, images, web, network, video, learning, curated, blogs, oddities, fun`，对应字典键 `cat.<cat>`（中英各一条） |
| `icon` | 是 | 一个字符，画在渐变方块里 |
| `c1` / `c2` | 是 | 渐变起止色（十六进制） |
| `zh` / `en` | 是 | 两个结构相同的对象，各含 `tag`（一句话定位）、`intro`（一两句介绍） |

### 5.2 `TUTS`（当前 6 条，id 1–6）

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 唯一数字 |
| `cat` | 是 | 属于 `TUT_CATS = ["frontend","tooling","static"]` |
| `tcat` | 是 | 标签键，对应字典 `tcat.<tcat>`（当前与 `cat` 同值） |
| `date` / `min` | 是 | `"YYYY-MM-DD"` / 阅读分钟数 |
| `level` | 是 | `"beginner"` 或 `"advanced"`，对应字典 `level.*` |
| `zh` / `en` | 是 | `title`、`excerpt`、`body[]` |

`body[]` 每项是 `{k, v}`，`k` 支持：

| k | 渲染成 | v 的类型 |
|---|---|---|
| `h` | 小标题 `<h4>` | string |
| `p` | 段落 | string |
| `code` | 代码块（内容会转义） | string，用 `\n` 换行 |
| `note` | 提示框 | string |
| `ol` | 有序列表 | string[] |
| `ul` | 无序列表（可加 `warn:true` 变警示样式） | string[] |

打开教程弹层会自动记「已读」；进度条按 `TUTS.length` 自动算，不用手改。

### 5.3 `POEMS`（当前 1000 首，id 1–1000 连续）

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 1–1000 连续且唯一；`poem-count` 与每日选诗都依赖它 |
| `title` / `author` | 是 | 简体题名 / 作者；**完整原题不可改动** |
| `lines` | 是 | 恰好 4 句简体正文 |
| `titleT` / `authorT` / `linesT` | 是 | 繁体原帖，供水印；与简体分开维护，不要互转覆盖 |
| `authorPy` | 是 | 作者拼音（带声调），全库齐全；异体字读音依本字考订 |
| `enTitle` | 否 | 英文界面题名；配解读的 60 首都有 |
| `zhNote` / `enNote` | 否 | 一句读后感，中 / 英对应 |
| `render` | 否 | 全诗示例英译 |
| `titleShort` / `preface` | 否 | 仅 3 首带序者；**成对出现**，且 `preface + titleShort === title` 可无损还原原题 |
| `enAuthor` | 否 | 代码支持，当前数据未用；英文界面缺省回退 `authorPy` |

约束：`lines` / `linesT` 都是 4 句（水印按「前两句 / 后两句」拆左右）；`enTitle` / `zhNote` / `enNote` / `render` **四个同进同退**；`zhNote` 存在即进入「有解读」筛选，计数自动，无需改代码。

### 5.4 `WORDS`（当前 4352 词，id 1–4352 连续）

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 1–4352 连续且唯一；`word-count` 与每日选词都依赖它 |
| `w` | 是 | 单词（英文），全库小写去重后唯一 |
| `p` | 否 | 美音音标（含 `/ /`），缺失时渲染跳过；当前缺 7 条 |
| `q` | 否 | 英音音标（含 `/ /`），当前齐全 |
| `pos` | 是 | 词性缩写，如 `n.` / `v.`；为空时隐藏词性徽标 |
| `m` | 是 | **中文简短释义**；原词表自带，不允许留空（生成时以 `—` 兜底） |
| `c` | 是 | 分类数组，元素 ∈ `["cet4","business","programmer"]`；**可多属**，顺序按生成时首次出现 |

约束：不要把 `m` 改成英文（英文界面只把标签写成 `Chinese gloss`）；不要新增 `c` 里没有的分类，否则筛选 chip 与 `t("words."+c)` 会取到键名。

---

## 6. 常见操作步骤

### A. 改一句文案

1. 在 HTML 里找到 `data-i18n="xxx"` 拿到键名（或直接在 `I18N` 里搜那句中文）。
2. 在 `I18N.zh` 和 `I18N.en` 同时改同名键。
3. 保存，浏览器刷新。带 `<br>` / `<em>` 的键保持标签完整。

### B. 加一个收录站点

1. 在 `const SITES = [` 末尾追加一个对象，按 5.1 填全字段（尤其 `zh` / `en` 都要有，**只有 tag + intro**）。
2. `cat` 用现有 20 个 slug 之一（见 5.1）；要加新分类就同步改 `SITE_CATS` **并**在字典加 `cat.<新值>` 的中英两条。
3. `id` 取当前最大值 +1。
4. 改 Hero 里硬编码的统计数 `586`（另外三个数 `06`、`1000`、`4352` 同理，加教程 / 加诗 / 加词时也要改）。
5. 校验（见第 7 节）。

### C. 加一篇教程

1. 在 `const TUTS = [` 末尾追加，按 5.2 填；`zh.body` / `en.body` 的块顺序可以不同，但建议对应。
2. `cat` / `tcat` 用现有三类之一，`level` 用现有两级之一。
3. 改 Hero 的 `06`。
4. 校验。

### D. 加 / 改诗（**两份同步**）

推荐流程：先改结构化的 `poems-data.json`，再用脚本把 `index.html` 里 `const POEMS = [...]` 整段重建；或反过来改 HTML 后重新导出 JSON。**绝不能只改一处**。

```python
# 参考：用 JSON 重建 HTML 内嵌 POEMS 段（保留原文件的 CRLF 换行，避免整文件 diff）
import json, re
p = "index.html"
with open(p, encoding="utf-8", newline="") as f:
    s = f.read()
data = json.load(open("poems-data.json", encoding="utf-8"))
nl = "\r\n" if "\r\n" in s else "\n"
body = ("," + nl).join("  " + json.dumps(x, ensure_ascii=False) for x in data)
m = re.search(r"const POEMS = \[.*?" + nl + r"\];", s, re.S)
assert m, "未找到 POEMS 数组边界，请检查段格式"
s = s[:m.start()] + "const POEMS = [" + nl + body + nl + "];" + s[m.end():]
with open(p, "w", encoding="utf-8", newline="") as f:
    f.write(s)
```

> 重建后务必跑第 7 节的一致性校验。序列化格式（紧凑、无缩进、UTF-8）要与现有保持一致，避免无关 diff；`title` / `titleT` 等古籍原文不要顺手改字。

### E. 加 / 改单词（同为两份同步）

`words-data.json` 是主副本。改完用它重建内嵌段（把 D 的脚本里 `POEMS` / `poems-data.json` 换成 `WORDS` / `words-data.json` 即可），并同步 Hero 的 `4352`。新词 `id` 取最大值 +1，`c` 只能用现有三类。重建脚本输出同样要保留 CRLF 与紧凑格式。

### F. 给某首诗配解读

在该诗对象补 `enTitle` + `zhNote` + `enNote` + `render`。写法要求：一句话读后感扣住这首诗的具体句子，不套模板；典故可核才用，不确定留字面。补完「有解读 · N」自动 +1，6 首窗口和池内翻页自动覆盖，**不用改任何 JS**。

### G. 处理带诗序的长标题

仅当原题确为「序 + 题」结构才拆（目前只有义净 3 首）。按原字符串切分，`title` / `titleT` 原文一字不动，新增 `titleShort` 与 `preface`，并验证 `preface + titleShort === title`。页面会自动显示短题 + 小字序文模块、完整原题悬停可查、水印下移与正文齐平。

### H. 换配色

改 `:root` 和 `[data-theme="dark"]` 里的**同名**变量。不要新增只出现在其中一套的变量，也不要写 `[data-theme="dark"] .card { ... }` 这类覆盖规则——组件应只读变量。

### I. 调水印

只动这几处：`.poem-watermark` 的 `color: var(--poem-wm)`（深浅）、`.wm-col` 的 `line-height` / `letter-spacing` / 字体、`alignWatermark()` 里的 `0.62` 系数或 `cap`（手机 26 / 桌面 40）。调高低错落改 `.wm-col span` 的四条 `translateY`（见 2.7），**不要**改成整列平移或严格逐级下降。**不要**把 `justify-content:center` 改回固定 gap，也不要改成 `space-between`。改完必须在多个宽度实测。

### J. 验证手机 V 手势

无头浏览器默认无触屏，直接画不出手势。用 CDP 先开触屏模拟再重载：`Emulation.setTouchEmulationEnabled {enabled:true, maxTouchPoints:1}` + `Emulation.setDeviceMetricsOverride`（设手机尺寸 / `mobile:true`），`Page.reload`。在页面空白处按 V 轨迹（下→上，两笔水平同向）滑动，应弹出「指浪」随机一站卡；对勾形状、普通上下滚动不应触发。真机验收直接用手画即可。

---

## 7. 改完必做的校验

在项目目录执行（需要 Python 3 与 Node.js）：

```bash
# 1) JS 语法：抽出 <script> 内容交给 node 检查
python - <<'PY'
import re
s = open("index.html", encoding="utf-8").read()
b = re.findall(r"<script[^>]*>(.*?)</script>", s, re.S)
open("_check.js", "w", encoding="utf-8").write("\n;\n".join(b))
PY
node --check _check.js && rm _check.js
```

```bash
# 2) 一致性 + 零外部请求
python - <<'PY'
import json, re
s = open("index.html", encoding="utf-8").read()

def arr(name):
    i = s.find("const %s = [" % name); j = s.find("\n];", i)
    return json.loads(s[s.find("[", i):j + 2])

# a. 中英字典键成对
a, b = s.find("zh: {"), s.find("en: {"); c = s.find("};", b)
kz = set(re.findall(r'"([a-zA-Z][a-zA-Z0-9.]*)"\s*:', s[a:b])) | {"metaTitle"}
ke = set(re.findall(r'"([a-zA-Z][a-zA-Z0-9.]*)"\s*:', s[b:c])) | {"metaTitle"}
print("字典键 zh/en:", len(kz), len(ke), "一致:", kz == ke, "差集:", kz ^ ke)

# b. 两份内嵌数组与 JSON 逐字段一致
print("诗数据一致:", arr("POEMS") == json.load(open("poems-data.json", encoding="utf-8")))
print("词数据一致:", arr("WORDS") == json.load(open("words-data.json", encoding="utf-8")))
p = json.load(open("poems-data.json", encoding="utf-8"))
w = json.load(open("words-data.json", encoding="utf-8"))
print("诗四句正文:", all(len(x["lines"]) == 4 and len(x["linesT"]) == 4 for x in p))
print("解读四字段同进同退:", all(bool(x.get("zhNote")) == bool(x.get("enNote")) ==
                              bool(x.get("enTitle")) == bool(x.get("render")) for x in p))
print("序可还原原题:", all(x["preface"] + x["titleShort"] == x["title"] for x in p if x.get("preface")))
print("词 id 连续:", [x["id"] for x in w] == list(range(1, len(w) + 1)))
print("词释义非空:", all(x["m"] and x["c"] for x in w))

# c. 零外部请求（只看资源加载型引用；导航外链不算）
pats = [r"<script[^>]+src=", r"<link[^>]+href=[\"']https?://",
        r"fetch\(", r"XMLHttpRequest", r"@import", r"url\(\s*https?://"]
print("资源加载型外部引用:", sum(len(re.findall(q, s, re.I)) for q in pats))

# d. 本版结构：卷号 / 三词一组 / 分页 / 分类三行目录
for k in ['#words .eyebrow::after{ content:"卷四"; }', 'WORDS_PER_DAY = 3',
          'SITE_ROWS_PER_PAGE = 6', 'ROWS_PER_PAGE = 4', 'function pageSize', 'function reflowPages',
          'function renderPager', 'data-pg="go"',
          'id="site-pager"', 'id="tut-pager"', 'id="word-set"']:
    print("结构 %-48s %d" % (k, s.count(k)))
print("分类条最多三行:", '#site-filters,#tut-filters{' in s and 'flex-wrap:wrap' in s and 'max-height:calc(var(--chip-h) * 3' in s)
print("搜索命中精确定位:", 'function showWord' in s and '.word-item.is-hit::after{' in s and 'data-word="' in s)
print("命中字词高亮:", 'function highlightTextNodes' in s and 'mark.hit-hl{' in s and 'function gotoHit' in s)
print("残留旧单词卡:", s.count('id="word-save"') + s.count('currentWord'))
print("词笺自适应变宽:", 'width:min(100%, 1000px)' in s and 'max-width:620px' not in s)
print("单词禁止拆行:", 'white-space:nowrap; overflow-wrap:normal; word-break:normal; padding-right:26px' in s and 'function fitWordTerms' in s and '.wi-term{' in s)
print("Hero 四锚点齐备:", s.count('class="stat-link"') == 4 and all(k in s for k in ['href="#site-filters"','href="#tut-filters"','href="#poem-stage"','href="#word-stage"']))
print("锚点目标与留白:", all(k in s for k in ['id="poem-stage"','id="word-stage"','scroll-margin-top:86px','#site-filters.reveal,#tut-filters.reveal,#poem-stage.reveal,#word-stage.reveal{ transform:none; }']))
print("共用一步到位跳转:", 'function jumpToContent(target, hash)' in s and 'function heroJump(a)' in s and 'window.scrollTo({ top:y, behavior:"smooth" })' in s and 'el.style.opacity = "1"' in s and 'if(hash) try{' in s)
print("翻页落在内容区:", 'const scrollTop = () => jumpToContent(kind === "site" ? "#site-filters" : "#tut-filters");' in s and 'sec.scrollIntoView' not in s)
print("换首换组滚回笺顶:", s.count('jumpToContent("#poem-stage")') == 2 and s.count('jumpToContent("#word-stage")') == 2 and 'function stepPoem' in s and 'function stepWord' in s)
print("卷标题不露出:", 'headBottom - headerH + 1' in s and 'tTop - headerH - 10' in s and 'if(head) head.style.transform = "none"' in s)
print("锚点提示双语:", s.count('data-i18n-tip="hero.s') == 4 and all(k in s for k in ['"hero.s1Go"','"hero.s2Go"','"hero.s3Go"','"hero.s4Go"']))
print("下拉层叠正确:", '#home > .wrap{ z-index:5; }' in s and 'z-index:60' in s)
print("定位原文站内定位:", 'function viewSource()' in s and 'id="modal-source"' in s and '.is-flash{' in s)
print("定位原文双语键:", '"modal.source":"定位原文"' in s and '"modal.source":"Locate on page"' in s)
print("定位原文按钮组:", 'class="modal-actions"' in s and 'id="modal-visit"' in s and 'id="modal-host"' in s)
print("图标深色变量:", '--apricot-soft' in s and '--lilac-soft' in s)
print("站点列数自适应:", 'repeat(auto-fill, minmax(min(100%, 150px), 1fr))' in s and s.count('.site-grid{ grid-template-columns') == 0)
print("按行数自适应分页:", 'SITE_ROWS_PER_PAGE = 6' in s and 'ROWS_PER_PAGE = 4' in s and 'SITE_PAGE_SIZE' not in s and 'TUT_PAGE_SIZE' not in s and 'function reflowPages' in s)
print("指定页跳转:", 'data-pg="go"' in s and 'class="pg-input"' in s and '"pager.jump"' in s)
print("站点卡片无底部按钮:", '.site-foot{' not in s and 'guide-btn' not in s and 'class="visit"' not in s)
print("站点卡片点整卡开弹层:", 'card.addEventListener("click", () => openModal(kind, id));' in s)
print("站点标题/网址直跳官网:", '<a class="site-name" href="${esc(s.url)}" target="_blank"' in s and '<a class="site-host" href="${esc(s.url)}" target="_blank"' in s and 'querySelectorAll(".site-name,.site-host")' in s)
print("不再整卡 window.open:", 'window.open(s.url' not in s)
print("内嵌 favicon:", 'rel="icon" href="data:image/svg+xml' in s and 'favicon.ico' not in s and 'href="/logo.svg"' not in s)
print("V 手势唤起指浪:", 'function enableVGesture' in s and '/* ---------- 手机端 V 手势 → 指浪' in s and s.count('openPick()') >= 2)
print("水印四句错落:", all(k in s for k in [
    '.poem-watermark .wm-col:last-child span:first-child{ transform:translateY(-16px)',
    '.poem-watermark .wm-col:first-child span:first-child{ transform:translateY(-6px)',
    '.poem-watermark .wm-col:last-child span:last-child{ transform:translateY(4px)',
    '.poem-watermark .wm-col:first-child span:last-child{ transform:translateY(16px)']))
print("诗词搜索默认中文题:", '(p.enTitle || "").toLowerCase().includes(q)' in s and '? p.enTitle : (p.titleShort || p.title)' in s)
print("弹层前往官网无箭头:", '"guide.visit":"打开官网"' in s and '"guide.visit":"Open site"' in s and '打开官网 ↗' not in s and 'Open site ↗' not in s)
print("弹层收藏按钮 36px:", '.modal-save{' in s and 'width:36px; height:36px' in s)
PY
```

3. **真实渲染**：用浏览器打开 `index.html`，逐项点一遍——中 / EN 切换、四个板块的筛选与翻页（把窗口拉窄到两列时站点才出现第 2 页，并试指定页跳转）、每日三词一组的上一组 / 下一组、每词独立书签、分类条最多占三行（超过三行才出纵向滚动条）、收藏、搜索（含搜单词）、**点站点卡片开介绍弹层、点站名或网址才直接跳官网（书签照常）**、详情弹层（搜索命中站点 / 教程 / 诗）、「指浪」弹卡（立即前往 / 先不去 / 换一个 / ESC）、深浅主题、手机宽度、**拉伸窗口时词笺随之变宽、电脑端长单词整词一行显示（`collection` 不被拆成 `collectio` / `n`）**、**四个 Hero 统计数点一下直达对应内容区（不是卷标题）、卷标题完全不露、内容区落在 86px（距导航栏 11px）、内容立即显示不等淡入、分类条 / 笺顶完整可见不用再往上滚、切「中 / EN」后停留位置不动；改完记得硬刷新预览，file:// 页面会缓存旧版**、**窄到两列出现第 2 页后点「下一页 / 上一页 / 前往」也一步到位落在分类条（不连卷标题 + 介绍一起显示）、地址栏 hash 不变**、**「下一首 / 上一首 / 随手一首」与「下一组 / 上一组 / 随手一组」点了会滚回笺顶且内容已更新（不是原地不动）**、**搜索下拉拉到很长时不被「指浪诀」盖住**、**弹层「定位原文」在站点 / 教程 / 诗三类里都能关窗并滚到对应条目并高亮**、**中文搜诗默认显示中文题（只有查询词命中英文题才显示英文）**、**弹层「打开官网」文案无 ↗、收藏图标 36px 清晰可见**、**手机在页面空白处画 V 能唤起指浪弹卡，普通滚动 / 对勾不误触**。
4. **改过水印才需要做**：在 324 / 360 / 400 / 440 / 480 / 510 / 540 px 逐档量两侧水印列心，确认与「边界↔诗句」中点偏差在几像素内、不贴边、不压正文；有诗序的诗额外确认水印与正文竖向齐平；四句高低错落符合 2.7（第 3 句介于 1、2 之间）。

---

## 8. 常见坑 / 不要做

| 不要 | 原因 |
|---|---|
| 引入 CDN、远程字体、统计脚本、`fetch()`、在线词典 API | 破坏「零外部请求 / 离线可用」，`file://` 下还会被 CORS 挡住 |
| 把 `poems-data.json` / `words-data.json` 当运行时数据源去读 | 页面从不读它们；这样改既多余又违反纯静态 |
| 只改一份诗 / 词数据 | 两份会不一致，下次重建时改动丢失 |
| 改品牌引语、四个功法名、英文定稿 | 都是已确认的定稿 |
| 把站点弹层加回「食用指南」长文 | 站点定位是轻量分享，用户已明确不做 |
| 把水印改回固定 gap 或 `space-between` | 分别是「拉宽后冻结」和「贴边」，都已被否掉 |
| 把站点分类条改回一行就滚动的横滑 `flex-wrap:nowrap`、删掉 `max-height`，或删掉分页 | 一行就出滚动条、分类看不全；或分类一多手机端堆满屏幕；内容一多，一屏塞不下也不好翻 |
| 把每日单词改回「一天一词」的单卡 | 已明确改成一天三词一组，`wordAnchor` 是组首词，别退回 `currentWord` |
| 把 `.word-paper` 改回固定 `max-width:620px`，或给 `.wi-term` 加回 `word-break:break-word` | 三栏被挤窄后长单词会从中间断行（`collection` → `collectio` / `n`），明明屏幕宽度够却把词拆了；旧版就是这个 bug |
| 把 Hero 四个统计项改回 `<div>`，或让点「EN」承担「跳到单词」 | 「一步到位」有三处入口（Hero 统计数 / 分页翻页 / 诗·词换首换组），共用 `jumpToContent()`；EN 只切语言，混进定位会让切语言时莫名跳走，停在顶部的人会被拉到别处 |
| 把四个锚点的落点改回固定 `120px`（或 CSS 兜底值改回 120px）、把 `heroJump()` 里的动态计算改回固定 `+45px`，或给它们加回 `.reveal` 的 `translateY(22px)` | `.sec-head` 与内容区只差 12px，120px 会让卷标题从 75px 导航栏下露出约 33px；若改回 90px 更糟，加上入场位移后只剩 68px < 75px，分类条 / 笺顶直接被压住（三档均已实测复现） |
| 删掉 `jumpToContent()` / `heroJump()`，或把它改回纯 `href` 原生跳转 | 目标都是 `.reveal`，落点会先空白 / 半透明约 0.7s，要等 observer 触发或动滚轮才显形，看起来就像分类被跳过；函数里的强制显示与显式落点计算缺一不可，且翻页 / 换首换组也依赖它 |
| 搜索命中单词只滚到 `#words` 板块顶部 | 词笺在板块顶部下方约 250px，访问者看不到具体词；命中词不在当前分类池时还会被池首词静默替换 |
| 用 `innerHTML` + 正则做搜索高亮 | 会绕过 `esc()`、误伤标签属性与事件；现有 `highlightTextNodes` 走 TreeWalker 只动文本节点 |
| 改 `data-i18n` 键名却漏改字典 | 页面会直接显示键名 |
| 删外链的 `rel="noopener noreferrer"` | 新标签页安全回退 |
| 往 `innerHTML` 里塞未转义内容 | 现有 `esc()` 已统一处理，新增渲染请照用 |
| 编造词源、典故、读音、英文释义 | 不确定的只留字面或模糊意译；词表释义保持原中文 |
| 增删诗 / 词却不考虑 id 连续性 | `dayNumber() % 长度` 与「第 N / 总数」都依赖它 |
| 删掉 `#home > .wrap{ z-index:5; }`，或把 Hero 的 `.wrap` 与各卷设成同一个 z-index | 搜索结果一多，向下溢出的下拉会被 DOM 靠后的「指浪诀」盖住（已实测复现）；各卷同为 1 时后来者居上 |
| 把弹层「定位原文」改成直接打开外链 | 只有站点有外链、且已有「打开官网」按钮；教程 / 诗没有外部原文，`viewSource()` 的语义是**站内定位**，改掉会破坏一致性 |
| 给站点卡片加回底部「看介绍 / 打开官网」按钮 | 现在**点整卡开介绍弹层、点站名 / 网址跳官网**，底部按钮已无必要；加回去会让两种入口并存、行为不一致 |
| 把站名 / 网址的点击事件冒泡到卡片 | `.site-name,.site-host` 的 `click` 必须 `stopPropagation`，否则跳官网的同时还会弹介绍层 |
| 换成来源不明或 GPL 系词表 | 许可风险，见第 10 节 |
| 把分页改回固定条数 `SITE_PAGE_SIZE` / `TUT_PAGE_SIZE`，或删掉 `reflowPages()` | 页大小必须是「实测列数 × 对应行数常量（`SITE_ROWS_PER_PAGE` / `ROWS_PER_PAGE`）」的动态值；固定条数会在宽屏列多时强行分页（9 站也被拆成两页），窄屏列少时一页塞超过设定行数；删掉 resize 重算会让拉宽 / 缩窄后页码与实际行数不符 |
| 把 `renderPager()` 的 `scrollTop()` 改回 `sec.scrollIntoView({block:"start"})` 滚整节 | 翻页后会把卷标题 + 介绍一起顶到视口里，不是「一步到位」；应落在内容区分类条（86px，卷标题露出 0） |
| 删掉 `stepPoem()` / `stepWord()` 及两个随手处理器里的 `jumpToContent()` | 工具条在诗笺 / 词笺下方，换首换组后页面不动，新内容在视口外看不见；这三处按钮必须滚回笺顶 |
| 给翻页 / 换首换组按钮传 hash，或让它们复用 `heroJump(a)` | 会改地址栏、破坏「按钮只换内容」的语义；hash 同步只属于 Hero 锚点（`jumpToContent` 的第二个参数） |
| 把水印四句错落改回整列 `first-child`/`last-child` 平移，或做成 1→2→3→4 严格下降 | 前者 1、2 句同高看不出逐句错落，后者是楼梯不是错落；现用四条 `span` 的 `translateY`，第 3 句介于 1、2 之间 |
| 把 favicon 拆成外部 `favicon.ico` / `logo.svg`，或只改文件不改 `<link rel="icon">` | 破坏零外部请求；图标是内嵌 data URI，浏览器标签页有缓存，旧图多半是缓存不是没改 |
| 把 V 手势换成 `stepPoem()` 等导航动作，或在宽屏 / 桌面注册监听 | 手势唤起的是**指浪**（随机一站，同页头按钮）；桌面无触屏，注册了也用不上还添乱 |
| 把 V 手势的 `passive:true` 去掉、加 `preventDefault()` | 会拦截页面正常滚动；手势只做识别，不阻挡默认行为 |
| 把「打开官网」按钮文案加回 `↗`、`guide.visit` 改回带箭头 | 定稿文案无箭头；弹层收藏按钮也别从 36px 缩回 16px，手机上会看不见 |

---

## 9. 术语对照

| 术语 | 含义 |
|---|---|
| 指浪 | 页头 CTA 按钮，随机抽一个收录站并弹介绍卡；手机端画 V 手势是它的第二个入口（见 2.11） |
| 拾浪诀 | 第四卷功法名，对应「每日单词」；英文 `Gather the Waves` |
| 站点介绍 | 站点详情弹层：一句话定位 + 一两句介绍 + 分类 + 前往按钮（旧版「食用指南」已废）；**由卡片点击与搜索命中两路进入**，站名 / 网址点击才是直接跳官网 |
| 6 项窗口 | 诗区 / 词区的筛选统一只列 6 个签，以当前项（词区为组首词）为中心，靠近池末尾自动补齐 |
| 组首词 / `wordAnchor` | 每日三词组的第一词 id；主笺一次渲染它起步的 3 个词 |
| 筛选池 | `poemPool()` / `wordPool()`：翻页只在池内循环 |
| 笺底水印 | `linesT` 繁体原帖竖排，左右各两句，朱砂淡色；四句高低错落，第 3 句介于第 1、2 句之间 |
| 诗序 | 原题里「序 + 题」结构，拆成 `preface` + `titleShort`，原题不动 |
| 每日一首 / 每日三词 | 按本地日历日确定性选，零请求、无需存储、刷新不变；词是「一组三词」 |
| 定位原文 | 详情弹层底部按钮：关窗 → 站内定位到该条目的完整呈现处并高亮；**不是**打开外部原站（那是「打开官网」） |
| 描边脉冲 / `is-flash` | 「定位原文」落地后给目标卡片 / 诗笺的一圈 2.4 秒提示，用 `outline` 动画，不改布局与层叠 |

---

## 10. 词库来源与许可

### 10.1 为什么是 4352 词，不是 4394 词

最初候选是 qwerty-learner 的 CET4 / BEC词表（4394 词）。核查后发现该仓库 `LICENSE` 为 **GPL-3.0**，且其 `public/dicts` 目录（393 个文件）没有独立的 README / LICENSE / 来源说明，许可与出处不清晰，**已弃用**。

最终采用 **CodeVocab**（`github.com/wjt2018/codevocab`，MIT）的 `wordbooks/cet4.json` / `business.json` / `programmer.json`，按单词小写去重合并（跨分类的词 `c` 收进多个分类），得到 **4352 词**：四级、商务、编程三类，比原方案多了 `programmer` 一类。这是目前能安全内嵌的全量。

### 10.2 数据出处

| 内容 | 来源 | 许可 |
|---|---|---|
| 词表 / 分类 | CodeVocab `wordbooks/*.json` | MIT |
| 中文释义、英式音标 | ECDICT | MIT |
| 美式音标 | CMUdict | BSD 风格 |

`p`（美音）取 `phonetic_us`，`q`（英音）取 `phonetic`，`m` 取 `meaning`；只做去零宽字符与 trim，**不改写原文字面**。全库无空释义，缺美音 7 条、英音齐全。

### 10.3 MIT 许可文本（CodeVocab）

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

---

## 11. 部署（GitHub Pages）

线上地址 `https://yanxou.github.io/oncvo/`。仓库 `https://github.com/Yanxou/oncvo.git`，无构建步骤——`.github/workflows/deploy-pages.yml` 在 push 到 `main` 时把仓库根目录整个上传为 Pages artifact 再部署：

1. `actions/checkout@v4` 取源码
2. `actions/upload-pages-artifact@v3` 上传 `.`（整个仓库，含 `index.html` / 两份 json 副本）
3. `run: sleep 10` —— **别删**：artifact 元数据 API 有延迟，紧接部署会报 `Found 0 artifact(s)`；历史坑还包括重跑产生重复 `github-pages` artifact（需清理后重跑）
4. `actions/deploy-pages@v4` 部署，权限 `pages:write` + `id-token:write`

改完 `index.html` 后提交并推送到 `main`，等 Actions 跑完（绿色），再硬刷线上页面验收。仓库需是 public、Settings → Pages 的 Source 设为 **GitHub Actions**。 push 后可用 `curl -sL https://yanxou.github.io/oncvo/ | grep '你的新文案'` 确认上线。

**Git TLS（本机 Windows）**：schannel 后端曾报 `CRYPT_E_NO_REVOCATION_CHECK`，openssl 后端又缺 CA。现行做法是先导出 Windows 根证书到 `C:/Users/Yanxou/AppData/Local/Temp/oncvo-ca.pem`，推送时显式指定而不关闭校验：

```bash
git -c http.sslBackend=openssl -c http.sslCAInfo="C:/Users/Yanxou/AppData/Local/Temp/oncvo-ca.pem" push origin main
```

换机器 / 证书过期时需在目标机重新导出根证书；**不要**用 `git config --global http.sslVerify false` 绕过。
