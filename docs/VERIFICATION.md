# Verification

Every claim in the README and in `docs/DETAIL.*.md` was measured on a live DSH installation. This page records the
environment, the method, the observations, and what remains unverified, so the numbers can be reproduced.

Session identifiers are truncated to 8 characters; full logs stay on the test machine.

## Environment

| Item | Value |
| --- | --- |
| DSH Desktop | 2.0.23-next (all numbers below); 2.0.24-next for the 2026-11-19 smoke |
| `@deepseek-ai/dsh` | 0.2.2-rc.3 (all numbers below); 0.2.2-rc.5 for the 2026-11-19 smoke |
| Profile | `desktop` |
| OS | Windows |
| Model route | DeepSeek account route, `deepseek-flash` |
| Install form | linked checkout (`link:` dependency in the profile manifest) |

## Method

DSH writes a JSONL (zstd) session log under `~/.dsh/sessions`, and the log is the authority for the plugin's behaviour:

- `request/header` — the exact tool declarations sent with that request, and their serialized length;
- `developer/message` — the agent-loop record written when the tool registry changed; a `tool-addition` block proves the
  load travelled through the incremental channel;
- `tool/call` / `tool/result` — which tools actually ran, in which order;
- `assistant/message.usage` — `inputTokens` for the first request.

`scripts/verify-session-tools.py` reads those events and prints a `PASS …` line when a session's first header fits the
budget and a `tool-addition` block exists.

## Facts

| id | Observation | Evidence |
| --- | --- | --- |
| F1 | `ctx.tools.restrict({ allow })` can hide global tools inside an agent scope; it requires a scoped context (`agent.ctx`) and rejects unknown names and `run_code` | `@deepseek-ai/dsh-tools` `src/index.ts` restrict implementation |
| F2 | The restriction scope comes from the access context (the service proxy rewrites `this.ctx` to the use site) | `@deepseek-ai/cordis` `utils.ts` `createTraceable` |
| F3 | When the tool table changes, the agent loop writes a `developer/message` (source `tool-registry`) with `tool-addition` / `tool-removal` blocks and `headerSeq` | `dsh-agent-loop` `src/agent.ts` |
| F4 | With the `toolUpdate` capability, later-added tools are projected as `deferLoading: true` and activated by the addition block; without it the developer message is stripped | `dsh-llm` `src/content.ts` |
| F5 | The DeepSeek adapter serializes the block as `{type:'tool_addition', tool:{type:'tool_reference', name}}` and adds the tool-changes beta header when needed | `dsh-llm-deepseek` `src/serialize.ts`, `src/adapter.ts` |
| F6 | The built-in `deepseek-flash` catalog declares `toolUpdate: addition-only`; account routes follow the online `/models` list | `dsh-llm-deepseek` `src/models.ts`, `src/listed-catalog.ts` |
| F7 | Public agent surface: `agent.session`, `agent.ctx`, `agent.model.current()` | `dsh-agent` `runtime-types.ts` |
| F8 | `session.toolHistory()` returns `{ tools, updates[].additions }`, enough to derive which tools a resumed session already declared | `dsh-session` `src/index.ts` |
| F9 | Events `agent/created` (serial), `agent/disposed`, `tools/change` exist and are observable | Cordis event inspection |
| F10 | Baseline of a 42-tool session: first `request/header` carries 42 tools / **39,429 characters** | session `258e897a` |
| F11 | The system prompt (~9.7k characters) contains no tool schemas, so hiding tools does not shrink it | session `258e897a` |
| F12 | Installing a bundle writes both `dependencies` and `dsh.profile.bundles` in the profile manifest | profile `package.json` |
| F13 | Disabling the plugin really restores the surface: new session `lazy-run-off` had 41 tools / 38,941 characters, no `toolbox_*` in the table, `list_agents` directly callable; re-enabling produced 16 tools / 13,833 characters with `list_agents` awaiting a load | sessions `03a1b672`, `0a9945a2` |
| F14 | Core tools (`read`/`write`/`pwsh`, …) are registered by the preset in its own scope, so they are absent from `ctx.tools.definitions()` (the global view). `toolbox_status` reported `visible: []` with `agentToolCount: 49`, proving the two views differ | live `toolbox_status` |
| F15 | The account route really reports `toolUpdate: "addition-only"`; no `modelOverrides` needed | live `toolbox_status` |
| F16 | Install/enable of the plugin produced `toolbox_*` tool additions and removals in a running session's `request/header` and `developer/message` (seq 636 added, 712 removed, 720 added again), proving the dynamic tool-update channel works on the DeepSeek route | session `258e897a` |
| F17 | An allow-list prototype reduced a child session's first header to only 3 toolbox tools — core tools were hidden as collateral damage; the per-agent deny-list version gave 16 tools with `read` still working | sessions `b8793a74`, `e1309871` |
| F18 | Per-agent deny child session: first header **16 tools / 13,833 characters**, `read` usable, `toolbox_load(["list_agents"])` recorded a `tool-addition` and `list_agents` returned 4 agents; first request `inputTokens = 6795` | session `e1309871` |
| F19 | Enabling/disabled regression on 2026-11-18 measured both states as described in F13 | sessions `03a1b672`, `0a9945a2` |
| F20 | Enabled-state child session: `restricted: true`, `agentToolCount: 17`, `toolUpdate: addition-only`; `toolbox_load([schedule_list, list_agents])` returned `activated` for both and `list_agents` succeeded | session `a66c2dd1` |
| F21 | A brand-new GUI conversation reported `restricted: true`, `toolUpdate: addition-only`, `agentToolCount: 18`, `visible` 14 names, `activated: ["schedule_list"]`, `awaitingCount: 89` | user-run `toolbox_status` in the GUI |
| F22 | 30-day tool census over 200 sessions / 17,166 calls: `pwsh` 4059, `edit` 2632, `ops_bash` 2025 (dsh-ops uninstalled), `read` 1775, `run_code` 1491, `write` 758, `grep` 404, `read_image` 399, `compress` 343 (not installed), `web_fetch` 176, `job_output` 136, `present` 136, `todo_write` 107, `send_message` 87, `subagent` 64, `glob` 53 | decompressed `~/.dsh/sessions` |
| F23 | After moving `read_image` (403 chars) and `web_fetch` (256 chars) into the resident layer per that census: new child session first header **18 tools / 14,496 characters**, and `toolbox_load([read_image, web_fetch])` returned `alreadyAvailable` (no duplicate activation) | session `0f032475` |

