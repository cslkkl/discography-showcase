# js/ — 脚本手册

- 职责：资料出口与全部检视逻辑
- 被谁依赖：入口页 `index.html` 载入 `data.js` + `landing.js`；
  歌手页 `artist.html` 依序载入 `data.js`、`lyrics.js`、`lyric-stage.js`、`cursor.js`、`app.js`
- 跨模组契约：`app.js` 在 `window` 上放两个入口给舞台与指针用——
  `window.JCTracks`（`trackOf` / `albumAny` / `artistOfAlbum`，跨歌手解析一首歌）
  与既有的 `window.JCLyrics`；`lyric-stage.js` 提供 `window.JCLyricStage`，
  `cursor.js` 提供 `window.JCCursor`

## 档案

### `data.js`（生成物，勿手改）

- 产生者：`_data/build.mjs`，指令 `npm run build`
- 形状：`window.DISCOGRAPHY = { toSimplified, order: [歌手id], schema, artists: { 歌手id: 展示集 } }`
  - `schema` 是歌曲档案资料模型的契约宣告（`version`、`required`、`optional`、
    `lyricsLine`、`lyricsInline`）。要判断栏位形状时读它，不要靠猜
- 每个展示集含原「歌手全集」的 `albums` / `tracks` / `eras` / `collaborators` /
  `longest` / `shortest` / `growth` / `gaps` / `signature` / `distribution` / `stats` /
  `toSimplified`，另加身份栏位 `id` / `name` / `en` / `seal` / `tagline` /
  `taglineEn` / `intro` / `heroFan` / `covers` / `tint`，以及年份时间轴 `timeline`。
  `covers` 仍在使用中：入口页 `landing.js` 取每位歌手 `covers` 前三张组成封面组；
  `heroFan` 只在歌手页主视觉还是「精选五张」时用过，改成走完 `albums` 的轮播后
  已无取用者（保留是为了不改资料契约，新渲染不要再依赖它）
- 每首曲目另带一份 `song` 纪录（见 [../docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md)
  的「歌曲档案」）：`id` `no` `title` `artist` `album` `albumId` `year` `duration`
  `durationSec` `cover`，四个署名栏位 `lyricist` `composer` `arranger` `producer`
  恒存在（空字串＝未收录），选填 `credits` / `description` / `story` / `tags` / `lyrics`。
  未收录的选填栏位不写进产物
- `timeline` 是「某一年发行了哪些作品」的索引：
  `[{ year, count, albums: [专辑id], songs: [song.id] }]`，依年份排序
- 内嵌 OpenCC 的 `TSPhrases` 与 `TSCharacters` 供 `toSimplified()` 使用
- 改这里的栏位等于改检视层契约，须同步 [../docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md)

### `app.js`（歌手页，手写，IIFE，无依赖）

- 职责：读 `?a=<id>` 取得对应歌手的展示集，渲染全部展示面、绑定互动、处理繁简转换
- 入口处把展示集赋值给内部变量 `JC`，因此渲染器内部全部沿用 `JC.*`，换歌手不需要改渲染函式
- 没有参数或 id 不存在 → `location.replace('index.html')` 回入口
- 页面上所有会写出歌手名字的槽位（标题、描述、印章、品牌副题、主视觉眉题与首行、
  MediaSession 的 artist）一律由 `applyArtistChrome()` 从资料填充
- 歌手切换器：`bindArtistSwitch()` 由 `DISCOGRAPHY.order` 生成选单，当前歌手打勾，
  选单尾附「所有歌手」回入口；点外关闭、`Esc` 关闭。
  点歌手项目是**就地换资料**（`applyArtist`），不整页导航，所以正在播的歌不中断

主要函式分组：

