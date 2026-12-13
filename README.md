dsh-prompt-refine
=================

[English](./README.md) | [简体中文](./README.zh-CN.md)

Prompt refinement for the DeepSeek Harness **web GUI**: rewrite the composer draft into a
structured prompt where **goal** and **acceptance criteria** are mandatory and role / boundaries /
output format / steps appear only when implied. By default the plugin first restates what it
understands, you confirm (and may edit) that reading, and only then does it rewrite. Preview the
before/after side by side, then fill the result back into the composer, copy it, or undo.

> **Provenance & license**: this package is a modified fork of
> [rongxingda/dsh-prompt-enhance](https://github.com/rongxingda/dsh-prompt-enhance) `0.3.5`
> (commit `a43a916`), distributed under the Apache License 2.0. Copyright of the upstream work
> belongs to its original author. Besides the plugin identity, defaults and local build setup,
> this fork **rewrites the default template and adds a two-stage confirmation flow** (see
> "Design rationale" below); it is **not** original software. See [NOTICE](./NOTICE) and
> [LICENSE](./LICENSE).

> **Unofficial fork**: this branch is maintained independently and has no affiliation with
> [rongxingda/dsh-prompt-enhance](https://github.com/rongxingda/dsh-prompt-enhance); issues about
> this fork belong to this repository, not the upstream tracker.

## Features

- ✨ button in the composer tool row: rewrites the current draft (or fills a rewritten prompt
  into an empty composer).
- Shortcut `Ctrl+Alt+R` (configurable; kept distinct from upstream's `Ctrl+Alt+E`).
- `/enhance` slash command.
- `v2` template (default): goal + acceptance criteria required; background / boundaries / output
  format / steps only when the draft or context actually needs them.
- Two-stage flow (on by default): restate the goal, the done-criteria and the assumptions first;
  **the confirm panel is editable**, and the rewrite only runs after you confirm (or skip).
- Failure paths stay usable: a failed restate falls back to a direct rewrite with a notice; the
  error panel also offers "rewrite directly".
- A result missing its goal or acceptance block gets a one-line notice (no automatic retry).
- Side-by-side preview with a single-column fallback.
- Fill back, copy, and an undo bar that restores the original draft.
- Refinement goes through the **harness LLM service**: routing is
  "configured provider/model → current session model → host default model", so no API key of your
  own is required.
- Streaming output, optional conversation context, concurrency and rate limits.

## Design rationale: why it works this way

A rewrite is not about prettier wording: it turns intent into an executable contract. Each choice
below states its basis (who said it, what we measured) and the benefit it buys.

### 1. Goal + acceptance criteria are mandatory, the rest is conditional

- **Basis**: Anthropic's December 2026 prompting guide centres on acceptance criteria that an
  outsider can check against the delivered result; xAI's [@poteto](https://x.com/poteto) makes the
  same point (raise the goal, drop vague asks). Measured against the upstream v1 six-section
  template, short drafts mostly produced zero-information filler in the role/steps sections
  ("You are a senior expert…") while diluting the goal and the acceptance criteria.
- **Benefit**: shorter output that reads like a task brief; after fill-back you can judge "done"
  against the criteria instead of a feeling.

### 2. Restate first, rewrite second (default on)

- **Basis**: a rewrite is one model call, and a wrong direction wastes it twice. @poteto's
  practice is "have the model restate the request in its own words before it starts"; Anthropic's
  guide also recommends showing understanding before acting. Measured here, the restate call is a
  small request (~1 s, a few hundred tokens) — far cheaper than a misdirected rewrite.
- **Benefit**: misreadings are caught before you pay; the goal / acceptance / assumptions fields
  are editable, so the rewrite follows your version. Alignment becomes two-way.

### 3. Ban vague emphasis words, keep hard constraints

- **Basis**: Anthropic's guide compares the cost of "boosters" (`IMPORTANT`, `be thorough`, …)
  against their small benefit, and @poteto explicitly argues against emphasis words standing in
  for concrete constraints. `must / must not / do not` are constraints, not emphasis, and stay
  allowed.
- **Benefit**: fewer output tokens for the same meaning; boundaries written as hard constraints
  make scope creep less likely.

### 4. Failure paths must keep going

- **Basis**: the restate step is an aid, not a gate; a model that rejects the request or times out
  must not lock the entry point.
- **Benefit**: a failed restate degrades to a direct rewrite with a notice, and the error panel
  offers "rewrite directly" instead of trapping you in a retry loop that fails the same way.

### 5. Missing blocks are reported, not retried

- **Basis**: an automatic retry costs another call and may still miss the block; whether the
  output is usable is a human call.
- **Benefit**: under the default v2 template, a result without a goal or acceptance block shows a
  one-line notice — no silent pass, no unrequested spend.

### 6. Rewrites go through the harness LLM service

- **Basis**: upstream design and the DSH permission model — the plugin holds no credentials.
- **Benefit**: models and quota are managed by the harness; switching models needs no plugin
  change, and the plugin never touches your API key.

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
`strategyMode` (`replace-default` | `extend-default`), `templateVersion` (`v2` default — goal and
acceptance criteria required; `v1` legacy six-section template), `shortcut` (`ctrl+alt+r`),
`confirmBeforeRewrite` (true; each enhance then costs two calls and the per-minute quota halves),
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
