# 声之年轮 — 维护索引

多歌手唱片陈列站：以年轮与数据陈列歌手的完整录音室目录。
现收录周杰伦、陶喆、Taylor Swift、林志炫、薛之谦、林俊杰、方大同、邓紫棋。零执行期依赖，无建置步骤，
`index.html` 选歌手、`artist.html` 陈列。

## 全局规则

- 站点主体不得引入执行期依赖；新增依赖只允许进 `devDependencies`。
  使用者于 2026-10-15 确认的 Task 04 完整 Folia 歌词舞台是定向例外：
  可在独立、按需载入的舞台模组内使用必要执行期依赖与独立建置，
  不扩展到首页及歌手页主体；范围与验收见 [完整升级待办](docs/upgrade-roadmap.md)。
- `js/data.js` 是生成物，禁止手改；改资料一律改 `_data/artists/<id>/` 后重跑
- 新增歌手 = 新增 `_data/artists/<id>/` 资料夹 + `npm run build`，不改 `build.mjs`
- 不得自创名称：歌手名用通行译名（拉丁歌手直接用其英文名），
  主视觉题名 `heroTitle` 用歌手本名；不得为歌手编造名号、别称或诗化题名
- 文案以繁体撰写，执行时由 `localize()` 转简体；预设显示简体
- 主题分三层：站点层（深墨底、颗粒、品牌）全站共享；
  歌手层（强调色、印章、题名、母题）由 `meta.mjs` 的 `theme` 声明；
  专辑层（抽内强调色）由封面派生，构建期算好对比。
  同一歌手页内只有一个强调色；入口页中性底，以各歌手的强调色作点缀
- Task 04 的全屏歌词舞台可使用逐曲主题与原模式所需字体、光影；
  此例外仅在舞台内生效，退出后恢复目前浏览内容的站点主题，详见
  [Task 04 规格](docs/task-04-folia-stage.md)
- 母题装饰写进 `css/motifs.css`，钩子是根元素 `data-motif`；只做氛围，不改版式、
  不动正文对比度，装饰色一律取 `var(--accent)`
- 圆角两个档位：控制项 `--r-pill`、面与图 `--r`。**明列例外**是入口的 `.ld-cta`
  与歌手页 `.hero-cta` 内的按钮：它们是**文字型按钮**（透明底、无圆角、hover 时底部
  长出 1px 强调色细线，`.ld-cta` 的箭头是文字符号 `→` 而非 svg），
  其余图示型控制项（顶栏、展柜箭头、播放列、抽屉）仍一律 `--r-pill`
- 字体四族各司一职：Noto Serif SC（中文标题）、Cormorant Garamond（拉丁铭牌，自托管）、
  Bodoni Moda（数字与年份）、Noto Sans SC（正文与控制项）
- 可见文案禁用 emoji 与破折号

## 常用指令

```powershell
npm run serve          # http://127.0.0.1:8099
npm run build          # 遍历 _data/artists/* 重生成 js/data.js（略过自有音档，产物可公开）
npm run build:local    # 同上，但折入 assets/audio 里的自有音档，供本机整首播放
npm run listen         # 登记自有音档后直接按本机态构建；听歌用这条
npm run pack           # 打包可公开发的 dist/（不含本机音档与歌词）
npm run stamp          # 给 HTML 的 js/css 引用刷版本号，防混版卡死
npm run lint           # ESLint
npm run format         # Prettier 写入
npm run check          # lint + format:check + check:docs + check:eol + check:ps1
npm run hooks:install  # 启用 .githooks（新复制仓库后跑一次）
```

检查选择：

| 改动类型 | 跑什么 |
|---|---|
| `css/` `js/` | `npm run lint` + 站点 E2E |
| `_data/` | `npm run build` 后比对 `js/data.js` 与站点 E2E |
| `*.md` | `npm run check:docs` + `npm run check:eol` |
| 根设定档 | `npm run check` 全套 |

## 提交规范

判据：每个提交单独取出，都要能编译、能测、能回滚；拆不动就合并，假拆分比真合并危险。

- 一个改动一个提交，不在同一提交里混入无关改动
- 提交信息格式 `<type>(<scope>): <subject>`，scope 取模组名（`ui` / `rings` / `docs`）
- 提交信息写清「做了什么、为什么、怎么验」，不写流水账
- 动手前先预判：每个提交单独 checkout，`npm run lint` 与站点 E2E 都要能过
- 禁止拆出前向依赖的提交：被调用的函数必须与调用方同提交，或先引入旧行为的函数、后一个提交再改行为
- 同一 hunk 拆给多个提交时，共享的上下文行不能只归一家，否则后续提交的 `git apply` 会失配
- 文档同步归入同一提交；一次同步跨多个改动时，`docs:` 提交紧随其后

## 验证快照

CI 在 push 后自动执行；本节数字与 CI 结果互相校对，发现漂移先报告再改。

- 歌手 8 位：david-tao（9 专辑/131 曲）、gem（6/70）、jay-chou（16/175）、jj-lin（14/169）、khalil-fong（10/128）、taylor-swift（12/174）、terry-lin（10/126）、xue-zhiqian（13/131），共 1104 曲全部可试听
- 自有音档：1104 曲中 1098 首可整首播放（99.5%）、901 首有歌词；其余只有官方 30 秒试听
  （陶喆缺 5 首：不一样、今天晚间新闻、桂冠英雄、沙滩 (Acappella Version)、沙滩 (Guitar Version)；
  Taylor Swift 的 8 秒口白 outro 来源目录也没有这个档）。
  同名不同录音的槽位已逐首核对时长，
  含林志炫〈Miss Mama〉（4:31 与 3:46 两版）与〈有些女人不能碰〉（4:47 与 5:02 两版）；
  音档与歌词都是 gitignored 的 sidecar
- 曲目序号 `n` 在每张专辑内连续唯一：双 CD 精选曾按碟重编而撞键（两首歌共用一个音档），
  现由 `build.mjs` 统一重编，碟号另存 `disc`
- 主题三层实测：八位歌手各有强调色与母题（halftone / prism / ink / ripple / groove / midnight / aria / neon），
  对比度 4.67:1（jay-chou）至 9.82:1（david-tao）；同歌手每张专辑抽屉色从封面派生，多数互不重复
  （已知例外：taylor-swift 的 ts2017 与 ts2020a 同为 `#616161`，xue-zhiqian 的 xue2017 / xue2018 / xue2022 同为 `#616161`）
