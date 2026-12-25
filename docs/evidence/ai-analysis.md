# Task 04 两层分析工具：实测证据

- 任务：`task-3`「两层分析工具：AI 整曲主题服务与完整音档段落预分析」
- 日期：2026-10-15（Asia/Shanghai）
- 环境：Windows、Node v24.15.0、npm 11.12.1；本机**没有** ffmpeg／ffprobe；
  Playwright chromium（`chromium-1248`，44.1 kHz stereo FLAC/MP3 解码可用）
- 指令：`node --test "tools/test/*.test.mjs"`、`node tools/analyze-audio.mjs`、
  `node tools/theme-service.mjs` + `node tools/verify-real-song.mjs`
- 本文只写**真的跑过**的结果。凡是推论、估算或未执行的一律标明。

## 一、结论摘要

| 项目 | 状态 |
| --- | --- |
| 整曲主题服务（端点／校验／分段／汇总／快取／降级／脱敏） | 完成，测试覆盖 |
| 完整音档段落预分析（8 首真实全曲） | 完成，8/8 时间轴合法 |
| 纯函式测试（schema／分段汇总／边界侦测／时间轴／降级） | 85 项全通过 |
| **真实 AI 贯通** | **未达成——本机没有可用密钥**（见 §6，含实际观察到的 401） |
| 测试替身贯通整条链路 | 完成，且输出明确标为 `test-double-not-real-ai` |
| 段落时间与播放进度一致（跨段落拖动） | 完成，逐点对帐 |

## 二、样本（6 类，共 8 首真实全曲）

挑选依据是歌词的客观量（平均句长、拉丁字母比例）与是否有歌词登记。
所有样本都是**本机完整音档**，不是 30 秒试听。

| # | 样本类型 | songId | 歌手／专辑／年份（公开中继资料） | 容器 | 曲长 s | 段落 | 歌词行／字 | 平均句长 | 区块 | 最大重复 | 重复信心 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 安静抒情 | `lin1998-11` 冬 | 林志炫／蒙娜丽莎的眼泪／1998 | flac | 234.306 | 14 | 56／317 | 5.7 | 5 | 12 | 1.00 |
| 2 | 强节奏 | `ts2010-10` Better Than Revenge | Taylor Swift／Speak Now／2010 | flac | 217.160 | 13 | 57／2481 | 43.5 | 5 | 3 | 0.75 |
| 3 | 中英歌词 | `jj2004-1` 第二天堂 | 林俊杰／第二天堂(江南)／2004 | flac | 266.000 | 18 | 67／920 | 13.7 | 7 | 4 | 0.95 |
| 3 | 中英歌词（另一首） | `ts2024-15` The Alchemy | Taylor Swift／TTPD／2024 | flac | 196.900 | 14 | 43／1800 | 41.9 | 5 | 5 | 1.00 |
| 4 | 长句 | `ts2014-4` Out of the Woods | Taylor Swift／1989／2014 | flac | 235.800 | 16 | 217／3458 | 15.9 | 6 | 24 | 1.00 |
| 5 | 快速短句 | `jj2013-2` 零度的亲吻 | 林俊杰／因你 而在／2013 | flac | 229.784 | 15 | 46／247 | 5.4 | 5 | 4 | 0.95 |
| 5 | 快速短句（另一首） | `chopin2005-10` 珊瑚海 | 周杰伦／11月的萧邦／2005 | flac | 255.466 | 13 | 67／414 | 6.2 | 6 | 4 | 0.95 |
| 6 | 纯音乐 | `jj2015-11` 序曲:12年前 | 林俊杰／和自己对话／2015 | mp3 | 367.133 | 20 | 0／0 | — | 0 | — | — |

音档与歌词全文都不会出现在本文件、日志或产物里；上表只有公开中继资料与量测数字。

### 量测结果（同一批样本）