| 分组 | 函式 |
|---|---|
| 歌手解析 | 档案顶部：`?a=` → `JC`，无效即回入口 |
| 繁简 | `walkText` `walkEl` `localize` `setLang` |
| 建构工具 | `el` `esc` `srcset` `frag` `iconPaths` `playBtn` |
| 开场 | `runBoot` `finishBoot` |
| 主视觉轮播 | `renderFan` `fanPaint` `fanGo` `fanOffset` `fanHover` `resetFanShift`（走完 `albums`，点两侧翻、点中央开抽屉、方向键／Home／End；悬停或聚焦时该张跳出来、其余照视觉方向让开；换片是 `is-shifting` → 换位 → `is-arriving` 的两阶段状态机） |
| 环境光 | `setAmbient`（把当前专辑的 `sourceAvg` 以 `"r, g, b"` 写进 `#hero` 的 `--amb`，CSS 端以 `rgba(var(--amb), α)` 消费） |
| 各展示面 | `renderAll` `resetHosts` `renderFigures` `renderMarquee` `renderRings` `renderRack` `renderChrono` `renderEras` `renderWall` `renderGrowth` `renderGaps` `renderBars` `renderFacts` `renderRanks` `renderCollab` `renderPicks` `renderChapters` |
| 展柜卷动 | `measureRack` `paintRackFromScroll` `rackStepBy`（原生横向卷动；拖曳、左右箭头、←→／Home／End 共用一条路径） |
| 曲目总表 | `buildIndex` `renderCat` `renderCatBase` |
| 抽屉 | `openSheet` `closeSheet` `stepSheet` `trapFocus` |
| 歌曲档案 | `archiveNo` `songOf` `eraOfYear` `creditRowsHTML` `extraCreditsText` `proseHTML` `CREDIT_ROLES` `trackCollab` `archiveHTML` `saSay` `saPaintNav` `openArchive` `closeArchive` `stepArchive` `openLyricsFor` `bindArchive` `trapArchiveFocus` `setLive` `ambTriple` `trackActions` `trackNameButton` |
| 播放 | `trackOf` `syncPlayingRows` `plPaint` `plLoad` `plSelect` `plStep` `plClose` `setMediaSession` `initAudio` `syncRangeFill` |
| 歌曲状态列 | `msbNodes` `msbPaint` `msbShow` `msbHide` `msbPlaying` `msbFocus`（底部「当前档案卡」`#msb`：只在「点了一首歌」时出现，见下节） |
| 歌手外观 | `applyArtistChrome`（品牌、题名、眉题，以及档案层 `#haEn`／`#haMeta`／`#haNote` 与年表轴 `#heroAxis` 的渲染都在这里） `bindArtistSwitch` `applyArtist` |
| 揭示 | `observeReveals` |
| 其他 | `toast` `magnetize` `bindChrome`（内含 `bindSleeve`） `bind` `init` |

就地在歌手间切换：

- `init()` 与 `applyArtist(id)` 共用 `renderAll()`，不各留一份渲染清单
- `applyArtist()` 先 `resetHosts()` 再重绘，最后 `syncPlayingRows()` 重新标记正在播的那列；
  `<audio>` 不重建，所以换歌手时播放不中断
- `resetHosts()` 清的是 `appendChild` 型宿主（`APPEND_HOSTS`）与模组级 `index`／`fanCards`／
  `cards`／`ringNodes`／`legendNodes`／`ringsLive`；`buildIndex()` 自己也清 `index`
- 换歌手用 `history.pushState` 更新 `?a=`，`popstate` 就地套用，不触发整页导航
- `resetFanShift()` 在换歌手时收回换片状态机的全部状态（两个计时器、`fanPending`、
  `fanShiftBusy`、`heroArt` 上的 `is-lit`）。留著上一位歌手的计时器，它会在新资料上
  补跑一次 `fanPaint()`，把新歌手的轮播多推一格

歌手页的档案层与年表轴（都在 `applyArtistChrome()` 内）：

- 档案层 `.hero-archive`：`#haEn` 取 `JC.en`（缺就退回 `JC.name`）；
  `#haMeta` 由 `stats` 拼成「2000 至 2026 · 16 ALBUMS · 175 WORKS」；
  `#haNote` 取 `lastSentence(JC.intro)`，即 `intro` 的**末句**，不新增手写文案。
  `#heroEyebrow` 只留 `tagline`，不再重复拉丁名（同一个拉丁名曾在首屏出现两次）
- 年表轴 `#heroAxis`：每张专辑一道 `.ha-alb` 刻痕、每个阶段起点一颗 `.ha-dot` 圆点与
  `.ha-year`、阶段名 `.ha-title`；位置 = `(year − from) / (to − from)` 写进 `--p`
  （年份运算在 JS，CSS 只负责画）。末阶段 `to > from` 时另立一个 `--p: 100%` 的端点标记，
  否则端点会与该阶段自己的标签叠在同一个位置。刻痕与圆点 `aria-hidden`，
  整条轴以 `aria-label` 交代。实测林志炫 14 个子项、周杰伦 5 个年份标签（2000/2005/2010/2022/2026）
- `bindSleeve(host)`：展柜与封面墙共用的指标追踪，同一条 rAF 内写 `--px`／`--py`
  （聚光位置）与 `--rx`／`--ry`（微倾，上限 2.2deg）；`pointerleave` 时清掉角度。
  热路径只读一次 `getBoundingClientRect`，`pointerType === 'touch'` 与减少动效下不介入

歌曲档案（Song Archive）：