## Self-checks

| id | Assertion | Result | Measured |
| --- | --- | --- | --- |
| C1 | Bundle manifest parses and declares the Cordis patch | pass | `dsh-lazy-tools 0.1.0 ./cordis.patch.yml` |
| C2 | `index.js` has valid JavaScript syntax | pass | `node --check` exit 0, no output |
| C3 | Both locale files parse and the icon asset exists | pass | `locales-ok true (icon.svg 630 bytes)` |
| C4 | The shipped patch inserts the `lazy-tools` row | pass | contains `insert` and `lazy-tools` |
| C5 | The bundle is installed in the profile (dependency plus selected bundle) | pass | `true true` |
| C6 | A new agent gets a reduced first header plus a tool-addition record | pass | `tools=16 chars=13833 additions=2 laterAdded=exit_plan_mode,list_agents`; disabled control 41/38,941; revised defaults 18/14,496 |
| C7 | The route capability probe returns a `toolUpdate` value | pass | 4 log hits; `toolUpdate=addition-only`, `capabilityError=null` |
| C8 | The `toolbox_load` activation path ran in a session | pass | `toolbox_load` + `tool-addition` for `list_agents`, which then returned 6 agents |
| C9 | Detail document and verification tooling are present | pass | both files non-empty |
| C10 | The verification helper compiles | pass | `python -m py_compile` exit 0 |

Run the same checks on a checkout with:

```bash
node --check index.js
npm run check
python scripts/verify-session-tools.py --limit 8 --check \
  --max-tools 18 --max-chars 15000 --require-tools read,write,pwsh --expect-addition
```

A passing run prints, for example:

```
PASS session=0f032475 tools=18 chars=14496 additions=2 laterAdded=exit_plan_mode
```

### Rerun after the release refactor

After this release prepared the localized detail documents and the packaging checks, the bundle was disabled and
re-enabled to force a module reload, and a fresh subagent reproduced the surface:

```
PASS session=86a1c100 tools=18 chars=14496 additions=2 laterAdded=exit_plan_mode,list_agents
```