| songId | rmsMean | 动态范围 dB | 起音数 | 起音率 /s | 静音比 | 段落最短／中位 s | 能量阶段 | 段落种类分布 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| chopin2005-10 | 0.220 | 14.7 | 305 | 1.19 | 13% | 10.7／16.4 | 1 low→4 mid→8 high | neutral×6, chorus×6, outro×1 |
| jj2004-1 | 0.199 | 14.2 | 391 | 1.47 | 12% | 9.6／13.7 | low→mid→high→mid→high | neutral×6, chorus×8, instrumental×4 |
| jj2013-2 | 0.173 | 17.4 | 252 | 1.10 | 11% | 9.1／15.9 | low→mid→high→mid | neutral×12, chorus×2, outro×1 |
| jj2015-11 | 0.071 | 9.6 | 553 | 1.51 | 12% | 9.3／16.7 | 全曲低能量为主 | instrumental×20 |
| lin1998-11 | 0.112 | 7.9 | 275 | 1.17 | 13% | 7.4／15.9 | low→mid→high | neutral×5, chorus×8, outro×1 |
| ts2010-10 | 0.288 | 5.5 | 284 | 1.31 | 19% | 11.2／14.1 | 高能量为主 | neutral×9, chorus×4 |
| ts2014-4 | 0.229 | 10.6 | 324 | 1.37 | 14% | 7.2／13.1 | low→mid→high→mid→high | neutral×8, chorus×8 |
| ts2024-15 | 0.219 | 15.4 | 259 | 1.32 | 14% | 9.1／12.0 | low→mid→high | neutral×6, chorus×7, instrumental×1 |

**观察（测量，不是情绪判断）**：安静抒情的 `lin1998-11` 动态范围只有 7.9 dB，
而〈珊瑚海〉有 14.7 dB；纯音乐序曲的 `rmsMean` 0.071 是全批最低。
音量高低与段落是否被标成副歌**没有**直接关系——副歌标签只来自重复结构，不来自音量。
这正是 §8「音量高不等于快乐」要求的处理方式。

### 每项输出的来源分开标注

- **音讯测量**：`measurement` 全部栏位、`boundaryCandidates`、每个段落的 `energy`／`measured.rms`。
- **歌词时间推断**：每个段落的 `sources` 含 `lyrics-time`；`intro`／`outro`／`instrumental`
  的分类完全由歌词时间决定（没有歌词行的段落才是器乐段）。
- **歌词重复结构**：`repeatStructure`；只有它会让 `kind` 变成 `chorus`。
- **模型判断**：`theme.mood`／`rationale`／情境判断。**在段落 sidecar 里 `modelJudgment: false`**，
  因为这条流程完全不呼叫模型；段落里的 `mood` 一律是空字串。

## 三、真实音档段落的合法性与一致性

验证指令：`node --test "tools/test/*.test.mjs"`（含 `sidecar.test.mjs`，直接读 8 份真实产物）

| 检查 | 结果 |
| --- | --- |
| 每个段落过 §2.5 schema（含不越曲长） | 8/8 档全部通过，0 错误 |
| 时间递增、首尾相接、第一段从 0、最后一段等于曲长 | 8/8 通过 |
| 最短段落 ≥ 7.2s、中位 12.0–16.7s | 全部 > 4s 下限，无负时长、无可解释性差的重叠 |
| 跨段落拖动立即得到正确状态 | 每首以 ≤0.06s 网格取 4000+ 个时间点，`resolveSegmentAt` 与线性扫描**逐点一致**；每个内部边界前后 1ms 落在不同段落 |
| sidecar 不含音档路径、Windows 绝对路径、家目录路径 | 8/8 clean |
| sidecar 不含歌词全文 | 逐行比对 5 首有歌词样本的全部歌词行，0 命中 |

「拖到哪里就得到哪里」的做法是把查询写成纯函式（二元搜寻，不看历史、不看上一帧）。
测试不是抽样对答案，是对整首的细网格逐点比对，所以 seek 后立刻取状态与循序播放是一致的。

## 四、纯函式测试结果

```
node --test "tools/test/*.test.mjs"
ℹ tests 85
ℹ pass 85
ℹ fail 0
```

开发过程中这些测试抓到的**真实缺陷**（都已修掉，并留下回归测试）：

1. **封面降级主题缺 `secondary` 栏位** → 整份降级主题被 schema 拒绝、回 null，
   降级路径等于没有降级。现在五个颜色栏位都会补齐并过对比度。
2. **分段覆盖率把换行也算进字元数** → `coveredCharCount > charCount`，覆盖判定失真。
   现在 `chars`（送模型的负载长度）与 `sourceChars`（歌词本身字元数）分开记。
3. **重复结构把「唱两遍的主歌」也算成副歌** → 拆成 `repeatedKeys`（≥2 次）与
   `chorusKeys`（次数等于最大值），只有后者能标 chorus。
