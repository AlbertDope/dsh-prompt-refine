dsh-prompt-refine
=================

[English](./README.md) | 简体中文

DeepSeek Harness **Web GUI** 的输入框提示词增强插件：把一个潦草的草稿改写成结构化提示词——**目标**和**验收标准**必写，角色 / 边界 / 输出格式 / 步骤按需；默认先复述它理解到的需求，你确认（且可编辑）后再改写。结果先在输入框上方**并排预览**，再决定填充回输入框、复制、或撤销恢复原文。

> **来源与许可证**：本包是基于 [rongxingda/dsh-prompt-enhance](https://github.com/rongxingda/dsh-prompt-enhance) `0.3.5`（commit `a43a916`）的修改版（fork），按 Apache License 2.0 分发。上游版权归原作者所有。本分支除了改插件标识、默认值和本地构建配置，还**重写了改写模板并加了两阶段确认流程**（详见下面的「设计依据」）；本分支**不是原创软件**。完整声明见 [NOTICE](./NOTICE) 与 [LICENSE](./LICENSE)。

> **非官方衍生版**：本分支独立维护，与上游仓库没有隶属关系；本仓库的问题请提到本仓库，上游 issue 只处理上游版本。

## 功能

- 输入框工具行里的 ✨ 按钮，点击即改写当前草稿（无草稿时改写并填充到输入框）。
- 快捷键 `Ctrl+Alt+R`（可在设置里改；默认值已与上游 `Ctrl+Alt+E` 区分）。
- `/enhance` 斜杠命令。
- 改写模板 `v2`（默认）：目标 + 验收标准必写；背景与限制 / 边界 / 输出格式 / 步骤只在草稿或上下文确实需要时出现，不硬凑六段。
- 两阶段流程（默认开）：先复述草稿真正要什么（目标、怎么算做完、我做的假设），**确认页可直接编辑**这三块，确认后才改写；也可以一键跳过。
- 失败路径不卡死：复述失败时自动降级为直接改写并给一行提示；错误面板另有「直接改写」按钮。
- 结果缺「目标」或「验收标准」块时给一行提醒（只提示，不自动重试）。
- 并排预览：左侧原文、右侧改写结果，可切换到单栏会话。
- 一键填充回输入框、复制、撤销（撤销条恢复原文）。
- 改写走**宿主 LLM 服务**：模型路由顺序为「设置页指定的模型对 → 当前会话模型 → 宿主默认模型」，不需要自备 API key。
- 支持流式输出、可选的会话上下文感知（读取最近 N 条消息）、频率与并发限制。

## 设计依据：为什么这样改

改写不是「把话说漂亮」，而是把**意图**变成**可执行的约定**。下面每条都写了依据（谁说的、我们量到了什么）以及它带来的好处。

### 1. 目标 + 验收标准必写，其余按需

- **依据**：Anthropic 官方 2026 年 12 月那篇关于提示词的文章，核心之一就是「验收标准要能被第三方照着判」；xAI 的 [@poteto](https://x.com/poteto)（中文圈常叫她「土豆姐」）讲提示词时也反复强调，先把目标拉高、别用空泛要求。我们拿上游的 v1 六段模板实测，短草稿里「角色」和「步骤」两块经常是零信息的套话（"你是一位资深专家……"），反而把目标和验收标准稀释掉。
- **为什么好用**：输出更短、更像一份可执行的任务书；回填后你能直接照着验收标准判断「做完没有」，而不是凭感觉。

### 2. 默认两阶段：先复述、再改写

- **依据**：改写本身要花一次模型调用；方向错了等于两次都白花。@poteto 的做法是「先让模型用自己的话复述一遍再动手」；Anthropic 的文章也建议让模型先展示理解再执行。我们实测复述这一次是个小请求（约 1 秒档、几百 token），比一次跑偏的改写便宜得多。
- **为什么好用**：跑偏在花钱之前就被拦住；确认页里的目标 / 验收标准 / 假设都能直接改，改完按你的版本改写——「对齐」不再只是单向展示。

### 3. 只禁空泛强调词，保留硬约束

- **依据**：Anthropic 文章里对比过，堆 `IMPORTANT` / `务必` / `be thorough` 这类「增强词」收益很小、成本可观；@poteto 也明确反对用强调词代替具体约束。但 `必须 / 禁止 / 不得 / must not` 是**约束**，不是强调，应该允许。
- **为什么好用**：同样的意思，输出 token 更少；边界写成硬约束后，模型越权（放大范围、动无关文件）的概率更低。

### 4. 失败路径要能继续

- **依据**：两阶段里的复述只是辅助，模型偶发不支持 / 超时，不该把入口卡死。
- **为什么好用**：复述失败自动降级为直接改写，并提示「已按你的草稿直接改写」；错误面板另有「直接改写」按钮，不会在同一个失败点上反复重试。

### 5. 结果缺块只提示、不自动重试

- **依据**：自动重试会再花一次额度，而且可能仍然缺块；该不该用是人的判断。
- **为什么好用**：默认 v2 模板下，结果缺「目标」或「验收标准」时给一行提醒，不替你花钱，也不静默放过不合格的输出。

### 6. 改写走宿主 LLM 服务

- **依据**：沿用上游设计，也符合 DSH 的权限模型——插件不持有密钥。
- **为什么好用**：模型和额度由宿主统一管理，换模型不用改插件；插件本身不接触你的 API key。

## 安装（本地 link 方式）

```powershell
# profile 目录
$profile = "$env:USERPROFILE\.dsh\profiles\desktop"
# 1) 备份 profile 的 package.json / cordis.patch.yml
# 2) dependencies 增加： "dsh-prompt-refine": "link:D:/path/to/dsh-prompt-refine"
# 3) dsh.profile.bundles 增加： "dsh-prompt-refine"
# 4) 安装并重启 DSH
$pnpm = "D:\deepseek\resources\runtime\primary-runtime\dependencies\pnpm\bin\pnpm.cjs"
node $pnpm --dir $profile install
```

link 安装后，源码目录就是生效目录：改 `src/` 后重新 `pnpm build` 并重启 DSH 即可，无需重装。

## 构建与测试

```powershell
$pnpm = "D:\deepseek\resources\runtime\primary-runtime\dependencies\pnpm\bin\pnpm.cjs"
$node = "D:\deepseek\resources\runtime\primary-runtime\dependencies\node\bin\node.exe"
node $pnpm install
node $pnpm build              # tsc -p . && node scripts/build.mjs
node --check lib/index.js
node --check lib/client.js
node $pnpm test               # vitest
```

`lib/client.js` 是打包产物，改客户端代码后只重启不 build 看不到效果。

## 设置项

设置页按插件 id `prompt-refine` 存储（换 id 后旧配置读不到，需要重配）。主要字段：

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 总开关 |
| `provider` / `model` | 空 | 指定模型对；空则按会话模型、宿主默认模型回退 |
| `temperature` | `0.3` | 改写温度 |
| `reasoningEffort` | `off` | `off` / `low` / `high` / `inherit` |
| `maxOutputTokens` | `8192` | 输出上限 |
| `maxInputChars` | `12000` | 输入草稿截断上限 |
| `timeoutMs` | `60000` | 单次请求超时 |
| `systemPrompt` | 空 | 覆盖内置系统提示词 |
| `strategyMode` | `replace-default` | `replace-default` 或 `extend-default` |
| `templateVersion` | `v2` | `v2`（目标 + 验收标准必写）或 `v1`（旧版六段模板，用于回滚对照） |
| `shortcut` | `ctrl+alt+r` | 触发快捷键 |
| `confirmBeforeRewrite` | `true` | 改写前先复述意图并等用户确认；开启后每次增强消耗两次调用，每分钟额度按半数折算 |
| `maxConcurrent` | `2` | 并发上限 |
| `rateLimitPerMinute` | `10` | 每分钟请求上限 |
| `streaming` | `true` | 流式输出 |
| `contextAware` | `true` | 读取最近会话消息作上下文 |
| `contextMaxMessages` | `8` | 上下文消息条数上限 |
| `contextMaxChars` | `4000` | 上下文字符数上限 |

## 路由

- `POST /prompt-refine/enhance`：`{ sessionId?, text, stage?: 'restate', confirmed? }`；带 `stage: 'restate'` 时返回 `{ ok, stage: 'restate', restate: { goal, acceptance, assumptions } }`
- `POST /prompt-refine/enhance-stream`

## 与上游同步

```powershell
git fetch upstream
git log --oneline upstream/main -10   # 看上游新提交
git cherry-pick <commit>              # 按需挑，冲突自理
```

## 许可证

Apache License 2.0。派生自 rongxingda/dsh-prompt-enhance `0.3.5`；必须保留 `LICENSE` 与本文顶部的来源说明，不得声称原创。
