# 段落驱动的完整验证方案（3 首代表歌曲）

本档是**验证方案与实测结果**，不是完成宣告。
它明确区分三类东西：**本地规则**（确定性运算）、**人工预设**（人的审美决定）、
**AI 扩充**（未启用）。任何一类都不得描述成另一类。

- 建立日期：2026-10-15
- 环境：本机态（`npm run build:local`）、MCP chromium（页内 `innerWidth` 自证 1440×901）、
  **主题服务完全关闭**（`http://127.0.0.1:8788` 不可达）、无任何 API 密钥
- 资料：`storage/segments/` 的 9 份 sidecar（机器产生的时间与能量）

## 一、三首代表歌曲与挑选理由

挑选依据是**实测能量形态**，不是主观印象。三首覆盖不同分布：

| 歌 | 歌手／年 | 段数 | 能量 min–max（中位） | calm/normal/chaotic | 为什么挑它 |
| --- | --- | --- | --- | --- | --- |
| `jay2000-1` 可爱女人 | 周杰伦／2000 | 15 | 0.110–0.551（0.388） | 6/9/0 | 中低能量、**没有 chaotic**；检验「低能量歌不被过度渲染」 |
| `jj2004-1` 第二天堂 | 林俊杰／2004 | 18 | 0.000–0.795（0.635） | 2/13/3 | 跨度最大，含**近无声开场**与 3 段 chaotic；检验动态范围与章节转折 |
| `ts2014-4` Out of the Woods | Taylor Swift／2014 | 16 | 0.036–0.713（0.508） | 5/11/0 | 中高能量、**无 chaotic**；检验「明亮但不激烈」这条中间路线 |

其余 6 首 sidecar 歌曲（`chopin2005-10`、`jj2013-2`、`jj2015-11`、`lin1998-11`、
`ts2010-10`、`ts2024-15`）**没有逐段人工预设**，走安全预设：只有能量驱动的动效强度。
其中 `jj2015-11`（序曲：12年前）20 段全是 instrumental，是「无歌词、不上舞台」的边界样本。

## 二、三类东西的来源与界线

| 类别 | 由谁决定 | 存在哪 | 状态列的写法 |
| --- | --- | --- | --- |
| **本地规则** | 专辑封面主色（`album.tint`）的确定性色彩运算 | `js/stage-themes.js` 的 `coverTheme()` | 「主题：本地规则（封面派生）」 |
| **人工预设** | 人挑的 5 个风格主题＋逐曲／逐段指派 | `js/stage-themes.js` 的 `PRESETS`／`SONG_PRESETS`／`SEGMENT_PRESETS` | 「主题：人工预设（怀旧）」／「段落覆写（人工预设）」 |
| **AI 扩充** | 外部模型（需密钥） | `tools/theme-service.mjs` | 「主题：真实 AI」；替身写「测试替身（非真实 AI）」 |

**明确声明**：本文所有「忧伤／温暖／怀旧／明亮／激昂」都是**人工依实测能量与发行年代
挑选的风格标签**，不是模型辨识出的情绪。sidecar 的 `provenance.modelJudgment` 为 `false`，
其附注原文是「段落边界与能量全部来自音讯测量与歌词时间；不含模型的情绪判断」。

## 三、逐段预设的语意：章节制

逐段预设以段落**起始秒**为键，语意是**章节**而不是逐段列举：
某一条从它的 `start` 起生效，直到下一条为止。

- 覆盖是完整的：没列到的段落沿用当前章节，不会「退回歌曲预设再跳回来」。
- 变化是稀疏的：18 段只写 7 处转折；**模式完全不在段落层出现**，
  所以不会每句歌词或每段都换一次模式。

容差 0.75 秒（`SEGMENT_TOLERANCE_SEC`）：sidecar 重算后边界漂移零点几秒仍算同一章节。

## 四、实测结果（无服务、无密钥）

### 4.1 可爱女人（章节：怀旧 calm → 温暖 normal → 怀旧 normal → 温暖 normal → 怀旧 calm）

| 播放位置 | 段 | 能量 | 主色 | 动效强度 | 背景 |
| --- | --- | --- | --- | --- | --- |
| 70s | 4 | 0.388 | `#d98f56` 温暖 | normal | common |
| 100s | 6 | 0.413 | `#b9925e` 怀旧 | normal | common |
| 185s | 11 | 0.524 | `#d98f56` 温暖 | normal | common |
| 232s | 14 | 0.110 | `#b9925e` 怀旧 | calm | common |