- 让「歌」成为独立入口：点歌名不再是播放或展开清单，而是进到一首歌的档案空间。
  三条入口都走 `data-archive="albumId:n"` 与同一个出口 `openArchive(albumId, n)`：
  曲目总表的歌名钮、抽屉曲目列的歌名钮、代表曲（`.pick`）
- 曲目列改成档案式条目并长出悬停动作：编号栏是播放钮、歌名是档案入口，
  另有三个指标捷径（`▶ 播放`／`◎ 阅读歌词`／`→ 查看档案`）由 `trackActions(a, t)`
  产生。它们是 `span` 加 `aria-hidden`，**不进 Tab 序**：键盘与读屏走的是编号栏播放钮
  与歌名钮，所以每列恰有 2 个 Tab 停点。`trackNameButton(a, t, cls)` 是曲目总表与
  抽屉曲目列共用的歌名钮建构子
- 档案是叠在抽屉之上的模态（`z-index` 1000；抽屉 990、歌词舞台 1002、播放列 1005、
  提示条 1010）。开启时把还在底下的抽屉标 `aria-hidden="true"`，关档后还原
- 内容由 `archiveHTML(a, t)` 产生；每一首歌的档案纪录走 `songOf(a, t)`：
  `t.song` 存在就直接用（`build.mjs` 产出的每首歌自带纪录：`no` `title` `artist`
  `album` `year` `duration` `cover`，四个署名栏位 `lyricist`／`composer`／
  `arranger`／`producer`，以及选填的 `credits`／`description`／`story`／`tags`），
  不存在就由曲目与专辑就地补出同样的形状——HTML 更新而 JS 还是快取的旧版时，
  画面与从前一致。`eraOfYear(y)` 找出这首歌落在哪个年代分期；`archiveNo(a, t)` 给
  全歌手目录的笔次（`song.no` 优先，没有才自己数），`trackCollab()` 从歌名抽合作者。
  资料模型与理由见 [../docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md) 的「歌曲档案」
- 创作资讯分两栏（`.sa-notes`）：左边是这首歌的事实表（`曲序`／`发行`／`出版`／
  `长度`／`音源`／`歌词`／`合作`／`选录`），右边是署名栏 `.sa-credits`。
  署名栏只放四个规范角色（`CREDIT_ROLES` 定顺序，`creditRowsHTML(s)` 产生；
  四个都没有时留一列「署名／未收录」）。**其他署名**（混音／母带／吉他／OP…）
  不放这一栏：它们的值常带录音室与城市（实测「Randy Merrill at Sterling Sound
  (New York, NY)」），塞进两百多像素宽的栏位会折成三四行，把底部两个入口顶出首屏
  （实测 `.sa-acts` 底缘 845 → 1049）。`extraCreditsText(s)` 把它们整理成一行，
  放到入口之后的补充区。**这一行多数时候不存在**：实测 1322 笔 `song` 记录里
  只有 162 笔带其他署名（`credits.json` 816 条里 146 条），所以补充区平常
  只有逐曲文案与时代背景
- 补充区 `.sa-story` 在**两个入口之后**：`其他署名`、`歌曲介绍`、`创作背景`、
  `时代背景 · <分期名>`。逐曲文案的长度不可预期，放在入口之前一填上文案就会把入口
  推下折线；`时代背景` 取 `eraOfYear()` 的分期说明（既有编辑层文案，不新增）。
  四段都空时整个区块不产生
- 关闭有 900ms 收尾：先移除 `is-open` 等淡出跑完，才设 `hidden` 并清空内容。
  守卫用序号 `saSeq` 而**不是** `saOpen()`：收尾期间 `hidden` 还是 false，
  用后者会恒为真、档案再也收不掉。淡出途中重开要补回 `is-open`，
  否则内容换好却停在透明态
- `Esc` 的先后：档案开著而歌词舞台也开著时，先关舞台、档案留著。所以 `bindArchive()`
  必须在 `initAudio()` 之前呼叫（两支都在 capture 阶段的 `document` keydown 上，
  先注册者先处理），且舞台开著时档案整支让路
- 换歌手（`applyArtist`）以 `{ instant: true, keepFocus: true }` 就地收起档案，
  免得它指著上一份目录
- 颜色沿用两条既有通道：`--accent` 取该张专辑派生的色（与抽屉面板同一条规则），
  封面平均色走 `--amb` 只做低透明度光晕。`ambTriple()` 由原 `setAmbient()` 拆出，
  两者共用同一个十六进位解析出口
- 顶列 `saPaintNav(hit)` 写第几首／共几首与专辑名，`#saPrev`／`#saNext` 到端各自
  `disabled`；`stepArchive(d)` 只在该张专辑内走。`saSay(msg)` 是档案底部的就地说明
  （不开空舞台、不弹 toast 盖住档案），写入后把底部带进视野；
  文字一律经 `setLive()` 清掉 `localize()` 的原文快取
