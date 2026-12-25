# .github/workflows/ — CI 说明

- 职责：push 后在独立环境跑唯读校验
- 与本地钩子的分工：本地钩子只跑本次 diff 触达的模组并可自动修；CI 跑全量且只读
- 两者呼叫 `scripts/` 内同一份脚本，不各自内联逻辑

## 档案

### `ci.yml`

- 触发：push 到任意分支、以及针对 `main` 的 pull request
- 步骤：`npm ci` → `eslint .` → `prettier --check .` → 连结校验 → 行尾校验
- 只读：不执行 `--write`，不提交任何变更

## 变更影响路由

改这里 → 必跑：

- 任何 workflow → 本地先跑一遍等价命令（`npm run check`），确认全绿
- 新增检查项 → 同步 [../../AGENTS.md](../../AGENTS.md) 的验证快照与本档

## 已知限制

CI 在每次 push 后执行；本地以 `npm run check` 为同一套检查，结果应与 CI 一致。

使用约束见 [AGENTS.md](AGENTS.md)。
