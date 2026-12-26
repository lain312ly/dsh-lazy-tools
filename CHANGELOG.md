# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] — 2026-12-26

### Added

- **`toolbox_why(name)` — why a tool is resident, deferred, adopted, or held.**
  Returns its resident sources (`census` / `default-list` / `config.visible` / `adopted-new-tool`),
  whether this agent currently sees or defers it, its declaration size, the recorded census row
  with thresholds and a verdict, and the adoption state. Registered alongside `toolbox_*`
  (always visible, never deferred itself) because `TOOLBOX` lists the meta tools.
- **Adoption brake (`adoptionBatchLimit`, default `5`, `0` disables).**
  Previously any never-before-seen global tool appearing after startup became resident
  immediately — up to the 32-name `adopted` cap. Today a single install dropping 11 IM tools
  (or a worse burst) adds straight to the resident layer. Now names are collected inside a
  150 ms burst window: a trickle of `<= adoptionBatchLimit` still becomes resident as before,
  but a larger burst is held in `pending` (`toolbox_status.census.pendingNew`, persisted in
  `registry.json` as `pending`). Held tools stay loadable through `toolbox_load` and are
  absorbed by the next non-dry-run `toolbox_census`.
- **`toolbox_status.savings` — declaration-cost accounting.**
  Reports `fullChars` (all non-`run_code` tools of the composition), `initialDeclaredChars`,
  `catalogChars` (actual prompt catalog length), `declaredNowChars` (tools visible to this
  step right now), `activatedChars`, `initialSavedChars` / `initialSavedPercent`, and
  `netSavedChars` (remaining savings after tools have been loaded). Character metric matches
  the census (`JSON.stringify` of the tool definition); no guessed token counts.
  `toolbox_status.census` also gains `pendingNew` and `residentBreakdown`.

### Improved

- **`toolbox_search`: Chinese intent synonyms, user `aliases`, and parameter hints.**
  Queries tokenize CJK runs (full run + 2-grams) as well as ASCII words. A built-in intent
  vocabulary (`读文件` -> `read`/`file`, `定时任务` -> `schedule`/`cron`, `shell` -> `pwsh`/`bash`, …)
  and configurable `aliases: { tool_name: ['keyword', …] }` match tools whose descriptions do
  not contain the query words. Direct matches rank ahead of synonym-only matches; non-tokenizable
  queries return `total: 0` instead of throwing; results include `required` parameter names.
- **`toolbox_load`: `unknownSuggestions` for mistyped names.**
  When a name lands in `unknown`, `unknownSuggestions` offers up to three
  close candidates (prefix / substring / shared prefix / bounded Levenshtein distance) from the tool pool.
## [0.1.10] — 2026-12-19

### Fixed

- **DSH 0.3.0-rc.2 (Desktop 2.0.28-next) compatibility: the plugin silently stopped hiding tools.**
  `ctx.tools.definitions(scope)` no longer exists; the tool service now exposes
  `getAll(scope)`. Every view read threw and was swallowed, so the snapshot and the
  universe stayed empty: `restricted: false`, `agentToolCount: 0`, `composedToolCount: 0`.

  Fix: list tools through `getAll(scope)`, and for a PTC root — whose `getAll()`
  returns only its program entry (`run_code`) — read that root's `bindings(scope)`,
  the registrations programs actually call. `tools.definitions()` is still used as a
  fallback on older hosts.

  Also: DSH 0.3 removed step-time `when` conditions and `tools.executable()`, so
  `gated` is now always empty (`toolbox_load` can no longer answer `platformGated`).
  A PTC-root regression test was added: `npm test` 29 → 30 cases.
## [0.1.9] — 2026-12-12

### Fixed