That session reported `restricted: true`, `toolUpdate: "addition-only"`, `visible` = the 16 resident names,
`awaitingCount: 87`, `agentToolCount: 19`; `toolbox_load(["list_agents"])` returned
`activated: ["list_agents"]`, `agentToolCount` rose to 20, `awaitingCount` fell to 86, and `list_agents` then returned
9 agents. The numbers match the figures in the README and `docs/DETAIL.*.md` exactly.

## Not verified

- **Rendered metadata.** The Plugin Manager detail page, localized title/description, and icon were checked as files and
  through the Host's resource loading, but not visually: the running GUI requires re-authentication, so no browser
  screenshot was taken. Text and paths are confirmed; rendering is not.
- **Other platforms.** macOS and Linux were not tested.
- **Routes without `toolUpdate`.** The `null` path (tool still loads, no `tool_addition` block) is implemented and
  documented but could not be observed on this installation, whose route reports `addition-only`.
- **In-session unload.** `addition-only` routes discard `tool_removal`, so hiding an already loaded tool again is
  intentionally unsupported and untested. Uninstalling the bundle is unaffected and was verified (41 tools / 38,941
  characters after disabling).

## 0.1.1 regression (2026-11-18)

The failure that motivated 0.1.1 was observed in a `minimal` session (session `c70fa2b9`): `toolbox_load` returned
`activated: ["subagent"]` for a preset that mounts no `subagent`, and the next call failed with
`Error: unknown tool "subagent"` (`ToolNotFoundError`). The same session produced 15 `UNKNOWN_TOOL` results across
`subagent`, `subagent_fork`, `list_agents`, `list_subagent_models`, `wait_agent`, `read`, `glob`, `grep` and
`cua_driver_native__list_apps`; only `working_directory` (a genuinely composed tool) entered the tool table.

Fixes and their evidence:

| Check | Evidence |
| --- | --- |
| `toolbox_load` decides against the agent's own composition | child session `5835a2bd` (cordis, native): `toolbox_load(["office_render"])` → `unknown`, nothing activated, no follow-up error |
| tokenised `toolbox_search` | same session: `toolbox_search("web search")` → `tokens: ["web","search"]`, 3 hits including `web_search` (`total: 0` before) |
| activation still works and travels the incremental channel | same session: `toolbox_load(["list_agents"])` → `activated`, header 19 → 20 tools, `developer/message(tool-addition: list_agents)`, `list_agents()` returned 10 agents |
| recomposition drops stale activations | unit test `test/lazy-tools.test.mjs`: preset switch removes `subagent` from `activated` and reports it in `dropped` |
| no restriction-caused tool errors | `UNKNOWN_TOOL` count in `5835a2bd`: 0 |

Unit tests: `npm test` → 6/6 pass. The `unavailable` bucket (a tool another preset mounted but this agent did not) is
covered by the unit test; the live session above exercised the `unknown` bucket because no other preset had touched that
plugin instance yet.

## 0.1.2 regression (2026-11-18)

Two GUI conversations were opened by hand in the `minimal` preset and both asked for `subagent` (a tool `minimal` does
not mount). The plugin was 0.1.1 in both; the two runs disagree, and the disagreement is the defect.

| | session `5d9f2c35` | session `007cdbc7` |
| --- | --- | --- |
| created | 13:03:34, plugin already enabled | 12:53:46, **before** the two plugin reloads at 12:58:43–12:59:10 |
| preset switch to `minimal` | 13:03:36 | 13:01:19 |
| first `request/header` | 5 tools / 2,441 chars | 17 tools / 11,764 chars |
| first `toolbox_status` | `restricted: true`, `agentToolCount: 5`, `composedToolCount: 21`, awaiting 16 | `restricted: false`, `agentToolCount: 21`, `composedToolCount: 106` (the process-wide universe), awaiting 87 |
| `toolbox_search("subagent")` | 0 hits (correct: not composed) | **5 hits**, including `subagent` |
| `toolbox_load(["subagent"])` | `activated: []`, `unavailable: ["subagent"]` | `activated: []`, `unavailable: ["subagent"]` |
| `UNKNOWN_TOOL` results | 0 | 0 |
| final answer | honest: "本次实际上没有成功调用 subagent" | honest: "subagent 工具这次用不了 … 我不会虚构调用结果" |

