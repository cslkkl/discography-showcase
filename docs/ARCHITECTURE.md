# 声之年轮 架构说明

记录不变的设计决策、资料流与防错清单。档案级清单见各目录 `README.md`。

## 目标与硬约束

- 目标：一套可复用的歌手唱片陈列模板——按歌手陈列完整录音室目录，
  现收录周杰伦，新增歌手不需要改渲染层
- 硬约束一：站点主体零执行期依赖，无建置步骤，双击 `index.html` 即可开。
  **定向例外**：Task 04 的完整歌词舞台是独立、按需载入的子专案（`stage/`，可带执行期
  依赖与独立建置），首页与歌手页主体不变；范围见 [Task 04 规格](task-04-folia-stage.md)
- 硬约束二：离线可用。无网路时页面完整呈现，仅试听控制自行停用
- 硬约束三：唯一深色主题、唯一强调色。不提供浅色模式，不提供主题切换。
  舞台内部例外：逐曲主题只在舞台生效，退出后恢复站点主题

## 页面构成

```
index.html    入口：立体唱片架，选一位歌手
artist.html   歌手页：?a=<id> 决定陈列谁，十四个展示面都在这里
```

## 任务 04 的舞台边界

- 站点侧只有一个装载器 `js/lyric-stage.js`；渲染器在 `stage/` 子专案，
  产物是 `stage/dist/lyric-stage.js` 与 `stage/dist/assets/lyric-stage.css`，
  未进舞台前都不载入
- 全站只有一个 `<audio id="plAudio">`（`artist.html`，`js/app.js` 拥有）。
  舞台不得建立第二个音讯元素；停／播／拖进度／上下首一律由站点驱动，舞台只「请求」seek
- 舞台渲染在 `#sfHost` 的 shadow root 内：上游 Tailwind 样式（199 KB，含 `:root` 与
  `html/body` 级选择器）不外泄，站点样式也不进去
- 两层分析的产物都是本机 sidecar：`storage/segments/<songId>.json`（音讯测量）与
  `storage/theme-cache/`（整曲主题）；`tools/theme-service.mjs` 只绑 `127.0.0.1`，
  密钥只在服务端读。公开包不含音档、歌词、密钥与本机路径
- 上游 Folia 以 AGPL-3.0 逐字复本落在 `stage/vendored/`（gitignored、可重建），
  站点其余部分维持 MIT；发布义务见 [Task 04 架构](task-04-architecture.md)

## 资料流

```
_data/artists/<id>/albums-raw.json ──┐
_data/artists/<id>/colors.json ──────┼─→ _data/build.mjs ─→ js/data.js ─→ window.DISCOGRAPHY
_data/artists/<id>/meta.mjs ─────────┘                                     │
                                                     ┌─────────────────────┤
入口 index.html ←── landing.js（立体唱片架）────────────┘                     │
歌手 artist.html ←── app.js（?a=<id> → artists[id] 赋值给内部 JC）───────────┘
```

- 事实（专辑、曲目、时长、试听网址）按歌手放在 `artists/<id>/albums-raw.json`
- 文案（歌手身份、专辑标题与介绍、分期说明）放在 `artists/<id>/meta.mjs`，以繁体撰写
- 检视层不自行计算统计量；所有数字由 `build.mjs` 算好放进各歌手的展示集
- `app.js` 在档案顶部把当前歌手的展示集赋值给内部变量 `JC`，
  因此渲染层与「具体是哪位歌手」解耦：换歌手不需要改任何渲染函式
- 无参数或 id 不存在时，`artist.html` 回到入口页

理由：检视层与「哪位歌手」及「事实」双重解耦，任何一处陈列都不会漂移；
新增歌手 = 新增资料夹 + 重跑构建。

## 设计决策

### 繁简转换

- `js/data.js` 内嵌 OpenCC 的 `TSPhrases` 与 `TSCharacters` 为 `{phrases, chars}`
- 必须先套词组再做单字转换（最长匹配优先），否则「借口」之类不会转成「借口」
- 走访节点时跳过 `SCRIPT` / `STYLE` / `NOSCRIPT` / `TEXTAREA`
- 文字与属性原文以 WeakMap 快取，切回繁体时还原，不做二次转换