- 入口页是一台唱片架：八位歌手可逐一选中，姓名、统计、强调色与 `href` 同步；
  无参数或无效 `?a=` 回入口，已删歌手的残留选择回退首位。
  切换只靠点两侧封面、点舞台空白处（左退右进）与拖曳，不设左右箭头与序号计数；
  点中央那张已选中的封面等同「进入专辑」，直接进该歌手页
- 歌手页主视觉是可左右翻的专辑轮播：中央为当前专辑、两侧各两张（其余 `hidden` 且不下载），
  点两侧翻到中央、点中央开启该专辑抽屉、方向键与 Home／End 可操作；
  实测点右邻封面后中央由《散了吧》变成《蒙娜丽莎的眼泪》，再点中央开出 12 首的抽屉。
  滑鼠停在任一张（或键盘聚焦）时该张放大跳出来，其余照**视觉方向**往外让开
  （实测最右那张被指到时，其余四张位置全部左移 40–55px；移出即精确回位。
  注意「其余四张大小不变」要判在缩放 `--fs` 上：让开是横向位移，
  而卡片带著 `perspective` 投影，**投影宽度会漂 3–4px**，按 ±1px 严判会误报）
- 主视觉的纵深是**每张卡自己的 `perspective(1400px)`**，不是祖先 `perspective` ＋ 子层
  `preserve-3d`：实测真实命中率 100%（独立复现 68/68 点、12×8 网格、jay-chou、CSS 1440；
  另一轮为 1622/1622，林志炫，五张投影宽 376 / 291 / 230 / 243 / 299、与左栏文字间隙 58–70px）；
  换片停稳 ~1042ms。真实点右邻后 `click.target` 为 `IMG`，中央由《Jay》变《范特西，开启专辑》、**未误开抽屉**
- 歌手页「展柜」是原生横向卷动：页面纵向卷动不被劫持，卡片要横看再自己拖／按箭头。
  实测 1440 宽下 `scrollWidth` 3778 / `clientWidth` 1906，拖曳 0→368（一张卡），
  右箭头 0→368→736，左箭头回 368，`End` 1872、`Home` 0，拖曳不误开抽屉
- 切换歌手是**就地换资料**，不整页重载，所以正在播的歌不会中断：
  实测连切八次（走完八位再回首位）`paused` 恒为 false、`currentTime` 由 1.3 持续到 8.8 秒，
  且每次切片后曲目数／年轮／卷宗／年表／年代／封面墙／精选皆为该歌手正确值、零累积
- 歌手页 `main` 下 10 个 `<section>`（三视图合并后实测八位歌手一致）；展示面由 `renderAll()` 一次列全，
  就地换歌手与首次载入共用同一条路径，无合作者标注的歌手（薛之谦）该区自动收起
  （档案层与年表轴都放在既有的 `.hero-copy` 内，未新增 `<section>`）
- 播放列图示（连续播放整张／全屏歌词／关闭播放列等）滑鼠移上或键盘聚焦时显示说明，
  文字直接取 `aria-label`（实测 12px、`::after` 的 opacity 由 0 变 1），翻译与状态变化自动跟上
- `eslint .` 0 问题；`prettier --check .` 全通过（2026-10-15 复验：
  `stage/**` 12 个档补排版后才全绿；`stage/dev/evidence.json` 是机器产物，已列入 `.prettierignore`）
- `check-line-endings.py` 4529 档 0 不一致（这个数含 gitignored 的本机媒体与字体，
  会随本机 sidecar 增减；口径是「本机工作树扣掉未追踪的暂存档」）；
  `check-markdown-links.py` 48 档 216 连结 0 错误
  （已 `--exclude "*/stage/vendored"`：那是 Folia 上游逐字复本，不属本站文档网络，
  它内部的相对连结指向没被复制过来的上游文件）；
  `check-ps1-ascii.mjs` 6 档全 ASCII
- Task 04 舞台：`stage/dist/lyric-stage.js` 311480 bytes ＋ `stage/dist/assets/lyric-stage.css` 199560 bytes；
  上游基准 Folia 0.7.18、commit `9a01e788…`、1798 档 / 18872422 bytes（`stage/vendored/`，gitignored 可重建）。
  站点侧实测（本机态，MCP chromium，`innerWidth` 自证）：三条歌词入口都以真实指标开得起来；
  14 模式逐一以真实 `<select>` 切换后 `data-stage-mode` 等于所选值、播放不中断、`audio` 恒为 1；
  shadow root 内尺寸 2560×1306、画布 1344×685、`data-stage-webgl="true"`；
  换歌与 120ms 连点两次 `plNext` 都跟得上；`data-stage-paused` 随暂停／恢复切换；
  连开关 20 次后 `style`／`.stage-full-root`／`.stage-root`／`canvas`／`audio` 都不累积；
  无本机歌词（陶喆全 131 首）就地说明、不开空舞台
- Task 04 舞台第二轮（2026-10-15，恢复自动与能力判断）：
  舞台回报状态走 `payload.onState`，`data-stage-*` 新增
  `auto`／`locks`／`intensity`／`theme-source`／`theme-accent`／`segment`／`segment-energy`／
  `mode-requested`。实测：手动选模式 → `auto=false`、`locks=m`、`aria-pressed=false`；
  手动调强度 → `locks=mi` 且主色**未**被灰阶覆盖；按恢复自动 → `auto=true`、`locks` 空、
  模式与强度回到歌曲自身的选择、`aria-pressed=true`、可重复；
  段落强度依能量正确切换（`0.020`→calm、`0.678`→normal、`0.000`→calm），
  手动锁强度后段落不再覆盖。无 WebGL 时 `diorama`／`lumiere` 于渲染器启动前换成 `classic`
  并写出 `no-webgl-mode-fallback:<mode>`（错误边界不再被触发），
  `pendolo`／`still` 维持不变；`latent` 背景收敛为 `common`