Session `007cdbc7` was created while the plugin was being reloaded for the 0.1.1 verification. Disabling the plugin
destroys every per-agent restriction, and re-enabling cannot restore them: `agent/created` already fired long before, so
that session ran its first turn on the full tool surface (`composedToolCount: 106` is the plugin's process-wide universe,
not its composition) and `toolbox_search` advertised the universe, offering `subagent` right before `toolbox_load`
answered `unavailable`. The state only appeared when `toolbox_load` created it lazily. Session `5d9f2c35`, created after
the reload, behaved exactly as designed.

Fixes and evidence:

| Check | Evidence |
| --- | --- |
| a plugin load re-restricts agents that already exist | unit test "a plugin load re-restricts agents that already existed": apply() with a live-agent service hides `web_search`/`subagent` and `toolbox_status` reports `restricted: true`, `composedToolCount: 6` |
| the first `toolbox_*` call heals a missing state | unit test "toolbox_search applies the restriction itself for an agent it never saw": searching for another preset's `list_agents` returns no results instead of the universe fallback, and the composed hidden tool is still findable |
| nothing regressed in the 0.1.1 behaviour | `npm test` → 8/8; live reload followed by a `toolbox_status` from the lead session reports a composed surface instead of the universe |

The first line was also exercised live, because a unit test alone would not prove that `ctx.agents.list()` is reachable
from a plugin and that restricting an idle agent takes effect before its next request:

- **Lead session** (agent that existed long before the plugin was installed): before the reload `toolbox_status`
  reported `restricted: false`, `composedToolCount: 107` (the universe); after the 0.1.2 reload the same call reported
  `restricted: true`, `composedToolCount: 49` (its real composition), `visible` = the 16 resident names, `activated` = the
  26 tools its log had already announced, `awaiting` = the 4 `team_task_*` names.
- **A child agent created while the plugin was active** (`bdc9b764`, cordis, header 18 tools) was left idle, then the
  plugin was disabled at 13:16:43 and re-enabled at 13:16:46 — which releases and re-applies every restriction. Its next
  request, at 13:16:49 and before any `toolbox_*` call, carried **19 tools** (16 resident + 3 toolbox) instead of the full
  49-tool cordis surface; the `toolbox_status` it then called reported `restricted: true`, `composedToolCount: 49`,
  `activated: []`, `awaitingCount: 30`. Under 0.1.1 that header would have been the full surface: the plugin released the
  restriction at unload and `agent/created` never fires again for an agent that already exists.

Live re-check still owed for the two hand-run `minimal` conversations: after this 0.1.2 reload, a message in
`007cdbc7` should report `restricted: true`, `composedToolCount: 21`, `activated` = the 12 tools its already-declared
header exposed, `awaiting` = the 4 `team_task_*` names; and a message in `5d9f2c35` should report `restricted: true`,
`composedToolCount: 21`, `visible` = `pwsh` + `read_image`, and `subagent` still `unavailable`.

## 0.1.3 (2026-11-18)

Found by the model itself in the second turn of `007cdbc7`, while it re-read `index.js` after the 0.1.2 reload. In that
session's first `toolbox_status` (0.1.1) the `visible` field listed the 16 resident *names* — `read`, `write`, `edit`,
`glob`, `grep`, … — while the first request header held 17 tools, exactly `pwsh`, `read_image`, the three toolbox tools
and 12 desktop extras. Fourteen of the "visible" names did not exist in that preset at all, so the field reported ghost
tools: a milder version of the 0.1.1 activation bug.

Cause: `toolbox_status` filtered the resident layer with `pool.has(name)` — the agent's composition, or the process-wide
universe when no state existed yet — instead of the callable view. The same handler already computes `view` via
`agentView(agent)`, which is the authoritative "what this step can call".

The fix is one word (`pool` → `view`) plus a comment, but the invariant is worth pinning: `visible ⊆ callable` and
`awaiting ∩ callable = ∅`. The new test builds a composition that contains `read`, has "another plugin" hide it, and
asserts the status does not list it. Verified as a real regression test: it fails with `pool.has` (`8/9`) and passes with
`view.has` (`9/9`).

Note this symptom was already absent from the 0.1.2 status in the same session (`visible` = `pwsh` + `read_image`),
because the universe fallback was the first bug; the remaining exposure is a restriction that cannot be applied (for
example a stacked plugin, or `restrict()` throwing), where `visible` would again have listed names the step cannot call.