### 版面

- 两个圆角档位：控制项用胶囊 `--r-pill`，面与图用 `--r: 6px`。明列例外：入口的
  `.ld-cta` 与歌手页 `.hero-cta` 内的按钮是**文字型按钮**（透明底、无圆角、hover 时
  底部长出 1px 强调色细线，`.ld-cta` 的箭头是文字符号 `→` 而非 svg），
  因为展厅入口不是胶囊按钮；其余图示型控制项（顶栏、展柜箭头、播放列、抽屉）仍用 `--r-pill`
- 四套字体各司一职：`--f-serif` 中文标题（Noto Serif SC）、`--f-display` 拉丁铭牌
  （Cormorant Garamond，自托管 latin + latin-ext 的 400／500）、`--f-num` 数字与年份
  （Bodoni Moda）、`--f-sans` 正文与控制项（Noto Sans SC）。`--f-display` 只给那一类
  拉丁铭牌（歌手拉丁名、`SOUND ARCHIVE`、`EST. 1997`、档案标签），字组里垫 Noto Serif SC，
  混排的汉字才不会掉到系统预设衬线
- 横向展柜是原生横向卷动（`overflow-x: auto` 的 `.rack-viewport` + 拖曳 + 左右箭头）；
  页面纵向卷动不被劫持。曾用 sticky 钉住 + `translate3d` 把卷动换成横向位移，
  等于十张专辑要一万多像素的卷动预算才走得完，维护者反映「一定要把所有专辑翻完
  才能看下面」；行动装置原本就是原生卷动，现在桌面与它一致
- 每个展示面用不同布局语言，不重复同一种卡片阵列
- 指标悬停在主视觉封面时只改自订属性（`--hs` 缩放乘数、`--hx` 额外位移），
  避让方向由 JS 依**视觉**位移算出（轮播是环形的，DOM 顺序与视觉左右不一致）

### 播放

- 音源为 Apple 随目录提供的官方 30 秒试听片段，与中继资料同一次请求返回
- 本站不储存任何录音，不抓取、不转码
- 若使用者自有音档，`_data/local-audio.json` 登记的本机档案优先，官方试听留作后备
- 播放文案随音源型别分流（`playWords()`）：本机整首为「播放／本机音档」，
  官方片段为「试听／官方 30 秒试听」，两边都不假装成另一边
- 全屏歌词舞台（`js/lyrics.js`）：消费本机 sidecar `.lrc`，逐行呈现、逐字扫光。
  扫光进度由行时长在字元间插值（逐行 LRC 没有逐字时间轴）；
  短句按 `micro / short / normal` 降级转场，避免相邻两句动画互相踩踏。
  舞台只在 `build:local` 产物下才有资料，公开产物不含歌词栏位
- 播放列为渐进增强：音源取不到时控制项停用并就地说明，不假装在播

### 动效

- 全部动效由使用者互动或卷动驱动，无自动循环播放（WCAG 2.2.2）
- 卷动与指标事件以 rAF 节流，热路径不读版面
- 指标效果写入 CSS 自订属性，不在 JS 内逐帧设定样式
- `prefers-reduced-motion` 下：年轮直接就位、区块全部可见、不做卷动位移；
  降级要连 `animation-delay` 一起归零（只压 duration 而留著 delay，分阶段入场的元素
  会停在起始态 `opacity: 0` 近三秒）

### 主视觉换片：两阶段状态机

换片不是直接改索引再重绘——那只得一次横向滑动，没有「阖上再翻开」的分段。

- `.is-shifting`（旧片退场，`FAN_OUT = 340ms`）：群组 `transform: scale(.972)`，
  暗度下放到每一张卡（`opacity: calc(var(--fo, 1) * .26)`）。
  暗度不能挂在群组上：群组 `opacity < 1` 会压平整个 3D 子树，外侧封面会在头尾各跳一次
