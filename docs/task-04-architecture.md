# Task 04 实作架构与介面契约

上游以本机 Folia 为移植基准，版本与 commit 见 `stage/vendor/folia/SOURCE.md`。
需求以 [Task 04 规格](task-04-folia-stage.md) 为准，本档只定介面与档案边界，方便多人分工。

## 一、分层

```
artist.html / js/app.js / js/lyrics.js      站点主体：零执行期依赖、无建置
        │  window.JCLyrics（既有契约，保持）
        ▼
js/lyric-stage.js                            舞台装载器（经典脚本）
        │  按需 import('<stage 产物>')        未进舞台前不载入任何渲染器
        ▼
stage/                                       独立子专案：可有执行期依赖与独立建置
  vendored/folia/src/**                      上游原始码逐字复制（AGPL-3.0，未修改）
  src/entry.jsx                              舞台挂载入口 mount/update/unmount
  src/bridge/**                              站点 ↔ Folia props 适配
  src/theme/**                               第一层：整曲主题（AI + 快取 + 锁定）
  src/segments/**                            第二层：段落调度
  src/shims/**                               上游外部模组的替身
  dist/**                                    建置产物，供站点按需载入
tools/                                       本机工具（不进公开产物）
  theme-service.mjs                          AI 主题服务（密钥只在这里读）
  analyze-audio.mjs                          完整音档预分析 → 段落 sidecar
```

## 二、硬性契约

### 2.1 音讯唯一来源

- 全站只有一个 `<audio id="plAudio">`，在 `artist.html`，由 `js/app.js` 拥有。
- 舞台**不得**建立第二个 `HTMLAudioElement`，不得 `new Audio()`，不得接 `AudioContext` 的
  `createMediaElementSource` 之外的解码路径去播同一首歌。
- 舞台读时间的唯一方式是 `bridge` 传进来的取样函式；停 / 播 / 拖进度 / 上下首全部由站点驱动。

`bridge` 对外介面（`stage/src/bridge/audio-bridge.js`）：

```js
createAudioBridge(audioEl) => {
  getTime(): number          // 当前播放秒数
  isPaused(): boolean
  getDuration(): number
  subscribe(cb): () => void  // 站点事件（timeupdate/play/pause/seeked/ratechange）
  seek(sec): void            // 交给站点；舞台不自己设 currentTime
  dispose(): void            // 解绑全部监听、清 rAF
}
```

### 2.2 舞台挂载 API（`js/lyric-stage.js` 与 `stage/src/entry.jsx` 之间的唯一介面）

```js
mount(hostEl, payload) => Promise<StageHandle>
payload = {
  mode: 'classic'|'monet'|... ,      // 允许 null → 用主题推荐值
  theme: SongTheme,                  // 见 2.4，可先给封面主题
  lines: FoliaLine[],                // 见 2.3
  segments: StageSegment[] | null,   // 见 2.5，null = 不分段
  coverUrl: string | null,
  song: { id, title, artist, album, year },
  audio: { getTime, isPaused, getDuration, subscribe, seek },
  reducedMotion: boolean
}
StageHandle = {
  setMode(mode): Promise<void>       // 平滑换模式，不黑屏
  applyTheme(theme): void            // 迟到的 AI 主题；若已手动锁定则忽略
  applySegments(segments): void
  setPaused(paused): void
  dispose(): Promise<void>           // 停动画回圈、释放 WebGL/Pixi/监听/纹理
}
```

### 2.3 歌词形状（`FoliaLine`）

站点既有 `js/lyrics.js` 的 `{ time, text, end }` 逐行形状**不变**。
舞台侧 `src/bridge/lines.js` 转成 Folia `Line`：

```js
Line = {
  words: [{ text, startTime, endTime }],  // 由渐层合成；标为估算
  startTime, endTime, fullText,
  renderHints?, isChorus?, wordSegments?
}
```

- 逐行 LRC 没有逐字时间 → 依 Folia `utils/lyrics/parserCore.ts` 的权重规则合成，
  并在 `Line.wordsSource = 'estimated'` 标明（可选栏位，不影响上游渲染）。
- 有 `<mm:ss.xx>` 增强标签时用真时间轴，标 `real`。