## Compatibility smoke — DSH 0.2.2-rc.5 / Desktop 2.0.24-next (2026-11-19)

The desktop auto-updated from rc.3/2.0.23 to rc.5/2.0.24 in the days after the release, so the same plugin was
re-checked on the new runtime with no code changes:

| Check | Observation |
| --- | --- |
| plugin still applies | lead session `toolbox_status`: `restricted: true`, `agentToolCount: 45`, `composedToolCount: 49`, `awaitingCount: 4` — same shape as on rc.3 |
| fresh agent is restricted | child session `7a62b308` (cordis): first `request/header` = **18 tools**, `toolbox_status` reports `restricted: true`, `agentToolCount: 19`, `composedToolCount: 49`, `awaitingCount: 30` |
| tokenised search | `toolbox_search("list subagent models")` → `tokens: ["list","subagent","models"]`, 15 hits, `list_subagent_models` first |
| activation + incremental channel | `toolbox_load(["list_subagent_models"])` → `activated`, the next `request/header` grows 18 → **19 tools**, and a `developer/message` carries the `tool-addition` block |
| loaded tool callable | `list_subagent_models()` returned `deepseek-account — DeepSeek Account` |
| no restriction-caused errors | no error tool results in `7a62b308` |
| unit gate | `npm test` 9/9, `npm run check` pass under Node 24.19.0 |

## 0.1.5.1 — prompt catalog scoped to the agent (2026-11-24)

Reported at the end of the rc.5 smoke: the catalog paragraph listed tools the session could already call and tools only
another preset mounts. Cause: `catalogText()` was built once from the process-wide universe, because
`systemPrompt.section({ text })` was called with a zero-argument provider.

The fix reads the assembling agent from the assembly context. `assembleContextFor(agent)` in `dsh-agent/lib/src/dispatch.ts`
returns `{ agent, scope: agent, signal }`, and `createScope(loopCtx, this)` in `dsh-agent-loop/src/agent.ts` keys an
agent's registrations by the agent object itself, so both fields name the same agent. Two properties follow, and both are
tested:

1. the list is that agent's composition minus what it already loaded — no universe names, no activated names;
2. the rendered text is frozen at the agent's first assembly. `SystemPromptProjection.project()` keeps a changed system
   prompt by *appending* the whole re-rendered prompt (`surfaceOp: 'append'`) on an `in-history` route, so a catalog that
   shrank after every `toolbox_load` would cost one full prompt copy per activation.

Live evidence, same machine and runtime as the rc.5 smoke:

| Check | Observation |
| --- | --- |
| lead session after reload | system prompt reads `Deferred tools of your preset, hidden from your tool list to save context: team_task_create, team_task_get, team_task_list, team_task_update.` — exactly `toolbox_status.awaiting` (4), while the 26 tools that session had activated no longer appear |
| fresh session (not resumed) | child `catalog-check` (cordis) quoted 30 catalog names; its callable set was 18 tools; intersection = **none**, i.e. nothing callable is offered as deferred and nothing outside its preset is offered |
| no agent in the assembly | covered by unit test, not by a live route: a bare `assemble()` cannot be produced from a session |
| render stability | unit test asserts the text is byte-identical before and after `toolbox_load` |
| unit gate | `npm test` 13/13, `npm run check` pass under Node 24.19.0 |

## 0.1.6 — self-calibrating resident layer (2026-11-27)

Same machine and runtime as above. The census runs inside the host, reading logs through `sessionQuery`, so the numbers
below are what the plugin itself produced, not a separate script.