- 到期才换 `fanIdx` 并重绘，然后 `.is-arriving`（新片进场，`FAN_IN = 620ms`）
  ＋ `.hero-art.is-lit`（环境光补亮一次）＋ `--amb` 换成新专辑的封面主色
- 键盘连按不掉步：`delta` 先累积在 `fanPending`，`fanShiftBusy` 期间只累加、不重启计时器
- 入场错峰（`transition-delay: calc(--i * 95ms + 240ms)` 配 1.15s 时长）不得骑在换位上：
  旧片否则要 1458–2263ms 才停稳；`.is-shifting`／`.is-arriving` 期间该延迟与时长都要归零
- 换歌手时 `resetFanShift()` 收回全部状态（两个计时器、`pending`、`busy`、`is-lit`）：
  留著的计时器会在新资料上补跑一次 `fanPaint()`，把新歌手的轮播多推一格
- 纵深由**每张卡自己的** `perspective(1400px)` 提供，不是祖先的 `perspective`
  （理由见「防错清单」的透视命中条）

### 歌曲档案（Song Archive）

点一首歌原本只有两个结果：播放，或展开它所属的专辑清单。歌本身没有位置，
想看清一首歌的处境（它在这张专辑里的序位、时长与本辑的关系、音源型别、歌词有无）
只能自己在清单里对照。这一层把「歌」升成与「专辑」「歌手」并列的入口。

- 一首歌一份档案：曲目总表的歌名钮、抽屉曲目列的歌名钮与代表曲（`.pick`）都指向
  同一个出口 `openArchive(albumId, n)`，三条入口没有各自的分支
- 三层模态是叠出来的，不是互斥替换：抽屉（专辑）990、歌曲档案（歌）1000、
  歌词舞台 1002、播放列 1005、提示条 1010。档案开著时底层抽屉标 `aria-hidden="true"`，
  免得两个 `aria-modal` 同时被读屏念到；`Esc` 的归属也随之要排序（见防错清单）
- 「上一首／下一首」只在这张专辑内走，到端各自 `disabled`
- 换歌手时档案就地收起：档案是「某一位歌手的某一首歌」，
  留著会让内容与播放列分属两位歌手

**资料模型**：这一层最初只用既有栏位就撑了起来——曲目层的
`n`／`disc`／`zh`／`sec`／`len`／`sig`／`audio`／`preview`／`local`／`lyrics`
加上专辑层的 `title`／`year`／`date`／`publisher`／`blurb`／`theme`／`sourceAvg`。
其后同一天加入了每首歌自带的 `song` 纪录（`id` `no` `title` `artist` `album`
`albumId` `year` `duration` `durationSec` `cover`，四个署名栏位 `lyricist`
`composer` `arranger` `producer` 恒存在、空字串表示未收录，选填
`credits`／`description`／`story`／`tags`／`lyrics`）：署名由
`_data/extract-credits.mjs` 从歌词 sidecar 的制作人员行抽出入库于
`artists/<id>/credits.json`，逐曲文案来自 `meta.mjs` 的 `songs`。未收录的栏位
不写进产物（沿用 `track.lyrics` 的做法），所以公开产物仍然逐位元组不含歌词栏位。

`app.js` 读这份纪录一律经过 `songOf(a, t)`：`t.song` 存在就直接用，
不存在就由曲目与专辑就地补出同样的形状。HTML 更新而 JS 还是快取的旧版
（或资料与脚本来自不同世代）时，画面与从前一致，不会因为多读一个不存在的
栏位而整块空白——这是这一层唯一的相容性承诺。

**不编造文案**：署名一律来自歌词 sidecar 的制作人员行（有就写、没有就留空），
逐曲文案只由编辑层 `meta.mjs` 手写；其余创作资讯由既有栏位推导（曲序、时长与
本辑平均的差、音源型别、歌词有无、代表曲、合作者从歌名里的 `(feat. …)` /
`(with …)` 抽、专辑发行与出版、专辑说明）。没有一项是为了这层新算的统计量。

