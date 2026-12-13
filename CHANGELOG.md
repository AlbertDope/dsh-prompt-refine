# 变更记录

本文件只记录本 fork（`dsh-prompt-refine`）自身的变更；上游 `dsh-prompt-enhance` 的历史见
`docs/` 下随仓库保留的 release notes 与上游仓库。

## 0.2.2 — 2026-12-13

- 适配 DSH 0.3.0-rc.1：实测宿主侧该行以 active 加载（plugin row `include:prompt-refine`）。
- `engines.dsh` 放宽为 `>=0.2.2-rc.5 <0.4.0`：0.2.1 里写的 `<0.3.0` 按 semver 预发布规则不覆盖 `0.3.0-rc.1`，正式 0.3.0 上线时会被拒载。

## 0.2.1 — 2026-12-12

- 确认面板的三块内容（目标 / 验收标准 / 假设）改为可编辑，假设可增删；确认后按编辑后的副本改写。
- 复述失败不再卡死：自动降级为直接改写，面板顶部给一行提示；错误面板另给「直接改写」按钮。
- 确认阶段也会提示「草稿已改动」（此前只在结果阶段提示）。
- 放开约束动词：`必须` / `禁止` / `不得` / `must not` 可用于边界块；只禁止 `务必`、`一定要`、`IMPORTANT`、`高质量` 这类空泛强调词。
- v2 默认模板的结果若缺少「目标」或「验收标准」块，结果面板显示提醒（不自动重试）。
- 设置页说明补充：开启「先复述再改写」后每次增强消耗两次模型调用，每分钟额度按半数折算。
- `engines.dsh` 收窄为 `>=0.2.2-rc.5 <0.3.0`：DSH 升到 0.3 时会明确拒绝加载，而不是静默半残。

## 0.2.0 — 2026-12-11

按「土豆姐 / Anthropic 实测」结论重写模板，并加入「先复述、确认后再改写」的两阶段流程。

### 变更

- 默认模板（`strategyMode: replace-default`）换成 v2：只保留「这件事/做到什么算成功/边界」三类信息，
  不再固定编造角色与多余步骤；`templateVersion` 设置「默认（v2）」/「旧版（v1）」可切回原模板。
- v2 输出强制带标签块：`目标` 与 `验收标准` 必写，`背景与限制` / `边界` / `输出格式` / `步骤` 只在有内容时出现，
  空块与空标题一律省略（2026-12-11 二次修正：无标签的自由段落会被模型写成散文，用户无法快速核对）。
- 新增「先复述再改写」阶段：复述草稿的真实意图，列出验收标准与假设，用户确认（或跳过）后才真正改写；
  设置项 `confirmBeforeRewrite`，默认开。复述结果会作为改写阶段的已知前提一起下发。
- 新增 `POST /prompt-refine/enhance` 两阶段协议：`stage: 'restate'` 返回
  `{ goal, acceptance, assumptions }`，改写请求可带 `confirmed` 携带已确认的摘要。
- 面板新增确认态：显示「这件事」「做到什么算成功」「我做的假设」与「确认并改写 / 跳过确认」按钮。
- 设置面板新增「改写前先复述确认」「提示词模板版本」两项；`prompt-refine:settings` 载荷增加
  `confirmBeforeRewrite`、`templateVersion`。
- 测试：263 个用例（24 个文件）全绿，新增复述协议、确认阶段与模板版本的覆盖。

### 已知

- 分组字段（目标 / 验收 / 边界三段格式）不是本次版本的目标，等验证完这一版再决定。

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
