# css/ — 样式手册

- 职责：全站样式、设计权杖、动效降级
- 被谁依赖：`index.html`（入口）与 `artist.html`（歌手页）皆以 `<link>` 载入；
  `js/app.js` 只切换 class 与自订属性，不写样式

## 分节索引

| 节 | 内容 |
|---|---|
| 1 | reset 与设计权杖（`:root` 自订属性） |
| 2 | 全域氛围（颗粒、背景） |
| 3 | 开场帘幕 |
| 4 | 顶栏 |
| 5 | 控制项（按钮、胶囊、语言切换） |
| 6 | 主视觉扇形（可左右翻的专辑轮播） |
| 7 | 数字带 |
| 8 | 歌名带 |
| 9 | 区块标题共用样式 |
| 10 | 专辑展柜（原生横向卷动 + 拖曳／箭头） |
| 11 | 作品年表 |
| 12 | 曲目总表 |
| 13 | 页尾 |
| 14 | 专辑抽屉 |
| 15 | 提示条 |
| 16 | 进场揭示 |
| 17 | 年轮 |
| 18 | 年代分期 |
| 19 | 封面墙 |
| 20 | 数据面 |
| 21 | 长篇与短篇 |
| 22 | 合作者 |
| 23 | 代表曲 |
| 24 | 播放（曲目控制项与底部播放列，含图示的悬停说明） |
| 25 | 响应式（1100 / 860 / 620 三档） |
| 26 | 入口页（立体唱片架、三阶段入场、档案标签与年份轴） |
| 27 | 全屏歌词舞台 |
| 28 | 歌曲档案 Song Archive（顶列翻页、唱片视觉、创作资讯、底部两个文字型入口） |
| 29 | 歌曲状态列 Mini Song Bar（底部「当前档案卡」，含换歌的两段错峰与让位） |
| 30 | 完整歌词舞台外框（Task 04：顶栏、渲染宿主、底部控制列；渲染在 shadow root 内） |
| 31 | 可选自订指针（Task 13：预设关闭，只在展品互动区显示，不取代原生游标） |
| 32 | `prefers-reduced-motion` 降级（永远排在档案最后，覆盖才会生效） |

另有 `motifs.css`：每位歌手的专属装饰（母题），钩子是根元素 `data-motif`，
由歌手 `meta.mjs` 的 `theme.motif` 声明。目前八组：
`ink`（周杰伦）、`halftone`（陶喆）、`midnight`（Taylor Swift）、`aria`（林志炫）、
`ripple`（林俊杰）、`groove`（方大同）、`prism`（邓紫棋）、`neon`（薛之谦）。
一位歌手一组规则，只做氛围与细节，
不改版式、不动正文对比度，装饰色一律取 `var(--accent)`（令牌换色时母题自动跟随）。
`halftone` 另用 `mask-image` 让网点由中心带往边缘淡出，只取 `var(--accent)` 与 `var(--ink-0)` 混色。
歌手页的抽屉另接受专辑层主题：面板上的 `--accent` / `--accent-on` 由 app.js
按该张封面派生（构建期算好对比），打开抽屉即进入这张唱片自己的色彩世界。

窄屏（≤860px）另有两处结构件：章节条 `.chapters`（顶栏下方的 sticky 入口，
标签取自桌面导览）与目录三视图切换 `.cat-views`（窄屏可横向滚动）。
「浏览」与「试听」分成两颗控制项：`.album-play`（展柜卡片）与 `.wt-play`（封面墙角落）。

入口页的舞台尺度由 `.ld-hero` 的 `--ld-cover` 决定：
`clamp(196px, min(62vw, 40vh), 400px)`，另在 ≤860px 收成 `clamp(196px, min(62vw, 40vh), 300px)`、
≤620px 收成 `clamp(168px, 58vw, 238px)`。实测中央封面 1440×900 → **360px**、
1366×768 → **307px**、390×844 → **226px**（旧文件写的「桌面 253px 至 328px」已过时）。
封面组的位置用 `data-off` 对应
`--x` / `--yh` / `--s` / `--ry` / `--rh` / `--rxh` / `--hg` / `--tz` / `--o` / `--z` 等自订属性，
位移以自身封面宽的百分比计算，不依赖每次切换量测版面。
**纵深由每张卡自己的 `perspective(1400px)` 提供**（`--tz`：中央 0、相邻 −64px、远端 −140px），
不是祖先 `perspective` ＋ 子层 `preserve-3d`——后者会吃掉后排卡片的指标命中，见下方变更影响路由。
歌手色由 JS 写在 `.ld-hero` 的 `--accent` / `--accent-on`，
只点缀印章、选中态、主按钮与低强度光晕。