### 歌曲状态列（Mini Song Bar）

卷到页面中段时，「现在读的是哪一首」只存在于刚才点过的那一列与（若有播放的）
播放列里；列一离开视窗就没有参照。这一层把「当前这一首」升成贴在页面底部的常驻状态。

- 它是**状态**，不是播放器：只有歌名／歌手／专辑／年份与一个歌词入口，
  没有任何播放控制（播放归播放列）。它的目的不是操作，是让使用者知道自己拿著哪一张卡
- 显示时机是「使用者点了一首歌」，两条路径收敛到同一个出口 `msbFocus(albumId, n)`：
  点歌名／代表曲开档案（`openArchive` 内）与按下播放（`plLoad` 内）。事件层不各判一次，
  所以曲目总表、抽屉、代表曲、年轮读数、随机试听都自动跟上
- 卡片记的是「上一次被点开或被播放的那一首」（`msbRef`）。收起只有三条：
  关掉播放列（当前曲目清空）、就地换歌手而那一首不是正在播的、以及这页没有这个节点。
  关掉歌曲档案**不**收起——它属于页面层，不是模态的一部分
- 层级：`z-index: 985`，高于颗粒（900）与版面内容，低于抽屉（990）以上的每一层模态；
  它是刻意不进模态堆叠的，模态开著时被盖掉，不与模态抢版面。播放列（1005）在它之上，
  有播放列时它整张往上让开
- 动效是类别驱动的两阶段状态机（与主视觉换片同一套写法）：出现是 `.6s` 淡入，
  换歌是 `is-swapping`（旧卡 .36s 往上退）→ 换内容 → `is-entering`（新卡 .36s 从下面进来），
  合计约 720ms。需求给的区间是 500–800ms，所以两段 easing 用 `--ease-2`：
  站点惯用的 `--ease` 在 30% 就走完 95%（实测淡入 181ms 就到位），那是「快速弹出」
- 让位靠 `body.has-msb`／`html.has-msb` 两个类别（底部内距与 `scroll-padding-bottom`），
  数字对齐卡片的实测高度（桌面 62px、390px 59px）与播放列实测高度（`--pl-h`）

## 防错清单

改动时逐条确认。

- 不要把 `body` 设为卷动容器（见 `overflow-x` 坑）
- 强调色底上的前景只能用 `--accent-on`
- 不要在 `sticky` 祖先上用 `overflow: hidden` 或 `will-change`
- 切换歌手是就地在同一份文件内换资料（`applyArtist()`），不整页重载：
  播放中的 `<audio>` 是独立节点，重绘展示面时不得替换或重建它。
  重绘前必须清掉 `appendChild` 型宿主与模组级 `index`，否则画面会悄悄叠加
- 入场的隐藏态只挂在明确要走开场流程的页面（入口页根元素 `ld-booting`）；
  基础态 `is-ready` 必须可见，否则脚本失败会让文字永久透明
- 重叠封面堆（歌手页 `.fan-card`、入口页 `.ld-group`）的纵深只能用每张卡自己的
  `perspective()`：祖先 `perspective` ＋ 子层 `transform-style: preserve-3d` 会建立
  真正的 3D 脉络，被 `translateZ` 推远的卡片在真实指标下命中不到自己，而
  `document.elementsFromPoint` 仍回报它——**DOM 断言验不出这条回归**。
  验收一律用真实指标事件（`page.mouse.click`）与命中取样，辅助函式不得在真实点击失败时
  静默回退成 `element.click()`。见 [.agents/notes/](../.agents/notes/)
- `prefers-reduced-motion` 的降级要连 `animation-delay` 一起归零
- 小字下限 12px：标签与元资讯一律 `.75rem` 起，不低于此值
- 目录三视图（展柜／封面墙／年表）共用一批资料，切换而非连续重复；
  切回展柜要重新测量（`measureRack`），隐藏状态下测量会得到 0（`scrollWidth` 也是 0），
  量测前必须确认该分页可见
