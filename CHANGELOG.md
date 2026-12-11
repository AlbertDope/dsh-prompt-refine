# 变更记录

本文件只记录本 fork（`dsh-prompt-refine`）自身的变更；上游 `dsh-prompt-enhance` 的历史见
`docs/` 下随仓库保留的 release notes 与上游仓库。

## 0.1.0 — 2026-12-11

首个本地分支版本，基于上游 `dsh-prompt-enhance@0.3.5`（commit `a43a916`）做等价迁移。

### 变更

- 包名 `dsh-prompt-enhance` → `dsh-prompt-refine`；版本重置为 `0.1.0`，标记 `private: true`。
- cordis row id `prompt-enhance` → `prompt-refine`（`cordis.patch.yml`、`src/index.ts`、
  `PROMPT_REFINE_ROW_IDS` 同步）。
- 宿主路由前缀 `/prompt-enhance/*` → `/prompt-refine/*`（含 `/enhance`、
  `/enhance-stream` 两个端点）。
- 设置存储命名空间 `prompt-enhance` → `prompt-refine`，schema 常量改名为
  `PROMPT_REFINE_NAMESPACE`。
- 默认快捷键 `ctrl+alt+e` → `ctrl+alt+r`，避免与上游版本冲突。
- `dsh.engines.dsh` 由 `>=0.1.1-rc.2 <0.3.0` 放宽为 `>=0.2.2-rc.5`，避免 DSH 升级到
  0.3 后被判不兼容。
- 新增 `upstream` 字段记录来源（包名、仓库、版本、commit、许可证）。
- 删除上游 `.github/workflows`（CI / npm publish）与 `package-lock.json`；本地改用 pnpm。
- 新增 `NOTICE`（Apache-2.0 归属与修改说明）与本 `CHANGELOG.md`；重写两篇 README。
- CSS 类前缀 `dsh-pe-` / `--pe-` 与内部导出名 `ENHANCE_*` 保持不变（纯内部标识，
  不影响安装与路由）。

### 验证

- `pnpm build` 通过，`node --check lib/index.js` / `node --check lib/client.js` 通过。
- `vitest` 全量用例通过。
- 重启 DSH 后逐项验收：✨ 按钮、并排预览、撤销条、`/enhance`、设置页。