28 节的歌曲档案（Song Archive）是第三层模态：`.sarch` 叠在抽屉（`.sheet`）之上，
把「一首歌」当成一份独立档案。它的进场是四段错峰，时长要一起看：
`.sa-scrim` 淡入 .62s、`.sa-panel` 淡入 .8s，内部四个区块（`.sa-head` / `.sa-art` /
`.sa-craft` / `.sa-acts`）各 .6s 并依序延迟 40／120／180／240ms，最后一段在 840ms
内结束，整体落在 600–1000ms 的区间。旧页面不是被压暗的，而是被这层不透明的墨幕
盖掉（实测底色 `rgba(4, 4, 6, .82)` 加 14px 背景模糊），所以**不得**去压 `main` 的
`opacity`：分组不透明度会把主视觉那棵 3D 子树压平。唱片 `.sa-disc` 是静态的同心圆
沟纹、不做旋转；封面平均色 `--amb` 只做两层低透明度光晕（≤ .30），
不参与文字、边框、按钮或任何状态的著色。

模态层的 z-index 堆叠要成套看：抽屉 990 → 歌曲档案 1000 → 歌词舞台 1002 →
播放列 1005 → 提示条 1010（歌词舞台原本是 90，这次一并改为 1002，
并移除 `html.has-lyrics .player { z-index: 95 }`）。固定层（播放列）会盖住档案底部的
就地说明，所以 `body.has-player` 下 `.sa-inner` 要留下相应的底部留白。

创作资讯在档案里是**两栏**（`.sa-notes`：事实表 `.sa-facts` ＋ 署名栏 `.sa-credits`），
两栏并排而不是接成一长串，是为了守住底部两个入口的首屏位置：实测左栏本就是较高的
那一栏，署名接在下面会把 `.sa-acts` 由 845 顶到 1049。署名栏只放四个规范角色；
其他署名（值常带录音室与城市；实测 1322 笔里只有 162 笔有，多数曲目不会出现这一行）
与逐曲文案、时代背景走入口之后的 `.sa-story`。
`.sa-story` 是独立的格线列（`grid-template-areas` 的 `story`），
区块不存在时整列不占高度；≤860px 时 `.sa-notes` 收回单栏（那时一栏只剩 300–700px）

**29 节的歌曲状态列是页面层，不进那套模态堆叠**：`z-index: 985`，高于颗粒（900）
与所有版面内容，低于抽屉（990）以上的每一层模态——模态开著时它被盖掉，
不与模态抢版面；播放列（1005）是固定层，有播放列时整张卡往上让开
（`--msb-b`），桌面留 18px 间隙、390px 贴齐播放列上缘。
卡片是 `position: fixed`、桌面 `left: 50%` ＋ `--msb-x: -50%` 置中、
`max-width: min(92vw, 46rem)`；≤620px 收掉 `--msb-x` 与左右描边、圆角归零，
整张贴满萤幕宽度。让位由 `body.has-msb`（底部内距）与 `html.has-msb`
（`scroll-padding-bottom`）两条规则承担，数字要与卡片实测高度对得上
（桌面 62px、390px 59px），改内距就要一起量。

**全站小字下限 12px 是硬约束，没有例外**：本轮在两处抓到违规并修掉——
新增的舞台外框（`.sf-kicker`／`.sf-lab` 曾用 `.72rem` = 11.52px、`.sf-status` `.74rem` = 11.84px）
与**既有**的抽屉官方入口（`.sl-label`／`.sl-link`／`.sl-note` 同为 `.72`／`.74rem`）。
后者之所以长期没被发现，是因为下限扫描只量了 `main/header/footer`，
抽屉关著时那一段 `offsetParent` 为 null、量不到。**做字号下限复验时要把
抽屉、歌曲档案、歌词舞台都打开再量**，只扫首屏会漏掉一整类。
现在 `style.css` 与 `motifs.css` 扫 `font-size` 已无低于 12px 的宣告。