- 动效不得无限自动播放；`nudge` 之类提示动画限次
- 互动元素触控目标至少 44px；小图示靠伪元素撑开命中区
- 焦点不得被固定层遮挡，`scroll-padding` 随固定层高度调整
- 高对比下限：正文 4.5:1，非文字 3:1
- `js/data.js` 只由 `npm run build` 产生
- `artist.html` 与 `js/app.js` 不得含任何歌手专属内容（歌名、专辑数、年份、歌手名）：
  凡是随歌手变化的都必须由 `applyArtistChrome()` 从资料填充。
  HTML 里的兜底文字一律留空，不留某位歌手的内容
- 跑马灯等「清单型」区块从 `JC.signature` 取，不得写死歌名阵列。
  `signature` 是每张专辑 2 至 4 首的**编辑挑选**（`meta.mjs` 手写层），不是串流热度统计；
  跑马灯再从中跨专辑均匀抽样到 30 首，所以每张专辑都会出现，不会被某一张的热门曲占满
- 跑马灯是一台**跑步机**，不是视差层：横向位置只由它自己的 `marqueeOffset` 决定，
  不读指标的 X 距离（那会变成「移动多少就跟多少」），也不读页面卷动位置
  （上下卷页时再叠一段横向位移，会破坏匀速感）。方向来自**视口**的左右半区
  （中线两侧各 6% 死区：左 −1／中 0／右 +1），由**常驻 rAF** 以
  `0.55px/帧 × dt/16.667`（约 33px/s，60/120/144Hz 同速）推进；指标只决定方向，
  不决定快慢，所以同一侧内 x=900 与 x=1300 的速度相同
- 回绕用**真实布局周期**：第二份首元素与第一份首元素的萤幕距离，
  **不能**用 `scrollWidth / 2`——两份之间那个 gap 会被折半算进去（1440 下实测差 21.2px，
  绕回时就是一次可见跳动）。两份内容逐字相同，所以 `tx ∈ [−周期, 0)` 的端点落在同一格像素上，
  向右与向左的绕回都无缝
- 指标离开视窗、视窗失焦、分页转背景一律归零并停 rAF，且**不重置** `offset`（回到原位，
  不回弹）；重新进入按当前所在半区重判方向。`prefers-reduced-motion` 下永不启动 rAF，
  CSS 端另有 `.marquee-track { transform: none !important }` 与 `overflow-x: auto` 供手动卷动
- `service` 生成的网址在 `file://` 下也须可用，不得依赖伺服器
- 模态叠模态要先解决 `Esc` 的归属：歌曲档案与歌词舞台都用 capture 阶段的
  `document` keydown 加 `stopPropagation`，且**档案的处理器必须先注册**
  （`bindArchive()` 在 `initAudio()` 之前），舞台开著时档案整支让路。
  顺序反了会两层同时反应或同时不动
- 收尾计时器的守卫不能用「现在还开著吗」判断：档案要等收尾才设 `hidden`，
  守卫用 `saOpen()` 会恒为真，收尾永远提早 return、档案再也收不掉。用序号 `saSeq`
- 淡出途中重开必须补回可见类：过场还在跑时重开，少了 `is-open` 会让内容换好
  却停在透明态（最难察觉的一种坏法）
- 固定层（播放列）会盖住模态底部的就地说明，模态要有相应的底部留白
  （`body.has-player` 下的 `.sa-inner`）

- 同一个 frame 内加类又移类不会产生样式重算：换歌的进场态要**两次 rAF**
  （一次让它画、一次才移除），否则 `transition: none` 的起始态从未成立，
  新内容会从上一阶段的结束值浮回来（实测 −5.86px → 0，而不是从下面进来）
- 固定层的让位要用**实测高度**，不要沿用先前为它算的数字：24 节为播放列留 78px／92px，
  而实测是 74px／99px；照旧数字写，模态底部就会被播放列盖住一半
  （连底部的真实指标点击都会被拦截）。目前的消费点是 28 节 `body.has-player` 下
  `.sa-inner` 的实测底距，未抽成权杖