4. **`groupLyricRegions` 的运算子优先序**：`line.end ?? line.time - current.start`
   少了括号，`span` 变成绝对时间，于是 67 行的歌被切成 63 个区块。
5. **`computeCoverage` 把 `windows-path` 排除在禁用样式之外** → 模型可以输出
   `C:\Users\...` 而不被挡。已改为一律拒绝。
6. **候选边界的三路讯号不在同一个标尺上**：spectral flux 的原始数值取决于 FFT 大小与振幅，
   直接跟写死的 0.5（静音交界）比大小等于让单位决定胜负。现在换算到 0..1 的相对突出度，
   频谱突变 > 静音交界 > 20 秒网格的能量阶段交界。
7. **单边移动平均把峰值整体往后推半个窗** → 边界时间跟著偏掉。改成置中移动平均（前缀和）。
8. **毫秒四舍五入让段落越过曲长**：真实曲长 255.46693877551022，
   四舍五入成 255.467 就多 0.06 毫秒。现在对外时间轴取毫秒**下界**，段落也夹在同一条界线内。
9. **`cacheFileStem` 可能留下 `..`**：`../../etc/passwd` 清掉分隔符后仍是 `.._.._etc_passwd`，
   档名不该保有路径语意。
10. **CJS interop**：`import('playwright')` 的 `chromium` 落在 `.default` 上，
    只检查 `loaded.chromium` 会误判成「找不到 Playwright」。

## 五、测试替身贯通（**不是真实 AI**）

`THEME_PROVIDER=stub` 是明确指定的测试替身，输出带 `model: 'test-double'` 与
`note: 'test-double-not-real-ai:…'`。它只用来证明链路完整。

### 5.1 单段（`jj2004-1` 第二天堂，真有歌词）

| 步骤 | 结果 |
| --- | --- |
| 第一次 `POST /theme` | `status: generated`，`chunkCount: 1`，`mergeMode: model-synthesis`（逐段分析＋第二次汇总呼叫都跑了） |
| 送出范围 | 歌词 1948 字元／81 行 → 切段后覆盖 66 行／901 字元（`inputChars` 901、`coveredCharCount` 901、`coverage.complete: true`） |
| 指纹 | `fp1-6dc26f4e7dada6a3fb73de5f92ff822d` |
| 快取档 | `jj2004-1.fp1-6dc26f4e7dada6a3fb73de5f92ff822d.json` |
| 第二次同输入 | `status: cache-hit`，`provenance.source: cache`，`note: cache-hit:原来源=ai`，指纹相同 |
| `force: true` | `status: generated`（重新产生） |
| 来源标注 | `moodSources: { lyricInference: true, audioMeasurement: false, modelJudgment: 'test-double' }` |

注：1948 字元是整个 `.lrc` 档（含时间戳与制作人员行），切段后实际进模型的歌词是 901 字元／66 行，
差的 15 行是标题头行、制作人员行与对唱标记，被解析器滤掉。

### 5.2 多段覆盖（`ts2014-4` Out of the Woods，长歌词）

| 项目 | 值 |
| --- | --- |
| 送出的歌词 | 6554 字元／228 行 |
| 切段后 | **4 段**：`[0,73]`、`[74,141]`、`[142,213]`、`[214,215]`；负载 1200／1194／1198／30 字元 |
| 覆盖 | `lineCount 216`、`coveredLineCount 216`、`charCount 3410`、`coveredCharCount 3410`、`complete: true` |
| 汇总 | `mergeMode: model-synthesis`，两次模型呼叫都成功 |
| 指纹 | `fp1-4f49d53898b26c08f5aaf2e2cfd238dd` |

这是对上游 `slice(0, 2000)` 的直接对照：**这首歌 6554 字元，2000 字元只涵盖前三成**，
在本服务里是 4 段全覆盖 + 一次汇总。

### 5.3 快取清单（`GET /theme-cache`）

```json
{ "count": 2, "items": [
  { "file": "jj2004-1.fp1-6dc26f4e7dada6a3fb73de5f92ff822d.json", "songId": "jj2004-1",
    "fingerprint": "fp1-6dc26f4e7dada6a3fb73de5f92ff822d", "source": "ai",
    "model": "test-double", "chunkCount": 1 },
  { "file": "ts2014-4.fp1-4f49d53898b26c08f5aaf2e2cfd238dd.json", "songId": "ts2014-4",
    "fingerprint": "fp1-4f49d53898b26c08f5aaf2e2cfd238dd", "source": "ai",
    "model": "test-double", "chunkCount": 4 } ] }
```