**30 节只画舞台的外框，歌词渲染在 shadow root 里**：`#sfHost` 是渲染宿主，
`stage/src/entry.jsx` 的 React 根与上游 199 KB 的 Tailwind 样式都留在里面，
所以站点样式与舞台样式互不外泄。外框是 `position: fixed`、z-index 1003
（盖过歌曲档案 1000，播放列 1005 仍在上层），格线三列 `auto minmax(0,1fr) auto`
——**标记顺序必须是顶栏 → 宿主 → 控制列**，顺序写反会让顶栏占走 `1fr`
（实测顶栏被撑到 1441px、宿主高度 0）。`body.has-player` 时控制列底部要让开
播放列高度。宿主在 shadow root 内的尺寸由注入样式开头的 `:host` 与
`.stage-full-root` 两条决定（文件 CSS 进不去 shadow root）。

**31 节的可选指针不取代原生游标**：`.cursor-custom` 只把两个装饰层（`.cur-dot`
5px 圆点、`.cur-ring` 26px 细环）打开，两者都 `pointer-events: none`；
显示与否由 `js/cursor.js` 依指标所在元素切 `.cursor-on`／`.cursor-hot`，
不是全域 `cursor: none`，所以输入栏、卷动条、外部连结与可选文字仍是原生指针。
`(pointer: coarse)`、`(hover: none)`、`prefers-reduced-motion`、`forced-colors`
四种情况在 CSS 与 JS 两边都停用。

## 设计权杖

- 墨与纸：`--ink-0` `#08080A`、`--paper` `#F3F0EA`、`--paper-2` `#A9A59D`、`--paper-3` `#8A867E`
- 描边三档：`--line` `--line-2` `--line-3`，`--line-2` 是 3:1 非文字下限
- 强调：`--accent` `#E0412B`、其上文字 `--accent-on` `#0A0A0B`
- 品牌印记（站徽）：**位图，不是 CSS 上的字形**。母版是 `assets/brand-mark.png`
  （1254×1254，设计定稿原档，不改不重绘），派生 `favicon.ico`（16/32/48）、
  `icon-32.png`、`icon-64.png`、`icon-180.png` 与 `apple-touch-icon.png`（180 全出血）。
  4 节 `.brand-seal`（歌手页顶栏）与 26 节 `.ld-seal`（入口铭牌）只负责盒子尺寸，
  背景、圆角与红心全在图里，所以样式里**没有任何品牌色令牌**——色锁仍只有 `--accent`。
  母版汇出时外圈是白底（非透明），派生时按实测圆角半径 21.05% 重算遮罩才得到干净边缘；
  细节见 `.agents/notes/`。歌手的印章字仍在开场幕 `.boot-seal` 与页尾 `.foot-seal`，
  那是歌手层的身分，不是站徽
- 圆角：`--r` 6px、`--r-pill` 999px。**明列例外**：入口的 `.ld-cta` 与歌手页
  `.hero-cta` 内的按钮是**文字型按钮**（透明底、无圆角，hover 时底部长出 1px 强调色细线；
  `.ld-cta` 的箭头是文字符号 `→` 而非 svg）。其余图示型控制项（顶栏、展柜箭头、播放列、抽屉）
  仍一律 `--r-pill`——这是刻意例外，不是遗漏
  这个例外的消费点现在有四个：`.ld-cta`、`.hero-cta .btn`、**`.sa-act`**
  （歌曲档案底部的两个入口，见 28 节）与 **`.msb-title`／`.msb-act`**
  （歌曲状态列的歌名与「查看歌词」，见 29 节）
- 字体四族，一职一族：`--f-serif` 中文标题（Noto Serif SC）、
  `--f-display` 拉丁铭牌（Cormorant Garamond）、`--f-num` 数字与年份（Bodoni Moda）、
  `--f-sans` 正文与控制项（Noto Sans SC）
- `--f-display: 'Cormorant Garamond', 'Bodoni Moda', 'Noto Serif SC', 'Songti SC', serif;`
  消费点：`.ld-en` `.ld-branden` `.ld-est` `.ld-stats` `.ha-en` `.brand-text .bt-en`
  （歌手拉丁名、`SOUND ARCHIVE`、`EST. 1997`、档案标签）。字组里垫 Noto Serif SC，
  混排的汉字才不会掉到系统预设衬线
