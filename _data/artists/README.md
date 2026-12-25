# artists/ — 歌手资料夹

每位歌手一个资料夹，资料夹名即歌手 id（小写短横线，如 `jay-chou`）。

## 一个歌手资料夹的构成

```
artists/<id>/
├── albums-raw.json   # 事实：发行日、曲目、时长、封面键、试听网址
├── colors.json       # 事实：各封面平均色（由 extract-colors.ps1 生成）
├── credits.json      # 事实：逐曲署名（由 extract-credits.mjs 从歌词 sidecar 生成，可缺）
└── meta.mjs          # 唯一手写层：身份、专辑标题与介绍、代表曲、年代分期、逐曲文案
```

`meta.mjs` 导出的 `id` 必须与资料夹同名，`build.mjs` 会校验。
`credits.json` 是最年轻的一份：没有歌词 sidecar 的歌手（或还没有歌词的新歌手）
就是没有这个档，`build.mjs` 读不到时署名整批留空，不是错误。

## 新增一位歌手的步骤

1. `_data/artists/<id>/albums-raw.json`：抓目录事实。
   先列候选：`node _data/fetch-artist.mjs --list --itunes-id <歌手id> --country tw`
   再抓取（含封面下载与试听网址）：
   `node _data/fetch-artist.mjs --fetch --itunes-id <歌手id> --artist <id> --keys "<collectionId=键, ...>"`
   歌手 id 可用 `search?term=<名>&entity=musicArtist` 查询。
   只挑录音室专辑：排除单曲、EP、现场、卡拉OK版与精选混音；拿不准的先看曲目再决定
2. 封面：1200px 原图由抓取脚本自动下载到 `assets/covers/<专辑id>.jpg`，跑
   `make-responsive-covers.ps1` 产生 480 / 960 两档（扫整个目录，补齐缺失的）。
   专辑 id 全局唯一，惯例为「歌手前缀 + 年份」，同年撞车加 a/b 后缀
3. `_data/artists/<id>/colors.json`：跑
   `extract-colors.ps1 -Artist <id>`
4. `_data/artists/<id>/meta.mjs`：手写编辑层。必填栏位见
   `jay-chou/meta.mjs` 的栏位形状（id / name / en / seal / tagline / taglineEn /
   intro / kanjiFix / phraseFix / collabFix / heroFan / eras / albums / theme）。
   其中 `theme` 定义这位歌手的视觉人格：`accent`（唯一强调色）、
   `accentOn`（印在强调色底上的文字色，须与 accent 对比充足）、
   `motif`（指向 css/motifs.css 里的一组专属装饰）、
   `heroTitle`（歌手页主视觉题名，逐字展开；用歌手本名，不自创名号）。
   名字一律用通行译名，拉丁歌手直接用其英文名，不得自创。
   颜色建议从这位歌手的封面主色或应援色取，取完检查与 `accentOn` 的对比。
   选填的 `songs` 是逐曲文案（`description` 歌曲介绍／`story` 创作背景，
   也可覆写四个署名）：键是 `<专辑id>-<序号>`，打错键建置会直接报错；
   没写的歌就没有这几段，介面不留空壳。**不得为曲目虚构创作资料**，
   拿不准就留空
5. 试听：`fetch-previews.ps1 -Artist <id>`
6. 署名（有歌词 sidecar 时）：先把音档与歌词落盘（步骤 7），再
   `node _data/extract-credits.mjs --artist <id> --write`。署名是事实，
   来自 sidecar `.lrc` 的制作人员行；重跑幂等，没有 sidecar 时不做事
7. `npm run build`，然后打开入口页确认新歌手出现在清单
8. 有自有音档时，把来源目录对齐落盘（见 [_data/README.md](../README.md) 的
   `place-media.mjs`）：`node _data/place-media.mjs --artist <id> --from <来源目录> --write`，
   再接 `node _data/local-audio.mjs --write` 登记（它同时登记 sidecar 歌词），
   最后 `npm run build:local`。歌词放在音档同目录同名 `.lrc` 即可一起被登记。
   本机态的每首歌会多一个 `song.lyrics = { source, format }` 描述子

## 规则

- 步骤 1 与 4 是唯一需要人的判断的地方：事实要可查证，介绍要自己写
- `eras` 的 note 不允许引入事实以外的情节；拿不准就少写
- `meta.mjs` 的 `songs` 只写查得到的东西（专辑说明、发行资讯、访谈或官方文案）；
  **署名一律走 `credits.json`**（那是 sidecar 里明明白白写著的），不要在 `songs`
  里凭印象补词曲作者
- `heroFan` 不填则由构建自动按发行序均匀取样五张
- 歌手资料夹内不再建双件：本目录的 README 是新增步骤的唯一 home，
  各资料夹由 `meta.mjs` 自描述

规则层见 [../AGENTS.md](../AGENTS.md)。
