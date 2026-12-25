# _data/ — 资料管线手册

- 职责：抓取事实、保存中间产物、生成 `js/data.js`
- 被谁依赖：仅 `js/data.js` 是它的产物；站点本身不读本目录
- 多歌手：每位歌手一个资料夹，见 [artists/](artists/README.md)

## 档案

### 生成器与伺服器

- `build.mjs`：唯一生成器。遍历 `artists/*`，读各自的 `albums-raw.json` + `colors.json` +
  `meta.mjs`（另有选填的 `credits.json`），写出 `js/data.js`（`window.DISCOGRAPHY`）。
  新增歌手不需要改这个档案
- `build.mjs` 对 `js/lyrics/` 只做一件事：公开建置时把整个目录删掉，免得公开产物
  带上歌词全文（该目录是第三方版权歌词文本，不进版本库，与 `assets/audio`、
  `local-lyrics.json` 同进出）。**本机态已经没有任何东西生成它**，盘上残留的
  `js/lyrics/<专辑id>.js`（`window.LYRICS["<专辑id>-<序号>"] = "<LRC 全文>"`）是旧构建的
  遗留物：`js/lyrics.js` 取歌词只走 `XMLHttpRequest` 读 sidecar `.lrc`，没有载入这些
  payload 的程式，所以 **`file://` 下歌词读不出来**，这批档案目前是死档
  （见 [../AGENTS.md](../AGENTS.md) 的待办）
- `extract-credits.mjs`：从歌词 sidecar 的制作人员行抽出署名，写出各歌手的
  `artists/<id>/credits.json`。用法与规则见下
- `fetch-s2t.mjs`：抓 OpenCC 的简→繁字典，写出 `_data/STCharacters.js`（抽取署名时
  要把简体来源转成繁体，见下）。`--from <档案>` 可用本机已有的字典档，离线也能重建
- `serve.mjs`：零依赖静态伺服器，供本机预览与自动化验证；埠号由参数指定。
  支援 HTTP Range 与串流：本机音档单曲可达 200 MB，整档读入会爆记忆体，
  且没有 `accept-ranges` 时浏览器把音源视为不可寻址、进度条拖不动
- `local-audio.mjs`：扫描自有音档目录，生成 `_data/local-audio.json`。用法与对应规则见下
- `place-media.mjs`：把使用者自备的音档与歌词从来源目录对齐进 `assets/audio/<专辑id>/`。
  依「档名序号 → 曲名」对应，用 FLAC 档头时长交叉验证，同卷硬连结落盘（不占额外空间）
  - `--write` 才真的落盘，预设只报告。`--prune` 清掉「被较好版本取代的同槽残留」
    （先落了 `.mp3`、后来择优改选 `.flac`，旧档不会被登记却是目录里的垃圾）；
    它设有安全上限：候选超过 20 个或超过保留数的四分之一就中止并以非零退出
  - 同一首若先落了卡拉OK版／伴奏版会被版本分数挡下；时长差超过 5 秒的档拒绝落盘，
    3 到 5 秒之间视为母带差异，接受但记录
  - 同名多曲先按括号版本限定词分层：〈沙滩 (钢琴版)〉不会去填〈沙滩 (Acappella Version)〉
    或〈沙滩 (Guitar Version)〉。`norm()` 把小括号整段拿掉，同名不同版本来共用一个键，
    而这几个版本的时长只差 0.6 至 2.3 秒（容差 3 秒），光靠时长挡不住。
    分层只在**来源档名自己带了限定词**时生效，来源没带限定词时维持原行为，
    所以「同一份录音在目录里的两个条目」（如〈Mine〉与〈Mine (US Version)〉）不会被误判成缺
  - 标题对不上时可用 `meta.mjs` 的 `audioAlias` 人工对应：
    `{ Mascara: '烟熏妆' }`，或 `{ 圣所: { zh: '圣所', acceptDurationDiff: true } }`。
    这是人的判断，所以住在编辑层；只有 `place-media.mjs` 读它，`js/data.js` 不含此栏位

### 每位歌手一个资料夹

`artists/<id>/`，id 为仓内唯一的小写短横线标识（如 `jay-chou`）：

| 档案 | 性质 | 说明 |
|---|---|---|
| `albums-raw.json` | 事实 | 发行日、曲目、时长、封面键、试听网址 |
| `colors.json` | 事实 | 各封面平均色，供年轮上色 |
| `credits.json` | 事实 | 逐曲署名（词／曲／编曲／制作人与其他），由 `extract-credits.mjs` 生成 |
| `meta.mjs` | 编辑层 | 歌手身份、每张专辑的标题与介绍、代表曲、年代分期、逐曲文案、清洗规则 |

完整的新增步骤见 [artists/README.md](artists/README.md)。

### 逐曲署名（`credits.json`）