- `openLyricsFor(albumId, n, note)` 是「阅读歌词」的出口：先把这首载进播放列
  （歌词要跟著音讯走，已在播的同一首不动播放状态），再交给 `JCLyrics.openFor()`

歌曲状态列（Mini Song Bar，`#msb`）：页面底部的「当前音乐档案卡」。它不是播放器，
一格播放控制都没有，只交代现在读的是哪一首与歌词入口（样式见
[../css/README.md](../css/README.md) 的 29 节）：

- 显示时机是「使用者点了一首歌」，两条路径都收敛到 `msbFocus(albumId, n)`：
  点歌名／代表曲开档案（`openArchive()` 内）与按下播放（`plLoad()` 内）。
  事件层不各判一次，所以曲目总表、抽屉、代表曲、年轮读数、随机试听都自动跟上
- 卡片指著的是「上一次被点开或被播放的那一首」，`msbRef` 保存 `{ album, n }`。
  同一首再点一次不重播动画；换歌才走两段错峰
- 收起的三条规则：关闭播放列（`plClose()`，当前曲目清空）一起淡出；
  就地换歌手时若那一首不是正在播的那一首就收起（`msbPlaying()` 为真时留著，
  与播放列「不因换歌手而清空」一致）；关档案**不**收起——它是页面层的常驻状态
- 内容四项（歌名／歌手／专辑／年份）与两颗入口的名字都走 `setLive()`／`dropAttr()`，
  否则切换繁简会还原成上一首的歌名（与 `syncPlayingRows` 同一条理由）
- 它的两颗入口都不自己做事：歌名 → `openArchive(msbRef.album, msbRef.n)`，
  「查看歌词」→ `openLyricsFor(msbRef.album, msbRef.n)`（没有本机歌词档时就地弹
  toast 说明，与档案的阅读歌词完全同一条路径）
- 动效是类别驱动的两阶段状态机（与主视觉换片同一套写法）：
  `is-swapping`（旧卡 .36s 往上退）→ 换内容 → `is-entering`（新卡 .36s 从下面进来），
  合计约 720ms；出现／消失是 `.6s` 淡入淡出。**换歌那两段一定要两次 rAF**：
  同一个 frame 内加类又移类不会产生样式重算，新卡会变成从上一阶段的 -8px 浮回 0
  （实测值，见 [../AGENTS.md](../AGENTS.md) 的活跃坑）
- 收起用序号 `msbSeq` 守卫收尾计时器（同 `saSeq` 的理由），淡出途中又被叫回来时
  作废上一轮；`REDUCED.matches` 时不排队等那 .36s，内容直接换掉
- 让位：`body.has-msb`／`html.has-msb` 两个类别由 `msbShow()`／`msbHide()` 切换，
  CSS 端据此加底部内距与 `scroll-padding-bottom`，所以卡片不遮正文、也不遮焦点落点

### `lyrics.js`（歌手页全屏歌词，手写，IIFE，无依赖）

- 职责：解析逐行 LRC 并驱动全屏歌词舞台（`#lyricStage`），对外只暴露 `window.JCLyrics`
- 资料来源：`song.lyrics`（一个 sidecar 描述子 `{ source, format }`，只有
  `npm run build:local` 才会写入；公开产物连这个键都没有）。
  歌词档是与音档同目录的 sidecar `.lrc`，由 `_data/local-audio.mjs` 一并登记；
  歌词**文本不进 data.js**——它是第三方版权文本，逐首内嵌也会让产物多出约 2 MB
- 取档（`loadFor(albumTitle, track)`，歌词文本的唯一入口）只有一条路：
  用 `XMLHttpRequest` 读 `track.lyrics` 指的 sidecar `.lrc`。
  `status` 非 0 也非 200 时视为取不到，交给 `settlePending()` 走「这首没有歌词」的去路。
  这一条路在 `file://` 下被 CORS 挡掉，**所以那个协定下歌词读不出来**（`http://` 下正常），
  歌词舞台在 `file://` 拿不到文本
- 盘上另有 `js/lyrics/<专辑id>.js`（`window.LYRICS["<专辑id>-<序号>"] = "<LRC 全文>"`，
  只有本机态、gitignored），但取档路径完全不碰它们：`_data/build.mjs` 对该目录只做
  「公开建置时整个删掉」一件事，**没有任何生成者**，`js/lyrics.js` 也没有载入者，
  两头都是死的（见 [../AGENTS.md](../AGENTS.md) 的待办）。`window.LYRICS` 因此
  不是任何一条取档路径的一部分，公开产物更没有它