- Task 04 舞台第三轮（2026-10-15，本地视觉主题系统）：AI 从核心依赖降为**可选精修**，
  舞台启动只依赖本地解析（`js/stage-themes.js`：5 个人工预设＋封面派生的本地规则），
  段落改为「先服务、后静态 `storage/segments/`」两段式取得，服务全关也能运作。
  `isRealAiTheme()` 是「不得把非真实 AI 写成 AI 分析成功」的唯一判据。
  新增 `data-stage-theme-source` 的取值 `preset`／`cover`／`segment`／`manual`／`ai`／`cache`，
  状态列为**两段式**（讯息＋摘要），摘要随 `syncFromState` 每次现算。
  三首代表歌曲实测（服务完全关闭、无密钥）：段落主色／强度／背景逐项与 sidecar 能量相符、
  手动锁定后主题与背景都不被段落覆写、恢复自动回到本地规则、切歌跟随、关闭后 canvas 归 0、
  四平台 `overflowX 0` 且无 <12px、无 WebGL 时歌词仍可见且 0 个 Paper Shaders 错误。
  逐项数值见 [段落验证方案](docs/evidence/segment-verification-plan.md)
- Task 04 两层分析：`POST /theme` 在无密钥时回 `reason: provider-unavailable` 的封面降级主题；
  `GET /segments/jay2000-1` 回 200 且带 loopback CORS；`node tools/analyze-audio.mjs --only jay2000-1`
  产出 15 段（239.027 秒、歌词可用）。**真实 AI 仍未接通**（见待办）
- Task 13 可选自订指针：预设关闭、偏好存 `localStorage` 的 `jc-cursor`；
  实测开关切换与记忆生效、装饰只在展品互动区出现、`pointerleave` 收起、
  两层装饰 `pointer-events: none`、`body`／`html` 的 `cursor` 仍为 `auto`
- `npm run pack`：2463 档 / 67.3 MB；引用检查 313 个本地引用 0 缺失；
  舞台模组「完整且干净」；外泄检查「干净」。以 `--root dist` 起服务后实测：
  入口 8 位歌手 → 真实点击进入歌手页（10 个 section、131 列、9 条年表）→
  官方试听可播（`duration 10`）→ 状态列歌词入口就地说明「这首没有本机歌词」；
  公开资料 `withLocal 0` / `withLyrics 0`
- `file://` 与 `http://` 两条路径：入口 → 歌手 → 播放 全链路可用
  （2026-10-14 以 `file://` 逐位实测八位歌手：封面载入、曲目数与年轮数正确、`paused` 皆为 false。
  **歌词在 `file://` 下读不出来**：2026-10-15 实测 `XMLHttpRequest` 读 sidecar `.lrc` 被 CORS 挡掉
  （`fetch` 同样不行），而 `js/lyrics.js` 的取档只有这一条路，所以那个协定下拿不到歌词文本；
  公开产物不含歌词）
- 全站小字下限 12px（实测 <12px 为 0）；歌手页首屏露出下一段 23–36px。
  这一条的口径是 `vh − nextTop`（hero 与 figures 之间 **gap = 0**，
  所以写成 `nextTop − heroBottom` 会恒为 0）；`verify` 独立复现 1440×900 → 36px、
  1366×768 → 31px，390×844 的 hero 高于视口，此档不适用
- 全屏歌词舞台：175 首周杰伦曲目全数登记到 sidecar `.lrc`（16 张专辑零缺失）；
  解析器滤掉标题头行与制作人员行、保留副歌重复歌名；播放中扫光随时间推进；
  `build:local` 才写入歌词栏位（公开产物逐位元组不含该栏位）
- 官方深链：专辑抽屉列出该歌手的官方入口（平台清单由 `meta.mjs` 的 `listen` 宣告）；
  Apple 用目录自带的 `collectionId` 直达专辑（90/90 张都有），其余平台为搜寻连结
- 入口页是单一舞台：中央封面组 + 两侧相邻与远端，中央封面 `--ld-cover` 为
  `clamp(196px, min(62vw, 40vh), 400px)`；实测 1440×900 → 360px、1366×768 → 307px、
  390×844 → 226px（旧记录的「桌面 253–297px、窄屏 65%」已过时）。
  首屏四要素（品牌、中央封面、当前资讯、主操作）
  在 1366×768 与 390×844 都在折线以上。
  实测三档折线（品牌底缘／舞台底缘／CTA 底缘，全部在折线以上、`overflowX = 0`）：
  1440×900 → 84 / 510 / 810；1366×768 → 80 / 442 / 735；390×844 → 78 / 349 / 636。
  独立复现（`verify`，独立进程 + 真实指标）另量 hero 底缘到视口底：1440×900 → 36px、
  1366×768 → 31px；390×844 的 hero 高 959 > 视口 844，「露出下一段」此档不适用，
  只承诺四要素在折线以上（PASS）
- 入口页年份轴线宽：桌面 300px、390px 下 132px；歌手编目条（8 个 `.ld-tab`）高度
  桌面 61px、390px 152px（两列）
- 入口页真实点命中（`verify`，独立进程 + `page.mouse.click`）：自首位点右一
  david-tao → gem（+1）；自首位点右二 david-tao → jay-chou（**+2**，`click.target` 为 `IMG`）。
  修好前点右二只前进一位、`target` 是 `UL.ld-groups`
- 入口页 `--amb` 八位（各自等于该歌手 `covers[0]` 所属专辑的 `sourceAvg`）：
  16, 64, 138／121, 76, 105／114, 97, 91／161, 126, 150／171, 165, 159／203, 191, 175／
  87, 21, 30／142, 162, 188
- 8 位歌手档案层实测（`#haEn` / `#haMeta`）：陶喆 David Tao／1997 至 2025 · 9 ALBUMS · 131 WORKS；
  邓紫棋 G.E.M.／2009 至 2022 · 6 ALBUMS · 70 WORKS；周杰伦 Jay Chou／2000 至 2026 · 16 ALBUMS · 175 WORKS；
  林俊杰 JJ Lin／2003 至 2023 · 14 ALBUMS · 169 WORKS；方大同 Khalil Fong／2005 至 2024 · 10 ALBUMS · 128 WORKS；
  Taylor Swift／2006 至 2025 · 12 ALBUMS · 174 WORKS；林志炫 Terry Lin／1997 至 2020 · 10 ALBUMS · 126 WORKS；
  薛之谦 Joker Xue／2006 至 2024 · 13 ALBUMS · 131 WORKS
- 减少动效（`prefers-reduced-motion: reduce`）：入口页 52ms 内即无 `ld-booting`、
  资讯区与切换列 `opacity` 为 1、`.ld-group` 的 transform 为 `matrix(1, 0, 0, 1, 0, 0)`；
  歌手页 `.fan-sheen` 与 `.album-plate` 为 `display: none` / `transform: none`，
  档案层与年表轴仍 `opacity` 1
