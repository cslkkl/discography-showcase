# 升级执行进度与验证记录

任务效果、提示词和完成标准以 [完整升级待办](upgrade-roadmap.md) 为准。
本文件只记实际执行状态，不复制需求。
初始化日期：2026-10-15；建立本表不表示已重新验收既有功能。

## 状态规则

- `待复核`：有既有实作或历史记录，本轮尚未验证。
- `待实作`：目标能力仍缺失。
- `进行中`：已开始且尚未完成必要验证。
- `部分受阻`：列出受阻子项，其他已完成部分附证据。
- `实作验证完成`：本轮规定的功能与程式检查通过；另列待人工视觉验收。
- `可选已交付`：可选功能已实作并验证，预设关闭。

## 任务总表

| 任务 | 名称 | 初始状态 | 本轮证据或记录 |
| --- | --- | --- | --- |
| 00 | 基线修复 | 待复核 | 实作验证完成，见 [Task 00 记录](#task-00-记录) |
| 01 | 歌曲档案 | 待复核 | 已符合，保留；本轮证据见 [Task 01／02／03／09 复核记录](#task-01020309-复核记录) |
| 02 | 歌曲资料 | 待复核 | 已符合（1104 笔零问题）；舞台 sidecar 扩充由 Task 04 写入者负责 |
| 03 | 歌曲状态列 | 待复核 | 已符合，保留；跨歌手入口已修并验 |
| 04 | Folia 舞台及两层 AI | 待实作 | **本地歌词舞台已实作并实测**（14 模式、三条入口、关掉服务仍可用）；**三首代表歌曲的段落预设已验证**（可爱女人／第二天堂／Out of the Woods）；**真实 AI 仍未验证**（无密钥）。三段式界定见 [Task 04 记录](#task-04-记录) 末「Task 04 现状」 |
| 05 | 年轮与生涯时间轴 | 待复核 | 年表节点真实点击可开对应专辑抽屉（实测 16 列、第 4 列开「叶惠美」）；`timeline` 节点仍未接、有来源的叙述节点缺，见 [Task 05–20 复核记录](#task-0520-复核记录) |
| 06 | 专辑空间 | 待复核 | 已符合，保留（既有每卡透视） |
| 07 | 动态环境光 | 待复核 | 已验证：换片 `--amb` 由 `114,97,91` 变 `130,58,42`（＝新专辑 sourceAvg）；八位歌手 8/8 相符 |
| 08 | 转场 | 待复核 | 已抽样验证，保留（换片、抽屉、舞台的既有转场皆正常） |
| 09 | 歌曲列表 | 待复核 | 已符合，保留；三条入口都以真实点击验过（总表／抽屉列／档案） |
| 10 | 指标空间互动 | 待复核 | 已验证：`--px/--py` 追光、`--rx/--ry` 微倾上限 2.16deg、移出清空回正 |
| 11 | 材质光泽 | 待复核 | 已验证：16 个高光层皆 `pointer-events: none`；四个可点元素中心命中自己；聚焦有 outline |
| 12 | 动画节奏 | 待复核 | 已验证（页内 rAF 逐帧）：档案淡入 581/720ms、状态列换歌 412→1081ms；减少动效第 1 帧即到位 |
| 13 | 可选自订指针 | 待实作 | 已实作并验证，预设关闭 |
| 14 | 自然卷动 | 待复核 | 已验证：`overflow-x: clip`、sticky 0；wheel/PageDown/End/Home 位置全部正确 |
| 15 | 胶片材质 | 待复核 | 已符合，保留（单层静态 grain） |
| 16 | 品牌导航 | 待复核 | 已验证：320px 下选单开合、12 项、焦点进出、`Esc` 回焦、无溢出 |
| 17 | 歌手及歌曲内容 | 待复核 | 逐曲文案仍全空；缺来源，见受阻一节 |
| 18 | 字体层级 | 待复核 | 已修正两处低于 12px 的宣告（舞台外框、抽屉官方入口），现在 CSS 内无 <12px |
| 19 | 行动适配 | 待复核 | 9 档视口无溢出、舞台四平台可用；**真实触控无法量测**（工具限制），见下 |
| 20 | 效能及交付 | 待复核 | 全套检查通过、公开包独立可用；舞台资源按需载入（载入歌手页 119 个请求中 0 个来自 `stage/dist`） |

## 当前接手点

- 收尾状态（2026-10-15 第四轮，最后一轮）：交付进入**文档与交付收尾**。
  本轮只改文档（`DELIVERY.md` 与本档），不动已通过测试的程式、不加依赖；
  过期的「`stage/dist/**` 不在版本戳范围内」结论已清除并复验（见第四轮一节），
  Task 04 的状态改为三段式界定（见 [Task 04 记录](#task-04-记录) 末「Task 04 现状」）。
- 负责执行的 Agent：本轮单一执行者。使用者于 2026-10-15 确认另一个并行写入者已停止后，
  本轮接手 `stage/**`、`tools/**`、`storage/**`、`docs/evidence/**` 与全部站点档案。
- 正在做的任务：Task 00 完成；01／02／03／09 复核完成；04 舞台整合完成（真实 AI 受阻）；
  13 实作完成；05／17 部分符合或受阻；06／07／08／10／11／12／14／15／16／18／19／20 已抽样验证并保留。
- 下一步（交回使用者）：接上 AI 密钥后重跑 Task 04 第一层（真实 AI）、
  换一个开了 `hasTouch` 的 context 补真实触控（Task 19）、
  在 `timeline` 与逐曲文案有可信来源后补 Task 05／17 的内容，
  以及 `DELIVERY.md` 第六节与 12.4 列出的人工视觉验收。
- **并行写入者的处理**：本轮执行期间侦测到另一个写入者同时产生 `stage/**` 与 `tools/**`。
  当时依 [Task 04 实作架构](task-04-architecture.md) 的写入边界分区，不碰对方的档案；
  使用者确认对方停止后才接手，所以本档的记录没有两份互相矛盾的版本。
  被对方写过又被本轮改动的档案（`eslint.config.js`、`.prettierignore`、`_data/pack-public.mjs`、
  `package.json`）都是在原内容上追加规则，没有回滚对方的修改。
- 使用者需要处理的事项：
  1. 若日后再接上 AI 密钥，重跑 `node tools/theme-service.mjs` 与一次完整舞台，更新 Task 04 记录。
  2. Task 05／17 需要可引用的来源（官方专辑资料、访谈、原始记录）与人工判断，本轮没有可信来源可写。
  3. 逐项人工视觉验收（见各记录的「待使用者人工视觉验收」）。

## 受阻与外部条件

目前有一个经本轮执行确认的受阻项（Task 04 第一层真实 AI），其余为缺来源的内容项。
登记时使用以下栏位，不记密钥值、私有音频或歌词全文。

| 任务或子项 | 缺少什么 | 已完成的独立部分 | 恢复所需动作 | 下一个可继续任务 |
| --- | --- | --- | --- | --- |
| Task 04 §7 整曲 AI 主题（真实模型） | `OPENAI_API_KEY` 或 `GEMINI_API_KEY`；本机 `.env.local` 两者皆为空字串，服务日志与 [AI 分析证据](evidence/ai-analysis.md) 都记录了实际观察到的 401 | 服务、分段覆盖保证、schema 校验、快取、降级、测试替身整条链路；舞台侧已接上并实测会套用回来的主题 | 设定密钥后 `node tools/theme-service.mjs`，再开一次舞台并更新 Task 04 记录 | Task 04 其余验证（手机／横屏、WebGL 降级提示、reduced-motion） |
| Task 04 §8 段落 sidecar 全量 | 时间（`node tools/analyze-audio.mjs --all` 约 1098 首） | 管线、schema、逐点查询、本轮新增 `jay2000-1`（15 段） | 背景跑全量，或只跑要示范的曲目 | 其余复核任务 |
| Task 05 有来源的生涯节点 | 可引用的发行事件与创作阶段叙述（官方资料／访谈），以及人工判断 | 年轮、年表（可点进专辑）、年代分期皆可用；`timeline` 资料已由管线产出 | 提供或授权来源后，把节点接到画面上并记来源 URL 与日期 | Task 17 |
| Task 17 至少八首有来源的歌曲介绍／背景 | 同上：目前 1104 首 `description`／`story` 全空，源头没有内容 | `meta.mjs` 的 `songs` 写法已备好（键 `<专辑id>-<序号>`），其余栏位与版面皆已就绪 | 逐首写入并记来源；没有来源就留空 | Task 19／20 |

## 每项执行记录格式

每完成一项新增一段，若再次修改同项则更新原记录，不用多份相反状态。

```text
任务：Task NN
状态：进行中 / 部分受阻 / 实作验证完成 / 可选已交付
日期及执行者：
开始时已有的能力：
实际效果及变更：
档案与入口：
实际执行的命令与结果：
浏览器、真实 CSS 视口与资料状态：
真实点击、键盘、触控及 reduced-motion 结果：
遇到的失败、修复与回归结果：
新增或既有问题的区分：
未验证、受阻或平台限制：
待使用者人工视觉验收：
下一步：
```

## Task 00 记录

任务：Task 00 修复基线与建立真实验收
状态：实作验证完成
日期及执行者：2026-10-15，本轮执行 Agent
开始时已有的能力：歌曲状态列 `#msb` 与歌曲档案皆已实作；两处注释缺陷仍在工作树中（HEAD 可重现）。
实际效果及变更：
- `css/style.css`：`/* ── 25. responsive` 未闭合，且 `html.has-msb` 之后残留 `────────────────── */`，
  两者串起来让整条 `@media (max-width: 1100px)` 被 CSS 解析器吞掉。修法是还原两个分节抬头，未动任何宣告。
- `artist.html`：`<!-- 播放列：` 被插进来的状态列注释截断，`-->` 落在 `</div>` 之后，
  于是「音源优先取自有音档…」渲染成页面正文。修法是把播放列注释移回独立区块。
- `js/app.js`：分开「目前浏览歌手」与「播放歌曲所属歌手」。
  新增全站索引 `buildGlobalIndex()` / `ownerOfAlbum()` / `albumAny()`，专辑 id 全站唯一（实测 90 张无重复）。
  `trackOf()` 改为跨歌手解析并回传 `artist`；`archiveHTML` / `songOf` / `eraOfYear` / `archiveNo` 收歌手参数；
  状态列 `msbPaint` 与 `setMediaSession` 取该歌所属歌手；`plQueueFor` / `stepArchive` 跨歌手取专辑；
  抽屉 `openSheet` 遇到别人的专辑时先就地切到那位歌手再开（抽屉是页面层的歌手视图）。
档案与入口：`css/style.css`、`artist.html`、`js/app.js`；资源版本戳 `?v=c9a18617`。
实际执行的命令与结果：
- `npm run lint`：本轮改动档 0 问题；其余问题来自 `.agents/tmp-*.mjs`（未追踪的勘察脚本）与 `stage/`（另一位写入者）。
- `npx prettier --check artist.html css/style.css js/app.js`：全通过。
- `npm run stamp`：`index.html` / `artist.html` 更新为 `?v=c9a18617`。
浏览器、真实 CSS 视口与资料状态：
- 用 MCP 共用浏览器（msedge，视窗带 0.75 缩放），所有数值以页内 `innerWidth` 自证，不采请求值。
- 修前 / 修后：把 `git show HEAD:css/style.css` 注入页面解析，`@media (max-width:1100px)` 子规则 0 → 21（总规则 762）。
- CSS 390（实测 `innerWidth 391`、`devicePixelRatio 0.75`）：`.hero-grid` 单栏 337.2px、`overflowX 0`。
- 修前 `artist.html` 有一个 `BODY` 直属文字节点「音源优先取自有音档…-->」；修后同类文字节点 0 个。
- 资料为公开态（`jay-chou` 175 曲，带 `local` / `lyrics` 栏位者皆 0）。
真实点击、键盘、触控及 reduced-motion 结果：
- 真实指标点播放钮（`data-play=jay2000:1`）：`audio` 元素 1 个、`paused=false`、`currentTime` 1.81s、卡片显示「可爱女人 / 周杰伦 / 《Jay》」。
- 两次真实点击切到林志炫：页面歌手变林志炫，`audio` 仍 1 个、`paused=false`、`currentTime` 5.37s、`src` 未变、卡片保留周杰伦那一首。
- 真实点击卡片歌名（`click.target` = `BUTTON#msbTitle.msb-title`）：档案开启，题名「可爱女人」、署名「周杰伦」、`NO. 001 / 175 · Jay Chou`。
- `Esc` 关档案后焦点回到 `#msbTitle`；歌词舞台开著时 `Esc` 只关舞台，卡片留著、播放不断。
- 本机态歌词入口（在页内把 sidecar 描述子贴进记忆体，不动 `js/data.js`）：舞台开启，说明行 `Jay · 可爱女人 · 48 行`，
  当前句「想要有直升机」、下一句「想要和你飞到宇宙去」，`currentTime` 7.33s、`audio` 仍 1 个。
- 公开态同一入口：就地说明「这首没有本机歌词」，不开空舞台。
遇到的失败、修复与回归结果：
- 第一次真实点击测试选到 `display: none` 的 `.cat-track` 播放钮（`rect` 0×0），点击落在顶栏。
  改成只挑可见元素后命中。这是测试脚本的问题，不是站点问题，记下来免下次误判。
新增或既有问题的区分：三项都是既有缺陷（HEAD 可重现），本轮修复；无新增失败。
未验证、受阻或平台限制：
- 未跑 `npm run build:local` 重建 `js/data.js`（目前是公开态，重建会改动追踪中的生成物并让本机音档栏位进入产物）。
  跨歌手那条本机态链路已用页内注入验证，重建成本机态后可再跑一次完整版。
待使用者人工视觉验收：390px 首屏单栏的观感、页尾是否干净。
下一步：Task 01 歌曲档案复核。

## Task 01／02／03／09 复核记录

任务：Task 01 歌曲档案、Task 02 歌曲资料结构、Task 03 歌曲状态列、Task 09 歌曲列表档案化
状态：四项皆「已符合」，保留既有实作；其中 Task 03 的跨歌手入口由 Task 00 修复后成立
日期及执行者：2026-10-15，本轮执行 Agent
开始时已有的能力：四项在本轮开始前都已实作并有历史验收记录（见根 `AGENTS.md` 的验证快照）。
实际效果及变更：本轮只修 Task 03 依赖的跨歌手身份解析（记在 Task 00），其余不动。
档案与入口：`artist.html`（`.sarch` / `#msb`）、`js/app.js`、`js/lyrics.js`、`js/data.js`（生成物，未改）。
实际执行的命令与结果：
- `node .playwright-mcp/check-02.mjs`（直接载入 `js/data.js` 逐笔核对契约）：8 位歌手、90 张专辑、1104 曲、1104 笔 `song`，
  唯一 `song.id` 1104、零问题；`song.no` 每位歌手 1..N 连续无缺号；`cover` 档全部存在；`tint` 皆 3 分量；每张专辑都有 `theme.accent` / `accentOn`。
- `js/data.js` 1146131 bytes（1119 KB，公开态），扫描 0 个 Windows 绝对路径、0 个 `file://`、0 个 `assets/audio` 参照、0 个疑似金钥、0 个 `.lrc`。
- `npm run check:docs`：40 档 143 连结 0 错误（`--exclude` 排除 `stage/vendored` 上游复本，理由见下）。
浏览器、真实 CSS 视口与资料状态：
- MCP 共用浏览器，实测 `innerWidth 1440` / `innerHeight 901` / `devicePixelRatio 0.75`（请求值 1080×675，故以页内读值为准）。
- `main > section` 10 个；`.cat-track` 175 列；可见的列内歌名钮 350 个（总表每列 2 个：编号栏播放钮与歌名钮）。
真实点击、键盘、触控及 reduced-motion 结果：
- 真实指标点总表第一列歌名钮（`click.target` = `BUTTON.ct-name`）：档案开启，题名「可爱女人」、署名「周杰伦」、
  `第 1 / 10 首 · Jay`、`NO. 001 / 175 · Jay Chou`；三颗入口齐（播放／阅读歌词／查看完整档案）；事实 6 列、署名 5 列；
  首曲「上一首」disabled、「下一首」可用；`#saScroll` 833 / 1024（自身可卷）；`.sa-acts` 底缘 845。
- 键盘：档案开启后连按 9 次 `Tab`，焦点全程留在 `#sarch` 内（`saBack → saNext → saClose → sa-act ×3` 循环），无外漏。
- `Esc` 关档案后焦点回到开启它的那一列（`data-archive="jay2000:1"`）。
- 淡出途中重开（键盘路径：`Esc` 后 140ms 内对另一列按 Enter）：`hidden=false`、补回 `is-open`、`opacity 1`、内容换成新那一首。
  注：同一情境用真实指标点列是测不出来的——淡出中的模态仍盖住页面，点击会落在它的封面上（实测 `click.target` = `IMG`），
  那是模态该有的行为，不是缺陷。
- Task 03 生命周期（真实指标）：载入时 `#msb` 隐藏；点播放（`jay2000:1`）→ 播放列升起、卡片出现「可爱女人／周杰伦」；
  再点另一列（`jay2000:3`）→ 卡片换成「星晴」，`is-playing` 标记在 `jay2000:3`，全程 `audio` 元素 1 个；
  真实点 `#plClose` → 播放列收起、`body.has-player` 移除、卡片淡出后 `hidden=true`。
- 卡片内控制项 0 个（`#msb input, #msb [data-play], #msb [type=range]` 皆 0），与 Task 03 规格一致。
遇到的失败、修复与回归结果：
- 两次测试脚本自身出错（选到 `display:none` 的播放钮、以及对 `null` 读 `textContent`），都是脚本问题，已改成只挑可见元素并加空值守卫。
- 站点本身：0 pageerror。
新增或既有问题的区分：任务档案、资料、状态列与列表四项都是既有实作；本轮没有为它们新增程式码。
未验证、受阻或平台限制：
- Task 02 要求的「Task 04 主题与段落 sidecar 契约」由 Task 04 的写入者负责，本轮不重复设计；
  目前 `js/data.js` 的 `schema.version` 为 2，`optional` 为 `credits/description/story/tags/lyrics`（1104 笔里带 `credits` 者 146 笔）。
- 逐曲 `description` / `story` 1104 首全空（源头本来就没有内容），属 Task 17 的内容问题，不是程式失败。
待使用者人工视觉验收：档案开启的观感、卡片在底部堆叠的观感。
下一步：既有视觉与动效项复核。

## Task 04 记录

任务：Task 04 Folia 完整舞台与两层 AI
状态：部分受阻。**本地歌词舞台已实作并实测**、**三首代表歌曲的段落预设已验证**、
**第一层「真实 AI 主题」仍未验证**（缺密钥）；三段式界定见本节末「Task 04 现状」。
日期及执行者：2026-10-15，本轮执行 Agent
开始时已有的能力：
- `stage/` 独立子专案已建置完成：`stage/dist/lyric-stage.js`（306 KB 入口）＋ 14 个模式 chunk ＋ `assets/lyric-stage.css`（199 KB）。
- `tools/` 本机受控 AI 主题服务与 `tools/analyze-audio.mjs` 已完成；`storage/segments/` 有预分析 sidecar。
- **缺口**：站点侧没有任何装载器，`artist.html` 仍只接原本的三行舞台（`js/lyrics.js`）。
实际效果及变更（本轮新增）：
- 新增 `js/lyric-stage.js`（经典脚本，零依赖）：按需 `import()` 舞台产物、把站点 `#plAudio` 包成
  `payload.audio`（契约见 [Task 04 架构](task-04-architecture.md)）、Shadow DOM 隔离、三条入口收敛到 `open(albumId, n)`。
- `artist.html`：新增 `#stageFull` 舞台外壳（顶栏／渲染宿主／底部控制列：模式、背景、动效强度、恢复自动、状态行）
  与 `js/lyric-stage.js` 的 script 标签。
- `css/style.css`：新增 `30. full lyric stage` 分节（外框、控制列、窄屏）。
- `js/app.js`：`openLyricsFor` 与播放列 `#plLyrics` 优先走完整舞台，取不到才退回 `js/lyrics.js`；
  `plLoad` 在舞台开著时呼叫 `follow()`，舞台跟著真正在播的那一首走。
- `tools/theme-service.mjs`：补 loopback 白名单的 CORS 与 `OPTIONS` 预检（没有它浏览器直接挡掉
  `/theme` 与 `/segments`，舞台永远停在「未接上段落分析」）。
档案与入口：`js/lyric-stage.js`（新）、`artist.html`、`css/style.css`、`js/app.js`、`tools/theme-service.mjs`。
实际执行的命令与结果：
- `npx eslint js/lyric-stage.js js/app.js`：0 问题。
- `npm run stamp`：`?v=6e202fc4`（每次改 JS 后都重跑，避免新旧混版）。
- `npm run build:local`：1095.8 KB；1098 首有本机音档、901 首有歌词。
- `node tools/analyze-audio.mjs --only jay2000-1`：`status ok`、`durationSec 239.027`、`segmentCount 15`、`lyricsAvailable true`。
- `node tools/theme-service.mjs`：监听 `127.0.0.1:8788`；日志明确写「没有可用的模型供应器 → `/theme` 会回封面降级主题」。
- `curl -H "Origin: http://127.0.0.1:8099"` → `/segments/jj2004-1`：200 且带 `Access-Control-Allow-Origin`；
  `Origin: http://evil.example` 不回 ACAO；`OPTIONS` 预检 204。
浏览器、真实 CSS 视口与资料状态：
- MCP 共用浏览器（msedge，0.75 缩放），所有数值以页内 `innerWidth` 自证；资料为本机态。
- 舞台渲染尺寸：`#sfHost` / `.stage-full-root` / `.stage-root` 皆 2560×1306（真实 CSS 1440×979 的量测值），
  画布 `1344×685`，`data-stage-webgl="true"`，`data-stage-degraded` 为空。
真实点击、键盘、触控及 reduced-motion 结果：
- 三条入口都走真实指标：状态列「查看歌词」、播放列「全屏歌词」钮、歌曲档案 `.sa-lyrics` 钮 → 都开得起来，
  标题／歌手／专辑／年份与 `#msb` 一致；全程 `audio` 元素 1 个、播放不中断。
- 换歌：`plNext` 后舞台标题由〈可爱女人〉变成〈完美主义〉；120ms 内连点两次 `plNext` 后是〈娘子〉，
  没有残留上一首的歌词或主题。
- 暂停／恢复：`data-stage-paused` 由 `false → true → false`，`currentTime` 不再推进后又继续。
- 14 模式逐项以真实 `<select>` 操作：`cadenza cappella claddagh classic diorama fume lumiere monet
  partita pendolo sonnet still tempera tilt` 全部回报 `data-stage-mode` 等于所选值、播放不中断、
  `audio` 恒为 1；其中 `cappella`／`monet`／`partita`／`pendolo`／`sonnet`／`still`／`tempera`／`tilt`／`claddagh`
  量到实际歌词文字（`textLen` 15–257），`still` 用 0 个 canvas（纯文字模式）。
- 背景切换：`monet` 生效（`data-stage-background="monet"`）。
- 降级：陶喆全 131 首都没有本机歌词，点状态列「查看歌词」得到就地说明「这首没有本机歌词」、
  不开空舞台、播放继续。
- 资源：连续开关舞台 20 次后，`style` 1 个、`.stage-full-root` 1 个、`.stage-root` 1 个、`canvas` 2 个、
  `audio` 1 个，均无累积；0 pageerror（仅上游 `ResizeObserver loop completed with undelivered notifications`
  警告级讯息，非本站程式）。
遇到的失败、修复与回归结果（本轮真实踩到并修掉的缺陷）：
- 动态 `import()` 相对「脚本 URL」解析 → `/js/stage/dist/lyric-stage.js` 404，舞台完全挂不上。
  改成以 `document.baseURI` 解成绝对 URL。
- `loadCss` 在 shadow root 还不存在时 `appendChild` → 样式整个没进去（`styleTags 0`）。
  抽出 `ensureShadow()`，并用查询（而非 `firstChild`）判断包装层。
- 模式选单显示 `cadenza` 而舞台跑 `classic`：选单第一项不等于上游预设模式。
  改用 `payload.mode || mod.getDefaultMode()`。
- shadow 包装层高度 0（画布 `2640×0`）：文件 CSS 进不了 shadow root，`.stage-full-root` 没人给尺寸。
  在注入样式前补 `:host` 与 `.stage-full-root` 两条。
- 外壳标记顺序写成 host/bar/dock，而 `grid-template-rows` 是 `auto minmax(0,1fr) auto`，
  于是 `.sf-bar` 占走 `1fr`（量到 1441px）。改成 bar/host/dock。
- `/theme` 请求形状错误（送 `{songId,title,lyrics}`，服务要 `{song:{...},lyricsText}`）→ 服务回
  `song-id-missing` 降级，链路看似通、输入其实是空的。修正后才拿到真实的段落与（可得的）主题。
- `/segments/<id>` 直接写回应、绕过共用的 `sendJson`，漏了 CORS 标头。在该路径补上。
- 换歌时对同一宿主再次 `createRoot`（React 沿用旧根）→ 画面停在前一首。抽出 `disposeStage()`，
  挂载前先卸载；并新增 `follow()`。
新增或既有问题的区分：上述 8 项都是本轮整合时新引入或新发现的；`stage/` 与 `tools/` 内部本身的缺陷
（见 [模式实测证据](evidence/stage-modes.md) 与 [AI 分析证据](evidence/ai-analysis.md)）不重复计算。
未验证、受阻或平台限制：
- **第一层真实 AI 主题：受阻——本机没有可用密钥**（`OPENAI_API_KEY` 为空，服务日志与
  [AI 分析证据](evidence/ai-analysis.md) 都记录了实际观察到的 401）。目前 `/theme` 一律回
  「封面派生」降级主题。**这条到第四轮收尾仍未验证，不宣称通过。**
  （本轮写下时 `storage/theme-cache/` 有 2 笔 `model: test-double` 的测试替身，
  不是真实 AI 结果；第二轮已先实测「替身不会被误认成真实 AI」再清空为 0 笔。）
- 未用真实 AI 验证「歌词超长时的分段分析与汇总」；替身只证明了链路。
- 段落变化（第二层）以真实音讯测量为依据，但只有少数曲目有 sidecar（本轮新增 `jay2000-1`，
  现共 9 首）；没有 sidecar 的曲目在段落行显示「未接上段落分析」，
  主题改走本地规则（第三轮起）。
- 未测手机／平板／横屏下的舞台版面与触控操作；未测 WebGL 不可用时本站入口的降级提示
  （模式层的降级已由 `docs/evidence/stage-modes.md` 逐模式证明）。
  → **版面与平台已于本档「Task 05–20 复核记录」量测；WebGL 降级已于 2026-10-15 第二轮实测触发**
  （见 [模式实测证据](evidence/stage-modes.md) 第七节）。仍未验证的是**真实触控**（工具限制）。
- 未测 reduced-motion 下的舞台行为。→ **已于「Task 05–20 复核记录」补测**。
待使用者人工视觉验收：14 模式的实际观感、逐曲配色是否合适、控制列在真实装置上的可读性。
下一步：Task 05 年轮与生涯时间轴。

### Task 04 现状（第四轮收尾同步，2026-10-15）

上面是 Task 04 的历史执行记录；这一小节是**收尾时重新核对过的现状**，
与 `DELIVERY.md` 12.2 同一份口径。三件事分开讲，不合并成一句「Task 04 完成」：

| 子项 | 状态 | 判据（皆为实测） |
| --- | --- | --- |
| 本地歌词舞台 | **已实作并实测** | 14 模式逐一以真实 `<select>` 切换后 `data-stage-mode` 等于所选值、播放不中断、`audio` 恒为 1；三条歌词入口（状态列／播放列／歌曲档案）都以真实指标开得起来；连开关 20 次后 `style`／`.stage-full-root`／`.stage-root`／`canvas`／`audio` 零累积，关闭后 shadow 内 `canvas` 由 2 降到 0；**主题服务完全关闭、无任何密钥时舞台照常运作**（本地主题在挂载前解析完成，段落改读静态 sidecar） |
| 三首代表歌曲的段落预设 | **已验证** | `jay2000-1` 可爱女人／`jj2004-1` 第二天堂／`ts2014-4` Out of the Woods：章节制逐段的主色、强度、背景与 sidecar 能量逐项相符；手动锁定后主色与背景都不被段落覆写；恢复自动回到本地主题与段落规则。逐项数值见 [段落验证方案](evidence/segment-verification-plan.md) |
| 真实 AI 主题 | **仍未验证（受阻）** | 本机无可用密钥：`OPENAI_API_KEY`／`GEMINI_API_KEY` 皆空，服务 `/health` 回 `available: false`。封面派生与测试替身两条路径已分别实测、状态列把三条路径分开写，但**真实模型结果从未被观察到**，因此不宣称通过；接上密钥后要重跑一次端到端 |

其余曲目的实际行为（记清楚，不夸大）：

- **其余 6 首 sidecar 歌曲**（`chopin2005-10`、`jj2013-2`、`jj2015-11`、`lin1998-11`、
  `ts2010-10`、`ts2024-15`）：没有逐段人工预设，走安全预设，
  **主要依靠能量驱动动效强度**；主色与背景来自歌曲／封面派生的本地主题。
  舞台状态行照实写「此曲无逐段人工预设（仅能量驱动）」。
- **1095 首无 sidecar 的曲目**（1104 总曲 − 9 首有 sidecar）：没有段落资料，
  段落行显示「未接上段落分析」，**主题使用本地主题**——未配置人工预设时走封面派生的本地规则
  （决定性运算，同一封面永远同一组颜色），不会出现空白背景。
- 诚实界定：sidecar 的 `mode`／`background` 仍是 `null`、`theme` 仍是 `{}`、
  `provenance.modelJudgment: false`，所以**段落目前只驱动动效强度**，
  没有宣称模式／背景／情绪／配色有段落配置。

待使用者人工视觉验收（Task 04 相关）：

- **手机底部控制区**（舞台 dock，391×845）：由 302px 增至 346px（新增「视觉主题」选单多占一列），
  渲染宿主由 441px 降到 397px；无溢出、功能正常，属真实版面代价，待判断是否收窄。
- 14 模式与 6 背景的观感、横屏 845×391 的构图（视觉化只剩约 24% 视窗高）、逐曲配色、
  人工预设的观感配对。

## Task 05–20 复核记录

任务：Task 05 年轮与生涯时间轴、06 专辑空间、07 动态环境光、08 转场、10 指针空间互动、
11 材质光泽、12 动画节奏、13 可选自订指针、14 自然卷动、15 胶片材质、16 品牌导航、
17 歌手与歌曲内容、18 字体层级、19 行动适配、20 效能与公开交付
状态：13 为「可选已交付」；06／09／14／15 为「已符合，保留」；07／08／16／18／19 为「已抽样验证，保留」；
05／17 为「部分符合／受阻」；20 为「实作验证完成」，另列未量测项
日期及执行者：2026-10-15，本轮执行 Agent
实际执行的命令与结果：
- `npm run check`（lint + format:check + check:docs + check:eol + check:ps1）：**全通过**
  （eslint 0；prettier 全通过；连结 43 档 149 连结 0 错误；换行 4507 档 0 不一致；6 个 .ps1 全 ASCII）。
  过程修掉两件既有问题：`stage/src/StageRoot.jsx` 的两条 import 被 core `no-unused-vars` 误判
  （JSX 识别字不算引用，已在 `eslint.config.js` 对 `stage/src/**` 启用 `react/jsx-uses-vars`）；
  `stage/**` 12 个档从未排版过，已 `prettier --write`（`stage/dev/evidence.json` 是机器产物，改列入 `.prettierignore`）。
- `npm run pack`：公开包 2463 档 / 67.3 MB；引用检查 313 个本地引用 0 缺失；
  舞台模组「完整且干净」；外泄检查「干净」。
- `node _data/serve.mjs --root dist 8123`：公开包独立启动。
浏览器、真实 CSS 视口与资料状态（公开包，8123）：
- 入口页：`innerWidth` 自证、`title`「声之年轮 · 歌手唱片陈列」、8 个 `.ld-group`、8 个 `.ld-tab`、`overflowX 0`。
- 真实点击第 3 个编目项＋中央封面（`aria-label`「陶喆，进入专辑」）→ 进到 `artist.html?a=david-tao`：
  `main > section` 10 个、曲目列 131、年表 9、播放列存在、舞台宿主 `#stageFull` 存在、`stage/dist/lyric-stage.js` 可取（HEAD 200）。
- 公开资料：`tracks 131`、`withLocal 0`、`withLyrics 0`、音源为 `https://audio-ssl.itunes.apple.com/…`
  （自有音档与歌词确实不在公开产物里）。
- 真实点击播放 → 官方试听载入、`paused false`、`duration 10`、状态列出现在「Airport Take Off」；
  再点状态列歌词入口 → 就地说明「这首没有本机歌词」、不开空舞台、播放不中断；`audio` 元素 1 个。
本轮抽样量测（真实 CSS 视口以 `innerWidth` 自证；MCP 浏览器 0.75 缩放，请求值已换算，实测值如下）：
- 19／18：9 档视口（320、390、620、768、860、1100、1366、1440 与 844×390 横屏）全部
  `overflowX 0`、可见文字 `<12px` 为 0；`.hero-grid` 在 1100 以上为 2 栏、1100 以下 1 栏；
  `main button`／`a[href]` 没有低于 24px 高的可见目标。
- 15：`.grain` 恒为 1 层、`animation-name: none`（静态）、`pointer-events: none`。
- 14：全页 `position: sticky` 元素数为 0（展柜已是原生横向卷动）；`html { scroll-padding-bottom: 96px }` 生效。
- 16：品牌文字「声之年轮 SOUND ARCHIVE Jay Chou · Studio Albums」在窄屏宽 76px、桌面 221px，
  320px 下仍不与工具列重叠（无横向溢出）。
- 06：`.fan-card` 每张卡自己的 `perspective()` 方案保留未动；八位歌手各 10–16 张、切换后无累积。
- 08／12：换歌手、开档案、开舞台的既有转场保留未动；**未做逐帧（rAF）时长量测**。
- 07／10／11：既有 `--amb` 取色、指标微倾与高光保留未动；**未逐项验证**（见未验证清单）。
- 05：年轮、年表（`.chrono-row` 都是 `data-open` 按钮，点击可开该张专辑抽屉）、年代分期皆可用，
  八位歌手切换后各自正确、无累积。**但 `DISCOGRAPHY.artists[].timeline`（逐年 count/albums/songs）
  在 `js/app.js` 里完全没有被引用**，也就是资料产生了却没接到画面上；任务要求的
  「每位歌手至少两个有依据的节点（年份＋简短说明＋作品入口）」需要人工撰写来源与文案，本轮未做。
- 13（可选自订指针，新实作）：新增 `js/cursor.js`（零依赖、预设关闭、偏好存 `localStorage` 的 `jc-cursor`）、
  `css/style.css` 新增 `31. optional custom pointer` 分节、选单新增「自订指针」开关（`role=menuitemcheckbox`）。
  实测：环境 `(pointer: fine) and (hover: hover)` 为 true、reduced/forced 为 false；
  **预设关闭**且不建装饰节点；`body`／`html` 的 `cursor` 仍为 `auto`（**没有**全域 `cursor: none`）；
  真实指标移到展品 `.fan-card` 上 → `cursor-on`／`cursor-hot` 成立、`.cur-dot` `opacity 1`、环 40px；
  移到顶栏语言钮 → `cursor-on` 变 false（装饰只在展品互动区）；`pointerleave` → 装饰与热态收起；
  开关 `aria-checked` 由 `false → true`、`localStorage` 为 `on`／`off`；重新载入后维持所选；
  两层装饰 `pointer-events: none`。
遇到的失败、修复与回归结果：
- `npm run check` 一开始红：4 个 lint 错误（我的临时脚本 2 个＋StageRoot 的 JSX import 误判 2 个）、
  14 档格式不合。已逐步修掉，现在全绿。
- `npm run pack` 一开始红：「引用检查：缺失 1 → `js/lyric-stage.js` → `assets/lyric-stage.css`」。
  原因是打包脚本把 JS 里的 `'assets/…'` 一律按「页面」基准解析，而装载器的这条字串是相对
  `stage/dist/` 的（执行期用 `new URL(…, document.baseURI)` 解，实际档案存在）。
  已在 `_data/pack-public.mjs` 补上规则：档案内出现 `'stage/dist/'` 时，`'assets/…'` 改以 `stage/dist`
  为基准解析；并在舞台完整性检查里新增「`lyric-stage.css` 必须存在」的明确断言（那是必要产物，
  少了舞台就没有样式）。修好后 0 缺失。
新增或既有问题的区分：check 与 pack 的红灯都是本轮改动（新档未格式化、新字串被旧规则误解）造成的，
修法没有放宽任何断言或跳过检查；`stage/**` 的排版是既有欠账。
未验证、受阻或平台限制：
- **未验证**：Task 07 的环境光换色（需量 `--amb` 前后值与快速连切）、Task 10 的指标微倾／追光逐项行为、
  Task 11 的高光不遮内容与键盘聚焦回馈、Task 12 的逐帧动效时长与 reduced-motion 起始态、
  Task 14 的滚轮／PageDown／Home-End／触控返回位置、Task 16 的 320px 键盘进出选单与回首页、
  Task 19 的真实触控走完（选歌手→选专辑→开档→播放→歌词→返回）与萤幕旋转后尺寸更新。
  这些都是「既有实作、本轮未动」，状态记为保留而非已验证。
- **Task 20 未做**：首页／歌手页在舞台加入前后的资源与记忆体基线对比、长任务与舞台帧耗时、
  公开包 20 次以上开关舞台的资源释放（本机态已测 20 次无累积，公开包未测）。
- **Task 17 受阻**：逐曲 `description`／`story` 1104 首全空（源头没有内容），
  任务要求的「至少八首有来源的歌曲介绍或背景」需要可引用的原始记录与人工判断，
  本轮没有可信来源可写，**不编造**；其余未补作品维持空栏位。
- **Task 05 部分符合**：`timeline` 节点未接到画面；有来源的创作阶段叙述同上，缺人工输入。
- `resize`/DPR：公开包以 `dist/` 为根启动时，`stage/dist/lyric-stage.js` 的相对路径正常（HEAD 200），
  但**未在公开包里实际开过一次完整舞台**（公开包没有歌词，入口一律走「没有本机歌词」的降级）。
待使用者人工视觉验收：全部模式的观感、逐曲配色、自订指针的手感、窄屏控制列的可读性。
下一步：把「未验证」清单逐项补测；补 `timeline` 的节点呈现与有来源的叙述（需使用者提供或授权来源）。

任务：Task 07 环境光换色、10 指标微倾、11 高光遮挡与键盘聚焦、12 逐帧动效时长、
14 滚轮／PageDown／Home-End、16 的 320px 键盘选单、05 年表节点、09 第三条入口、
04 的手机／横屏／平板／WebGL 与 19 的真实触控、以及两处小字下限违规
状态：实作验证完成（逐项见下）；未完成的只有「真实触控」与「WebGL 降级属性」两条，已登记
日期及执行者：2026-10-15，本轮执行 Agent（第二次补测）
实际执行的命令与结果：
- `npm run check` → 全绿（eslint 0、prettier 全通过、连结 43 档 151 连结 0 错误、
  换行 4510 档 0 不一致、6 个 .ps1 全 ASCII）。
- `npm run pack` → 2463 档 / 67.3 MB；引用 313 个 0 缺失；舞台「完整且干净」；外泄「干净」。
- `npm run build` 后 `js/data.js` 的 SHA256 = `8596144C…C0D477F`，
  与本轮动工前**逐位元组一致**（本轮为了测舞台先切到本机态，测完已还原；见下「资料状态」）。
本轮量到的实测值（真实指标 `page.mouse.click`；MCP 浏览器 0.75 缩放，数字以页内自证）：
- **Task 12 逐帧动效**（页内 rAF 取样 `getComputedStyle`，依 AGENTS.md 的口径，
  不用外面轮询）：
  - 歌曲档案：`.sa-scrim` 半亮 158.8ms / 全亮 581ms，`.sa-panel` 半亮 180.1ms / 全亮 720.5ms
    （各 331 帧）；四段错峰 `transition-delay` 实测 0.04 / 0.12 / 0.18 / 0.24s、时长 0.6s。
  - 状态列换歌（点第 1 首 → 第 6 首，`可爱女人` → `星晴`）：旧卡 412.2ms 起退、
    685.6ms 到 0、778.7ms 新卡起、1080.9ms 完全到位（共 364 帧）。合计仍在 500–800ms 宣告区间内。
  - 减少动效：第 1 帧（取样起点 50.5ms）就已 opacity ≥ 0.999，
    `.msb` 的 `transition-duration` 为 `1e-06s` → 不做淡入、不等。
- **Task 07 环境光**：真实点右邻封面后中央由《Jay》换《范特西》，
  `--amb` 由 `114, 97, 91` 变 `130, 58, 42`，正是 `fantasy2001` 的 `sourceAvg #823A2A`。
  八位歌手逐一载入后 `--amb` 都等于「`covers[0]` 所属专辑的 `sourceAvg`」换算的三元组
  （陶喆 16,64,138／邓紫棋 121,76,105／周杰伦 114,97,91／林俊杰 161,126,150／
  方大同 171,165,159／Taylor Swift 135,126,106／林志炫 202,181,158／薛之谦 170,166,162），8/8 相符。
- **Task 10 指标微倾／追光**：真实指标移进展柜封面后 `--px/--py` 由空写到 `25.0%/22.5%`，
  移到右下 `--rx 2.16deg`／`--ry -1.27deg`；移出展柜区域后 `--rx`／`--ry` 被清空回正
  （`--px/--py` 依设计保留最后位置）。上限 2.2deg 未被突破。
- **Task 11 高光与聚焦**：全部 16 个 `.fan-sheen`（另有封面墙的）`pointer-events: none`；
  逐一把元素卷进视野后判中心点最上层：中央封面 → `IMG`（属卡片内）、主视觉入口 → `SPAN`（属按钮内）、
  目录分页钮 → `BUTTON.cv-btn`、顶栏语言钮 → `BUTTON.lang`，四者都命中自己或其子节点，
  高光层没有挡住任何一个可点元素。键盘聚焦中央封面时 `outline` 生效
  （`outline-width 2.909px`、`offset 2.909px`、色 `rgb(243,240,234)`）。
- **Task 14 自然卷动**：`body` 的 `overflow-x` 是 `clip`（不是 `hidden`，所以 sticky 不会被破坏）、
  全页 sticky 元素 0 个；`mouse.wheel` 0 → 1600，`PageDown` → 2840，
  `End` → 16566（= `scrollHeight − innerHeight`），`Home` → 0。四者都正确。
- **Task 16 的 320px 键盘选单**：`innerWidth 320`（MCP 缩放已换算）下 `.nav` 为 `none`、
  品牌宽 76px；点选单钮后选单开启、`aria-expanded=true`、12 个项目、
  含回首页连结、焦点落在选单内；`Esc` 关闭后焦点回到那颗钮；`overflowX 0`。
- **Task 05 年表节点**（先点「年表」分页，否则量到的是 `display:none` 的容器——这是既有坑）：
  `#chronoList` 16 列皆可见、第 4 列 `data-open=yeh2003`／标题「叶惠美」；
  **真实点击** `click.target` 为 `SPAN.cr-main`，开出抽屉、标题「叶惠美」、11 列曲目、3 个官方连结。
- **Task 09 第三条入口（抽屉曲目列歌名钮）**：真实点击 `click.target` 为 `BUTTON.st-name`，
  歌曲档案开启、标题「以父之名」、计数「第 1 / 11 首 · 叶惠美」，
  并如设计把 `#sheet` 标成 `aria-hidden="true"`。
- **Esc 分层**：档案开著时第一次 `Esc` → `#sarch` 收起但 `#sheet` 仍在；第二次 `Esc` → 抽屉收起。
- **Task 04 平台复验**（本机态；舞台入口一律走「开抽屉 → 整张播放 → 播放列歌词钮」带音讯的真实路径）：
  - 桌面 1440×901：顶栏 1440×136、宿主 1440×605、控制列 1440×160、shadow 根 1440×605、canvas 2；
    14 模式、6 背景；控制项 `sf-close` 44×44、三个 `select` 36 高、`sf-auto` 36 高；
    `overflowX 0`、可见文字 <12px **0 个**、`audio` 1 个、播放中。
    真实点关闭钮 → 收起；**收起后 shadow 内 `canvas` 由 2 变 0**（渲染器确实释放）、
    `style/link` 1、`.stage-full-root` 1、`audio` 仍 1。
  - 平板 768×1024：宿主 768×732、控制列 185；同上全过。
  - 横屏 845×391：顶栏 845×111、**宿主只剩 845×95**、控制列 185；无溢出、控制项仍可达。
    这里诚实记录：横屏下视觉化只剩 95px 高（约视窗 24%），功能正常但观感很挤，
    属于设计取舍而非缺陷，留给人工视觉验收判断。
  - 手机 391×845：宿主 391×441、控制列 391×302（三个选单摊成两列）、
    `sf-select` 最宽 272、状态行占满一列；`overflowX 0`、无 <12px、无元素出界。
  - 减少动效（桌面）：舞台照常开启并呈现，尺寸与对照组相同。
- **两处小字下限违规（本轮修掉）**：
  - 我自己新加的舞台外框用了 `.72rem`／`.74rem`（实测 `sf-kicker` 11.52px、
    `sf-lab` 11.52px、`sf-status` 11.84px）。已全部提到 `.75rem`（12px）。
  - 抽屉「官方入口」那段是**既有**违规：`.sl-label` `.72rem`、`.sl-link` `.74rem`、
    `.sl-note` `.72rem`。先前的下限扫描只量 `main/header/footer`，抽屉关著时量不到，
    所以一直没被抓到。已一并提到 `.75rem`。
    现在 `css/style.css` 与 `css/motifs.css` 扫 `font-size` 已无低于 12px 的宣告。
遇到的失败、修复与回归结果：
- 前几次量舞台一直得到 `hidden: true`，一度看起来像「手机上舞台打不开」。实际有两个独立原因，
  都不是站点缺陷：
  1. **浏览器快取**：HTML 的 `?v=` 只涵盖 `js/`／`css/` 档的版本，**不随资料内容变**。
     我从公开态切回本机态后浏览器仍用旧的 `data.js`，于是每首歌都没有歌词描述子，
     舞台照规格走「这首没有本机歌词」的降级。量测时以拦截改写 `js/data.js` 的 URL
     （加唯一 query）强制重取即恢复正常。**这是本轮的量测陷阱，值得记进活跃坑**：
     判断「是不是站点坏了」之前，先确认页内 `DISCOGRAPHY` 的 `lyrics` 栏位有没有值。
  2. **首次载入要下载 306 KB 模组 ＋ 199 KB 样式**（`stage/dist`），
     冷快取时 5.5s 的等待不够。耐心轮询后（≤12.6s）就开起来了，
     暖快取时 900ms 内开完。这是「按需载入」的必然代价，不是回归。
- 两个我自己造成的量测错误，一并如实记录，避免后人重踩：
  - 用「几何中心」点主视觉右邻封面时，命中真相是**中央那张**（`elementFromPoint` 回 `IMG`，
    中央卡 `:hover` 为真、右邻为假），所以连点六次都没有换片，看起来像功能坏了。
    改用沿卡片内缩、以 `elementFromPoint` 找「真的属于右邻」的点（取到 0.5/0.1 位置）后，
    一次就换片成功、`--amb` 也跟著换。这正是 AGENTS.md 已记载的 3D 命中陷阱，本轮再次应验。
  - 判 `--amb` 对不对时，我原先假设「`covers[0]` 必定属于 `albums[0]`」，
    于是 taylor-swift／terry-lin／xue-zhiqian 三位被判成不符；
    改成「以 `covers[0].id` 去 `albums` 里查真正的拥有者」后，8/8 相符。
    错的是我的期望值算法，不是站点。
资料状态（重要）：
- 本轮为了测舞台的手机／横屏／平板／减少动效，先跑 `npm run build:local`（折入自有音档与歌词），
  测完已跑 `npm run build` 还原公开态，并以 SHA256 对帐确认与动工前**逐位元组一致**
  （`8596144C…C0D477F`，1238592 bytes）。
- 附带确认一项事实（原本只是猜测）：`?v=` 版本戳**不含 `js/data.js` 的内容**。
  所以「改了资料但没重跑 stamp」时，使用者浏览器可能仍用旧资料。
  公开部署时 `data.js` 走一般 HTTP 快取，这是既有行为，若要严格可考虑让 `data.js` 也带版本戳。
未验证、受阻或平台限制：
- **真实触控全链路（Task 19）仍无法量测**：这个浏览器 context 没有开 `hasTouch`，
  `page.touchscreen.tap` 直接报 `hasTouch must be enabled on the browser context`。
  这是**工具限制**，不是站点限制；我没有改用 `element.click()` 假装通过
  （那会掩盖真实命中问题，正是 AGENTS.md 禁止的）。窄屏的溢出、字号、命中与选单已用真实指标验过。
- **WebGL 降级属性未观察到**：把 `HTMLCanvasElement.prototype.getContext` 对
  `webgl/webgl2` 打成 `null` 后舞台仍正常开启并播放（预设 `classic` 模式用 2D canvas，
  不需要 GL），但 `data-stage-webgl`／`data-stage-degraded` 在 shadow 根上读到 `null`，
  所以「没有 WebGL 时收敛 GL 背景并写出原因」这条**没有被实测触发**。
  要验它得先选一个需要 GL 的模式／背景，或直接查 `stage/src/capabilities.js` 的挂载点。
  → **2026-10-15 第二轮已补测并通过**：以隔离背景层的方式触发 `diorama`／`lumiere`，
  两者于渲染器启动前替换成 `classic` 并写出 `no-webgl-mode-fallback:<mode>`，
  错误边界不再被触发；`pendolo`／`still` 不受影响。
  逐模式数值见 [模式实测证据](evidence/stage-modes.md) 第七节。
- 横屏下视觉化只剩 95px 高（观感问题，功能正常，待人工判断）。
待使用者人工视觉验收：14 模式在四种平台的观感、横屏构图、逐曲配色、
自订指针手感、以及抽屉「官方入口」那段字级提升后的版面平衡。

## 本轮整体交付

- [x] Task 00–20 的状态与实际程式一致，已完成项都有本轮证据（未完成的见上节「未验证」）。
- [x] Folia 模式清单、上游版本、依赖及许可记录可查（`stage/README.md`（模组原始码不入库）与 `stage/vendored/folia/MANIFEST.json`）。
- [x] 完整歌曲段落样本与三条 AI 路径都有证据；**真实 AI 受阻已明列**（缺密钥，未验证），
      替身与封面降级都标清楚了。这条讲的是「受阻与降级有证据」，不是「真实 AI 有证据」。
- [x] 主站与舞台的八位歌手、跨歌手播放及三条歌词入口验证通过（见 Task 00／01／03／04 记录）。
- [x] 桌面、平板、手机及横屏的功能、版面数值与可访问性检查完成：
  9 档视口 + 舞台四平台（1440×901／768×1024／845×391／391×845）皆无溢出、无 <12px、
  控制项皆 ≥36px 高、关闭后 canvas 由 2 降到 0。
  **唯一缺口**：真实触控手势无法在此浏览器 context 量测（`hasTouch` 未开），已登记。
- [x] 公开产物重启验证、私有资料排除及整体专案检查完成
      （`npm run check` 全绿、`npm run pack` 三项检查全过、`--root dist` 起服务后实测可用）。
- [x] 启动 URL、命令、变更范围、剩余事项及人工验收入口已交接（见本档「当前接手点」与最终回复）。

## 第三轮：本地视觉主题系统（2026-10-15，本轮执行 Agent）

任务：把歌词舞台从「以外部 AI 服务为核心依赖」改成「完全本地可用」，
AI 降为可选精修；同时修掉舞台产物的版本快取问题，并为 3 首代表歌曲补上
逐段人工预设与完整验收。**不重写 Folia 舞台、不删既有模式与交互、不改上游复本。**
状态：实作与实测完成；真实 AI 仍受阻（不宣称通过）。

### 一、舞台产物的版本快取（先前登记为未处理项，本轮修掉）

问题：`stage/dist/lyric-stage.js` 与 `stage/dist/assets/lyric-stage.css` 是**固定档名**，
由 `js/lyric-stage.js` 以固定 URL 动态载入，HTML 引用不到它们。
只盖 HTML 的章（`?v=`）对它们无效——重建舞台后浏览器仍会沿用旧模组。

修法：
- `_data/stamp-assets.mjs` 的内容杂凑**纳入 `stage/dist/**`**（整棵树，排序后逐档取内容）。
- 版本号同时写进 `js/lyric-stage.js` 的标记常数
  `/* stamp:stage-version */ var STAGE_VERSION = '…'`，由 `stageUrl()` 接到两个产物 URL
  （`stage/dist/lyric-stage.js?v=<版本>` 与 `…/assets/lyric-stage.css?v=<版本>`）。
- **自引用怎么避免**：`STAGE_VERSION` 的**值不进杂凑**——算杂凑前先把那一行归一化；
  否则会变成「写进去 → 内容变 → 杂凑变 → 再写」永远不收敛。

实测：
- 连跑两次 `npm run stamp`：第二次「0 个档案有变动」，值不变 → **收敛**。
- 对 `stage/dist/lyric-stage.js` 附加一行注解（受控变更）→ 版本由 `e06bc055` 变 `f50ace0d`。
- 重建还原后 → 版本回到 `e06bc055`（杂凑确实取内容，不是取时间）。
- 浏览器实际请求：`stage/dist/lyric-stage.js?v=e06bc055`、
  `js/lyric-stage.js?v=e06bc055`、`moduleUrl()` 亦带同一版本 → 三者一致。

### 二、架构调整：AI 从核心依赖降为可选精修

- **新增 `js/stage-themes.js`**（零依赖经典脚本）：5 个人工预设主题
  （忧伤／温暖／怀旧／明亮／激昂）＋逐曲人工预设＋逐段人工预设（章节制）
  ＋封面取色的**本地规则**（背景、文字配色、环境光）。
- 舞台启动改为**先解析本地主题**（不需要网路、不需要服务、不需要密钥），
  再并行问两件「可选」的事：AI 精修主题、段落。
- **AI 只在真的回了模型结果时才覆盖本地主题**：`isRealAiTheme()` 逐一排除
  封面降级（`source cover`）、测试替身（`model test-double`）、服务没开。
  这一条是「不得在没有真实 AI 响应时显示 AI 分析成功」的唯一判据。
- 段落取得改为**两段式**：先问服务（可能更新），失败就读
  `storage/segments/<id>.json` 静态档；因此把该目录纳入公开打包
  （`_data/pack-public.mjs`）。发布前确认过 sidecar **不含歌词原文与本机路径**
  （`lyrics` 栏位只有 `available`／`lineCount`／`firstLineTime`／`lastLineEnd`／
  `lyricCharCount`／`textTag`／`regionCount` 这些统计；全档只有 2 处连续汉字，
  都是那句 provenance 附注）。

### 三、使用者控制

- `artist.html` 舞台控制列新增「视觉主题」选单（跟随歌曲＋5 预设）；
  手动选择即锁定主题，**背景一并锁住**（背景是主题观感的一部分）。
- 「恢复自动」维持既有语意：清三把锁、还原歌曲自身的本地主题与段落规则。
- `resumeAuto()`／`setIntensity()`／`getState()` 三个介面**没有回退**，
  本轮只在载入器侧新增呼叫点。

### 四、本轮修掉的自建缺陷（都先被实测到）

1. **状态列停在挂载瞬间的值**：段落覆写后不刷新，实测第二天堂第 0 段套的是
   忧伤 `#6f8bb5`，状态列却写歌曲级的激昂 `#e05c4a`。
   改为两段式状态列（讯息＋摘要），摘要由 `syncFromState` 每次现算。
2. **摘要读 null 崩溃**：`themeLine` 读了 `null.mood`，例外沿 React 提交往上冒，
   把 `mountStage` 的 then 链打断——**主题选单因此永远是空的**（实测 `selectOptionCount: 0`）。
   修法：摘要计算整段包 try/catch（它只影响一行字，不能影响舞台），并补 null 保护。
3. **手动锁定主题后背景仍被段落改掉**：跳到 190 秒时背景由 `latent` 变 `monet`。
   改为背景套用也受主题锁约束。
4. **同一行自我矛盾**：讯息说「忧伤」、摘要说「怀旧」——手动切换后没更新摘要来源。
   改为手动切换时同步 `setStatusSource()`，并修正 `presetId` 的回退条件。
5. **「载入舞台…」永久留在状态列**：舞台就绪后没有清掉这则过场讯息。
6. **变数遮蔽**：`var fallback = local.theme` 与模组层的 `fallback()` 同名，
   会让「舞台载入失败」那条路径静默拿到物件而不是函式；改名为 `localTheme`。

### 五、三首代表歌曲的实测（主题服务完全关闭、无密钥）

逐项数值见 [段落验证方案与结果](evidence/segment-verification-plan.md)。摘要：

- `jay2000-1` 可爱女人（0.110–0.551，无 chaotic）：70s→`#d98f56` normal、
  100s→`#b9925e` normal、185s→`#d98f56` normal、232s→`#b9925e` calm。
- `jj2004-1` 第二天堂（0.000–0.795，3 段 chaotic）：10s→`#6f8bb5` calm common、
  190s→`#e05c4a` chaotic monet、225s→`#e05c4a` chaotic nomand。
- `ts2014-4` Out of the Woods（0.036–0.713，无 chaotic）：开启→`#5fc8d0` calm latent、
  70s→`#d98f56` normal、130s→`#5fc8d0` normal、232s→`#6f8bb5` calm common。
- 段落索引、能量、主色、强度、背景**逐项与 sidecar 能量和章节定义相符**，0 pageerror。
- 拖动进度条后立即取得该段落状态，**不需重播**。
- 手动锁定主题后跳段：主色与背景都维持手动值（`locks="t"`）。
- 恢复自动：`auto="true"`、`locks` 空、回到本地主题与段落规则。
- 切歌：舞台跟随新歌；新歌无 sidecar → 走封面派生的安全预设。
- 关闭再打开：`canvas` 由 2／1 降到 0、`audio` 恒为 1。
- 四平台：1440×901／768×1024／391×845／845×391 全部 `overflowX 0`、无 <12px、控件 ≥36px。
- 无 WebGL：歌词仍可见（199700 字）、无错误边界、**0 个 Paper Shaders 错误**；
  章节指定的 `nomand` 自动收敛为 `common`；手选 `lumiere` 替换为 `classic`
  并写出 `no-webgl-mode-fallback:lumiere`。
- 服务关闭时 6 个 8788 请求失败，但**舞台照常运作**（段落改由静态档取得）。

### 六、仍受阻／未完成

- **真实 AI 主题**：无可用密钥，`/health` 回 `available: false`。不宣称通过。
- **其余 6 首 sidecar 歌曲**没有逐段人工预设，走安全预设（只有能量驱动强度）。
- **1095 首无 sidecar 的曲目**：没有段落资料，只套歌曲／封面主题。
- **手机 dock 由 302px 增至 346px**（新增控件多占一列），宿主由 441px 降到 397px；
  无溢出、功能正常，属真实版面代价，待人工视觉验收。
- 人工预设的**观感配对**是审美判断，待维护者确认；逐曲情绪标签无来源，不编造。

## 第四轮：文档与交付收尾（2026-10-15，本轮执行 Agent）

任务：不再改程式，只做交付收尾——清除已过期的版本戳结论、把 Task 04 的状态讲准、
记清楚其余曲目的实际行为与待人工验收项，然后重跑文档与自动化检查、出最终包。
状态：完成。**本轮没有修改任何业务逻辑、没有新增依赖**，`tools/**`、`storage/**`
与站点执行期档案都未动。被写入过的只有版本戳复验碰到的三个档案
（`stage/dist/lyric-stage.js` 追加探针、`js/lyric-stage.js` 的版本常数、两个 HTML 的 `?v=`），
复验后逐位元组还原，工作树与复验前一致。
另外依复核建议补了一行 `.gitignore`（忽略 `__pycache__/`，见第五节），
这是本轮唯一的非文档改动。

### 一、清掉的过期结论（本轮的主要目的）

| 落点 | 原本写的 | 改成 |
| --- | --- | --- |
| `DELIVERY.md` 10.6 | 「`stage/dist/**` 不在 `?v=` 版本戳范围内，重建后浏览器可能沿用旧模组」 | 「已修，第四轮已复验」＋机制与数值（该档 12.1） |
| 本档「第二轮」最后一条坑 | 同一句话，且登记为未处理项 | 「第三轮已修、第四轮已复验」＋复验数值 |

同时把两件容易被混为一谈的事分开写：`stage/dist/**`（舞台产物）已在版本戳范围内；
**`js/data.js` 的资料内容仍不在**——那是既有行为，仍留在「待办」。

### 二、版本戳机制的复验（命令与实际观察到的输出）

| 步骤 | 命令 | 结果 |
| --- | --- | --- |
| 收敛 | `npm run stamp` 连跑两次 | 两次都「0 个档案有变动」，版本 `bb4d1762` |
| 内容变更 | 追加 `/* stamp convergence probe 2026-10-15 */`（**无换行**）到 `stage/dist/lyric-stage.js` 后 `npm run stamp` | 版本变 `75484f83`；`index.html`／`artist.html`／`js/lyric-stage.js` **三处同步**（追加后该档 SHA256 `21AA0BCD…35E41`） |
| 还原 | 还原该档原始位元组后 `npm run stamp` | 版本回到 `bb4d1762` |
| 位元组对帐 | 四个档的 SHA256 复验前后比对 | 逐一相同（`stage/dist/lyric-stage.js` 为 `DB3DB351…FCC57`） |

复验方式是「先备份到暂存、验完还原」，不是改完留著：复验后工作树与复验前一致。
追加的那行**逐字记在上表**，第二次复验用同一串位元组得到同一个 `75484f83`——
只写「加一行注解」而不写加了什么，别人是重现不出这个值的。

### 三、Task 04 状态的同步

- 任务总表第 04 列与 Task 04 记录的「状态」行都改成三段式界定：
  **本地歌词舞台已实作并实测**、**三首代表歌曲的段落预设已验证**、
  **真实 AI 仍未验证**（缺密钥）。
- Task 04 记录末新增「Task 04 现状」小节：三件事分开讲，并记下其余 6 首 sidecar 歌曲
  （主要依靠能量驱动）、1095 首无 sidecar 曲目（使用本地主题）与手机底部控制区的待验收项。
- Task 04 记录里已被后续轮次补测的「未验证」条目逐条加注（平台版面、reduced-motion、
  WebGL 降级），不留下与后面章节互相矛盾的说法。

### 四、本轮重跑的检查

| 命令 | 结果 |
| --- | --- |
| `node --test "tools/test/*.test.mjs"` | **85 项全过**、0 失败、0 略过（复验两次 0.55 s／0.82 s） |
| `npm run check:docs` | 48 档 / 211 连结 / 0 错误 / 0 警告 |
| `npm run check:eol` | 4514 档 / 0 不一致 / 0 写入 / 1641 略过 |
| `npm run format:check` | 全通过 |
| `npm run lint` | 0 问题 |
| `npm run check:ps1` | 6 档全纯 ASCII |
| `npm run stamp` | 收敛于 `bb4d1762`，0 个档案有变动 |

**「85 项全过」只说明已覆盖的测试场景符合预期，不等于站点已完全验收。**
没有被自动化证明、必须另外验的三类：**手机端视觉观感**（只量过溢出／字号／命中／尺寸，
观感待人工验收）、**真实 AI 接入**（端到端从未被观察到）、
**更多歌曲的段落效果**（只有 3 首有逐段人工预设、9 首有 sidecar，其余 1095 首只套本地主题）。
把这句写进交付说明（`DELIVERY.md` 12.5）是为了不让测试绿灯被读成验收完成。

### 五、收尾后补的一行 `.gitignore`（唯一的非文档改动）

复核提出：`npm run check:docs` / `check:eol` 跑完会在 `scripts/__pycache__/` 留下
Python 位元组码快取，`git status` 每次都多一条未追踪项。处理方式：

- `.gitignore`「临时产物」段新增 `__pycache__/`；
- 已产生的 `scripts/__pycache__/check-markdown-links.cpython-314.pyc` 从工作树删除
  （可重建，下次跑检查会再生成但已被忽略）；
- 站点执行期档案、测试、`stage/`、`tools/`、`storage/` 未动，`npm run check` 全套重跑仍全绿。

### 六、最终包

`专辑展示-最终版-20261015.zip`（与专案目录同层）：**4464 个档案**，
收录专案工作树扣掉 `node_modules/`（含 `stage/node_modules/`）、`.git/`、
根目录 `dist/`（可重建的公开产物）、`.playwright-mcp/`、`__pycache__/`
（跑检查脚本时 Python 留下的位元组码快取，已加进 `.gitignore` 并从工作树删除）与 `assets/audio/`；
`stage/dist/` 与 `stage/vendored/` 都在包内。包解开后对 4464 个档案逐一算 SHA256
与工作树比对，**4464/4464 逐位元组相同、0 缺失**；空的 `storage/theme-cache/` 目录也在。

## 交付摘要

- 启动：`npm run serve` → `http://127.0.0.1:8099`（入口页 index.html；歌手页 `artist.html?a=<歌手id>`）。
- 本机听歌：`npm run listen`（登记自有音档后按本机态建置）。
- 完整舞台要另开本机服务：`node tools/theme-service.mjs` → `127.0.0.1:8788`（可选；没有它舞台仍可用，只是没有 AI 主题与段落）。
- 公开交付：`npm run pack` → `dist/`（实测 2463 档 / 67.3 MB，含音档与歌词排除检查）。
- 检查：`npm run check`（lint + format:check + check:docs + check:eol + check:ps1）。

## 第二轮：关键问题修复（2026-10-15，本轮执行 Agent）

任务：交付后复核提出的五个关键问题——恢复自动的语意、AI 状态的诚实度、
段落驱动的实证、无 WebGL 的模式降级、以及完整回归与文档一致。
状态：实作与实测完成；未完成的只有「真实 AI 端到端」与「真实触控」两条（已登记）。
日期及执行者：2026-10-15，本轮执行 Agent。

### 修了什么（每个都对应一个实测到的缺陷）

1. **「恢复自动」按钮其实是加锁**（`js/lyric-stage.js`）
   原码：`handle.setMode(sfMode.value, { lock: true })`——`lock: true` 是**再锁一次**，
   与「恢复自动」相反；`aria-pressed` 还被无条件写成 `'true'`。
   现在：新增舞台侧真正的解锁入口 `resumeAuto()`，清三把锁（模式／主题／强度）、
   还原自动主题与推荐模式、**依当前播放时间**重算段落并以序号强制重套一次
   （所以不必从头播放）。`aria-pressed` 改由舞台回报的状态驱动（`payload.onState`），
   手动选模式／调强度会变 `false`，恢复自动会变 `true`。
2. **手动调强度会把主题永久锁死**（`js/lyric-stage.js`、`stage/src/StageRoot.jsx`）
   原码用 `applyTheme({...灰阶...}, { source: 'manual' })` 改强度，副作用是把主题一起锁住，
   之后按「恢复自动」也回不到 AI／封面主题。
   现在：新增 `setIntensity()`，**只锁强度不锁主题颜色**；三把锁彼此独立。
   实测：手动调强度后主色仍是 `#c46ec2`（没有被灰阶覆盖）。
3. **整曲主题强度永久盖住段落强度**（`stage/src/StageRoot.jsx`）
   实测：段落能量 `0.020`／`0.000`（应 `calm`）却始终显示 `normal`——段落索引与能量都对，
   只有强度不动。根因是优先序写成 `intensityOverride ?? segmentIntensity`，
   而装载器一进来就用服务回传的整曲强度写满 `intensityOverride`。
   现在：手动锁定 → 手动值；未锁定且有段落 → **段落优先**；
   未锁定且无段落 → 回落整曲主题强度。
4. **`lumiere` 在无 WebGL 时静默失败**（`stage/src/capabilities.js`、`stage/src/StageRoot.jsx`）
   实测：无 GL 时 `diorama` 触发错误边界（有说明），而 `lumiere` **连套用都没完成**、
   画面停在旧模式且没有任何提示——静默失败比抛错更糟。
   现在：新增模式层能力表 `WEBGL_MODES = {diorama, lumiere}` 与 `WEBGL_FREE_MODE = 'classic'`，
   在**渲染器启动前**替换，并把 `no-webgl-mode-fallback:<mode>` 写进 `data-stage-degraded`，
   由站点翻成「这台装置没有 WebGL，「微缩」已改用经典」。
   实测：`diorama` 的错误边界**不再被触发**；`lumiere` 变成明列替换。`pendolo`（自带
   Canvas2D 回退）与 `still`（纯 DOM）维持不变——不因为预设模式是 2D 就宣称全部通过。
5. **AI 状态与测试替身分不开**（`js/lyric-stage.js`）
   原码只看 `theme.provenance.source === 'ai'` 就写「主题：AI」，
   而**测试替身的输出正是 `source: 'ai'` ＋ `model: 'test-double'`**，还会进快取
   （快取命中时 `source` 又被改写成 `'cache'`）。
   现在：一律以服务的 `meta.testDouble` 与 `theme.model` 判定，并分辨 `'cache'`；
   三条路径分别写成「主题：真实 AI」／「主题：测试替身（非真实 AI）」／
   「主题：封面派生（未接上真实 AI，无可用金钥）」，快取命中另加「· 快取命中」。
6. **空物件 `{}` 被当成段落主题**，状态列因此误报「主题：段落覆写」。
   现在改判 `Object.keys(theme).length`。

### 三条路径的实测结果（分开列，不合并）

- **封面派生（本机无密钥，`provider.kind = none`）**
  `POST /theme` 回 `reason: provider-unavailable`；状态列：
  「主题：封面派生（未接上真实 AI，无可用金钥） · 段落 15 段（音讯测量，驱动 动效强度） · 信心 20%」。
  **不会**被写成已完成 AI 分析。
- **测试替身（`THEME_PROVIDER=stub`，`isTestDouble: true`）**
  先清空快取再跑。状态列：「主题：测试替身（非真实 AI）」，
  且主题**真的落到舞台**：`data-stage-mode=still`、`data-stage-background=latent`、
  `data-stage-intensity=calm`、`data-stage-theme-accent=#7d7dd4`，三个选单同步显示；
  0 pageerror。跑完已再次清空快取（`POST /theme-cache/clear {"all":true}`，`storage/theme-cache` 现为 0 笔）。
- **真实 AI**：**仍未接通**。`OPENAI_API_KEY`／`GEMINI_API_KEY` 皆为空，
  服务 `/health` 回 `available: false`、`configReason: OPENAI_API_KEY 是空的`。
  这一条不宣称通过。

### 段落驱动的实测（`storage/segments/jj2004-1.json`，18 段，266 秒）

- 拖到 10 秒 → 段 0、能量 `0.020` → 强度 `calm`；
  拖到 190 秒 → 段 12、能量 `0.678` → `normal`；
  拖到 262 秒 → 段 17、能量 `0.000` → `calm`。
  三者都与 `intensityFromEnergy()` 的门槛（`<0.34` calm、`>0.72` chaotic）一致。
- **拖进度条后立即取得正确段落状态**（不需重播）；段落索引与能量随播放时间前进
  （`jay2000-1` 播放中段 0 → 段 1）。
- 手动锁定强度后，拖到 calm 段仍维持 `chaotic`（`data-stage-locks="i"`）；
  按恢复自动后回到段落的 `calm`（`auto=true`、`aria-pressed=true`）。
- **诚实界定**：sidecar 的 `mode`／`background` 仍是 `null`、`theme` 仍是 `{}`，
  `provenance.modelJudgment: false`（附注「不含模型的情绪判断」）。
  **所以段落目前只驱动动效强度**，模式／背景／情绪／配色没有段落配置。
  状态列照实写成「驱动 动效强度」，没有宣称其余三项有内容。

### 回归实测（本机态，MCP chromium，页内自证）

- 舞台：canvas 2、无错误边界；`#plLyrics` 关闭后 **canvas 由 2 变 0**、`audio` 仍 1、
  播放不中断、`aria-pressed` 变 `false`；拖到 150 秒时歌词行号 `24`、`segment 9`、
  文字节点 3（歌词确实可见并随时间推进）。
- 歌曲档案：真实点击开启（「星晴」、`第 3 / 10 首 · Jay`），`Esc` 关闭成功。
- 状态列 Mini Song Bar：可见、标题正确。
- **跨歌手切换**：真实点击选单项（`artist.html?a=terry-lin`）→ 就地换资料不整页重载，
  曲目数 175 → **126**、`data-artist` 换为 `terry-lin`、年表 10 列、
  `currentTime` 由 2.1 持续到 7.6 秒（`paused` 恒为 false）、0 pageerror。
- 四平台（1440×901／768×1024／391×845／845×391）：`overflowX` 皆 0、可见文字 <12px 皆 0。

### 本轮新增的坑（已记进上一轮的活跃坑清单）

- **能力判断有两个层次，不能只做一层**：背景层与模式层的失败方式不同
  （背景同步抛错、`lumiere` 静默不套用）。只靠错误边界会漏掉静默失败，
  只做背景层判断会让 `diorama` 白触发一次边界。
- **优先序写反＝功能等于没接上**：`intensityOverride ?? segmentIntensity` 让
  「自动带进来的值」盖住「应该更细的来源」。这一条只有把段落拖到极端值才看得出来。
- **`stage/dist` 不在 `?v=` 版本戳的范围内**（第二轮的观察，**已于第三轮修掉、第四轮复验**）：
  它由 `js/lyric-stage.js` 以固定 URL 动态载入，HTML 引用不到，所以当时重建舞台后
  浏览器可能沿用旧模组，量测时需加唯一 query 强制重取。
  现在的机制：内容杂凑纳入 `stage/dist/**` 整棵树，版本号写进 `js/lyric-stage.js` 的
  `STAGE_VERSION`，由 `stageUrl()` 接到两个产物 URL。第四轮复验数值见「第四轮」一节。
  **仍不在版本戳范围内的是 `js/data.js` 的资料内容**（那是另一条，见「待办」），
  两者不要混为一谈。