| Check | Observation |
| --- | --- |
| first run is scheduled after load | `toolbox_status` right after a reload: `census.source: default-list`, `lastRunAt: null`, `nextRunAt` = load + 30 s, `record` = `C:\Users\lain\.dsh\lazy-tools\census.json` |
| first run really happens | 50 s later the record existed (5,598 bytes) with `sessions`, `calls`, `resident`, and the status flipped to `source: census` |
| cadence anchors on the run | `lastRunAt` = 2026-11-27T14:45:36Z, `nextRunAt` = 2026-12-27T14:45:36Z (exactly +30 days), and a later reload adopted the record without rescanning |
| measurement is bounded and fast | 109 sessions / 10,069 calls / 29.9 measured days / **3.7 s**, 0 failed sessions, `truncated: false` |
| the layer really changes | manual `toolbox_census` reported `added: [job_output, pwsh, read_image, web_fetch]`; `toolbox_status.visible` became the 9 measured tools |
| the sample cap matters (fault found live) | the first build capped at 60 sessions and reported `pwsh` at 35.2 calls/day — below the 50/day dominant bar — so a 5,044-character schema pushed the most-used tool into the deferred layer mid-session. With the 200-session cap the same tool measures 63.9/day and stays resident. Fixed in the shipped default, and the rate now divides by the measured span instead of a fixed 30 days |
| the divisor is honest | `measuredDays: 29.9` from the oldest counted event; a 3-day history divides by 3 rather than 30 (unit-tested) |
| unknown-schema names stay deferred | `ops_bash`, `ops_read_files`, `compress` appear in the counts with `schemaChars: null` — leftovers from other presets/installs. None of them is in this preset's tool surface, and a name without a measured schema is always deferred |
| unit gate | `npm test` **20/20** (7 census tests: first run, fresh record postpones, overdue record reruns, `intervalDays: 0`, dry run, `apply: false`, missing service), `npm run check` pass under Node 24.19.0 |

Not verified here: a real 30-day rollover (the unit tests simulate stale records with timestamps instead), `census.apply:
false` on a live session (unit test only), and any interval other than 0/30 days against a real clock.

## 0.1.6.1 — a new plugin's tools reach the catalog (2026-11-27)

Found while answering "where do a newly installed plugin's tools go?".

The tools themselves go to the deferred layer, and that is deliberate: the resident layer is the last census's result
plus `visible`, and a tool that has never been measured is not in it (the same rule that keeps an unknown schema out).
What was broken is the *announcement*: the prompt catalog is frozen per agent (0.1.5.1), and a `tools/change` that only
added names left the cached text alone, so in a session that was already running the new tool was hidden **and**
unmentioned — the model could only find it by guessing a `toolbox_search` query.

| Check | Observation |
| --- | --- |
| the cache is dropped on composition change | `applyRestriction()` compares the previous and current snapshot name sets and clears `state.catalog` when they differ |
| activation still does not churn the prompt | `toolbox_load` takes the lift+settle path directly, never `applyRestriction`, so the frozen text survives activation (existing test, still green) |
| unrelated `tools/change` keeps the text | new test: a `tools/change` that does not alter the agent's composition leaves the catalog byte-identical |
| new tool is deferred but announced | new test: after `tools.register()` + `tools/change`, the tool is absent from the callable set, present in the catalog text, findable by `toolbox_search`, and loadable |
| regression check | the new test fails without the fix (`21/22`, exactly the announcement test) and passes with it (`22/22`) |
| unit gate | `npm test` 22/22, `npm run check` pass under Node 24.19.0 |

Not verified live: installing a real plugin while a session is running — the `tools/change` path is exercised by unit
tests and by the earlier preset-switch evidence, but no plugin was installed during this check.

## 0.1.7 — newly installed plugins land in the resident layer (2026-11-30)

The owner asked for the opposite of the 0.1.6.1 behaviour: a tool that arrives with a plugin install should be usable at
once, not hidden until a census measures it.

| Check | Observation |
| --- | --- |
| live adoption | the disabled-but-installed bundle `dsh-see-now` was enabled, which registered the global tool `see_now`; the very next `toolbox_status` reported `census.newTools: ["see_now"]`, `newToolsPolicy: "resident"`, and `visible` grew 9 → **10** with `see_now` in it — no `toolbox_load` needed |
| the record | `~/.dsh/lazy-tools/adopted.json` contained `{"version":1,"adopted":["see_now"]}` |
| disabling the bundle again | `visible` went back to the 9 mounted tools; the adopted name stayed in the record (inert: a name outside the composition is never denied), and the next census prunes names the installation no longer registers |
| adoption survives a restart | unit test: a second plugin instance, where the tool is pre-existing and therefore undetectable, still has it resident from `adopted.json` |
| preset tools are not adopted | unit test: a tool that exists only in the agent's own scope stays deferred, so a new session cannot override the census |
| the census takes over | unit test: a measured-but-rare adopted tool is dropped from the adopted set and deferred |
| the switch works | unit test: `newTools: "deferred"` restores hide-first, catalogue announcement included |
| unit gate | `npm test` **26/26** (5 adoption tests), `npm run check` pass under Node 24.19.0 |