- 开场动画只在首次载入跑；就地在歌手间切换不重播开场，也不重新载入页面
- 歌曲档案三条入口（总表歌名钮、抽屉曲目列歌名钮、代表曲）都能开档；
  1440×900 首屏内看得到底部入口：**32 样本**（8 位歌手 × 首曲／其他署名最多／代表曲／
  歌名最长各一）实测 `.sa-acts` 底缘 845–998，其中 845–876 是绝大多数，
  超过 900 的 5 首全是**既有**因素（2–3 行的长歌名把 `.sa-head` 撑高，
  与署名／逐曲文案无关：把新增的两块隐藏后再量，`.sa-acts` 的 `top` 差为 0，
  `.sa-craft` 高度逐首相同）。390×844 与 1366×768 两个入口都在折线下、
  要靠档案自己卷（卷动容器 `scrollHeight` 1024–1291 > `clientHeight` 700–832）；
  两种宽度都无横向溢出、无 <12px 字
- 歌曲档案的资料模型（每首歌自带 `song`）：署名只放四个规范角色在署名栏，
  其他署名（混音／母带／吉他…）走入口之后的补充区——它们的值常带录音室与城市，
  留在署名栏会把 `.sa-acts` 由 845 顶到 1049。
  **覆盖率别当成普遍行为**：实测 1322 笔 `song` 记录里只有 162 笔带其他署名
  （源头 `credits.json` 816 条里 146 条、共 386 列），所以多数档案的补充区
  只有逐曲文案与时代背景、没有「其他署名」那一行——看不到它不等于坏了。
  旧产物相容实测：把 data.js 回应尾端
  接一段 `delete track.song` 再载入，档案照样开得起来、署名区显示「未收录」、
  0 pageerror；繁简切换时署名一起转（薛之谦→薛之谦、宋涛→宋涛）
- 歌曲档案淡入实测（独立 1:1 chromium、以点击时刻为基准）：两轮各项落在
  `.sa-scrim` 半亮 194–310ms／全亮 424–511ms、`.sa-panel` 全亮 535–622ms、
  四段错峰最后一段 650–736ms 到位（宣告值上界 840ms），整体落在 600–1000ms
- 曲目列的悬停动作：静置 `opacity: 0`、真实指标悬停 `opacity: 1`、移出回 0；
  每列 Tab 停点恰 2 个（编号栏播放钮、歌名钮）；指标捷径实际点击可开档（`→ 查看档案` → 正确那一首）
- 歌曲档案的歌词入口三条路径：未预载（pending 受理后自动开舞台，实测 完美主义 53 行）、
  已预载（星晴 55 行）、无歌词档（公开产物，就地说明「这首没有本机歌词」、不开空舞台）
- `Esc` 分层：歌词舞台开著时先关舞台、档案留著；档案开著时 `Esc` 关档案并把焦点还给开启它的那一列
- `→ 查看完整档案` 换手到抽屉：档案即时退场、抽屉接手，焦点回到原本那一列
- 从抽屉进档案时 `#sheet` 被标 `aria-hidden="true"`，关档后还原
- 歌曲状态列 Mini Song Bar（`#msb`，歌手页页面层，z-index 985）独立实测 53 项全 PASS、
  0 pageerror（独立 1:1 chromium、页内 rAF 取样、真实指标点击）：载入时不存在；
  点歌名或按播放才出现；出现是 `.6s` 淡入（完全到位 523ms、0.95 在 378ms）；
  换歌是「旧卡退到 −8px → 换内容 → 新卡由 +8px 进到 0」两段合计 714ms（落在 500–800ms）；
  同一首再点不重播；关播放列淡出（量到 opacity 0.757 的中间态才 `hidden`）、
  切到别的歌手（非正在播那首）收起；
  版面实测：桌面 332×62 置中贴底 18px、768px 306×62、390px 390×59 全宽贴底无圆角；
  有播放列时桌面留 18px 间隙、390px 贴齐播放列上缘（gap 0）；
  让位 84／168px（390px 74／172px），卷到页底仍有 44px 净空（footer 底缘 776、卡片顶缘 820）；
  三档皆无横向溢位、卡片内无 <12px 字；25 字长歌名截断成一行且卡片高度不变（仍 59px）；
  繁简切换时四项内容与两颗 `aria-label` 一起转；减少动效下不做 14px 位移、不等那 .36s；
  卡片内没有任何播放控制（`#msb input/[data-play]` 皆 0）；
  既有结构零回归（`main` 下 10 个 `<section>`、175 列曲目、展柜仍可卷、`Esc` 分层不变）
- 站点截图 **20 张**，另有 [歌手入口概念参考](screenshots/concepts/)，见 `screenshots/`。
  一律 1:1 CSS 像素、独立 `chromium.launch()` 拍摄（共用 MCP 浏览器视窗带缩放，用它拍不到 1:1）。
  **全部 20 张已于 2026-10-17 按当前实现重拍**（品牌图示改版后），尺寸与旧图一致：
  1440×901 有 3 张（`18-landing`、`01-desktop-hero`、`20-lyric-stage`，T34）、
  1440×900 有 11 张（`02-album-detail`／`08-year-rings`／`09-eras`／`11-data`／`12-ranks`／
  `13-collaborators`／`14-signature-picks`／`15-player`／`16-sheet-player`／`17-offline-audio`／
  `10-cover-wall`，T37／T38）、`05-mobile-chronology` 300×700、`04-mobile-rack` 420×900、
  `06-offline-file-load` 1280×860、`07-desktop-chronology` 1600×1000、
  `03-mobile-hero` 300×700、`19-mobile-landing` 390×844。
  **取景／内容变化（不是只换文件）**：
  - T37（14 张）：`02-album-detail` 换成首张《Jay》抽屉（旧图是另一张专辑）；
    `15-player`／`17-offline-audio` 是当前 hero 版式（旧版 hero 已改）；
    `04`／`05`／`07` 停在区块起点（旧图滚到列表中部）
  - T38（3 张）：`03-mobile-hero` 换成周杰伦页（旧图是薛之谦页）；`10-cover-wall` 取景上移，
    让两行封面铺满视口（旧图含区块标题、封面较小）；`19-mobile-landing` 构图未变，只有站徽换新
  - 理由：旧图摄于 2026-10-12 至 10-14，**早于 2026-10-14 视觉升级与 2026-10-17 品牌改版**，
    要把图拉回旧取景只能还原已不存在的版式
  `17-offline-audio` 在 `file://` 下拍，画面上有 **2 条 `XMLHttpRequest` 报错属既有已知限制**
  （该协定读不到 `.lrc`），图本身正常，播放列显示「本机音档」。
  重拍口径：视口内图片 0 破图、`overflowX` 0、0 pageerror（`17` 的两条 XHR 除外）
