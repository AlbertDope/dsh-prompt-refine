dsh-prompt-refine
=================

[English](./README.md) | 简体中文

DeepSeek Harness **Web GUI** 的输入框提示词增强插件：把一个潦草的草稿改写成结构化提示词（角色、目标、步骤、输出格式、验收标准、边界），先在输入框上方**并排预览**改写前后的效果，再决定填充回输入框、复制、或撤销恢复原文。

> **来源与许可证**：本包是基于 [rongxingda/dsh-prompt-enhance](https://github.com/rongxingda/dsh-prompt-enhance) `0.3.5`（commit `a43a916`）的修改版（fork），按 Apache License 2.0 分发。上游版权归原作者所有，本分支只改插件标识、默认值与本地维护所需的构建配置，**不是原创软件**。完整声明见 [NOTICE](./NOTICE) 与 [LICENSE](./LICENSE)。

## 功能

- 输入框工具行里的 ✨ 按钮，点击即改写当前草稿（无草稿时改写并填充到输入框）。
- 快捷键 `Ctrl+Alt+R`（可在设置里改；默认值已与上游 `Ctrl+Alt+E` 区分）。
- `/enhance` 斜杠命令。
- 并排预览：左侧原文、右侧改写结果，可切换到单栏会话。
- 一键填充回输入框、复制、撤销（撤销条恢复原文）。
- 改写走**宿主 LLM 服务**：模型路由顺序为「设置页指定的模型对 → 当前会话模型 → 宿主默认模型」，不需要自备 API key。
- 支持流式输出、可选的会话上下文感知（读取最近 N 条消息）、频率与并发限制。
- 两阶段流程（默认开）：先复述草稿真正要什么（这件事、做到什么算成功、我做的假设），确认或跳过后才改写。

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
| `templateVersion` | `v2` | `v2`（新模板，默认）或 `v1`（旧版模板） |
| `shortcut` | `ctrl+alt+r` | 触发快捷键 |
| `confirmBeforeRewrite` | `true` | 改写前先复述意图并等用户确认 |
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