歌曲档案要显示作词／作曲／编曲／制作人，但 Apple 目录不提供署名，唯一的事实来源是
sidecar `.lrc` 开头那几行的制作人员行（`词：徐若瑄`）。歌词文本本身不进版本库
（第三方版权），署名是事实、可以入库，所以由工具抽出来单独保存：

```
node _data/local-audio.mjs --write        # 先登记 sidecar（或直接 npm run listen）
node _data/extract-credits.mjs            # 只报告：扫描几首、各角色覆盖率
node _data/extract-credits.mjs --write    # 写出 artists/<id>/credits.json
node _data/extract-credits.mjs --names    # 另列署名对照表（繁体化稽核用）
```

- 键与其他登记档一致：`<专辑id>-<序号>`；只写这首歌真的有的栏位
- 一个时间戳底下常挤著两三个角色（`词：方文山 作曲：林俊杰`），所以解析是
  「找出所有角色标记、两两之间的文字归前一个角色」，只认开头那个标记会把半截算进去
- 并列多名以 `/`、`、`、`,`、`&`、`+` 与**连两个以上空白**切开；单一空白保留
  （`Taylor Swift` 靠它），括号内的逗号也保留（母带署名常带 `(New York, NY)`）
- 繁体化：来源是简体，站点资料一律以繁体保存。只有单一候选的简体字才自动转，
  多候选者保留原字（范／于／余／胡／朴在姓名里就是本字），少数指名单位的署名写在
  工具内的 `NAME_FIX`（如 `周杰伦 → 周杰伦`、`钟兴民 → 钟兴民`）；OpenCC 会产出
  台湾标准异体（峰／为／启），再由 `VARIANT_FIX` 归一到本站惯用字形
- 纯事实、重跑幂等：同一批输入重跑，7 份 `credits.json` 逐位元组相同
- **没有 sidecar 也能建置**：`credits.json` 是入库的事实档，`build.mjs` 读它；
  `local-lyrics.json` 不在时本工具只是不做事（印一行说明就结束）
- 逐曲文案（`description`／`story`）不从这里来，那要人手写，住 `meta.mjs` 的 `songs`

### 抓取脚本（PowerShell，均接受 `-Artist` 参数）

- `fetch-previews.ps1 -Artist <id>`：为该歌手补齐 Apple 官方 30 秒试听网址
- `extract-colors.ps1 -Artist <id>`：算出该歌手各封面的平均色
- `make-responsive-covers.ps1`：由 1200px 原图产生 480 / 960 两档（扫整个 `assets/covers`）
- `fetch-fonts.ps1`：抓 Google Fonts 的 woff2 分片（全站共用，跑一次）
- `fetch-skill.ps1`：拉取外部 skill 的参考档（偶发 SSL 失败，可重跑）

### 第三方字典

- `TSCharacters.js` / `TSPhrases.js`：OpenCC 的繁简转换表，被 `build.mjs` 读入并内嵌。
  这是转换引擎，与歌手无关，全站共用一份
- `STCharacters.js`：同一份字典的**反方向**（简→繁），由 `fetch-s2t.mjs` 抓成单行
  序列化格式。它只在建构期抽取署名时用得到（来源 LRC 是简体、站点资料是繁体），
  所以不进 `js/data.js`，只留在 `_data/` 这一层。每个键的值可能有多个候选，
  抽取工具靠候选数判断「这个字有没有歧义」

### 可选输入：自有音档

`local-audio.json`（不存在时忽略）：把曲目对应到使用者自有音档，
格式 `{ "jay2000-1": "assets/audio/jay2000/01.m4a" }`。
键以专辑 id 为前缀，而专辑 id 全局唯一，故一份档案服务所有歌手。

**本地音档是 opt-in**：`npm run build` 一律忽略这份档案，因为
`js/data.js` 是要公开的产物，不能指向只有本机有的档案；
要把它们折进来自己听，用 `npm run build:local`（即 `--local`）。

**注意**：跑一次 `npm run build` 就会让全部曲目退回官方 30 秒试听（本机音档被略过），
已发生过一次「昨天还能整首播、今天只剩 30 秒」的误会。自己听歌请用 `npm run listen`，
它等于 `local-audio.mjs --write` 加 `build.mjs --local`。
`npm run pack` 有同样的副作用：它打包前会先跑一次不带 `--local` 的 `build.mjs`，
所以打包完 `js/data.js` 也变回公开态（实测本机态 721,213 bytes 被打成公开态 811,302 bytes），
要恢复本机整首播放得再跑一次 `npm run listen`。

同一个工具也会登记**歌词**：与音档同目录、同序号或同名的 sidecar `.lrc`
（例如 `assets/audio/jay2000/01 可爱女人.lrc`）会写进 `_data/local-lyrics.json`，
`build:local` 时逐曲写成 `track.song.lyrics`（一个 `{ source, format }` 描述子；
歌词文本仍然不进 data.js）。歌词与音档都不进版本库。
`extract-credits.mjs` 也读同一份登记档，把制作人员行抽成入库的署名。

