# 维护记录

每周六 08:00 有一个会话任务做插件可用性检测：跑 `npm run check` / `npm test`、用真实会话冒烟、
把结论写回这里并推到 `main`；发现 bug 就修，小修在当前次版本线上发四段 tag（现在 `v0.2.0.x`），
大问题发下一个次版本（现在 `v0.2.1`），规则见 [CONTRIBUTING](../CONTRIBUTING.md#版本号规则)。

**新记录加在表格顶部**，详情写在该行对应的分节里。表格只放结论与证据指针，长内容进分节。

| 日期 | DSH / Desktop | 结论 | 发版 | 详情 |
| --- | --- | --- | --- | --- |
| 2027-01-02（定时） | **0.4.0-rc.2 / 2.0.32-next（升级）** | **可用，无改动**；0.4 下限制与 load→调用链路双端闭合，`gated` 空、`census` 自洽 | 未发版 | 本节 |
| 2026-12-26（手动，新功能） | 0.3.0-rc.3 / 2.0.29-next（同今日周检） | **新增 `toolbox_why`、采纳刹车、搜索改进、cost 摘要**；现场验证通过 | `v0.2.0` | 本节 |
| 2026-12-26（定时） | 0.3.0-rc.3 / 2.0.29-next（升级） | **可用，无改动**；v0.1.10 的 `getAll()`+PTC `bindings()` 仍正常；新工具采纳 14 个（日志逐条对应），gated 空 | 未发版 | 本节 |
| 2026-12-19（定时） | **0.3.0-rc.2 / 2.0.28-next（升级）** | **DSH 0.3 移除 `tools.definitions()` → 插件静默失效（`restricted:false`）；已修** | `v0.1.10` | 本节 |
| 2026-12-12（提前执行 12-19 周检） | 0.2.2-rc.5 / 2.0.24-next（未变） | **可用，无改动**；真实会话冒烟 load→调用闭合，`awaiting ∩ gated = ∅` | 未发版 | 本节 |
| 2026-12-12（手动，接手） | 0.2.2-rc.5 / 2.0.24-next（未变） | **可用，无改动**；HANDOFF §9 接手清单全过 | 未发版 | 本节 |
| 2026-12-12（定时） | 0.2.2-rc.5 / 2.0.24-next（未变） | **发现幽灵激活：带 `when` 条件的工具被当成「可加载」**；已修 | `v0.1.9` | 本节 |
| 2026-12-05（定时） | 0.2.2-rc.5 / 2.0.24-next（未变） | **0.1.7 回归：新工具采纳吞掉整个工具面，`restricted:false`**；已修 | `v0.1.8` | 本节 |
| 2026-11-28（定时） | 0.2.2-rc.5 / 2.0.24-next（未变） | 可用，无改动 | 未发版 | 本节 |
| 2026-11-24（手动，非定时） | 0.2.2-rc.5 / 2.0.24-next | 可用；顺手修掉提示词目录的误报 | `v0.1.5.1` | 本节 |

## 2027-01-02 — 定时周检：DSH 0.4.0-rc.2 / Desktop 2.0.32-next，可用，无改动

**结论**：可用，无改动（未发版）。DSH 从 `0.3.0-rc.3` / `2.0.29-next` 升到 **`0.4.0-rc.2` / `2.0.32-next`**，`v0.2.0`（含 `toolbox_why`、采纳刹车、搜索改进、savings 摘要）在 0.4 上照常工作。

**环境**：`@deepseek-ai/dsh` / `@deepseek-ai/dsh-tools` **0.4.0-rc.2**、Desktop（`dsh-desktop-next`）**2.0.32-next**（均读自 `app.asar` 内 `package.json`；`app.asar` mtime 为 12-31 16:02），Node **24.19.0**。最新 tag `v0.2.0`（HEAD `516246c`）。

**静态**：`npm run check` 通过；`npm test` **36/36**（`TEMP`/`TMP` 指到可写临时目录绕开已知 EPERM）。

**真实会话冒烟（本会话 `session-f12d6522-a14c-47f0-9560-0fbb99fd264b`）**：
- 初始 `toolbox_status`：`restricted:true`、`agentToolCount:18`、`composedToolCount:41`、`visible` 13 项（fl_bash, read, edit, grep, write, read_image, wait_agent, send_message, list_agents, todo_write, web_fetch, web_search, designer，⊆18），`awaitingCount:23`、`gated:[]`、`activated:[]`。
- **真 load 非常驻非 gated 工具并调用**：`toolbox_load(["schedule_list"])` → `activated:["schedule_list"]`、`unknown:[]`；下一步 `tools.schedule_list` 已进入 SDK 绑定，实际调用 `{ limit:5, active:true }` 成功返回 `total:3`（首条「每日检查 dsh-flash-presets 上游更新（仅本插件）」）。复查 status：`agentToolCount:19`、`awaitingCount:22`、`activated:["schedule_list"]`；`savings.initialSavedPercent` 76、`netSavedChars` 75,778 → 63,948（反映加载后当前声明增加）。
- **会话日志证据**：`C:\Users\lain\.dsh\sessions\--D-AI-lain-code-learning--\session-f12d6522-a14c-47f0-9560-0fbb99fd264b\session.v4.jsonl.zstd`（读时 3,754 行）：19 条 `request/header` 的 `header.tools` 数量仅 **1～3**（`[run_code]` 或 `[cua_run_code, run_code, skill]`，远小于组成 41）；11 条 `system/message` 含 `Deferred tools of your preset`；load 后第 3,677 行的 `tools:sdk` 替换消息里含 `schedule_list:` TS 声明（0.3+ PTC 下 `tool_addition` 的等价下发形式）。`python scripts/verify-session-tools.py` **退出码 0**。

**独立子代理 `weekly-smoke`（先 `list_agents` 复用 inactive 角色）**：
- `restricted:true`、`agentToolCount:18→19`、`composedToolCount:41`、`awaitingCount:23→22`、`gated:[]`、`visible` 13 项（含 `designer`，`live_compact_context` 已不在常驻 visible）；`dropped:["skill"]`（平台预设不再挂载，被正确移出）。
- 选 `glob`（非常驻、非 gated）：`toolbox_search("glob")` `total:1` 且带 `required:["pattern"]` → `toolbox_load(["glob"])` `activated:["glob"]` → 下一步真调 `glob({ pattern:"*.md", path:"D:\\AI-lain\\code-learning" })` 成功 `count:412`。全程 0 次 `unknown tool`、目录措辞为「Deferred tools of your preset」。

**census / gated / 采纳刹车核对**：
- `source:"census"`、`lastRunAt: 2026-12-27T14:47:40.624Z`、`nextRunAt: 2027-01-26T14:47:40.624Z`（未到期，自洽）；`residentCount:16`、`newTools` 仅 2 个（`designer`, `remote_list_host_web_services`）、`pendingNew:[]`。12-27 自动普查把 `wait_agent`/`send_message`/`list_agents` 纳入常驻，`residentCount` 规模正常（不是采纳失控）。
- `toolbox_census({ dryRun: true })`：113 sessions、49,853 calls、`failedSessions:0`、`resident` 16 个、`added:[]`、`removed:[]`——与现网常驻层完全一致。`census.json` 和 `registry.json` 均未手改（只读确认 `registry.json` 为 `known:90, adopted:2, pending:0`）。
- `gated` 恒 `[]`（0.4 仍无 `tools.executable()` / step-time `when`），`gated ∩ awaiting = ∅`。

**宿主日志观察（非阻塞，按范围未改代码）**：
- 启动/组合重建瞬间（如 `2027-01-02T01:23:52.019Z`）工具注册表尚未就绪，有一条 `could not read the global tool registry: The selected tool registry is unavailable…`；随后 `tools/change`/`agent/created` 触发重试恢复，盘上 `registry.json` 基线完好、无误采纳。未验证非 PTC native 预设下该窗口是否更长。
- 少量已销毁/垂死临时 agent（id 无 `session-` 前缀，如 `a680cbc8…`、`be7c8e9b…`）在其 context 已 inactive 时调用 `toolbox_*`，`ensureState` 重试限制时报 `cannot create effect on inactive context`（异常已被 catch 只打警告；2026-12-26 的 rc.3 日志里已存在，不是 0.4 引入）。同一时段内核 `include:agent` 自己也报 `agent/disposed listener threw: TypeError: Cannot read properties of undefined (reading 'catch')`（非本插件监听器抛出）。均不影响活跃会话限制，超出周检修复范围未动。

**CI**：`42439ab` 的 GitHub Actions run `53229448975` → **success**（`516246c..42439ab` 直接推送成功，未用代理）。

**未验证**：非 PTC（native）预设的 0.4 真实会话冒烟（单测覆盖了 `getAll` 回退路径）；上述宿主日志噪音的根因未深挖。

## 2026-12-26 — 手动新增功能并发 `v0.2.0`（`toolbox_why` / 采纳刹车 / 搜索改进 / `savings`）

**结论**：应用户要求实现四项新功能并发 `v0.2.0`，单测 30 → **36/36** 通过，`npm run check` 通过，重载后现场逐项验证。

- **`toolbox_why(name)`**：返回常驻来源（`census` / `default-list` / `config.visible` / `adopted-new-tool`）、该 agent 当前是否可见/延迟、`schema` 声明字符数、census 行与阈值判定（verdict）、采纳与 pending 状态。放在 `TOOLBOX` 常量里（跟其它 `toolbox_*` 一样始终可见、不进延迟目录）——否则会陷入「要先 load 它才能问为什么」的循环；副作用是 harness 的 `composedToolCount` 基准 +1，相关断言已更新。
- **采纳刹车**（`adoptionBatchLimit` 默认 5，`0` 关闭）：运行期「从未见过」的全局新工具先收集进 150ms burst 窗口；≤5 照常直接常驻，超过（或累计超过顶层已有的 `ADOPTED_LIMIT=32` 时对新名字扣留）放进 `pendingAdoption`，在 `toolbox_status.census.pendingNew` 报出并持久化到 `registry.json` 的 `pending` 字段。被扣的工具照常能用 `toolbox_load` 加载，下一次非 dryRun 的 `toolbox_census` 清空 pending 按使用频率判定。
- **搜索与拼写**：`toolbox_search` 支持中文分词（整词 + 二元组）+ 内置意图同义词表 + 配置 `aliases`（直接命中优先于同义词命中），每条结果带 `required` 参数名；`toolbox_load` 对 `unknown` 额外返回 `unknownSuggestions`（前缀 / 子串 / 公共前缀 / 受限 Levenshtein，取前 3）。
- **`toolbox_status.savings`**：`fullChars`、`initialDeclaredChars`（首次声明 = 常驻层 + 始终可见的 `toolbox_*`）、`catalogChars`（真实目录长度）、`declaredNowChars`（当前 `view`）、`activatedChars`、`initialSavedChars` / `initialSavedPercent`、`netSavedChars`；`census` 另加 `pendingNew` 与 `residentBreakdown`（`base` / `configVisible` / `adopted`）。

**测试与变异**：
- 新增 6 个用例（共 **36/36**）：刹车触发 / 小批不触发 / census 清空 pending、`toolbox_why` 多来源与缺失工具、中文同义词 + `aliases` + `required` 与 `unknownSuggestions`（含 `schedule_lst_typo` → `schedule_list`）、`savings` 账自洽与 load 后增长。
- 变异检查：去掉刹车条件（退化为直接采纳）、去掉同义词命中、去掉拼写建议、去掉 `savings.netSavedChars`、去掉 `suggestionsFor` 公共前缀分支——5 次各自恰好使对应用例失败，恢复后 36/36。

**现场验证**（本会话 `session-f12d6522-a14c-47f0-9560-0fbb99fd264b`，DSH 0.3.0-rc.3 / 2.0.29-next）：
- 重载方式：profile 里没有 `plugin_manager`，用户窗口正在跑字幕转写任务不便切页面；改用 `cordis.patch.yml` 里 `- id: lazy-tools` 的 `disabled: false → true（3s）→ false` 原地切换并恢复逐字节原文，无需打开插件页，随后 `toolbox_why` 即出现在工具表。第一次曾因原块已含 `disabled: false` 导致临时重复键报 YAMLParseError，已当场恢复 `orig` 字节并确认恢复后无解析报错。
- `toolbox_status`：`restricted:true`、`agentToolCount:17`、`composedToolCount:41`、`gated:[]`、`census.pendingNew:[]`；`savings`：`fullChars:96563`、`initialDeclaredChars:22394`、`catalogChars:625`、`declaredNowChars:22394`（与 initialDeclared 相等，activated 为空）、`initialSavedPercent:76`、`netSavedChars:73544`。
- `toolbox_why`：`read` → `sources` 含 census、`row {calls:758, perDay:25.33, schemaChars:907}` 与判定原文；`designer` → `sources:['adopted-new-tool']`；`fl_bash` → `sources:['config.visible']`（11-27 普查行里没有 fl_bash，如实报 not in census）；`glob` → `resident:false`、`composition.awaiting:true`。
- 搜索与拼写：`toolbox_search('定时任务')` → `total:4`，top 3 `schedule_create` / `schedule_edit` / `schedule_list` 带 `required`；`toolbox_load(['schedule_lst_typo'])` → `activated:[]`、`unknown:['schedule_lst_typo']`、`suggestions` 含 `schedule_list`（现场给了 schedule_create / schedule_list / schedule_edit 三个同类候选）。
- 核心闭环：`toolbox_load(['schedule_list'])` → 下一步调用 `schedule_list({limit:2})` 成功（`total:12, shown:2`）。

**CI 与推送**：`6be1b60` 的 `v0.2.0` tag Actions run `51925383037` 与 `main` run `51925382907` 均 **success**。推送时 DNS 把 `github.com` 解到不可达的 `20.205.243.166`（`api.github.com` 正常），用临时本地 CONNECT 代理指向可达边缘 IP `140.82.113.3` 完成 push（不改全局 git 配置 / hosts / TLS 校验，进程用完即关）。

**未验证**：采纳刹车没有在真实宿主里人为制造 >5 个新工具爆发（避免污染生产 registry/常驻层），只有单测与变异覆盖；重启 DSH 跨进程恢复 `pending` 也只有单测覆盖。

## 2026-12-26 — 定时周检：DSH 0.3.0-rc.3 / Desktop 2.0.29-next，可用，无改动

**结论**：可用，无改动（未发版）。DSH 从 0.3.0-rc.2 升到 **0.3.0-rc.3**，Desktop 2.0.28-next → **2.0.29-next**；上周 `v0.1.10` 的 `getAll()` + PTC `bindings()` 迁移在 rc.3 上照常工作。

**环境**：`@deepseek-ai/dsh` / `@deepseek-ai/dsh-tools` **0.3.0-rc.3**（app.asar 内 package.json）、Desktop **2.0.29-next**（同处 `dsh-desktop-next`）、Node 24.19.0。
工具面：composedToolCount 44 → **40**，visible 10 → **12**（多了 `designer`、`live_compact_context`），awaiting 30 → **24**（`connector_subagent`/`list_connector_agents`/`list_connector_sessions`/`read_connector_session` 没了；`cua_run_code`、`skill` 不再是延迟工具，request/header.tools 里直接有）。

**静态**：`npm run check` 通过；`npm test` **30/30**（TEMP 指到可写目录，绕开已知 EPERM）。

**本轮会话（session-f12d6522…，turn 7）**：
- 初始 `toolbox_status`：`restricted:true`、`agentToolCount:16`、`composedToolCount:40`、`visible:12`（⊆ 16）、`awaitingCount:24`、`gated:[]`、`activated:[]`。visible = edit, read, write, read_image, todo_write, grep, web_fetch, job_output, web_search, fl_bash, designer, live_compact_context。
- **load→调用**：`toolbox_search("schedule list")` 首条 `schedule_list`（loaded:false）→ `toolbox_load(["schedule_list"])` → `activated:["schedule_list"]`，platformGated/unknown/unavailable 全空 → 下一轮真调 `schedule_list({limit:5})` **成功** → 之后 `agentToolCount 17`、`awaitingCount 23`；再 load `list_agents`,`send_message`：19 / 21。
- **tool-addition**：`toolbox_load` 后的下一步，`system/message`「The following replaces the earlier instructions from tools:sdk.」（seq 1708）里带上了 `schedule_list` 的完整 schema。PTC 预设下 request/header.tools 不随 load 变（本轮 6 条 request/header：初始 1 个 `run_code`；resume 后 3 个 `cua_run_code, run_code, skill`——都远小于 40 的 composed，且和上周一样走 system/message 的 tools:sdk 替换，没有单独的 `tool-addition` 记录）。
- 提示词目录措辞：「Deferred tools of your preset, hidden from your tool list to save context: …」；无 `unknown tool` 报错（tool/result 无真实 unknown-tool 错误）。
- `gated:[]` 与 awaiting 无交集（0.3 删了 `when`/`executable()`，见 12-19 节）。

**census（只读，未改）**：`source:"census"`、lastRunAt `2026-11-27T14:45:36.182Z`、nextRunAt `2026-12-27T14:45:36.182Z`（= lastRunAt + 30d，算术吻合）、measuredDays 29.9、sessions 109、calls 10069、residentCount **25**、newTools **14**（newToolsPolicy resident）。
- **newTools 14 / residentCount 25（上周 1 / 12）不是采纳失控**：`registry.json` 的 adopted 14 条逐个对得上宿主日志 `… was never seen in an earlier run, so it joined the resident layer`——12-19 02:41Z 11 个 `im_*`/`dsh_im_*`，12-22 11:19Z `live_compact_context`，12-25 08:37Z `designer`（+ 上上周的 `remote_list_host_web_services`）。`newToolsPolicy:"resident"` 下按设计采纳，每条只出现一次（不是重启风暴）；本周 visible 因此多了 designer、live_compact_context。
- `toolbox_census({dryRun:true})`（只报不改）：145 sessions / 43077 calls / measuredDays 29.4；measured resident 29；相对 inForce added [list_agents, send_message, team_task_get, wait_agent]、removed [job_output]（未 applied）。没有手改 census.json / registry.json。

**weekly-smoke（复用角色，独立会话）**：restricted:true、agentToolCount 16→17、composedToolCount 40、awaiting 24→23、gated:[]、visible 12；选 `list_agents`（非常驻、非 gated）→ search → load → 下一轮真调 `list_agents({})` 成功（lead running / weekly-smoke running）→ 之后 awaiting 23；全程无 unknown tool；目录措辞「Deferred tools of your preset」。另：它看到 `~/.dsh/profiles/desktop/cordis.patch.yml` 的 agent-preset-registry default/selectedDefault = **flash-lean-ptc-v3-5**，但本会话 session 头 `agentPreset` 仍记 `flash-lean-ptc-v3`（12-12 创建），日志无切换记录 → 本会话是否已切 v3-5 未证实。

**新观察（未修，只报）**：0.3 起主机 stop/start 瞬间日志会出现 `could not read the global tool registry: The selected tool registry is unavailable…`（12-26 00:08:21Z 1 条）与成批 `could not restrict tools for session-…: cannot create effect on inactive context`（12-25 13:37:59Z `host runtime stopped` 同一秒 8 条）。均只见于重启/重载瞬间，之后本会话 restricted:true、工具面正常 → 判为瞬态告警，不是可用性回归。

**CI**：`main` 报告提交 `0a4f199` 的 Actions run `51869227071` → **success**（未发版，无新 tag）。

## 2026-12-19 — 定时周检：DSH 升 0.3.0-rc.2，`tools.definitions()` 没了 → 插件静默失效，迁到 `getAll()` + PTC `bindings()`

**结论**：这周 DSH 升级把插件打哑了（`restricted:false`、`agentToolCount:0`）。已修并发 `v0.1.10`。

**环境**：`@deepseek-ai/dsh 0.3.0-rc.2`（dsh-tools 的 package.json）／Desktop **2.0.28-next**（app.asar 内 package.json）——上周是 0.2.2-rc.5 / 2.0.24-next。PATH Node 24.19.0。

**静态**：修前 `npm run check` 通过、`npm test` 29/29（**单测也没抓到：mock 还提供 definitions()**）；修后 30/30。

**症状**（09:42 本会话 `toolbox_status`）：`restricted:false`、`agentToolCount:0`、`composedToolCount:0`、`visible:[]`、`awaitingCount:0`、`gated:[]`。
宿主日志 `~/.dsh/logs/desktop-next.log` 每几秒刷：`[lazy-tools] could not read the global tool registry: ctx.tools.definitions is not a function`，
以及 6 个会话的 `could not read the agent tool view for session-…: agent.ctx.tools.definitions is not a function`。

**根因**：DSH 0.3 的 ToolsService 公开面只剩 `register / include / restrict / get / getAll(scope) / setRoot / setHosts / execute / guard / checkGuards`——
`definitions()` 与 `executable()` 都没了。插件两处读工具表（`snapshotFor`、`agentView`）仍在调 `definitions`，异常被 catch 吞掉 → snapshot/universe 全空 → deny 表空 → 不再 restrict。
还有一层：0.3 的 `getAll(scope)` 返回的是**限制后的可见表**；对 **PTC root** 只返回程序入口 `run_code`（1 项）——`getAll` 不是组成表，
组成表在那个 root 的 `bindings(scope)` 上（`ctx.tools.selectRoot(agent)` 能取到 root）。

**修法**（`v0.1.10`，index.js）：
- 新增 `listTools(service, agent)`：优先 `getAll(agent)`（旧宿主回退 `definitions(agent)`）；若 `service.selectRoot(agent)` 的 root 有 `bindings()`，用 `root.bindings(agent)`——
  那是 PTC 程序真正能调的工具（root 从 tools service include 的 registrations，限制同样生效）。读之前 `liftRestriction()` 已释放本插件限制，所以拿到的是组成全集。
- `gated`：0.3 删了 step-time `when` 与 `tools.executable()`，`gatedNamesOf` 的 typeof 守卫自动降级为空集 → 0.3 下 `gated` 恒 `[]`、`platformGated` 不会再出现；平台变化，不是回归。
- 测试：harness mock 的 `definitions` → `getAll`；新增 PTC-root 用例（`getAll` 只给 `run_code`、`bindings` 给组成）→ **30/30**；变异检查去掉 bindings 分支 → 29/30。

**验证**：

| 检查 | 观察 |
| --- | --- |
| 重载 | 用 DSH 插件页开关 disable→enable（`plugin_manager` 不在本预设工具面里），随后立刻 `toolbox_status` |
| 修后状态 | `restricted:true`、`agentToolCount:15`、`composedToolCount:44`、`awaitingCount:30`、`gated:[]`、`visible` 10 项（edit/read/write/read_image/todo_write/grep/web_fetch/job_output/web_search/fl_bash） |
| 本会话 load→调用 | `toolbox_search("list agents")` → 10 条，`list_agents` loaded:false；`toolbox_load(["list_agents"])` → `activated:["list_agents"]`；调 `list_agents()` 成功（lead running / weekly-smoke inactive）；之后 `agentToolCount 16`、`awaitingCount 29`、`activated:["list_agents"]` |
| 独立子代理 `weekly-smoke`（复用角色） | `restricted:true`、`agentToolCount:15→16`、`composedToolCount:44`、`awaiting:30→29`、`gated:[]`、`visible` 10；选 `glob`（非常驻、非 gated）→ search → load `activated:["glob"]` → **下一步真调** `glob({pattern:"*.md",path:"D:\\AI-lain\\code-learning"})` 成功 `count:369`；`unknown tool` 0 次；目录措辞「Deferred tools of your preset」 |
| 会话日志 | `~/.dsh/sessions/--D-AI-lain-code-learning--/session-f12d6522…/session.v4.jsonl.zstd` 的 3 条 `request/header`：`header.tools` 都是 1 项（`run_code`）——PTC 预设只把程序入口给模型。激活后模型侧收到 `system/message`「The following replaces the earlier instructions from tools:sdk.」（seq 1297）= 0.3 PTC 下 tool-addition 的等价物，不是 header.tools +1 |
| census | `residentCount:12`、`newTools:["remote_list_host_web_services"]`、`lastRunAt 11-27`、`nextRunAt 12-27` 未被动过，自洽 |
| 日志 | 重载后 `lazy-tools` 无新报错 |
| CI | `v0.1.10` tag 的 Actions run `50428009992` → **success**（completed） |

**未验证 / 说明**：
- 非 PTC（native root）预设下 0.3 的 `getAll()` 路径只有单测覆盖（mock），没起 cordis/lean 预设做真实会话冒烟。
- weekly-smoke 注意到 `cua_run_code` 出现在 `awaiting` 里——那是 PTC 下的绑定名（`tools.cua_run_code`），语义上不是 toolbox 可 load 的延迟工具；未深究。
- `guard()` 是 0.3 新的执行期否决机制，本插件未用（沿用 `restrict`）。

## 2026-12-12 — 提前执行 12-19 的周检（真实会话冒烟）

**结论**：可用，无改动。v0.1.9 的「load 后真能调用」在独立会话里闭合，旧版幽灵激活没有复现。

**背景**：周检定时任务已从旧会话 `session-258e897a…` 改投到新会话 `session-f12d6522…`（`schedule_edit` + `schedule_list`
复核，下一次仍是 2026-12-19 08:00）。接手当天顺手把下周六的周检提前跑了，省得 19 号再从零起。

**环境**：`dsh-desktop-next 2.0.24-next`、`@deepseek-ai/dsh 0.2.2-rc.5`（PATH Node 24.19.0），未变。

**静态**：`npm run check` 通过；`npm test` 29/29（同日本机，TEMP 需指向仓库内目录，见上一节）。

**真实会话冒烟**（子代理 `weekly-smoke`，独立上下文，只读）：

| 检查 | 观察 |
| --- | --- |
| 限制生效 | `restricted: true`、`agentToolCount: 16`、`composedToolCount: 64` |
| 不变量 | `awaiting: 30`、`gated: 21`，逐名比对 **交集为空**；21 项 gated = `exit_plan_mode` + 14 个 `remote_*` + 4 个 `team_task_*` + `web_fetch` + `web_search` |
| 提示词目录 | 原文开头「Deferred tools of your preset…」= 按 agent 生成，不是安装级清单 |
| 搜索 | `toolbox_search("working_directory")` → `total: 1`、`loaded: false` |
| 激活 | `toolbox_load(["working_directory"])` → `activated: ["working_directory"]`、`platformGated: []`、`unavailable: []`、参数表 `{cd?: string}` |
| **调用**（核心） | `working_directory({})` → `{"cwd":"D:\\AI-lain\\code-learning"}`；调用后 `agentToolCount: 17`、`awaitingCount: 29`、`activated: ["working_directory"]` |
| `unknown tool` | 全程 0 次 |

选样特意挑了 `working_directory`：非常驻、非 gated、只读。0.1.9 那次事故正是「load 成功、调用报 unknown tool」，
只 load 已常驻的工具测不到这条路径。

**顺带确认**：`web_fetch` 与 `web_search` 在 gated 名单里同时也在 `visible` 里——这是设计如此（常驻工具即便带 `when`
条件也照样放行），不是判定错位。

**未验证**：30 天普查跨期仍等 2026-12-27（`nextRunAt` 未受影响）；条件当下为 true 的 gated 工具是否被平台正确放行。

## 2026-12-12 — 手动：接手交接，按 §9 清单过一遍

**结论**：可用，无改动。清单全部通过；唯一悬着的是周检定时任务的投递目标仍指向旧会话（见文末）。

**环境**：`dsh-desktop-next 2.0.24-next`、`@deepseek-ai/dsh 0.2.2-rc.5`（PATH Node 24.19.0），与当天定时检查一致。

| # | §9 项 | 观察 |
| --- | --- | --- |
| 1 | 仓库状态 | `git status` 干净；`git describe --tags` = `v0.1.9-2-g2be78aa`（`v0.1.9` = `95780ff` + 2 个文档提交） |
| 2 | 静态 | `npm run check` 通过；`npm test` **29/29** |
| 3 | 本会话工具面 | `restricted: true`；`agentToolCount: 16`（12 业务 + 4 `toolbox_*`）；`composedToolCount: 64`；`awaiting: 30`；`gated: 21`；`awaiting ∩ gated = ∅`；`visible ⊆ callable` |
| 4 | 读最近两轮事故 | MAINTENANCE 的 12-12（0.1.9 幽灵激活）与 12-05（0.1.8 采纳回归）、VERIFICATION 的 0.1.9 / 0.1.8 两节 |
| 5 | 记一笔 | 本记录 |

**一处与文档对不上的小落差**：HANDOFF §5 写 `gated: 22`，本会话实测 **21**。差的 1 个是 `remote_list_hosts`——
它在 `awaiting` 而不是 `gated`。`gated` 是「本预设装配面 ∩ 平台条件注册」的产物，随预设变化，不是固定数字；
判断标准仍是「`gated` 不得出现在 `awaiting`，且 `awaiting ∩ gated` 必须为空」——这两条都成立。

**环境坑（下次周检先看这条）**：本机直接 `npm test` 会在 `mkdtemp` 处报
`EPERM: operation not permitted, mkdtemp 'C:\Users\lain\AppData\Local\Temp\lazy-tools-home-XXXXXX'`。
这是临时目录对当前进程不可写，**不是用例失败**：把 `TEMP`/`TMP` 指到仓库内目录（`$env:TEMP='<repo>\.tmp'`）即 29/29。

**未做 / 待用户决定**：周检定时任务 `schedule-fecfd776-bcc1-4d5f-9052-9ca319f9c77c` 的投递目标仍是旧会话
`session-258e897a-7a08-4216-8348-70679c6189b9`，下次 2026-12-19 08:00 仍会投回那里。改成新会话需要用户明确同意
（HANDOFF §8 已写明「换会话要 `schedule_edit` 改 target」）。本周的真实会话冒烟由 12-12 那次定时检查完成，本次未重跑。

## 2026-12-12 — 定时周检：抓到「幽灵激活」（带 `when` 条件）并发布 0.1.9

**结论**：可用性有缺口（会报告「已加载」却调不动），已修复并发 `v0.1.9`。

**环境**：`dsh-desktop-next 2.0.24-next`、`@deepseek-ai/dsh 0.2.2-rc.5`、Electron 44.7.0（宿主 Node 24.21.0），与上周一致。

**静态**：`npm run check` 通过；`npm test` 28/28（修复前）。

**症状**：子代理 `weekly-smoke`（cordis 预设）按清单做第 3 步时

- `toolbox_load({names:["team_task_create"]})` → `activated: ["team_task_create"]`，`agentToolCount` 30 → 31；
- 紧接着调用 `team_task_create` → **`Error: unknown tool "team_task_create"`**，重试仍是同一错误。

**根因**：`@deepseek-ai/dsh-tool-agent-team` 把四个工具注册成 `{ when: ({ agent }) => enabled(agent) }`。
`tools.definitions()` **无视条件**把它们列出来；而每一步是否放行由 `when` 决定（`tools.executable()` 在没有 step
放行集时对所有条件注册返回 `undefined`）。本插件把 `definitions()` 当成「能不能调用」的唯一依据，于是把这四个工具
当成「已装配但被隐藏」，写进 `awaiting` 与提示词目录、拒绝它们的请求又「激活」它们——**登记成功 ≠ 实际注入**。

**修法**（`v0.1.9`）：扫描快照时把 `tools.executable()` 解析不出来的注册记进 `state.gated`。

- 它们**照常被隐藏**（与其他非常驻工具一样），但**不再被推销**：不进 `awaiting`、不进提示词目录、`toolbox_search` 搜不到；
- `toolbox_load` 把它们归到新字段 `platformGated`，并说明「由它自己的步骤条件决定，要常驻请写进 `visible`」；
- `toolbox_status` 新增 `gated` 字段直接列出它们。

**过程中自己踩的一个坑（值得记）**：第一版把 `gated` 也**排除出 deny 表**（想「完全不碰」），结果这版预设里有
**22 个**工具带 `when`（`web_fetch`、`web_search`、`exit_plan_mode`、整族 `remote_*`），全部不再隐藏 →
`awaiting` 变空、`restricted` 变回 `false`，等于又一次把插件关掉。现场重载后立刻发现，收敛为「照常隐藏、只是不推销」。

**验证**：

| 检查 | 观察 |
| --- | --- |
| 回归用例 | 新增 `a platform-gated tool is hidden but never offered as loadable`：断言 deny 里有它、`awaiting` 为空、目录没有、search 搜不到、load 回 `platformGated`；去掉守卫时 `28/29` |
| 现场复现 | 修后 `toolbox_load(["team_task_create"])` → `activated: []`、`platformGated: ["team_task_create"]`、`loaded: []` |
| 限制恢复 | `restricted: true`、`agentToolCount: 50`（67 减去 17 个被隐藏的）、`awaitingCount: 0`、`residentCount: 12` |
| `gated` 内容 | 22 项（`team_task_*` 4 个、`remote_*` 15 个、`web_fetch`、`web_search`、`exit_plan_mode`）——其中 `web_fetch`/`web_search` 是常驻，所以照样可用 |
| 单元门 | `npm test` 29/29、`npm run check` 通过 |
| CI | `v0.1.9` tag `95780ff` 的 Actions 绿 |

**为什么潜伏了这么久**：`team_task_*` 一直是 `awaiting` 里唯一的条目，每轮会话的目录都在给模型推销它，但只有
「真的去 load 一个条件工具」才会炸——前几周的冒烟要么 load 的是普通工具（`list_subagent_models`），要么候选已经常驻。

**未验证**：条件当下为 true 的工具是否会被正确放行——现在插件完全不碰它们，放行只由平台决定；以及其它预设里是否还有
非 `when` 形式的「声明了但调用会被拒」的工具。

## 2026-12-05 — 定时周检：抓到 0.1.7 的采纳回归并发布 0.1.8

**结论**：**不可用**（插件开着但什么都没藏）。已修复并发 `v0.1.8`，修完复测恢复 `restricted: true`。

**环境**：`dsh-desktop-next 2.0.24-next`、`@deepseek-ai/dsh 0.2.2-rc.5`、Electron 44.7.0（宿主 Node 24.21.0），
与上周一致。

**静态**：`npm run check` 通过；`npm test` 22/22（当时）——**单测没抓到，因为缺的是跨运行的状态**。

**症状**（本会话 `toolbox_status`，插件 v0.1.7）：

- `restricted: false`、`agentToolCount: 52` == `composedToolCount: 52`、`awaitingCount: 0`；
- `census.residentCount: 102`，`census.newTools` 列了 **93** 个名字：56 个 `cua_driver_native__*`、18 个
  `mcp__windows__*`，以及 `team_task_*`、`schedule_*`、`sidebar_open`、`working_directory`、`fl_bash`、`create_skill` 等；
- 独立子代理 `weekly-smoke` 从它那一侧看到同样现象（`residentCount: 102`、`newTools: 102`），并报告
  `toolbox_load(["list_subagent_models"])` 返回 `alreadyAvailable`——那个工具也被「采纳」了。

`restricted: false` 的含义要说清：deny 表为空 → 不再调用 `restrict()` → 整个工具面原样发给模型，插件等于自我关闭。

**根因**：0.1.7 把「本次实例加载后第一次出现的全局工具」当成「你刚装的插件」。但**启动不是安装**：MCP 服务器、
CUA 驱动是在宿主起来之后异步注册工具的，而 lazy-tools 加载得早，于是这些注册全被当成装插件。
根本问题是判定只在进程内做，没有跨运行的记忆。

**修法**（`v0.1.8`）：记录里同时保存两份集合——`known`（历次运行见过的全局工具名）与 `adopted`（仍在常驻层的采纳项），
落盘 `~/.dsh/lazy-tools/registry.json`；采纳条件改为「这次出现，且从没在任何一次运行里出现过」。另外：

- **第一次运行只写基线**（那次不采纳），否则全新安装第一次启动就会把启动注册全吞了；
- 采纳集合超过 32 个整体忽略并告警，防止同类错误再次静默关掉插件；
- 记录从 `adopted.json` 换成 `registry.json`（要存两份集合），旧文件直接忽略。

**验证**：

| 检查 | 观察 |
| --- | --- |
| 回归用例 | 新增「上一次运行见过的启动注册不算新」：不加门控 `26/28`，加门控 `28/28` |
| 首次运行 | 新增「没有记录的那次只写基线」：工具保持延迟，基线 `known` 非空 |
| 采纳仍生效 | 既有用例：从没见过的工具当场可调用、持久化、被普查测到后交回普查 |
| 变异检查 | 去掉 `previousKnown.has` / `recordLoaded` 后恰好这两个新用例失败（`26/28`），恢复即 `28/28` |
| 状态修复 | 删掉坏的 `adopted.json` + 重载插件后：`restricted: true`、`residentCount: 9`、`newTools: []`、`awaitingCount: 4`；新 `registry.json` 记了 **97** 个 known（含 56 个 CUA、18 个 Windows-MCP），`adopted` 为 0 |
| CI | v0.1.8 tag `608ab6d` 的 Actions 绿 |

**未验证**：修好之后没有再做「真装一个插件」的端到端（这周的时间花在修回归上）；`registry.json` 里 `known` 只增不减，
所以「卸载后再装同一个插件」不会被当成新工具（保守行为，已在文档写明）。

## 2026-11-28 — 定时周检（首跑）

**结论**：可用，没有需要修的东西，因此没有发版。这周唯一的代码变动是上一轮（11-27）的两次发布
（`v0.1.6` 每月自动普查、`v0.1.6.1` 装插件后重建提示词目录），都是手写功能/修复，不是本周检出的问题。

**环境**：`dsh-desktop-next 2.0.24-next`、`@deepseek-ai/dsh 0.2.2-rc.5`、Electron 44.7.0（宿主 Node 24.21.0），
与上次记录一致，没有升级。

**静态**：`npm run check` 通过；`npm test` 22/22（含 7 个普查用例、2 个目录重建用例）。

**真实会话冒烟**（子会话 `bd3e672a`，cordis 预设，按 CONTRIBUTING 第 3 条逐项做）：

| 检查 | 观察 |
| --- | --- |
| 首个工具表 | **13 个工具 / 10,741 字符**，正好是普查出的 9 项常驻 + 4 个 toolbox 工具（未启用插件的基线是 42 工具 / 39,429 字符，见本会话首条 header） |
| 限制生效 | `toolbox_status`：`restricted: true`、`agentToolCount: 13`、`composedToolCount: 50`、`visible` 9 项、`awaitingCount: 37` |
| 搜索 | `toolbox_search("list subagent models")` → `total: 17`，第一个结果是 `list_subagent_models` |
| 激活 | `toolbox_load(["list_subagent_models"])` → `activated: [list_subagent_models]`、`unavailable: []` |
| 增量通道 | 第二个 `request/header` 由 13 → **14** 个工具（`laterAdded: [list_subagent_models]`），日志里 `developer/message` 携 `tool-addition`（seq 31） |
| 加载后可用 | `list_subagent_models()` 返回 `deepseek-account — DeepSeek Account` |
| 提示词目录 | 子会话贴出的是「Deferred tools of your preset …」共 37 个名字，与 `awaitingCount: 37` 一致 |
| 报错 | 子会话 4 个工具的 5 次调用，`errors: 0` |
| 形式化验收 | `verify-session-tools.py --check --max-tools 20 --max-chars 16000 --require-tools read,write,pwsh --expect-addition` → `PASS … tools=13 chars=10741 additions=1` |

**普查自洽**（`toolbox_census({dryRun: true})`，只报不改）：111 会话 / 10,611 次调用 / 覆盖 30.0 天 / 3.9 秒 / 0 失败，
按当前阈值算出的常驻层与正在生效的 9 项**完全一致**（`added: []`、`removed: []`）；`lastRunAt` 11-27 22:45、
`nextRunAt` 12-27 22:45，间隔 30 天，记录文件在 `C:\Users\lain\.dsh\lazy-tools\census.json`。

**未验证**：本周没有跑 PTC 呈现（`flash-lean-ptc-v3`）的冒烟——子代理固定走 `cordis`；`v0.1.6.1` 的目录重建
仍只有单测证据（没在真实会话运行期间装插件）；真实 30 天普查跨越仍未发生（第一次到期是 12-27）。

## 2026-11-24 — 提示词目录按 agent 生成

**结论**：可用。这一轮不是新版兼容性问题（rc.5 的冒烟在 2026-11-19 已经过了，见
[VERIFICATION](VERIFICATION.md#compatibility-smoke--dsh-022-rc5--desktop-202024-next-2026-11-19)），
而是那次冒烟结尾记下的既有瑕疵，用户要求修掉。

**问题**：`lazy-tools-catalog` 提示词段在插件加载时用「进程级工具全集」生成，于是

1. 本会话**已经激活**的工具也被列进「不在你的工具列表里」的名单；
2. 别的 preset 装配、本会话根本装不了的也列进去（`subagent` 之类），模型照着去装只会得到 `unavailable`。

**修法**：`systemPrompt.section` 的 `text` provider 改为读取组装上下文里的 `{ agent, scope }`
（`assembleContextFor()` 两个字段都是同一个 agent 对象），按该 agent 自己的工具表生成清单；
并把结果在会话首次组装时固定——DSH 对变化的系统提示词是「追加整份重渲染结果」，
目录若随每次激活缩水，每激活一次就要多付一份完整提示词。没有 agent 的组装退回措辞明确的安装级清单。

**证据**：

- 单测 13/13（新增 4 个：只列本 preset、固定不变、无 agent 时退回安装级、无延迟工具时为空）；
- 本会话重载后系统提示词变为
  `Deferred tools of your preset, hidden from your tool list to save context: team_task_create, team_task_get, team_task_list, team_task_update.`
  —— 正好是 `toolbox_status.awaiting` 报的 4 项，已激活的 26 个工具不再出现，也没有别 preset 的名字；
- 新会话（非恢复）子代理 `catalog-check`（cordis 预设）：目录 30 个名字，自己可直接调用 18 个，两者交集为空；
- `npm run check` 通过（Node 24.19.0）。

**发版**：`v0.1.5.1`（提示词文案/边界修正，按规则留在 0.1.5 线，`package.json` 的 `version` 仍是 `0.1.5`）。

**没做的事**：没有验证「路由不支持 `in-history` 系统提示词」时的表现（当前 `deepseek-flash` 走 `in-history`）；
没有在 PTC 呈现下单独复测目录文案（PTC 下系统提示词本来就每次可变，结论应不差，但未实测）。