清单里没有歌词内容；`POST /theme-cache/clear {"all": true}` 回 `{"removed": 2, "scope": "all"}`。
（清单中 `model: "test-double"` 本身就是在提醒这些不是真实 AI 结果。）

**测试替身的结果不会污染真实 AI 的快取**：指纹的组成包含 `provider` 与 `model`，
替身是 `stub`／`test-double`，真实供应器是 `openai`／`deepseek-v4-flash`，
两者必然算出不同指纹。这不是推理而是实测——同一首 `jj2004-1` 同样的歌词，
在替身下的指纹是 `fp1-6dc26f4e7dada6a3fb73de5f92ff822d`，
在指向 8317 的真实供应器下是 `fp1-3b1d09615b72884f06dfa72920da40c6`。
所以就算留著替身产生的快取，之后接上真密钥也只会重新分析，不会吃到替身的结果。

## 六、真实 AI 验证：**未达成，缺什么写在这里**

### 6.1 实际做了什么

1. 设定供应器指向本机 OpenAI 相容端点并送出一首真实完整歌词的请求：

   ```
   THEME_PROVIDER=openai
   OPENAI_API_URL=http://127.0.0.1:8317
   OPENAI_API_MODEL=deepseek-v4-flash
   OPENAI_API_KEY=<探针用占位字串，不是真密钥>
   ```

   `GET /health` 回 `kind: openai`、`available: true`、`endpoint: http://127.0.0.1:8317/v1/chat/completions`。

2. `POST /theme`（`jj2004-1`，`force: true`）的实际结果：

   ```json
   { "status": "degraded", "reason": "partial-coverage-rejected",
     "detail": "只有 0/1 段分析成功，拒绝回传不完整的整曲分析。",
     "chunkErrors": [{ "chunk": 0, "error": "openai-http-401:{\"error\":\"Invalid API key\"}" }],
     "theme.provenance.source": "cover" }
   ```

   耗时 32 ms——是立刻回 401，不是逾时或网路不可达。

3. 直接对 `http://127.0.0.1:8317` 探测：

   - `GET /v1/models` → `401 {"error":"Missing API key"}`
   - `POST /v1/chat/completions`（不带 key）→ `401`

4. 专案自己的 `folia-major/.env.local`：

   ```
   VITE_AI_PROVIDER = google
   GEMINI_API_KEY   = <空>
   OPENAI_API_KEY   = <空>
   OPENAI_API_URL   = https://api.deepseek.com
   OPENAI_API_MODEL = deepseek-v4-flash
   ```

   **两个密钥都是空字串**，没有指向本机 8317。

5. 依指示**没有**去翻使用者机器上的其他凭据档。

### 6.2 因此还缺什么（要让真实 AI 贯通，只需要其中一项）

| 选项 | 需要什么 |
| --- | --- |
| A（最直接） | 给 `OPENAI_API_KEY` 一个本机 CLI Proxy API 认得的密钥，并设 `OPENAI_API_URL=http://127.0.0.1:8317`、`OPENAI_API_MODEL=deepseek-v4-flash` |
| B | 给 `GEMINI_API_KEY` 一个有效的 Google 密钥（并设 `THEME_PROVIDER=gemini`） |
| C | 任何 OpenAI 相容端点的 base URL ＋ 密钥 ＋ 模型名 |

设定好之后，同一条指令即可完成验证并取得真实结果：

```powershell
$env:OPENAI_API_KEY='…'; $env:OPENAI_API_URL='http://127.0.0.1:8317'
$env:OPENAI_API_MODEL='deepseek-v4-flash'
node tools/theme-service.mjs
node tools/verify-real-song.mjs jj2004-1 --force
```

**未经验证的期待（明确标为未验证）**：目前只有测试替身的输出证明了 schema 校验、
覆盖保证、快取与降级都通；**真实模型输出的颜色／模式分布是否稳定、是否需要调整提示词，
一次都没有测过**。这也是本任务唯一没有达成的验收项。

### 6.3 降级路径（无密钥）实际观察