这份档案由 `local-audio.mjs` 生成，不要手写：

```
assets/audio/<专辑id>/<任意档名>.<m4a|mp3|aac|flac|opus|ogg|wav>

node _data/local-audio.mjs                    # 只报告，不写档
node _data/local-audio.mjs --write            # 写出 local-audio.json
node _data/local-audio.mjs --write --rename   # 另把档名补正为「两位数序号 + 描述」
node _data/local-audio.mjs --list-albums      # 列出全部专辑 id，供建立目录
node _data/local-audio.mjs --artist <id> [--album <id>]   # 只处理其中一部分
```

- 档名对应：先看前缀数字（`01`／`1 -`／`[04]`），没有数字才用曲名比对；
  曲名比对同时接受繁体原名与简体转换
- `--rename` 只补正序号，描述文字原样保留（`3 - 星晴.m4a` → `03 星晴.m4a`）
- 工具只写 `local-audio.json`；要生效需再接 `npm run build:local`
- **时长校验**：对上的音档会读 FLAC 档头的 STREAMINFO 算真实时长，
  与资料的时长比对（容差 3 秒）。序号写错而抓错曲目、截断档、假档都会报出来；
  非 FLAC 或资料缺时长者不计
- 音档与登记档都不进版本库，见 [../.gitignore](../.gitignore)；
  远端没有音档时播放会回退到 Apple 试听

合法来源：自有 CD 抓轨、购买的 DRM-free 数位专辑。站内不引入来源不明的录音。

## 资料流

```
fetch-previews.ps1 -Artist <id> ─┐
extract-colors.ps1  -Artist <id> ─┼─→ artists/<id>/albums-raw.json + colors.json ─┐
extract-credits.mjs（读 sidecar）──┼─→ artists/<id>/credits.json ──────────────────┤
                                  │                                                ├─→ build.mjs ─→ js/data.js
TSPhrases.js / TSCharacters.js ───┼────────────────────────────────────────────────┤
STCharacters.js（简→繁，只有抽取署名时用）─┘                                        │
artists/<id>/meta.mjs（繁体编辑层）┘────────────────────────────────────────────────┘
```

`js/data.js` 每首歌自带一份 `song` 纪录（见 [js/README.md](../js/README.md) 与
[docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md)）：事实来自 `albums-raw.json` 与
`credits.json`，逐曲文案来自 `meta.mjs` 的 `songs`（键 `<专辑id>-<序号>`，
打错键 `build.mjs` 会直接报错）。

## 变更影响路由

改这里 → 必跑：

- `build.mjs` → `npm run build`，比对 `js/data.js` 差异是否符合预期，再跑站点 E2E
- 任一 `meta.mjs` → `npm run build` + `npm run check:eol`
  （新增或修改 `songs` 的逐曲文案时，键必须是既有的 `<专辑id>-<序号>`，否则建置会报错）
- `extract-credits.mjs` → 重跑两次确认 `credits.json` 逐位元组相同（幂等），
  再 `npm run build`；动到繁体化规则时另看 `--names` 的对照表
- `fetch-s2t.mjs` → 重跑覆盖 `STCharacters.js`，再重跑 `extract-credits.mjs --write`
- 抓取脚本 → 带 `-Artist` 重跑，确认对应歌手的两个 json 未被意外改写
- `serve.mjs` → 重启预览伺服器并确认埠号与路径对应

## 已知坑

- `Set-Content` 预设 CRLF，会让 `.json` 变成纯 CRLF，提交前须统一为 LF
- iTunes 回传日文新字体（说 / 启 / 晩 / 涙），由歌手自己的 `meta.mjs` 补清洗规则
- 抓 `gf.css` 后必须把字体路径由 `../assets/fonts/` 改为 `./`，否则会 404
- 专辑 id 同时是封面档名，跨歌手必须唯一（惯例：歌手前缀 + 年份）
- **署名不能靠编**：`credits.json` 只装 sidecar 里真的写了的制作人员行。某首歌没有
  歌词档（公开仓库就是这个状态）就没有署名，`song` 的四个署名栏位留空字串，
  介面显示「未收录」——这是正确结果，不要为了填满而推测
- Node 的 `fetch` 不走系统代理，本机抓 OpenCC 字典可能 `ECONNRESET`；
  改走 `fetch-s2t.mjs --from <本机档案>`，或先用 PowerShell 下载（见档案开头用法）
- 从 LRC 抽出的署名前后有杂讯：一个时间戳可能挤著多个角色、英文角色标签（`Recorded
  by`）、值里带录音室与城市。解析要按角色标记切段、括号内不断句，并且只收有值的行，
  否则会混进 `词：方文山 作曲：林俊杰` 这种半截值

使用约束见 [AGENTS.md](AGENTS.md)。