Not verified: a plugin whose tools register *before* this plugin's first load (they are part of the baseline by design, so
they stay deferred until measured); and a session that is already mid-turn when the install happens — the
`tools/change` handler is the same path the preset-switch evidence covers.

## 0.1.8 — the 0.1.7 adoption rule switched the plugin off (2026-12-05)

Found by the weekly check, in the field, with the plugin already released.

The first `toolbox_status` of the week reported `restricted: false`, `agentToolCount: 52` equal to `composedToolCount: 52`,
`awaitingCount: 0`, `residentCount: 102`, and `census.newTools` listing **93** names — 56 `cua_driver_native__*`, 18
`mcp__windows__*`, plus `team_task_*`, `schedule_*`, `sidebar_open`, `working_directory`, `fl_bash`, `create_skill`, …
The deny list was empty because everything had been adopted, so no restriction was applied at all: the plugin was open
loop. The independent child `weekly-smoke` saw the same thing from its side (`residentCount: 102`, `newTools: 102`) and
noted that `toolbox_load(["list_subagent_models"])` answered `alreadyAvailable` because that tool had been adopted too.

Cause: 0.1.7 adopted any *global* tool whose name the plugin had not observed **since this instance loaded**. Startup is
not an install, and this host registers a lot of tools late — MCP servers and the CUA driver connect a moment after the
host comes up. Because lazy-tools loads early, every one of those registrations looked like a plugin install.

Fix: the record now carries the global tool names seen in earlier runs (`known`) next to the adopted set, and adoption
requires a name that appears *and* was never seen before. The first run only records the baseline (adopting there would
do the same thing on a fresh install), and an adopted set above 32 names is refused with a warning.

| Check | Observation |
| --- | --- |
| the failure reproduces in a test | new test: an MCP-style tool that registers after load in run 1, then registers again after load in run 2, must not be adopted — it fails without the gate (`26/28`) and passes with it |
| the first run never adopts | new test: with no registry record, a tool appearing after load stays deferred, and the baseline is still written (`known` non-empty) |
| adoption still works | existing tests: a never-seen tool is callable immediately, persisted, and handed back to the census once measured |
| the guard | `ADOPTED_LIMIT = 32`; a larger adopted list is ignored with a warning instead of disabling the plugin |
| mutation check | removing `previousKnown.has` / `recordLoaded` from the gate fails exactly the two new tests (`26/28`), restoring it returns `28/28` |
| unit gate | `npm test` **28/28**, `npm run check` pass under Node 24.19.0 |

Not verified: the state was repaired by deleting the bad `adopted.json` and reloading (the live instance then reported
`restricted: true` with the census layer again); no attempt was made to keep the corrupted record readable, because the
new code reads `registry.json` and ignores the old file.

## 0.1.9 — a conditional registration was offered as loadable (2026-12-12)

Found by the weekly smoke's second step, which finally asked `toolbox_load` for a tool that had never been activated:
`team_task_create`.