- 一行歌词的规范形状：`{ time, text, end }`。`time` 是秒（数字，便于比较与扫光插值），
  `text` 是该行文字，`end` 由解析器从下一行的 `time` 补出（最后一行给 4 秒）。
  `parseLrc()` 产出它，舞台内部直接消费，没有第二套形状；这个形状也宣告在
  `DISCOGRAPHY.schema.lyricsLine`
- 解析（`parseLrc(text, title)`）：只取时间轴行；丢掉 `[ti:]` 等标签、制作人员行
  （`词/曲/编曲/混音…`）、**演唱者标记**（整行只有「男：」「女：」「合：」这类）与
  **标题头行**（`<歌名> - 周杰伦 (Jay Chou)`）。
  标题比对要**先转简体再比**，因为歌词档是简体而站点曲名是繁体
- 短句降级（`hintFor`）：依行时长分 `micro < 0.7s` / `short < 1.6s` / `normal`，
  分别对应「不做转场、扫光瞬时」「快速」「常规」。思路取自 Folia 的 renderHints，
  阈值按本项目的行长分布重订
- 扫光（`sweep`）：逐行 LRC 没有逐字时间轴，点亮进度由**行时长在字元间插值**
- 前奏期（索引 < 0）显示首句但一字不点亮，避免整屏空白
- 换歌用序号（`loadSeq`）丢弃过期回应：快速连按上下首时先发的请求可能后到
- 减少动效时不生成逐字节点，整句直接呈现
- 与 app.js 的分工：app.js 在 `plLoad` 预载歌词、绑按钮与 `Esc`、关播放列时收舞台；
  舞台自身的渲染与时间轴完全在 lyrics.js 内
- `openFor(albumTitle, track, onFail)`：歌曲档案的歌词入口。档案按下「阅读歌词」时
  歌词未必已解析完（`plLoad` 的预载是非同步的），所以把两件事分开讲：
  回传 `false` 代表这首没有歌词（或舞台不在这一页），呼叫方拿 `onFail` 就地说明；
  回传 `true` 代表已受理，解析完成后自己开舞台。`cancel()` 作废这笔待开请求，
  档案关掉时由 app.js 呼叫，免得舞台自己弹回来
- `loadFor(albumTitle, track)`：签名由 `(albumId, albumTitle, track)` 收成两参数。
  `albumId` 从未被使用，留著一个不读的参数只会让呼叫端多传一个错的位
  （`openFor` 一度就因此传错位，被当成「这首没有本机歌词」）

### `lyric-stage.js`（歌手页完整歌词舞台的装载器，手写，IIFE，无依赖）

- 职责：把站点既有的唯一音讯（`#plAudio`）接上 Task 04 的 Folia 舞台产物；
  对外只暴露 `window.JCLyricStage`
- 它**不渲染**：14 种模式在独立子专案 `stage/` 里建置成 `stage/dist/lyric-stage.js`，
  样式是 `stage/dist/assets/lyric-stage.css`。未进舞台前两者都不载入
- 三条歌词入口（播放列 `#plLyrics`、歌曲档案 `[data-sa-lyrics]`、状态列 `#msbLyrics`）
  全部收敛到 `open(albumId, n, onFail)`；`albumId + n` 是稳定身份，
  用 `window.JCTracks.trackOf()` 跨歌手解析，**跟目前浏览哪一位歌手无关**
- **样式隔离**：舞台挂在 `#sfHost` 的 shadow root 里。上游 CSS 是 Tailwind 产物
  （199 KB，内含 `:root` 与 `html/body` 级选择器），直接挂进文件会改到站点样式。
  注入前先补 `:host` 与 `.stage-full-root` 两条（文件 CSS 进不了 shadow root，
  少了它们包装层高度是 0）
- **路径**：`stageUrl(file)` 以 `document.baseURI` 解成绝对 URL。
  不能把相对字串直接丢给 `import()`——动态 import 相对「脚本自己的 URL」解析，
  这支在 `js/` 底下会变成 `/js/stage/dist/…`（实测 404，整个舞台挂不上）
- 开场顺序：先挂舞台（封面派生主题＋无段落）→ 再问本机服务要整曲主题与段落 →
  回来才覆盖。**不等 AI 才显示**；`openSeq` 序号让换歌后才回来的回应一律作废
- 换歌：`follow(albumId, n, onFail)` 由 `js/app.js` 的 `plLoad` 呼叫；
  舞台开著就换到新那一首，没有本机歌词则收起并就地说明（不挂著上一首的歌词）
- 降级：没有本机歌词 → 就地说明、不开空舞台；产物取不到或载入失败 →
  退回 `js/lyrics.js` 的基本舞台；没有 AI 密钥 → 封面派生主题＋「未接上段落分析」