- 截图索引（`screenshots/`，档名即主题，逐张对应）：入口 `18-landing`／`19-mobile-landing`；
  歌手页主视觉 `01-desktop-hero`／`03-mobile-hero`；陈列面 `02-album-detail`／`04-mobile-rack`／
  `07-desktop-chronology`／`05-mobile-chronology`／`08-year-rings`／`09-eras`／`10-cover-wall`／
  `11-data`／`12-ranks`／`13-collaborators`／`14-signature-picks`；播放 `15-player`／
  `16-sheet-player`；离线 `06-offline-file-load`／`17-offline-audio`；歌词舞台 `20-lyric-stage`；
  概念稿 `concepts/artist-selector-{desktop,mobile}`

## 待办

- [ ] 补 `docs/postmortem/`（暂无值得复盘的事故）
- [ ] 决定是否把 `assets/fonts/` 212 个 subset 改为按需子集化
- [ ] 母题只做氛围层；八套母题（halftone/prism/ink/ripple/groove/midnight/aria/neon）可再按人细修
- [ ] Task 04 第一层「真实 AI 主题」仍受阻：本机没有可用密钥（`OPENAI_API_KEY` 为空，
      服务日志与 [AI 分析证据](docs/evidence/ai-analysis.md) 都记录了实际观察到的 401）。
      无密钥时 `/theme` 回封面降级主题，舞台维持**本地主题**，状态列照实写
      「主题：本地规则（封面派生）」（第三轮改的措辞）；真实 AI 与测试替身另写
      「主题：真实 AI（…）」「主题：测试替身（非真实 AI）」，三条路径分开，不会互相冒充。
      `storage/theme-cache/` 已清空为 0 笔（先前那 2 笔是 `model: test-double` 的测试替身）。
      接上密钥后要重跑一次端到端
- [ ] Task 04 段落 sidecar（`storage/segments/`）目前涵盖 9 首
      （`jay2000-1` 239.027 秒 / 15 段，另有 chopin2005-10、jj2004-1、jj2013-2、jj2015-11、
      lin1998-11、ts2010-10、ts2014-4、ts2024-15）。
      **侧car 的内容是机器产生的**（时间、能量、计数，不含歌词全文与本机路径），
      其余曲目一律显示「未接上段落分析」。全量要跑
      `node tools/analyze-audio.mjs --all`（1098 首，很久）
- [ ] `storage/theme-cache/` 目前是**空的 0 笔**（2026-10-15 第二轮收尾清掉）。
      先前那 2 笔是 `model: test-double` 的**测试替身**（`THEME_PROVIDER=stub`），
      不是真实 AI 结果；本轮已用 `POST /theme-cache/clear {"all":true}` 清空，
      并在清空前先实测过「替身快取被误认成真实 AI」这条防线（状态列照实写
      「测试替身（非真实 AI）」）。接上密钥后重跑端到端即可。
      这 0 笔与上面 9 个段落 sidecar 是 `storage/` 的全部内容
- [ ] Task 05 的 `timeline` 节点尚未接到画面：资料管线已产出
      `[{ year, count, albums, songs }]`，但 `js/app.js` 没有引用它；
      年轮／年表（`.chrono-row` 可点进专辑）／年代分期已可用
- [ ] Task 17 逐曲文案（`song.description` 歌曲介绍、`song.story` 创作背景）目前 1104 首全空；
      任务要求「至少八首有来源的介绍或背景」，缺的是可引用的原始记录与人的判断，
      没有来源就不写（不得编造）。写法已备好（`meta.mjs` 的 `songs`，键 `<专辑id>-<序号>`）
- [ ] 本轮仍未验证的两条（其余「未验证」清单已于 2026-10-15 第二次补测中逐项量测完成）：
      1. **真实触控全链路**（Task 19）——此环境的浏览器 context 没开 `hasTouch`，
         `page.touchscreen.tap` 直接抛错，属工具限制；窄屏的溢出、字号、命中与选单
         已用真实指标验过。要补测得换一个开了 `hasTouch` 的 context。
      2. **真实 AI 端到端**（Task 04 第一层）——本机无可用密钥，`/health` 回
         `available: false`、`configReason: OPENAI_API_KEY 是空的`。
         封面派生与测试替身两条已分别实测，且状态列把三条路径分开讲
         （替身写「测试替身（非真实 AI）」，不会被误认）。WebGL 降级已于
         2026-10-15 第二轮实测触发（见 [模式实测证据](docs/evidence/stage-modes.md) 第七节）。
      逐项数值见 [升级进度表](docs/upgrade-progress.md)
- [x] ~~`stage/dist/**` 不在 `?v=` 版本戳的范围内~~ **已修（2026-10-15 第三轮）**：
      内容杂凑纳入 `stage/dist/**`，版本号写进 `js/lyric-stage.js` 的
      `/* stamp:stage-version */ var STAGE_VERSION`，由 `stageUrl()` 接到两个产物 URL。
      自引用靠「算杂凑前把该常数归一化」避免。
      第三轮的受控变更实测是 `e06bc055` → `f50ace0d` → 还原回 `e06bc055`
      （那是该轮产物的内容，现已不是当前值）。
      **第四轮复验（2026-10-15，当前产物）**：连跑两次 `npm run stamp` 收敛于 `bb4d1762`
      （0 变动）；把 `/* stamp convergence probe 2026-10-15 */`（无换行）追加到
      `stage/dist/lyric-stage.js` 后版本变 `75484f83`（三处同步），
      还原该档后回到 `bb4d1762`，四个档的 SHA256 复验前后一致。
      浏览器实际请求 `stage/dist/lyric-stage.js?v=<版本>` 与 HTML 戳一致（第三轮实测）
- [ ] 横屏（845×391）下舞台的视觉化只剩 95px 高（约视窗 24%）：功能与控制项都正常、
      无溢出，但观感很挤。待人工视觉验收判断是否要另外调整横屏比例