- 拉丁展示体自托管：latin 与 latin-ext 子集、字重 400／500，新增 2 个 woff2
  （37,640 B latin、33,736 B latin-ext，合计 71,376 B），授权 OFL 见
  [../assets/fonts/licenses/OFL-CormorantGaramond.txt](../assets/fonts/licenses/OFL-CormorantGaramond.txt)，
  抓取脚本 `_data/fetch-display-font.ps1`（纯 ASCII、幂等：重跑输出 `downloaded=0 reused=4`
  且字体表 SHA256 不变）
- 尺度：`--gutter` `--page` 1440px `--nav-h` `--sect`

- 播放列的**实测**高度：单列 74px、≤860px 两列 99px（25 节覆写）。它与 24 节
  为播放列留的让位（78px／92px）不是同一个数——那两个是当初算的。
  任何要为播放列让位的东西都要用这两个实测值。目前的消费点是 28 节在
  `body.has-player` 下给 `.sa-inner` 的底部内距
  （桌面 `calc(clamp(56px, 8vw, 108px) + 76px)`、窄屏 `calc(56px + 104px)`），
  播放列换版式（少一行、字级变动）时要重量这两个数

- `--pl-h`：播放列的**实测**高度，单列 74px、≤860px 两列 99px（25 节覆写）。
  它与 24 节为播放列留的让位（78px／92px）不是同一个数——那两个是当初算的，
  这是 29 节量出来的。歌曲状态列用它算 `--msb-b` 与 `body.has-player.has-msb`
  的底部内距，所以播放列换版式（少一行、字级变动）时要重量这一颗
## 变更影响路由

改这里 → 必跑：

- 任何分节 → 站点 E2E（结构计数 20 项 + 图片 0 破图 + 无横向溢出），入口页与歌手页都要
- 1 节权杖 → 额外检查对比度（正文 4.5:1、非文字 3:1）；改动字级不得低于 `.75rem`
- 6 节主视觉 → 额外确认 `.fan-card` 保持 44px 以上可点面积、焦点可见，
  且悬停回馈不沿用入场那条 1.15s 过渡（否则滑鼠上去要等很久才有反应）；
  悬停避让只叠加 `--hs`（缩放乘数）与 `--hx`／`--hy`（额外位移），
  不改行内设的 `--fx`／`--fs`——行内自订属性优先序高于样式表。
  避让方向由 JS 算（轮播环形，DOM 顺序与视觉左右不一致），
  纯姊妹选择器 `~` 会把左边那两张也往右推。
  **几何三个旋钮互相牵制，改一个要量三个**：`.hero-art` 的 `aspect-ratio`
  （竖向留白）、`.fan-card` 的 `width`（封面大小）、`FAN_SPEC` 的 `x`
  （扇形张角＝横向跨度）。五张的横向跨度约是单张宽的 1.9 倍，
  所以放大封面必然外溢容器、吃掉与左栏标题的间隙——三者要一起调，
  并实测「与左栏标题的间隙」仍 ≥ 40px、竖向填充率不再空掉一半
- 6 节主视觉的**纵深** → 重叠封面堆（`.fan-card`）只能用每张卡自己的 `perspective(1400px)`，
  **不得**改回祖先 `perspective` ＋ 子层 `transform-style: preserve-3d`：那会形成真正的
  3D 脉络，被 `translateZ` 推远的卡片在真实指标下命中不到自己（实测命中率 72.3%，
  439 点穿透到宿主 `div.fan`，`click.target` 是 `DIV.fan`），而 `document.elementsFromPoint`
  仍回报该卡，所以 DOM 断言验不出这条回归。验收一律用真实指标（`page.mouse.click`）与
  命中取样，且辅助函式不得在真实点击失败时静默回退成 `element.click()`。
  不重叠的展柜（`.album-card`）／封面墙（`.wall-tile`）仍保留 `preserve-3d`（实测点击正常）
- 4 节顶栏 → 额外确认歌手切换器开合与 `Esc` 关闭；390px 下顶栏无溢出
- 10 节展柜 → 额外确认 `.rack-viewport` 的 `scrollWidth > clientWidth`（先切到展柜分页再量）、
  拖曳与箭头都可卷、`.rack-step` 到端 disabled