- 控制列：模式（14，手动选＝锁定）、背景（6）、动效强度、恢复自动；
  状态行写明主题来源、段落数、信心与「逐字时间为估算」
- 隐私：只有歌词文本与歌曲中继资料送到 `127.0.0.1:8788`（`tools/theme-service.mjs`），
  音档不上传；密钥只在服务端读

### `cursor.js`（可选自订指针，手写，IIFE，无依赖）

- 职责：Task 13 的可选指针装饰，对外只暴露 `window.JCCursor`
- **预设关闭**，偏好存 `localStorage` 的 `jc-cursor`；开关在歌手选单的「自订指针」项
- 只在展品互动区（`.fan`／`.ld-groups`／`.rack-track`／`.wall-grid`／`#catList`／
  `#sheetScroll`／`#saScroll`／`#picksList`）显示；**不设 `cursor: none`**，
  输入栏、卷动条、外部连结与可选文字一律保留原生指针
- 两层装饰（`.cur-dot`／`.cur-ring`）都 `pointer-events: none`，不拦点击
- rAF 合并更新；`pointerleave` 与 `visibilitychange` 收掉装饰并停回圈
- `(pointer: coarse)`／`(hover: none)`／`prefers-reduced-motion`／`forced-colors`
  自动停用（CSS 与 JS 两边都挡），选单项在这些环境下标成不可用

### `landing.js`（入口页，手写，IIFE，无依赖）

- 职责：渲染立体唱片架（当前歌手的封面组、姓名列、统计与进入入口），
  绑定切换与选择，连到 `artist.html?a=<id>`
- 歌手清单与顺序取自 `DISCOGRAPHY.order`；封面取 `covers` 前三张，
  统计取 `stats`，强调色取 `theme.accent` / `accentOn`，不另写歌手阵列
- 舞台位置由最小环形位移决定（`offsetOf`），`|off| <= 2` 留在舞台上，
  其余收进 `hidden` 不占焦点；切换只改 `data-off` 与 `aria-pressed`，不重建 DOM
- 操作：姓名直选、点两侧封面选中、点中央封面进入该歌手、点舞台空白处进退一位、
  拖曳与滑动、控制区方向键与 Home／End；选择记在 sessionStorage
  `discography-selected-artist`，失效即回退首位
- 0 位歌手显示空状态并收起唱片架
- 内含一份精简的繁简转换，复用 `DISCOGRAPHY.toSimplified`；刻意不引入 app.js，
  避免为一个静态页载入整个渲染器。与 app.js 的 localize 是两份实作，属已知取舍
- 动态写入（姓名、统计、aria-label）一律走 `setText` / `setAttr`，
  由它们记住繁体原文；切歌手后再切语言才不会还原成上一位歌手
- 语言选择与歌手页共用同一个 localStorage 键 `jc-lang`

主要函式：

| 函式 | 职责 |
|---|---|
| `statsText` | 拉丁式统计「9 ALBUMS · 131 WORKS」，数字全取 `stats`，不写死 |
| `noteText` | 取 `intro` 的**末句**（以「。」切分、去空白）；不得自创文案，资料缺 `intro` 时留白 |
| `ambientOf` | 环境光色：`covers[0]` 所属专辑的 `sourceAvg` → `"r, g, b"`；找不到或色值不合法时退回 `theme.accent`，两者皆无则交还 CSS 预设 |
| `flashSwitch` | 真正切位时给 `.ld-hero` 加 `is-switching`，`SWITCH_MS = 400` 后移除；减少动效下不加 |
| `select` / `step` / `paint` | 切位、位移与整台重绘；动态文字一律走 `setText`／`setAttr` 记繁体原文 |
| `settle` | 三阶段入场的收尾：移除 `html.ld-booting`、加上 `is-ready`；`BOOT_MS = 3400`，减少动效下立即呼叫 |

三阶段入场（品牌 → 唱片架 → 资讯区）由 CSS 的 `animation-delay` 排程，JS 只切类。
先前的双 rAF 立即收敛已移除：那等于把整段动画截断在起点。

## 变更影响路由

改这里 → 必跑：

- `data.js` 或其栏位 → `npm run build`，再跑站点 E2E
- `app.js` 任何渲染函式 → `npm run lint` + 站点 E2E（结构计数 20 项）
- 换歌手 / `applyArtist` / `resetHosts` → 额外实测：连切多位再切回首位后，
  曲目表、卷宗、年表、年代、封面墙、精选、年轮图例的数量皆为该歌手正确值且零累积；
  `#plAudio` 未重建、`paused` 恒为 false、`currentTime` 持续增加；上一页／下一页正确