- [ ] `?v=` 版本戳**不含 `js/data.js` 的资料内容**（只涵盖 `js/`、`css/` 档的版本）。
      所以改完 `_data/` 重跑 `build` 但没重跑 `stamp` 时，使用者的浏览器仍可能沿用旧资料。
      公开部署走一般 HTTP 快取，这是既有行为；要做严格快取控制就得让 `data.js` 也带版本戳
- [ ] `js/data.js` 已达 1096 KB（本机态）／1119 KB（公开态，八歌手）；gzip 226 KB
      （本机态大小随登记的歌词 sidecar 数变动）。
      每首歌自带 `song` 纪录（署名与逐曲文案的载体）是主要增量：raw +302 KB、gzip +36 KB。
      继续扩充歌手时考虑按歌手拆档或压缩
- [ ] `file://` 下读不到歌词（已知落差，不是死代码）：`js/lyrics.js` 取歌词文本只有一条路，
      用 `XMLHttpRequest` 读 sidecar `.lrc`，而该协定下 XHR 被 CORS 挡掉，
      **所以双击打开 `artist.html` 时歌词取不到**（`http://` 一切正常）。
      Task 04 的 `js/lyric-stage.js` 同理走 XHR，`file://` 下会退回基本舞台并就地说明。
      2026-10-15 收尾：盘上残留的 81 个 `js/lyrics/<专辑id>.js`（`window.LYRICS[…]`
      形式的歌词全文、gitignored）已全数移除（现为 0 档）；`_data/build.mjs` 只留一段
      防御性删除（公开建置时清空该目录，免旧档被复制出去），**既没有生成者也没有载入者**。
      要修就得生成侧与消费侧一起补（只补一侧等于换一批死代码）。
      设计纪录见 [.agents/notes/2026-10-15-file协议歌词读取.md](.agents/notes/2026-10-15-file协议歌词读取.md)（状态：已否决）
- [ ] 窄屏（≤620px）入口舞台的远端封面（`data-off=±2`）是纯死重：被相邻封面 100% 包住，
      真实 `:hover` 命中 0／5016 点（几何命中却有 4980，DOM 断言会假绿），且仍会下载封面。
      既有行为、非回归；清理方向是窄屏把 `|off|=2` 一并标 `hidden`。
      窄屏选歌手走底部编目条，真实指标实测 8/8 全中
- [ ] 跑马灯的无缝循环靠**两份逐字相同的内容副本**：`tx ∈ [−周期, 0)` 的两端落在同一格
      像素上，所以绕回不跳。这条成立的前提是**一个周期至少盖满当前视口**，
      否则绕回那一刻会露白。八位歌手实测最小的是 gem **4887px**（视口 1440），
      安全余量充足；将来若某位歌手的 `signature`／歌名变少，使周期小于视口宽，
      就得**增加副本数**或改用其他填充策略（动态补足到至少一个视口宽）。**本轮不实作**；
      只要动到 `marqueeSongs()` 的取样数或支援更窄的视口，就要回头重算这一条

## 活跃坑

- **HTML 更新而 JS 还是快取的旧版**：旧脚本找不到已被删掉的元素，会在
  `addEventListener` 抛错、初始化中断，整座唱片架停在「七张封面全叠在中央、
  歌名与统计空白、进入钮只剩一个色块」（实测就是这个样子，维护者回报过）。
  HTML 的 `js/`、`css/` 引用一律带 `?v=<版本>`，改过 `js/` 或 `css/` 就 `npm run stamp`
- 入口页拖曳若在 `pointerdown` 就 `setPointerCapture`，指标被舞台捕获后浏览器会把 `click`
  派发给舞台、而不是底下的封面钮，于是**点封面完全不切换歌手**（方向键与拖曳却正常，
  因为它们不经过那颗按钮）。捕获要延后到位移超过 8px、确认是拖曳时才做；且只要超过
  抓取门槛就视为拖曳、必须抑制随后的 click，否则「拖了但没到 40px 切换门槛」的手势
  会落进空白处点击而误切一位。实测 `click` 的 target 一直是 `ld-stage` 即可断定是这个原因
- **祖先 `perspective` ＋ 子层 `preserve-3d` 会吃掉「退到后面」那张封面的命中**：
  两者合起来形成真正的 3D 脉络，被 `translateZ` 推远的卡片在真实指标下命中不到自己。
  歌手页主视觉实测：在 `.fan` 子树内以 64×44 网格取样、只看落在卡片几何范围内的 1586 点，
  439 点（27.7%）穿透到宿主 `div.fan`，命中率只有 72.3%，真实点击的 `click.target` 是
  `DIV.fan`；入口页同因，点右二封面只前进一位、`click.target` 是 `UL.ld-groups`。
  修法是**每张卡自己的 `perspective(1400px)` 函式**（父层不挂透视、不挂 `preserve-3d`），
  命中率回到 100%，远端封面投影宽只由 241px 变 235px。
  需要真纵深的重叠封面堆（`.fan-card`、`.ld-group`）都走这条；不重叠的展柜／封面墙
  仍保留 `preserve-3d`（实测点击正常、开启抽屉成功）
- **`document.elementsFromPoint` 不是命中真相**：它会回报被遮住的卡片。实测对右邻那张，
  DOM 命中测试回报是它，真实点击却落在中央那张、还误开了抽屉。要判断「某点是否真的
  能点到某元素」得用浏览器自己的 `el.matches(':hover')` 挑点，再用 `page.mouse.click()` 验；
  测试辅助函式**不得**在真实点击失败时静默回退成 `element.click()`，那会直接掩盖这类回归。
  统一句话：3D 相关的交互改动，验收必须用真实指标事件与命中取样，不能只用 DOM 断言
- **群组 `opacity` 会压平 3D 子树**：`.fan.is-shifting` 原本用群组 `opacity: .26` 压暗，
  外侧封面在换片头尾各跳一次（宽度 241 → 257.7 → 241，7.2%）。暗度要下放到每一张卡
  （`opacity: calc(var(--fo, 1) * .26)`），群组只留 `transform: scale(.972)`
- **入场错峰不得骑在换位上**：`.fan-card` 的 `transition-delay: calc(--i * 95ms + 240ms)`
  配上 1.15s 入场时长，会让一次换片要 1458–2263ms 才停稳。
  `.fan.is-shifting .fan-card, .fan.is-arriving .fan-card { transition-delay: 0ms; transition-duration: .62s; }`
  之后停稳 ~1042ms
