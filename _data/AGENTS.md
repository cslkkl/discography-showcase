# _data/ — 规则层

继承根规则，见 [../AGENTS.md](../AGENTS.md)。

_data/ 特有约束：

- 本目录是可重建的输入层与工具层，不是站点的运行期资源；`index.html` 与 `artist.html` 不引用它
- 事实与文案分离：事实进 `artists/<id>/albums-raw.json` + `colors.json` + `credits.json`，
  文案进 `artists/<id>/meta.mjs`；`build.mjs` 不写任何事实
- 新增歌手 = 新增 `artists/<id>/` 资料夹 + `npm run build`，不改 `build.mjs`
- `credits.json` 是**可重建的事实**（`extract-credits.mjs` 从歌词 sidecar 的制作人员行抽出），
  但它入库、不是 gitignored 的 sidecar：歌词文本与音档才是 sidecar。署名可以入库，
  词曲作者是事实；**没有来源就留空**，不得凭印象补
- 抽取/抓取类脚本必须幂等（同输入重跑逐位元组相同）；失败要报错而非静默跳过。
  `node _data/extract-credits.mjs --write` 连跑两次的结果必须一致
- `meta.mjs` 导出的 `id` 必须与资料夹同名，构建时会校验
- 曲目序号 `n` 是站点内的键（音档路径、本机登记档、播放定位都用「专辑id + n」），
  由 `build.mjs` 统一重编为**专辑内连续唯一**；**不得直接沿用目录的 trackNumber**——
  双 CD 精选会按碟重新从 1 编号（林志炫《单身情歌.超炫精选》曾是两首 #2、两首 #4），
  撞键会让两首歌指向同一个音档，是会播错歌的错。碟号另存 `disc` 供显示，不参与键
- 抓取类脚本必须幂等，重跑不得产生重复或错乱；失败要报错而非静默跳过
- PowerShell 抓取脚本：**保持纯 ASCII**（本机 ACP 936，PS 5.1 会把无 BOM 的 UTF-8 当 GBK 读，
  中文注解行尾会吃掉下一行的换行、把程式码并进注解）。用 `npm run check:ps1` 把关；
  写档一律用 `[System.IO.File]::WriteAllText` 配 `UTF8Encoding($false)`
- 不引入 npm 依赖；需要网络时用 PowerShell 或 Node 内置模块

结构见 [README.md](README.md)，新增歌手步骤见 [artists/README.md](artists/README.md)。