- 主视觉轮播 / `fanHover` → 额外实测：悬停最右与最左那张时，其余卡片往同侧让开、
  被指那张放大、移出即精确回位；键盘聚焦同效
- 展柜 → 额外实测（**先点「展柜」分页再量**）：`scrollWidth > clientWidth`、
  箭头各卷一张且到端 disabled、拖曳可卷、拖曳不误开抽屉、←→／Home／End、HUD 编号与进度条
- 跑马灯 → 额外实测：方向由**视口**左右半区决定（中线 ±6% 死区），指标只定方向、
  不影响速度；常驻 rAF 以 `0.55px/帧 × dt/16.667`（约 33px/s）匀速跑，
  x=900／1100／1300 实测同速；指标停住不动仍持续移动；按**真实布局周期**回绕
  （`tx=0` 与 `tx=−周期` 的文字落点差 0.002px，跨绕回那一帧的相位步进等于普通帧）；
  上下卷动页面不再产生任何横向位移；指标离窗／视窗失焦／分页转背景归零且不重置位移，
  回窗按当前半区重判；`prefers-reduced-motion` 下不启动 rAF
- `lyrics.js` 或歌词舞台 → 额外实测：解析器（标题头行／制作人员行必须消失、
  副歌重复歌名必须保留）、播放中扫光随时间推进、换曲自动重载、
  `Esc` 与关闭钮、减少动效不逐字、无歌词时就地说明不开空舞台
- 播放相关 → 额外实测：播放 / 暂停 / 上下首 / 拖动 / `空格` / 关闭后清空 `src`
- `localize` 相关 → 额外确认播放中切换繁简不中断音讯
- 入口页 / 切换器 → 额外实测：入口渲染、点进歌手、无参数与无效 id 回入口、
  `file://` 全链路、切换器开合与 `Esc`
- `landing.js` → 额外实测：八位歌手逐一选择后姓名、统计、强调色与 `href`
  一致；姓名直选、点封面选中、点空白处进退一位、拖曳与滑动（未达 40px 不切换）、
  方向键与 Home／End、连点不失焦；
  0／1／2／6 位歌手与缺封面的 fixture；停用储存时仍可浏览
- 三阶段入场 / `settle` → 额外实测：`BOOT_MS`（3400ms）到期后同时移除 `ld-booting`
  并加上 `is-ready`，基础态完全可见；`prefers-reduced-motion` 下**立即**收敛、不等待
- 环境光 / `ambientOf` → 额外实测：`--amb` 随歌手变化，且等于该歌手 `covers[0]`
  所属专辑的 `sourceAvg`（八位歌手逐一比对）；找不到专辑时退回 `theme.accent`
- 档案层 / 年表轴 → 额外实测：八位歌手的 `#haEn` 与 `#haMeta` 皆为该歌手正确值；
  年表轴子项数 = 专辑数 ＋ 阶段数（＋末阶段端点 1），`--p` 落在 0–100% 之间
- 歌曲档案 / `openArchive` / `bindArchive` → 额外实测：三条入口都能开；
  `#saPrev`／`#saNext` 与 ←→ 在专辑内翻页、到端 `disabled`；`Esc` 先关舞台再关档案；
  `→ 查看完整档案` 换手到抽屉且不残留；换歌手时档案收干净
- 歌曲档案的资料模型 / `songOf` / `creditRowsHTML` / `extraCreditsText` → 额外实测
  （独立 1:1 chromium，8 位歌手 × 4 首＝32 样本：首曲／其他署名最多／代表曲／歌名最长）：
  署名栏与补充区**对首屏折线零成本**——把它们与「事实表独占整栏」两种状态各量一次，
  `.sa-acts` 的 `top` 差为 0、`.sa-craft` 高度完全相同（若把其他署名留在署名栏，
  底缘会由 845 涨到 1049，所以那条界线要守著）；结尾 `actsBottom` 落在 845–998，
  超过 900 的那几首全是**既有**因素（2–3 行的长歌名把 `.sa-head` 撑高），不是这次改动
- 旧产物相容 / `songOf` → 额外实测：把 data.js 回应尾端接一段 `delete track.song`
  再载入（**不要**用字串替换去改产物，`credits` 的巢状大括号会让它变成语法错误，
  量到的会是「资料没载入」而不是「缺栏位」）：档案照样开得起来、标题与编号正确、
  署名区显示「未收录」、其他列不变、0 pageerror
- 繁简切换 / 档案署名 → 额外实测：切到简体时署名一起转
  （薛之谦→薛之谦、宋涛→宋涛、韩阳→韩阳，实测 `data-lang` 由 `t` 变 `s`）