- **CJK 的 `ch` 单位陷阱**：`ch` 以 CJK 字体解析只有半个汉字宽，`30ch` 会把中文句子
  切成两三行（实测 391px 下 229.9px／3 行）。`.ha-note` 与 `.ld-note` 都改用
  `max-width: min(100%, 30rem)`
- **减少动效要连 `animation-delay` 一起归零**：只把 duration 压成 0 而留著 delay，
  分阶段入场的元素会停在起始态（`opacity: 0`）近三秒才出现。末节已加
  `animation-delay: 0ms !important` 与 `transition-delay: 0ms !important`
- **别把 `setViewportSize()` 的请求值当成 CSS 视口**：共用 MCP 浏览器视窗可能带非 1 的
  缩放（本专案就遇过视窗被缩到 75%，`1440×900` 的请求实际得到 CSS `1920×1200`）。
  任何版面数字都要以页面内读到的 `innerWidth` 自证；`viewport` 参数本身是 CSS 像素，
  用独立进程 `chromium.launch()` 时请求值即所得（实测 `1440×900` → `innerWidth 1440`、
  `dpr = 1`）。**不要把「乘 0.75」写进测试辅助函式**

- 去重守卫的自订量初值必须是「未选中」：年轮读数的 `ringsLive` 初值为 0，
  导致首次 `setRingLive(0)` 被 `if (i === ringsLive) return` 挡掉，读数永不填充（初值改 -1）
- 改 CSS 变数类的批量替换要扫全量：本专案曾只替换 `.66/.68/.72/.74rem`，
  漏掉 `.6rem` 与 `.7rem`，字号下限没真正落地
- 背景分页的 CSS transition 会被冻结在 `currentTime: 0`，此时 `getComputedStyle` 回传起始值。
  用 Playwright 验样式前必须先 `bringToFront()`，否则会把测量假象误判成 bug。见 [.agents/notes/](.agents/notes/)
- 现代 Chrome 给普通 CSSStyleRule 也挂了空的 `cssRules` 属性：遍历样式表时若以
  `if (r.cssRules)` 判断是否下钻，会把全部规则当嵌套规则跳过，得到「选择器不存在」的假象。
  判断必须用 `r.selectorText !== undefined`（本专案曾因此误判级联失效）
- `body { overflow-x: hidden }` 会让 `body` 成为卷动容器，导致全部 `position: sticky` 失效。
  必须用 `overflow-x: clip`，并以 `@supports not (overflow: clip)` 回退
- 本环境截图对 `sticky` / `fixed` 图层不可靠，常整片回传背景色。
  验证改用 DOM 断言，或在截图前隐藏其余 `section` 并回到顶部
- 全萤幕 `mix-blend-mode` 颗粒会让每一帧重绘整个视口，改为静态
- **就地换歌手必须清两类状态，否则画面会悄悄叠加**：一是 `appendChild` 型宿主
  （曲目总表、卷宗、年表、年代、封面墙、精选、年轮图例、主视觉、数据带、章节），
  二是模组级索引 `index`（`buildIndex()` 只 push）。实测不清时连切三位歌手后
  曲目表 126→301→427、卷宗 10→26→36、年表 10→26→36、年代 3→7→10、精选 35→73，
  而 `catTotal` 却是对的——数字对、DOM 叠，最容易看漏
- 抽屉开关要判外层 `.sheet` 的 `hidden`，不能判 `.sheet-panel`：
  后者是常驻 DOM、`display` 恒为 `flex`，用它判断会永远得到「已开启」，
  把拖曳误判成「误开抽屉」
- 歌手页目录区有「展柜／封面墙／年表」三个分页，**上次选中的分页存在浏览器 context 里**：
  Playwright 量单一视图前必须先点对应分页，否则量到的是 `display: none` 的容器，
  会把「容器高 0、不可卷」误判成功能坏了
- `position: sticky` 在展柜已不使用（改原生横向卷动）；若日后恢复 sticky，
  注意 `overflow: hidden` 与 `will-change` 都会破坏它，要用 `clip`
- PowerShell `Set-Content` / `Add-Content` 预设写 CRLF，且 5.1 的 `-Encoding UTF8` 会写入 BOM。
  两者都会污染事实层：BOM 让 `build.mjs` 的 `JSON.parse` 直接丢 SyntaxError（整份 data.js
  生不出来），CRLF 与 `.gitattributes` 的 LF 约定不符。抓取脚本改用
  `[System.IO.File]::WriteAllText` + `UTF8Encoding($false)`；`build.mjs` 的 `read()`
  也去一次 BOM 作容错
- iTunes 回传的日文新字体（说 / 启 / 晩 / 涙）需经该歌手 meta.mjs 的 kanjiFix 转正
- 大陆歌手在 TW 店的目录元数据可能已是繁体（如薛之谦）；若遇到简体来源，
  繁体模式下曲目名会保持简体，须在该歌手 meta.mjs 注明
- **模态的收尾计时器守卫不能用「现在还开著吗」判断**：歌曲档案要等 900ms 淡出跑完
  才设 `hidden`，守卫写成 `saOpen()` 会恒为真（那时 `hidden` 还是 false，正是等收尾
  才要设的），于是收尾永远提早 return，档案再也收不掉。守卫要用序号 `saSeq`；
  同理，淡出途中重开要补回 `is-open`，否则内容换好却停在透明态

- **同一个 frame 内加类又移类不会产生样式重算**：进场态若写成
  「加 `is-entering`（`transition: none`、`translateY(8px)`）→ 下一个 rAF 移除」，
  但 rAF 回呼跑在该 frame 的样式计算**之前**，加与移之间浏览器根本没机会算样式，
  起始态从未成立：实测元素是从上一阶段的结束值浮回 0（−5.86px），而不是从下面进来。
  要用**两次 rAF**（一次让它画、一次才移除）。这一条只有页内逐帧取样看得出来；
  在外面 `waitForTimeout` 轮询只量到 −0.11px（把退出的最远点漏掉），会误判成没问题。
  这个教训来自歌曲状态列的实作纪录
  [.agents/notes/2026-10-15-歌曲状态列.md](.agents/notes/2026-10-15-歌曲狀態列.md)（状态：生效）