- **`toolbox_load` could report a tool as activated that the platform then
  refused with `unknown tool`.** Found by the weekly smoke: loading
  `team_task_create` returned `activated: ["team_task_create"]` and grew
  `agentToolCount`, but the very next call failed with
  `Error: unknown tool "team_task_create"`.

  Cause: `ctx.tools.definitions()` lists a registration regardless of its
  step-time `when` condition, while the step admits it only when the owner's
  predicate passes (`tools.executable()` returns undefined for every conditional
  registration without a step's admitted set). The agent-team tools are exactly
  that kind: `{ when: ({ agent }) => enabled(agent) }`. This plugin treated them
  as "composed but hidden", so it advertised them in the prompt catalog, denied
  them, and "activated" them on request.

  Fix: tools whose registration carries a `when` condition are now recognised
  (`state.gated`). They stay hidden like any other non-resident tool, but the
  plugin no longer advertises them: not in `awaiting`, not in the prompt catalog,
  not in `toolbox_search`, and `toolbox_load` answers them through a new
  `platformGated` field with a note that their owner decides. `toolbox_status`
  reports the set as `gated`. A conditional tool you always want can still be
  pinned with `visible`.

## [0.1.8] — 2026-12-05

### Fixed

- **the 0.1.7 adoption rule switched the plugin off.** It treated every global
  tool name that appeared after load as "a plugin you just installed", but MCP
  servers and the CUA driver register their tools *asynchronously, shortly after
  the host comes up*. On this machine one restart adopted 93 names (56 CUA
  tools, 18 Windows-MCP tools, and the rest), the resident layer covered the
  whole surface, the deny list came out empty and `toolbox_status` reported
  `restricted: false` — the plugin hid nothing at all. Found by the weekly check
  on 2026-12-05.

### Changed

- adoption now compares against what earlier runs saw: the record holds
  `known` (global names seen before) and `adopted` (still resident), and only a
  name that appears for the first time *and* was never seen in an earlier run is
  adopted. A server reconnecting on startup is remembered, not adopted.
- the first run only records the baseline — adopting there would classify every
  startup registration as new — so a fresh install starts protecting the moment
  it loads.
- an adopted set larger than 32 names is ignored with a warning, so this failure
  mode cannot silently disable the plugin again.
- the record moved from `adopted.json` to `registry.json` (it carries both sets);
  an existing `adopted.json` is simply ignored and can be deleted.

## [0.1.7] — 2026-11-30

### Changed

- **a plugin installed while DSH runs now puts its tools straight into the
  resident layer** (`newTools: "resident"`, the new default). A tool that was
  just registered has no history, so the census cannot judge it and hiding it
  only costs a load step before the first use. Previously such a tool waited in
  the deferred layer until a monthly census happened to measure it.
- the adopted set is persisted at `$DSH_HOME/lazy-tools/adopted.json` and
  restored on load: after a restart those tools are pre-existing, so nothing
  would re-adopt them and they would silently fall back to deferred.
- once a census measures an adopted name (it was called inside the window) the
  name leaves the adopted set and the census rule takes over; names the
  installation no longer registers are pruned as well.
- only the **global** registry counts as a source of new tools. Tools a preset
  registers in its own scope (`read`/`write`/`pwsh`) appear for the first time in
  every new session, and adopting those would override the census on every
  conversation.
- `newTools: "deferred"` keeps the old hide-first behaviour, and
  `toolbox_status.census` now reports `newTools` and `newToolsPolicy`.

## [0.1.6.1] — 2026-11-27

### Fixed

- **a tool registered by a newly installed plugin now reaches the prompt catalog
  of a session that is already running.** The catalog is frozen per agent (0.1.5.1)
  and a `tools/change` that merely *added* names left the cached text untouched,
  so the new tool was hidden **and** unannounced: the model had no way to learn it
  existed without guessing a `toolbox_search` query. The cache is now dropped when
  the agent's own composition changes — a plugin install, a preset switch, an
  uninstall — while activation still never touches it, so the prompt stays
  byte-identical through `toolbox_load`.

## [0.1.6] — 2026-11-27

### Added

- **the resident layer now calibrates itself from your own usage, once a month.**
  `toolbox_census` counts this machine's `tool/call` and `tool/ptc-dispatch`
  events through DSH's `sessionQuery` service and re-derives which tools stay
  visible: at least `census.minCallsPerDay` calls per day with a schema under
  `census.maxSchemaChars`, or `census.dominantCallsPerDay` calls per day
  whatever the size. The shipped 17-tool list is now only the fallback used
  before the first census.

- **the clock starts when a census finishes, not when the plugin is installed.**
  Each run stamps `lastAt` and the next one is due `lastAt + intervalDays`, so a
  restart cannot postpone it. With no record yet the first run happens
  `census.startDelayMs` after load (30 s), which means a fresh install measures
  before it decides anything. `census.intervalDays` changes the period (1–365
  days); `0` disables automatic runs and leaves `toolbox_census` as the only
  trigger.

- `toolbox_census({dryRun})`, and a `census` block in `toolbox_status`
  (`source`, `lastRunAt`, `nextRunAt`, `measuredDays`, `sessions`, `calls`,
  `residentCount`, `record`).

### Changed

- the census result is persisted at `$DSH_HOME/lazy-tools/census.json` and
  adopted on load, so a restart never rescans; changing a threshold invalidates
  the stored numbers and the next run recomputes under the new rules.
- applying a census rebuilds the restriction of every live agent and unfreezes
  the prompt catalog, so a long-running session sees the new layer instead of
  waiting for its next birth.
- the daily rate is divided by the span the counts actually cover (oldest
  counted event to now, capped at the window), so a machine with three days of
  history is not divided by 30. Measured on the author's machine: 109 sessions,
  10,069 calls, 29.9 days, 3.7 s, resident layer 9 tools.
- `visible` stays additive in every case: a pinned tool is never squeezed out by
  a monthly result. `census.apply: false` records the measurement without
  touching the layer.

## [0.1.5.1] — 2026-11-24

### Fixed

- **The prompt catalog no longer lists tools the session can already call.**
  The section text provider now reads the assembling agent from the assembly
  context the loop passes (`{ agent, scope: agent }`) and builds the list from
  that agent's own composition minus what it has already loaded, instead of the
  process-wide tool universe. The previous text claimed those tools were
  "intentionally absent from your tool list", which was false for any tool this
  session had activated — and the list also carried names that another preset
  mounted and this session could never load.

- **The catalog is frozen per agent at its first assembly.** DSH keeps a changed
  system prompt by appending the whole re-rendered prompt to the history, so a
  list that shrank after every `toolbox_load` would have cost one full prompt
  copy per activation. A tool loaded later stays in the list, and `toolbox_load`
  answers `alreadyAvailable` for it.

### Added

- an assembly that names no agent the plugin has seen (a bare `assemble()`,
  another plugin's scope) gets its own hedged installation list, which claims
  nothing about the current tool list.
- `docs/MAINTENANCE.md` records each weekly availability check; it is excluded
  from the published bundle (`files: "!docs/MAINTENANCE.md"`), and
  `npm run check` now understands exclusion entries instead of failing on them.

## [0.1.5] — 2026-11-18

### Added

- the two helper scripts now ship with the bundle: `scripts/tool-census.py` and
  `scripts/verify-session-tools.py` are in `files`, so a bundle installed from a
  Git tag contains them at
  `~/.dsh/profiles/<profile>/node_modules/dsh-lazy-tools/scripts/` instead of
  existing only in a checkout.

### Changed

- documented the census where users actually look for it: README now shows a real
  30-day output excerpt, the full flag table, the read-only/privacy note, and the
  installed-bundle path; `docs/DETAIL.*.md` gained the same flag table.
- the locale descriptions no longer claim "only newly created agents are
  affected" — they match 0.1.2's load-time re-attach.

## [0.1.4] — 2026-11-18

### Changed

- **GitHub tags are the only distribution channel.** The 0.1.3 packaging work
  made the package publishable, but the first `npm publish` was rejected with
  HTTP 403 — the account requires a second factor (`--otp`) or a granular token
  with 2FA bypass, and the author decided not to publish to npm. `private` is
  back, the install snippets point at the GitHub tag, and the README's publish
  section now describes the tag flow instead of npm.

## [0.1.3] — 2026-11-18

### Fixed

- **`toolbox_status.visible` no longer reports tools the step cannot call.** It
  filtered the resident layer by `pool` — the agent's composition, or the
  process-wide universe when no state existed yet — instead of by the callable
  view. In a `minimal` session it claimed 16 resident tools (`read`, `write`,
  `edit`, …) while the request header declared 17 names, 14 of which that preset
  could never call. Filtering by the live view also covers stacked restrictions:
  a resident tool hidden by another plugin is no longer reported visible, and
  `visible` is now a subset of the callable surface by construction.

### Added

- test: `status visible lists only the tools the step can actually call`, which
  asserts `visible ⊆ callable` and `awaiting ∩ callable = ∅` (nine tests total).

### Changed

- Packaging is publishable: `private` removed from `package.json` and the
  repository/homepage/bugs URLs point at `github.com/lain312ly/dsh-lazy-tools`.
  `dsh-lazy-tools` was unused on the public npm registry, so the README install
  section now lists `dsh-lazy-tools@<version>` as the first target and documents
  `npm publish` (`npm pack --dry-run` shows the 12-file / 30.8 kB tarball).

## [0.1.2] — 2026-11-18

### Fixed

- **A plugin reload no longer leaves open sessions unrestricted.** Every
  restriction is destroyed when the plugin unloads, and `agent/created` never
  fires again for agents that were already live, so an updated or hot-reloaded
  plugin used to leave those sessions with the full tool surface and no lazy
  loading at all — until their first `toolbox_*` call made the state appear.
  On load the plugin now walks `ctx.agents.list()` and re-applies the
  restriction to every live agent. Observed in a manual `minimal` session
  (`toolbox_status` first reported `restricted: false`, `composedToolCount: 106`
  — the process-wide universe — then flipped to `restricted: true` and
  `composedToolCount: 21` after one load call).
- **`toolbox_search` / `toolbox_status` / `toolbox_load` self-heal a missing
  state.** When an agent is seen for the first time outside `agent/created`, the
  first `toolbox_*` call now applies the restriction before answering, instead
  of answering from the process-wide universe: search no longer offers tools
  that `toolbox_load` then reports as `unavailable`.

### Added

- `test/lazy-tools.test.mjs` grows to eight tests: the load-time sweep over
  existing agents, and search self-healing for an agent the plugin never saw.

## [0.1.1] — 2026-11-18

### Fixed

- **`toolbox_load` no longer "activates" tools the agent never had.** It used to
  consult the process-wide tool universe, which accumulates tools observed from
  every session and the global registry. In a `minimal` session it reported
  `activated: ["subagent"]` for a preset that mounts no `subagent`, and the very
  next call failed with `unknown tool "subagent"` (`ToolNotFoundError`) — 15 such
  failures in one 40-step session. Loads now decide against the calling agent's
  own composed tool set (read with the restriction lifted), report
  `unavailable` for names mounted by another preset, and leave the tool table
  untouched for them.
- **`toolbox_search` matches multi-word queries.** It compared the whole query as
  one substring, so `"web search"`, `"spawn subagent"` or any sentence returned
  `total: 0`. Queries are now tokenised on non-word characters and ranked with
  name hits before description hits.
- **Recompositions drop stale activations.** Switching a session to a preset that
  no longer mounts an activated tool now removes it from the activation set and
  reports it in `toolbox_status.dropped`, instead of leaving a phantom entry.

### Added

- `toolbox_search` results stay inside the calling agent's composition, so a
  preset never advertises another preset's tools.
- `toolbox_status` reports `composedToolCount` (the agent's own surface) and
  `dropped` (activations removed by the last recomposition).
- `test/lazy-tools.test.mjs`: six behavioural tests with an in-memory harness
  (`npm test`), covering hiding, activation, the unavailable bucket, tokenised
  search, cross-preset isolation and preset-switch cleanup.

## [0.1.0] — 2026-11-18

First public release.

### Added

- Bundle `dsh-lazy-tools` with a Loader patch that inserts the `lazy-tools` row;
  enabling the bundle is enough, no profile-level configuration is required.
- Per-agent progressive tool disclosure: `agent/created` snapshots the agent's
  own tool view and hides every non-resident tool with
  `agent.ctx.tools.restrict({ deny })`. A deny-list is used instead of an
  allow-list because preset core tools (`read`, `write`, `pwsh`, ...) are
  registered in the preset scope and are absent from the global registry view.
- `toolbox_search(query, limit?)` — name/description search over installed but
  unloaded tools.
- `toolbox_load(names[])` — activates tools for the calling agent and returns a
  parameter digest so the next step can call them directly.
- `toolbox_status()` — diagnostics: provider/model, route `toolUpdate`
  capability, resident/activated/awaiting tool lists, restriction state.
- Compact deferred-tool catalog as a system prompt section (order `3150`), so
  the model knows hidden tools exist without shipping their schemas.
- Resume support: activation state is derived from `session.toolHistory()`
  instead of being persisted; `resumePreserve` keeps tools declared earlier in
  the same session callable after a resume or fork.
- Cleanup on plugin unload: every per-agent restriction is released with
  `ctx.effect`.
- `scripts/check-package.mjs` — dependency-free manifest/asset validator, run by
  `npm run check` and by CI.
- `scripts/tool-census.py` — reads your own session logs and suggests a `visible`
  list from real call frequency and schema size, because the shipped resident
  layer reflects one machine's usage.
- `scripts/verify-session-tools.py` — reads zstd session logs and asserts the
  first `request/header` stayed small while a `tool_addition` block appeared.

### Measured

- Baseline session: 42 tools / 39,429 characters in the first `request/header`.
- Enabled, linked install: 18 tools / 14,496 characters (16 resident + 3 toolbox
  tools; `exit_plan_mode` is registered by the preset right after the first
  request), about 24 hidden tools.
- Route capability observed on this installation: `toolUpdate: "addition-only"`;
  `toolbox_load` produces a `developer/message` carrying `tool-addition`.
- Disable/enable regression: disabling restores 41 tools / 38,941 characters.

### Known limitations

- Only agents created after activation are restricted; pre-existing sessions
  keep the full surface until reopened in a new conversation.
- Tools that an agent registers in its own scope cannot be named by
  `tools.restrict()` and are therefore never hidden (intentional safety bound).
- `addition-only` routes discard `tool_removal`: a loaded tool cannot be hidden again inside the same session
  (no in-session unload). Disabling or removing the bundle is always possible and restores the full surface for new
  sessions.
- Combined with other plugins that also call `tools.restrict`, restrictions
  intersect and may over-hide.