- 24 节播放 → 额外确认强调色底上的图示用 `--accent-on`；
  图示提示用 `::after` + `content: attr(aria-label)`，`.pl-btns` 首尾两颗要往内对齐，
  否则贴著视窗边缘会被裁掉
- 25 节与末节 → 额外跑 380px 与 `prefers-reduced-motion` 两种模式。
  末节的降级要**连 `animation-delay` 一起归零**：只把 duration 压成 0 而留著 delay，
  分阶段入场的元素会停在起始态（`opacity: 0`）近三秒才出现
- 26 节入口 → 额外确认：封面组位置由 `data-off` 决定且远端组带 `hidden`；
  `.ld-stage` 保留 `overflow: clip` 与 44px 触控目标；减少动效下取消侧转；
  首屏四要素（品牌、中央封面、当前资讯、主操作）在 1366×768 与 390×844 都在折线以上。
  入口页的 `.ld-title`／`.ld-headrow`（「选一位歌手」那一行）已移除，不要再加回来。
  **三阶段入场只由类驱动**：`html.ld-booting`（序列跑完，`BOOT_MS = 3400`）→ 基础态
  `is-ready`，JS 只切类；每个 `@keyframes` 的结束值必须等于基础态，否则移类时会跳一下；
  `prefers-reduced-motion` 下必须立即收敛（不得让人等 3.4 秒）。
  排程的**权威**是 CSS 的 `animation-delay`（品牌 .12s；舞台 .7s；光晕 .9s；
  远端／相邻／中央封面 .95 / 1.15 / 1.35s；说明牌 2.0–2.35s；年份轴 2.45s；
  切换列 2.75s；提示 2.9s）。
  墙钟实测另有约 250–350ms 的固定起算延迟（样式表解析与首次样式计算），
  所以绝对毫秒会比宣告值晚一截，但**间隔逐段吻合**：远端→中央 204ms（宣告 200ms）、
  中央→说明牌 613ms（650ms）、说明牌→切换列 710ms（750ms）、
  `ld-booting` 于 3567ms 移除（`BOOT_MS` 3400 + 计时器）。要用毫秒对帐时先讲清楚基准。
  折线实测三档：1440×900 品牌／舞台／CTA 底缘 84 / 510 / 810，
  1366×768 → 80 / 442 / 735，390×844 → 78 / 349 / 636

**6 节与 26 节的透视改动要验真实指标命中**：这两节的重叠封面堆用的是每张卡自己的
`perspective()`，不是祖先 `perspective` ＋ 子层 `preserve-3d`。改动后必须用
`page.mouse.click()` 真实事件（不可用 `element.click()`）确认「点侧封面会把该张翻到中央／
选中该歌手」，并用 `el.matches(':hover')` 做命中取样——`document.elementsFromPoint`
会回报被遮住的卡片，DOM 断言验不出这类回归。详见根 [AGENTS.md](../AGENTS.md) 的活跃坑。

- 29 节歌曲状态列 → 额外实测（独立 1:1 chromium）：卡片与播放列在任何一档都不重叠
  （1440 桌面 18px 间隙、768 18px、390 贴齐上缘）；卷到页底时卡片不盖住最后一行正文；
  390px 无横向溢位、卡片内无 <12px 字；长歌名截断成一行且卡片高度不变（实测 25 字的
  歌名仍是 59px）。**量动效要在页内用 rAF 逐帧取样**：淡入是 `.6s`（实测完全到位 523ms、
  0.95 在 378ms），换歌是两段（旧卡退到 −8px → 新卡 +8px → 0，实测 714ms）。
  它的两段 easing 用 `--ease-2` 而不是站点惯用的 `--ease`：后者 30% 就走完 95%
  （实测淡入 181ms 就「到位」），读起来正是需求要避免的快速弹出；
  **改这一节的 easing 要重量淡入的到位时间**

## 刻意保留的格式

`style.css` 未纳入 Prettier，采一行多属性的紧凑分组写法。
理由与代价见 [../.prettierignore](../.prettierignore)。

使用约束见 [AGENTS.md](AGENTS.md)。