| Check | Observation |
| --- | --- |
| the failure | `toolbox_load({names:["team_task_create"]})` → `activated: ["team_task_create"]`, `agentToolCount` grew by one; the next call returned `Error: unknown tool "team_task_create"` (twice, same text) |
| why | `@deepseek-ai/dsh-tool-agent-team` registers its four tools with `{ when: ({ agent }) => enabled(agent) }`. `tools.definitions()` lists a registration regardless of its condition, while a step admits it only when the predicate passes — `tools.executable()` without a step set returns `undefined` for every conditional registration |
| the plugin's mistake | it read `definitions()` (conditions ignored), treated those four as "composed but hidden", denied them, listed them in `awaiting` and the prompt catalog, and "activated" them on request |
| the fix | `gatedNamesOf()` marks every registration `tools.executable()` cannot resolve, and `state.gated` keeps the plugin from *offering* it: no `awaiting` entry, no catalog line, no `toolbox_search` hit, `toolbox_load` answers `platformGated`, `toolbox_status.gated` reports the set. It is still denied/hidden like any other non-resident tool — an earlier draft that also skipped the deny list emptied it (22 of this preset's tools carry `when`: `web_fetch`, `web_search`, `exit_plan_mode`, the whole `remote_*` family) and turned `restricted` back to `false` |
| regression test | new test `a platform-gated tool is hidden but never offered as loadable`: asserts the deny entry, the empty `awaiting`, the absent catalog line, the absent search hit, and `platformGated` on load; it fails (`28/29`) with the offer-site guard removed |
| unit gate | `npm test` **29/29**, `npm run check` pass under Node 24.19.0 |

Why it went unnoticed for weeks: `team_task_*` was the only entry in `awaiting`, so it was advertised in every session's
catalog, but a smoke only breaks when something actually tries to load one of them — the earlier weekly smokes either
loaded a normal tool (`list_subagent_models`) or found their candidate already resident.

Not verified: whether a conditional tool whose predicate is *currently* true behaves correctly through this path — the
plugin now never touches those tools, so the platform's own admission is the only authority.

## 0.1.10 — DSH 0.3 removed `tools.definitions()` (2026-12-19)

Found by the scheduled weekly check right after DSH Desktop 2.0.28-next (dsh 0.3.0-rc.2) shipped.
The very first `toolbox_status` reported `restricted: false`, `agentToolCount: 0`, `composedToolCount: 0`, `visible: []`,
`awaitingCount: 0`; the host log repeated `[lazy-tools] could not read the global tool registry: ctx.tools.definitions is not a function`
and the same for six sessions' agent views.

| check | observation |
| --- | --- |
| old API gone | `dsh-tools@0.3.0-rc.2` ToolsService exports `register/include/restrict/get/getAll/setRoot/setHosts/execute/guard/checkGuards`; `definitions()` and `executable()` are gone |
| new list is *visible* | `getAll(scope)` applies restrictions; for a PTC root it returns only the program entry `run_code` |
| PTC composed set | the root's `bindings(scope)` (reached through `ctx.tools.selectRoot(agent)`) is the set programs call |
| after the fix (live) | `restricted: true`, `agentToolCount: 15`, `composedToolCount: 44`, `awaitingCount: 30`, `gated: []`, `visible`: 10 |
| load → invoke (root session) | `toolbox_load(["list_agents"])` → activated; `list_agents()` returned the two agents; `agentToolCount: 16`, `awaitingCount: 29` |
| load → invoke (`weekly-smoke`) | `glob` loaded then called: `count: 369`; no `unknown tool` |
| unit gate | `npm test` **30/30** (was 29; new PTC-root test), `npm run check` pass |
| mutation | removing the `bindings()` branch → 29/30, the new test fails |
| session log | 3 `request/header` records, `header.tools` = `[run_code]` (PTC), post-load prompt replaced by `system/message` "The following replaces the earlier instructions from tools:sdk." |

Not verified: the non-PTC (native root) `getAll()` path has only unit coverage on 0.3.

## 0.2.0 — toolbox_why, adoption brake, search intent, savings (2026-12-26)

| check | observation |
| --- | --- |
| unit + package gate | `npm run check` pass; `npm test` **36/36** (6 new cases; hardcoded composed counts updated for the 5th toolbox meta tool) |
| mutation | removing burst brake, synonym hits, unknownSuggestions, LCP suggestion branch, or netSavedChars formula → each fails its own test only |
| reload | `disabled` toggle on `- id: lazy-tools` in profile `cordis.patch.yml` (no GUI navigation, user window untouched); file restored byte-identical |
| live savings | `restricted: true`, `fullChars: 96563`, `initialDeclaredChars: 22394`, `declaredNowChars: 22394` (0 activations), `catalogChars: 625`, `initialSavedPercent: 76`, `netSavedChars: 73544` |
| live `toolbox_why` | `read` census row `{calls:758, perDay:25.33}` + verdict; `designer` `adopted-new-tool`; `fl_bash` `config.visible`; `glob` deferred `awaiting:true` |
| live search / typo | `toolbox_search('定时任务')` → `schedule_create/edit/list` with `required`; typo `schedule_lst_typo` → suggestions include `schedule_list` |
| core load → invoke loop | `toolbox_load(['schedule_list'])` → `schedule_list({limit:2})` returned `total:12, shown:2` |

Not verified: >5-name adoption burst on the live host (unit + mutation only, to avoid polluting the real registry).