- **固定层的让位要用实测高度，不要沿用先前为它算的数字**：播放列先前留的让位是
  78px／92px，实测是 74px／99px。照旧数字写，模态底部就会被固定层盖住一半，
  连底部的**真实指标点击**都会逾时（`pl-inner intercepts pointer events`），
  而 DOM 断言（`element.click()`）完全看不到这一条。目前不再抽权杖：28 节在
  `body.has-player` 下直接给 `.sa-inner` 实测底距（桌面 `calc(clamp(56px, 8vw, 108px) + 76px)`、
  窄屏 `calc(56px + 104px)`），换版式就要重量这两个数
- **动效时长要用页内 rAF 对帐**：外面的轮询第一笔就被往返时间吃成 0.855，
  量不出淡入时长。页内逐帧记录 `performance.now()` 与 `getComputedStyle` 才有
  可对帐的毫秒数（歌曲状态列实测淡入完全到位 523ms、换歌两段 714ms）
- **动态 `import()` 是相对「脚本自己的 URL」解析，不是相对文件**：
  `js/lyric-stage.js` 里的 `import('stage/dist/lyric-stage.js')` 会变成
  `/js/stage/dist/lyric-stage.js`（实测 404，整个舞台挂不上），而同一支里的
  `fetch('stage/dist/…')` 却正常——两者基准不同，最阴险的是它看起来「档案明明在」。
  一律用具名函式以 `document.baseURI` 解成绝对 URL（`stageUrl()`），别把裸相对路径丢给 `import()`
- **文件 CSS 进不了 shadow root，尺寸要在里面自己给**：舞台渲染在
  `#sfHost.shadowRoot` 内，站点 `.sf-host` 的尺寸不会传给里面的包装层；
  少了 `:host{display:block;width:100%;height:100%}` 与 `.stage-full-root{position:relative;…}`，
  `.stage-root` 高度就是 0（实测画布 `2640×0`，看起来「有挂上」却什么都看不到）。
  另外 shadow root 要在**注入样式之前**就存在，且判断包装层要用 `querySelector` 而不是 `firstChild`
  （样式标签可能排在前面）
- **固定高度的格线容器：标记顺序要对上 `grid-template-rows`**：`.stagefull` 是
  `auto minmax(0,1fr) auto`（顶栏／宿主／控制列），标记若写成宿主在前，
  顶栏会占走 `1fr`（实测被撑到 1441px，宿主 0）
- **Vite lib 模式的产物不能在站点页面直接 `createRoot` 同一个宿主两次**：
  换歌时对同一个宿主再 `createRoot`，React 会沿用旧根，画面停在前一首；
  必须先 `handle.dispose()` 再挂新的（`js/lyric-stage.js` 的 `disposeStage()`）
- **打包脚本对 JS 里 `'assets/…'` 的解析基准不是唯一的**：`_data/pack-public.mjs`
  原本一律按「页面」解析，于是舞台装载器那条相对 `stage/dist/` 的字串被报成缺失。
  规则已补：档案内出现 `'stage/dist/'` 时改以 `stage/dist` 为基准；
  同时舞台完整性检查会断言 `lyric-stage.css` 必须存在（少了舞台就没有样式）
- **`?v=` 版本戳不含 `js/data.js` 的内容**：它刷的是 `js/`、`css/` 档的版本。
  所以「切到本机态／改完资料重跑 `build`」之后，浏览器仍可能用快取的旧 `data.js`，
  表现出来是「明明有歌词却每首都说没有本机歌词」。判站点坏了之前先读
  `DISCOGRAPHY.artists[id].tracks[0].lyrics` 有没有值；量测时用
  `page.route` 改写 `js/data.js` 的 URL（加唯一 query）强制重取
- **主视觉重叠封面：用「几何中心」去点邻卡会打到中央那张**：`.fan-card` 有 `perspective`
  投影且中央卡叠在上层，`cards[live+1]` 的中心点落在中央卡上（实测 `elementFromPoint`
  回 `IMG`、中央卡 `:hover` 为真而邻卡为假），连点六次都不换片，看起来像功能坏了。
  点邻卡前要先沿卡片内缩、以 `elementFromPoint` 找出「真的属于该卡」的点
  （实测取到 0.5/0.1 位置）再 `page.mouse.click`；换片成功后 `--amb` 也会跟著换
- **`--amb` 的期望值要用 `covers[0].id` 回查 `albums`**：`covers[0]` 不保证是 `albums[0]`，
  直接拿 `albums[0].sourceAvg` 比会误判成不符（实测 8 位里有 3 位会被判错）

## 文档地图

- 架构与设计决策 → [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- 进行中计划与 UI 改进待办 → [docs/PLAN.md](docs/PLAN.md)
- 完整升级效果、逐项提示词与自主验收 → [docs/upgrade-roadmap.md](docs/upgrade-roadmap.md)
- 升级实际进度与检查证据 → [docs/upgrade-progress.md](docs/upgrade-progress.md)
- Task 04 完整 Folia 歌词舞台与两层 AI → [docs/task-04-folia-stage.md](docs/task-04-folia-stage.md)
- 首页立体唱片架执行规划 → [docs/artist-selector-plan.md](docs/artist-selector-plan.md)
- 早期歌词舞台勘察（当前范围见 Task 04） → [docs/lyric-stage-plan.md](docs/lyric-stage-plan.md)
- 决策与依据记录 → [.agents/notes/](.agents/notes/)
- Task 04 舞台模组手册 → `stage/README.md`（模组原始码不入库，故不设连结）
- Task 04 两层分析工具手册 → `tools/README.md`（工具原始码不入库，故不设连结）
- Task 04 模式与 AI 实测证据 → [docs/evidence/](docs/evidence/)
- 样式手册 → [css/README.md](css/README.md)
- 脚本手册 → [js/README.md](js/README.md)
- 资料管线手册 → [_data/README.md](_data/README.md)
- 新增歌手步骤 → [_data/artists/README.md](_data/artists/README.md)
- 校验脚本手册 → [scripts/README.md](scripts/README.md)
- CI 说明 → [.github/workflows/README.md](.github/workflows/README.md)
- 使用者入口 → [README.md](README.md)
- 本轮升级的交付说明（交付物、启动、改动清单、验收、未完成项） → `DELIVERY.md`（一次性交付文件，不随专案入库，故不设连结）

各目录的规则层见同目录 `AGENTS.md`。