`kind: none`、`available: false`、
`configReason: "OPENAI_API_KEY 是空的（专案 .env.local 的 GEMINI_API_KEY / OPENAI_API_KEY 都是空字串）"`，
`POST /theme` 回 `status: degraded`、`reason: provider-unavailable`、
`theme.provenance.source: "cover"`、`note: "seed-derived-placeholder"`，
回应仍是 200 且主题五个颜色栏位齐备、正文对比度 ≥4.5:1。舞台在这种状态下仍可用。

## 七、隐私与脱敏（实际扫描，不是宣称）

| 扫描对象 | 内容 | 结果 |
| --- | --- | --- |
| 服务回应／`verify-real-song` 报告 | 占位密钥字串、`sk-` 样式、`C:\Users\...`、使用者名称 | 5/5 clean |
| `storage/theme-cache/*.json` | 密钥、使用者名称、供应器错误原文 | 2/2 clean |
| `storage/segments/*.json` | `assets`、使用者名称、Windows 绝对路径、`.lrc` | 8/8 clean |
| 服务日志 | 实际输出中 `C:\Users\…` 被换成 `<redacted:windows-home>` | 已观察到 |

另外有测试直接断言：

- `/health` 与 `/theme` 的回应**不含** `OPENAI_API_KEY` 的值（用假密钥验证）；
- logger 输出不含金钥与家目录路径；
- 快取清单不含歌词内容；
- 段落 sidecar 不含任何歌词行的全文（逐行比对该首歌词档）。

**送出范围**：只有歌词文字（或纯音乐的曲名）＋ 公开中继资料（歌手／专辑／年份／曲名）。
**没有**上传音档、**没有**送出任何本机路径或档名。音讯只以量测摘要的形式（rms／动态范围／
起音率／静音比）进提示词，测试另有一段断言情绪栏位塞不进这个摘要。

## 八、未完成项与已知限制

1. **真实 AI 贯通未完成**（见 §6）——唯一未达成的验收项，原因是缺密钥而非程式缺陷。
2. **只分析了 8 首**：本档写作时 `storage/segments/` 有 8 份 sidecar
   （其后新增 `jay2000-1`，现为 9 份，见 [升级进度表](../upgrade-progress.md) 与
   [段落验证方案](segment-verification-plan.md)）。全库 1098 首可跑
   （`--all`），以实测 0.8–4.3 秒／首估算，全量约需 20–80 分钟，本次未执行。
   因此「段落品质在多样曲风上的普遍性」只有这 8 首的证据。
3. **段落种类的准确率没有 ground truth**：`chorus` 的判准是「重复结构可信且该段多数行是
   最高频重复行」，这是启发式。8 首里 `chorus` 占 2–8 段，看起来合理，但**没有**与人工标注
   对照过，不能宣称准确率。
4. **没有任何真实 AI 输出被 schema 拒绝或修复过**：`contrast-repaired:*` 这条路径
   只有合成输入的单元测试，没有真实模型样本。
5. **`storage/` 不在 `.gitignore` 里**：目前内容不含密钥、歌词全文、音档或私有路径
   （已扫描），所以入库不会泄漏；但它是本机衍生资料，是否要 ignore 由维护者决定。
   本任务的写入范围不含 `.gitignore`，未擅自修改。
6. **Chromium 版本靠执行档路径指定**：本机 Playwright 期待 chromium-1243，
   实际装的是 1248，工具以 `executablePath` 绕过。Playwright 升级后这个落差可能改变。
7. **降采样是盒状滤波**：11 kHz 以上会折叠进来。对包络与频谱流量足够，但**不适合**
   做音高或和声分析。日后若要更细的音乐分析，这条路要换。
8. **首次分析会写快取**：`POST /theme` 成功时一定写 `storage/theme-cache/`。
   降级路径（`source: cover`）刻意**不写** AI 快取，避免把降级结果当成 AI 结果快取起来
   （有测试断言降级后快取仍是空的）。
9. **未跑**：`npm run check:docs`／`check:eol`（文件连结与换行检查由维护者统一跑）；
   本文件与 `tools/README.md` 的换行与连结未经该两个脚本验证。
10. **`eslint.config.js` 加了一个 `tools/**/*.mjs` 区块**（Node + browser 全域）。
    这是本任务唯一的仓库根设定改动，属加法、未动既有规则；若维护者不希望根设定被改，
    替代做法是在每个档案顶端加 `/* global … */` 注解。
