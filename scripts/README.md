# scripts/ — 校验脚本

- 职责：文件网路与行尾的机器兜底校验
- 来源：`maintenance-flow` skill 原样复制，升级时整份覆盖
- 被谁依赖：`package.json` 的 `check:docs` / `check:eol` / `check:changed`，以及 `.githooks/` 与 CI
- 依赖：Python 3（本机为 3.14.4）

## 档案

### `check-markdown-links.py`

- 职责：校验 Markdown 的相对连结与锚点是否可解析
- 用法：`python scripts/check-markdown-links.py . --fragments --refs`
- 参数可为目录或单个 `.md`，可混用；`--fragments` 校验锚点，`--refs` 提示未做成连结的引用
- 退出码 0 表示无错误；`--fragments` 与 `--refs` 仅告警，不影响退出码

### `check-line-endings.py`

- 职责：逐位元组统计 LF / CRLF / 裸 CR，报告混行与不一致
- 用法：`python scripts/check-line-endings.py .`
- 预设只读；替换须显式 `--target lf --write`
- 跳过二进位与 UTF-16；保留 UTF-8 BOM 与档尾换行有无；只动行尾，内容零改动
- 退出码 0 表示无不一致

### `classify-changed-files.py`

- 职责：把 git 改动档案机械分类为 `docs` / `config` / `code`
- 用法：`python scripts/classify-changed-files.py`
- 只做分类，不决定跑哪些检查；对应关系写在 [../AGENTS.md](../AGENTS.md) 的检查选择表

## 变更影响路由

改这里 → 必跑：

- 任何脚本 → 对整仓跑一次，确认退出码为 0
- 新增脚本 → 同步 [../AGENTS.md](../AGENTS.md) 指令表与本档
- 从 skill 覆盖升级 → 覆盖后重跑 `npm run check` 全套

## 已知坑

- 呼叫时须带 `PYTHONIOENCODING=utf-8`，否则 Windows 主控台会让中文输出乱码

使用约束见 [AGENTS.md](AGENTS.md)。