### 4.2 第二天堂（章节：忧伤 calm → 温暖 normal → 明亮 normal → 温暖 normal → 激昂 chaotic → 激昂 chaotic → 忧伤 calm）

| 播放位置 | 段 | 能量 | 主色 | 动效强度 | 背景 |
| --- | --- | --- | --- | --- | --- |
| 10s | 0 | 0.020 | `#6f8bb5` 忧伤 | calm | common |
| 190s | 12 | 0.678 | `#e05c4a` 激昂 | chaotic | monet |
| 225s | 15 | 0.795 | `#e05c4a` 激昂 | chaotic | nomand |

### 4.3 Out of the Woods（章节：明亮 calm → 明亮 normal → 温暖 normal → 明亮 normal → 忧伤 calm）

| 播放位置 | 段 | 能量 | 主色 | 动效强度 | 背景 |
| --- | --- | --- | --- | --- | --- |
| 开启时 | 0 | 0.036 | `#5fc8d0` 明亮 | calm | latent |
| 70s | 5 | 0.713 | `#d98f56` 温暖 | normal | latent |
| 130s | 8 | 0.683 | `#5fc8d0` 明亮 | normal | latent |
| 232s | 15 | 0.039 | `#6f8bb5` 忧伤 | calm | common |

三首的段落索引、能量、主色、强度、背景都与 sidecar 能量和章节定义**逐项相符**，
0 pageerror。跳转**不需重播**：拖动进度条后立即得到该段落状态。

## 五、验收矩阵（逐项结果）

| 项目 | 可爱女人 | 第二天堂 | Out of the Woods |
| --- | --- | --- | --- |
| 歌词可见并随时间推进 | PASS | PASS | PASS |
| 进度跳转后段落正确 | PASS | PASS | PASS |
| 段落调整动效强度 | PASS | PASS | PASS |
| 段落调整主题（光影／主色） | PASS | PASS | PASS |
| 段落调整背景 | PASS（common） | PASS（monet／nomand） | PASS（latent／common） |
| 手动切换模式 | PASS | PASS | PASS |
| 手动切换主题并锁定 | PASS | PASS | PASS |
| 锁定后不被段落覆写（含背景） | PASS | PASS | PASS |
| 恢复自动回到本地主题与段落规则 | PASS | PASS | PASS |
| 切歌后舞台跟随 | PASS | PASS | PASS |
| 关闭再打开（资源归零、状态重建） | PASS（canvas 2→0） | PASS（canvas 1→0） | PASS |
| 暂停／恢复播放同步 | PASS | PASS | PASS |

平台与降级（第二天堂）：

| 项目 | 结果 |
| --- | --- |
| 桌面 1440×901 | `overflowX 0`、无 <12px、控件 ≥36px；dock 160px |
| 平板 768×1024 | `overflowX 0`、无 <12px；dock 217px |
| 手机 391×845 | `overflowX 0`、无 <12px；dock 346px、宿主 397px |
| 横屏 845×391 | `overflowX 0`、无 <12px；dock 185px、宿主 95px（既有观感议题） |
| 无 WebGL | `data-stage-webgl="false"`；`degraded="no-webgl-background-fallback no-webgl"`；歌词仍可见（199700 字）、无错误边界、0 个 Paper Shaders 错误 |
| 无 WebGL + 章节要 GL 背景 | `nomand` 自动收敛为 `common`（能力判断在启动前生效） |
| 无 WebGL + 手选 `lumiere` | 替换成 `classic`，`degraded` 追加 `no-webgl-mode-fallback:lumiere`，状态列写明 |

## 六、尚未完成／仍受阻

- **真实 AI 主题**：本机无可用密钥（`/health` 回 `available: false`）。这一条不宣称通过，
  AI 只作为可选精修，且只有在**真的回了模型结果**时才覆盖本地主题。
- **其余 6 首 sidecar 歌曲**没有逐段人工预设：走安全预设（只有能量驱动强度）。
- **另外 1095 首没有 sidecar 的曲目**：完全没有段落资料，只套歌曲／封面主题。
- **全量段落分析**要跑 `node tools/analyze-audio.mjs --all`（1098 首，很久）。
- **逐曲情绪标签没有来源**：不编造。本文的风格标签只覆盖上表 3 首。
- 人工预设的**观感**（哪首歌适合哪个主题）属审美判断，最终由维护者确认。