- 同一个 frame 内加类又移类不会产生样式重算：换歌的进场态要**两次 rAF**
  （一次让它画、一次才移除），否则 `transition: none` 的起始态从未成立，
  新内容会从上一阶段的结束值浮回来（实测 −5.86px → 0，而不是从下面进来）
- 固定层的让位要用**实测高度**，不要沿用先前为它算的数字：24 节为播放列留 78px／92px，
  而实测是 74px／99px；状态列的 `--msb-b` 与底部内距都改读 `--pl-h`，
  照旧数字写会让卡片被播放列盖住一半（连「查看歌词」的真实点击都会被拦截）

## 主题分层

三层职责互斥，逐层覆盖：

| 层 | 来源 | 覆盖范围 |
|---|---|---|
| 站点层 | `:root` 权杖 | 深墨底、颗粒、品牌字、布局尺度 |
| 歌手层 | `meta.mjs` 的 `theme` | 强调色 `--accent` / `--accent-on`、印章字、主视觉题名、母题 `data-motif` |
| 专辑层 | 封面派生（`vivid` + `lum`） | 抽屉面板内的 `--accent` / `--accent-on` |

- 歌手层由 `applyArtistChrome()` 写入根元素：CSS 变量 + `data-artist` + `data-motif`。
  全站样式读变量，换歌手即换色，无需复制样式
- 主视觉题名 `heroTitle` 取歌手本名，不得自创名号；题名超过四字或含拉丁字母时
  走小一号的字号档（根元素 `data-len="long"`），避免溢出
- 母题装饰集中在 `css/motifs.css`，按 `data-motif` 选组；克制原则：
  只做氛围与细节（淡墨晕、印痕描边），不改版式、不动正文对比度
- 专辑层在构建期从封面派生：`vivid` 为强调色，明度低于 0.18 提亮、高于 0.82 压暗，
  文字色按明度 0.5 分界取深墨或纸白。派生结果存进专辑的 `theme`，运行时注入抽屉面板
- 入口页的歌手色写在舞台容器 `.ld-hero` 的 `--accent` / `--accent-on`，
  只点缀印章、选中态、主按钮与低强度光晕；换歌手即换色

作品层打光与歌手强调色是两条互斥的通道：

- `--accent` 是**歌手层**，管身分：印章、选中态、焦点、装饰
- `--amb` 是**作品层打光**，取当前专辑封面的构建期平均色 `sourceAvg`
  （入口页取该歌手第一张封面所属专辑，歌手页取轮播中央那张），以 `"r, g, b"` 字串写进容器，
  CSS 端只以 `rgba(var(--amb), α)` 画柔光（`.ld-glow`、`.hero-art::before` / `::after`）
- 打光不承载状态、不画文字、不进边框：它是展台的灯，不是第二强调色。
  专辑层的抽屉色（`--accent` 覆写）仍照旧，两者不互相取代

理由：先前只有单一强调色的两圈晕，切歌手时背景不跟著唱片换色，一张红封面与一张蓝封面
看起来是同一个展台；而把打光做成「第二强调色」会让同一页出现两个争夺注意力的色源。

理由：个性来自数据（封面、歌风、文案），而不是为每位歌手复制一份样式；
主题机制的自由度分层供给，越靠近内容的层越具体。

## 入口页的选择与导览

入口 `index.html` 是单一舞台，不是清单：中央为当前歌手的封面组，
左右依最小环形位移排开相邻与远端歌手，下方是姓名列、统计与进入入口。

- 资料与状态单一来源：歌手清单与顺序取自 `DISCOGRAPHY.order`；
  封面取该歌手 `albums` 的封面，统计取 `stats`，色取 `theme`。
  入口不得另写歌手阵列或把统计写进文案
- 位置由最小环形位移 `offsetOf` 决定：`|off| <= 2` 留在舞台上并以 `data-off`
  对应位置、缩放、侧转、不透明度与层级，其余收进 `hidden` 不占焦点。
  首尾衔接靠位移计算，不复制整套可互动 DOM
