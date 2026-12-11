dsh-prompt-refine
=================

[English](./README.md) | [简体中文](./README.zh-CN.md)

Prompt refinement for the DeepSeek Harness **web GUI**: rewrite the composer draft into a
well-structured prompt (role, goal, steps, output format, acceptance criteria, boundaries),
preview the before/after side by side, then fill the result back into the composer, copy it,
or undo back to the original draft.

> **Provenance & license**: this package is a modified fork of
> [rongxingda/dsh-prompt-enhance](https://github.com/rongxingda/dsh-prompt-enhance) `0.3.5`
> (commit `a43a916`), distributed under the Apache License 2.0. Copyright of the upstream work
> belongs to its original author. This fork only changes the plugin identity, defaults and the
> local build setup; it is **not** original software. See [NOTICE](./NOTICE) and [LICENSE](./LICENSE).

## Features

- ✨ button in the composer tool row: rewrites the current draft (or fills a rewritten prompt
  into an empty composer).
- Shortcut `Ctrl+Alt+R` (configurable; kept distinct from upstream's `Ctrl+Alt+E`).
- `/enhance` slash command.
- Side-by-side preview: original draft on the left, rewritten prompt on the right, with a
  single-column fallback.
- Fill back, copy, and an undo bar that restores the original draft.
- Refinement goes through the **harness LLM service**: model routing order is
  "configured provider/model → current session model → host default model", so no API key of
  your own is required.
- Streaming output, optional conversation context, concurrency and rate limits.
- Two-stage flow (on by default): the plugin first restates what the draft really asks for —
  goal, acceptance criteria and its assumptions — and only rewrites after you confirm (or skip).

## Install (local `link:`)

```powershell
$profile = "$env:USERPROFILE\.dsh\profiles\desktop"
# 1) back up the profile's package.json / cordis.patch.yml
# 2) add to dependencies: "dsh-prompt-refine": "link:D:/path/to/dsh-prompt-refine"
# 3) add to dsh.profile.bundles: "dsh-prompt-refine"
# 4) install and restart DSH
$pnpm = "D:\deepseek\resources\runtime\primary-runtime\dependencies\pnpm\bin\pnpm.cjs"
node $pnpm --dir $profile install
```

With a `link:` install the source directory is the live directory: rebuild and restart DSH to
pick up changes.

## Build & test

```powershell
$pnpm = "D:\deepseek\resources\runtime\primary-runtime\dependencies\pnpm\bin\pnpm.cjs"
$node = "D:\deepseek\resources\runtime\primary-runtime\dependencies\node\bin\node.exe"
node $pnpm install
node $pnpm build              # tsc -p . && node scripts/build.mjs
node --check lib/index.js
node --check lib/client.js
node $pnpm test               # vitest
```

`lib/client.js` is a bundle: a restart without a build shows no client-side change.

## Settings

Stored under the plugin id `prompt-refine` (a different id means old settings are not read).
Fields: `enabled`, `provider`, `model`, `temperature` (0.3), `reasoningEffort` (`off`),
`maxOutputTokens` (8192), `maxInputChars` (12000), `timeoutMs` (60000), `systemPrompt`,
`strategyMode` (`replace-default` | `extend-default`), `templateVersion` (`v2` default, `v1` legacy),
`shortcut` (`ctrl+alt+r`), `confirmBeforeRewrite` (true),
`maxConcurrent` (2), `rateLimitPerMinute` (10), `streaming`, `contextAware`,
`contextMaxMessages` (8), `contextMaxChars` (4000).

## Routes

- `POST /prompt-refine/enhance` — `{ sessionId?, text, stage?: 'restate', confirmed? }`;
  `stage: 'restate'` answers `{ ok, stage: 'restate', restate: { goal, acceptance, assumptions } }`.
- `POST /prompt-refine/enhance-stream`

## Upstream sync

```powershell
git fetch upstream
git log --oneline upstream/main -10
git cherry-pick <commit>
```

## License

Apache License 2.0. Forked from rongxingda/dsh-prompt-enhance `0.3.5`; keep `LICENSE` and the
provenance note above intact, and do not present this as original work.