- 曲目列 / `trackActions` → 额外实测：静置 `opacity: 0`、真实指标悬停后 `opacity: 1`、
  移出回 0；每列 Tab 停点恰为 2（播放钮＋歌名钮）
- 主视觉的纵深 → 额外实测用**真实指标**（`page.mouse.click`）与命中取样，
  不能只用 DOM 断言：`document.elementsFromPoint` 会回报被遮住的卡片
- 歌曲状态列 / `msbFocus` / `msbShow` / `msbHide` → 额外实测（独立 1:1 chromium）：
  载入时不存在；点歌名与按播放都会出现；换歌是「旧卡退到 −8px → 换内容 →
  新卡由 ＋8px 进来」且总时长 500–800ms；出现是 `.6s` 淡入（量到完全到位）；
  同一首再点不重播；关播放列会淡出、切换歌手（非正在播那首）会收起；
  卡片与播放列不重叠（桌面 18px 间隙、390px 贴齐上缘）；卷到页底仍留净空；
  繁简切换时四项内容与两颗 `aria-label` 一起转；减少动效下不做位移与等待。
  **动效取样一律在页内用 rAF 逐帧读 `getComputedStyle`**：在外面轮询会被
  往返时间吃掉，抓不到换歌的最远点（实测会误判成 −0.11px）
- `lyric-stage.js` / `window.JCLyricStage` → 额外实测（本机态，MCP chromium，`innerWidth` 自证）：
  三条入口都以真实指标开得起来且对应同一首；14 模式逐项以真实 `<select>` 操作后
  `data-stage-mode` 等于所选值、播放不中断、`audio` 恒为 1；
  shadow root 内尺寸 2560×1306（真实 CSS 1440×979）、画布 1344×685、`data-stage-webgl="true"`；
  换歌与 120ms 内连点两次 `plNext` 都跟得上（不留上一首）；`data-stage-paused` 随暂停／恢复切换；
  连续开关 20 次后 `style`／`.stage-full-root`／`.stage-root`／`canvas`／`audio` 数量都不变；
  无本机歌词（陶喆全 131 首）→ 就地说明、不开空舞台；0 pageerror
  （仅上游 `ResizeObserver loop completed with undelivered notifications`，警告级）
- `cursor.js` / `window.JCCursor` → 额外实测：预设关且不建节点；`body`／`html` 的 `cursor` 仍为 `auto`；
  真实指标移到 `.fan-card` → `cursor-on`／`cursor-hot`、`.cur-dot` `opacity 1`、环 40px；
  移到顶栏控制项 → 装饰收起；`pointerleave` → 收起；开关 `aria-checked` 与 `localStorage` 同步；
  重新载入维持所选；两层 `pointer-events: none`
- 新增顶层函式 → 同步更新上表

## 已知坑

- 背景分页的 CSS transition 会冻结，用自动化验样式前必须先让页面置前
- app.js 的 localize 以 WeakMap 快取原文；动态覆写 `aria-label` 等属性前须先清快取，
  否则切换语言会还原成旧值。landing.js 同样以 WeakMap 记原文，因此动态内容一律走
  `setText` / `setAttr` 重设原文——否则切换歌手后再切语言会还原成上一位歌手
- 入口页与歌手页共用 `jc-lang`；两页的 `<html data-lang>` 由各自的脚本维护
- 入口页的 `main` 带 `.ld-main` 类，抵掉全站 `main { padding-top: var(--nav-h) }`：
  入口没有固定顶栏，那份让位会把首屏内容推到折线下方

- 进场的两段错峰**必须用两次 rAF**：在同一个 frame 内 `classList.add('is-entering')`
  又 `remove` 不会产生样式重算（加与移之间浏览器根本没有机会算样式），
  维持 `transition: none` 的「起始态」从未成立，内容于是从上一阶段的结束值浮回 0
  （实测 −5.86 → 0），而不是从下面进来。rAF 回呼跑在该 frame 的样式计算之前，
  所以要一次让它画、一次才移除。逐帧取样要在**页内**用 rAF 读 `getComputedStyle`：
  在外面轮询会被往返时间吃掉，抓不到最远点（实测会误判成没问题）

- 换歌的两段错峰**必须用两次 rAF**：在同一个 frame 内 `classList.add('is-entering')`
  又 `remove` 不会产生样式重算（加与移之间浏览器根本没有机会算样式），
  维持 `transition: none` 的「起始态」从未成立，新卡于是从上一阶段的 −8px 浮回 0
  （实测 −5.86 → 0），而不是从下面进来。rAF 回呼跑在该 frame 的样式计算之前，
  所以要一次让它画、一次才移除

使用约束见 [AGENTS.md](AGENTS.md)。