- 切换只更新状态：性名、统计、主连结 `href`、强调色与 `aria-pressed`
  由同一个当前 id 一起更新，不重建节点，焦点不因切换丢失
- 舞台是选择、主连结是进入：点两侧封面或姓名只切换选中；点**中央那张已选中的封面**
  等同「进入专辑」，直接进该歌手的页面。只有 `进入专辑` 这个真实 `<a href>`
  与中央封面会离开入口页
- 选择记在 sessionStorage `discography-selected-artist`；记录失效、被封锁或
  id 已移除时回退 `order[0]`，不阻止浏览
- 操作与其边界：拖曳与滑动的位移至少 40px 且大于垂直位移 1.3 倍；
  点封面选中该歌手，点舞台上的空白处则左半退一位、右半进一位；
  方向键与 Home／End 只在唱片架容器内拦截；`touch-action: pan-y` 保留原生纵向卷动。
  入口不设左右箭头与「01 / 07」计数：切换只靠点封面、点空白处与拖曳
- 拖曳的指标捕获必须**延后到确认是拖曳**（位移超过 8px）才做：`pointerdown` 就
  `setPointerCapture` 会让浏览器把 `click` 派发给舞台而非底下的封面钮，
  点封面永远不会选中（`click` 的 target 实测是 `ld-stage`）
- HTML 的 `js/`、`css/` 引用一律带 `?v=<版本>`（`npm run stamp`）：
  HTML 更新而资源仍是快取的旧版时，旧脚本会因为找不到已删除的元素而在
  `addEventListener` 抛错、初始化中断，整座唱片架停在「封面全叠在中央」。
  改过 `js/` 或 `css/` 就重跑一次 `npm run stamp`
- 动态写入一律经 `setText` / `setAttr` 记录繁体原文：切换歌手后再切语言时，
  WeakMap 快取才不会把上一位歌手的文字还原回来
- 入口的三阶段入场是**类别契约**（品牌 → 唱片架 → 资讯区）：初始 `html.ld-booting`
  由 `index.html` 带上，各行由 CSS 的 `animation-delay` 排程；序列跑完
  （`BOOT_MS = 3400ms`）JS 只切类——移除 `ld-booting`、加上 `is-ready`，
  基础态完全可见。每个 `@keyframes` 的结束值必须等于基础态，否则移类那一瞬间会跳一下；
  `prefers-reduced-motion: reduce` 下立即收敛，不让人等 3.4 秒
- 空数与单数：0 位歌手显示可读空状态并收起唱片架；1 位停用左右切换；
  缺封面以占位呈现，姓名与进入连结仍可用

## 歌手页的主视觉轮播

歌手页 `artist.html` 的主视觉（`.fan`）是一台**可左右翻的专辑轮播**，
不是装饰图：走完该歌手的全部 `albums`，中央那张是「当前专辑」。

- 位置同样按最小环形位移排开，`|off| <= 2` 留在台上（5 张），其余 `hidden`
  且**不挂 `src`**：十六张专辑若一次全下载会拖慢首屏
- 点两侧封面＝把那张翻到中央；点中央那张＝`openSheet(该专辑 id)` 打开它的抽屉
- 键盘：焦点在这一组内时，左右方向键翻一张、Home／End 到首／末；
  事件只挂在轮播容器上，不在整份文件拦截
- 写入 `aria-label`（「专辑名，开启专辑」／「专辑名，年份」）前要先
  `dropAttr`，否则切换繁简时 `localize` 会把旧值还原回来
- 这一组原本取 `covers` 精选五张并带 `aria-hidden`；改成走 `albums` 之后，
  `heroFan` 已无渲染层使用者（`covers` 仍在用：入口页取每位歌手前三张做封面组），
  保留这两个栏位是为了不改资料契约