### 2.4 主题形状（`SongTheme`，两层共用）

```js
SongTheme = {
  mood: string, confidence: number,
  colors: { background, primary, accent, secondary, textOnBackground },
  mode: string, background: string, intensity: 'calm'|'normal'|'chaotic',
  rationale: string,
  provenance: { source: 'ai'|'cover'|'manual', model?, promptVersion, inputFingerprint, generatedAt }
}
```

对应上游 `Theme`（`src/types.ts`）由 `src/theme/toFoliaTheme.js` 转换。
配色一律过对比度检查（正文 ≥ 4.5:1）。

### 2.5 段落形状（`StageSegment`）

```js
StageSegment = {
  start, end,                    // 秒，有限、start < end、可排序、不越曲长
  label, kind: 'intro'|'verse'|'chorus'|'bridge'|'instrumental'|'outro'|'neutral',
  energy, mood, confidence,
  mode: string|null,             // null = 沿用整体模式
  theme: Partial<SongTheme>,
  background: string|null,
  transition: 'none'|'fade'|'crossfade'
}
```

## 三、档案写入边界（不得跨）

| 工作流 | 拥有 |
| --- | --- |
| stage-build | `stage/**`（`stage/vendored/**` 只复制不修改） |
| baseline | `css/style.css`（仅 1100px 前那段）、`artist.html`（仅播放器注解）、`js/app.js` |
| ai-analysis | `tools/**`、`storage/**`（主题快取） |
| stage-integrate | `js/lyric-stage.js`（新）、`js/lyrics.js`、`artist.html`（仅舞台节） 、`css/style.css`（仅舞台节） |
| docs | `docs/**`、`AGENTS.md`、`js/README.md`、`css/README.md` |

## 四、上游同步规则

`stage/vendored/` **不进版本库**（根 `.gitignore` 已排除）。本机仓库早有同类规则：
外部参考副本（`folia-major/`）绝不入库。上游原始码改用「可重建落盘」：

```powershell
node stage/vendor.mjs            # 依固定 commit 从 FOLIA_SRC 落盘 + 写 MANIFEST.json
node stage/vendor.mjs --verify   # 只验杂凑，不复制
```

- 来源预设 `../folia-major`，可用 `FOLIA_SRC` 覆写；HEAD commit 不等于固定值就拒绝
- `MANIFEST.json` 逐档记相对路径、大小与 SHA-256，让「落盘内容」可独立复核
- **上游档一律逐字复制、不修改**。需要改行为时：
  1. 优先在上游选项 / props 层解决；
  2. 真的非得改上游档案时，改动写成 `stage/patches/*.patch`，在 `stage/SOURCE.md` 记录，
     建置脚本先复制再套 patch，让「上游原文」与「我们的修改」永远可分辨。
- 需要替身（stub）时放 `stage/src/shims/**`，每个替身都要在 `stage/SOURCE.md` 记
  「替换了哪个上游模组、为什么、替身做什么」。不得用简化效果冒充某个模式。

入库的是三份小而关键的档案：`stage/SOURCE.md`（来源清单）、`stage/LICENSE.folia`（上游
AGPL-3.0 全文）、`stage/patches/**`。

## 五、许可

- 站点其余部分维持 MIT（`LICENSE` 不动）。
- `stage/vendored/folia/**` 为 Folia 的 AGPL-3.0 原始码，我们**不修改**它。
  版权声明与许可全文见 `stage/LICENSE.folia`；来源、版本、commit、复制范围见 `stage/SOURCE.md`。
- 舞台模组（`stage/src/**`，我们的适配层）与站点其余部分不是同一个授权整体：
  两者由 `js/lyric-stage.js` 的动态 `import()` 在**执行期**连接，档案边界清楚、可分别取出。
  但这是**技术事实的陈述，不是法律结论**——AGPL 对「衍生作品」「对应源码」的适用范围
  需由维护者判断。本专案**不自行发布、部署或分发**这个模组，并在交付说明中
  把问题具体列出（见 `docs/upgrade-progress.md` 的受阻表）。
- 任何情况下都不得把导入的 Folia 代码重新标成 MIT，也不得改动整站的 `LICENSE`。