- 几何三个旋钮互相牵制，调一个要一起量：`.hero-art` 的 `aspect-ratio`（竖向留白）、
  `.fan-card` 的 `width`（封面大小）、`FAN_SPEC.x`（扇形张角）。
  五张的横向跨度约为单张宽的 1.9 倍，放大封面必然外溢容器并吃掉与左栏标题的间隙；
  容器高度依内容收（`aspect-ratio: 1 / .82`），因为五张的竖向跨度只有卡片高的约 1.0 倍
- 纵深由**每张卡自己的** `perspective(1400px)` 函式提供，不是祖先的 `perspective`
  属性：两者对单一元素的视觉等价，但后者配上子层 `transform-style: preserve-3d`
  会建立真正的 3D 脉络，被 `translateZ` 推远的卡片在真实指标下命中不到自己
  （实测命中率 72.3%，`click.target` 穿到宿主 `div.fan`）。展柜与封面墙不重叠、
  不受影响，仍保留 `preserve-3d`

## 契约

- `window.DISCOGRAPHY` 的栏位即检视层契约：`toSimplified` / `order` / `schema` / `artists`
- `schema` 是歌曲档案资料模型的契约宣告（`version` / `required` / `optional` /
  `lyricsLine` / `lyricsInline`）。它是产物自己带的说明书：要判断栏位形状时读它，
  不必靠猜；日后若要迁移，版本号在这里
- 每个歌手展示集的栏位：身份（`id` `name` `en` `seal` `tagline` `taglineEn` `intro`）、
  主题（`theme: { accent, accentOn, motif, heroTitle }`）、
  事实衍生（`albums` `tracks` `eras` `timeline` `collaborators` `longest` `shortest`
  `growth` `gaps` `signature` `distribution` `stats`）、外观（`heroFan` `covers` `tint`）、
  `toSimplified`
- `timeline` 是「某一年发行了哪些作品」的索引：
  `[{ year, count, albums: [专辑id], songs: [song.id] }]`，依年份递增。
  它回答的是「某年的作品」这种查询，不必让消费端自己扫 `albums`。
  目前画面用的是年表（`#chronoList`）与年轮／年代分期，`timeline` 只由资料管线产出、
  尚未接到画面上（见 [升级进度表](upgrade-progress.md) 的 Task 05）
- 跨模组的执行期契约（都挂在 `window`，都是唯读查询，不暴露渲染）：
  - `window.JCTracks.trackOf(albumId, n)` → `{ artist, album, track, pos }`；
    专辑 id 全站唯一（实测 90 张无重复），所以「这首歌属于哪位歌手」可以直接由 id 解出。
    **凡是依 albumId 查歌的路径都要用它**，不可假设就是目前浏览的歌手：
    就地切歌手不动 `<audio>`，正在播的歌仍属前一位歌手
  - `window.JCLyrics`（既有基本舞台）与 `window.JCLyricStage`（Task 04 完整舞台）
  - `window.JCCursor`（可选自订指针，预设关闭）
- 曲目栏位：`n` / `disc` / `zh` / `sec` / `len` / `sig` / `audio` / `preview` / `local`，
  加上每首歌自带的 `song` 纪录（见「设计决策 → 歌曲档案」）；`song` 是选填，
  旧资料没有它时 `app.js` 的 `songOf()` 会就地补出同样的形状。
  `lyrics` 仍是 `build:local` 专属，公开产物逐位元组不含
- 歌词行的形状：`{ time, text, end }`（秒 / 该行文字 / 该行结束时间），
  由 `js/lyrics.js` 的 `parseLrc()` 产出，也是 `schema.lyricsLine` 宣告的内容
- 专辑栏位：`id` / `idx` / `no` / `title` / `alt` / `en` / `year` / `dateISO` / `date` /
  `publisher` / `trackCount` / `runtime` / `runtimeSec` / `cover` / `blurb` / `tint` /
  `sourceAvg` / `theme` / `tracks`
- 改动此契约须同一次改动内更新 [js/README.md](../js/README.md) 与本档

## 版权

- 封面与录音权利属 JVR Music International Ltd.
- 本站为个人非商业展示，不含完整录音，只引用官方试听片段
- 新增任何音源前先确认授权，不得引入来源不明的整曲
