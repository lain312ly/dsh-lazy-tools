# 交接文档（HANDOFF）

> 给「接手这个项目的人/agent」看的：现状、心智模型、踩过的坑、怎么继续干。
> 读完本文 + [CONTRIBUTING](../CONTRIBUTING.md) + [MAINTENANCE](MAINTENANCE.md) 最新一节，就能无缝接上。
> 写于 2026-12-12，对应 `v0.1.9`。

> **2026-12-19 更新**：DSH 升到 `0.3.0-rc.2` / Desktop `2.0.28-next`，`tools.definitions()` 已移除 → 插件迁到 `getAll()` + PTC root `bindings()`，当前 `v0.1.10`（见 [MAINTENANCE](MAINTENANCE.md) 最新一节）。本文其余内容按 2026-12-12 的 `v0.1.9` 状态写就，§2.4「平台条件工具（gated）」在 0.3 已不适用（`when`/`executable()` 被删，`gated` 恒空）。


## 0. 一句话现状

`dsh-lazy-tools` 是一个自用、已发布到 GitHub 的 DSH 插件（不是 npm）：把不常用的工具从每次请求里隐藏，
模型需要时用 `toolbox_search` / `toolbox_load` 按需加载；常驻层由**每月自动普查**按真实调用量重算。
`main` 干净、CI 绿、测试 30/30、最新 tag `v0.1.10`（安装片段指向 `#v0.1.10`）。

## 1. 仓库与运行环境

| 项 | 值 |
| --- | --- |
| 仓库 | `D:\AI-lain\code-learning\dsh-lazy-tools`，GitHub `lain312ly/dsh-lazy-tools`（`main`，只发 tag，不发 npm） |
| 当前版本 | `package.json` `0.1.9`；tag `v0.1.9`（`95780ff`），其后只有一次文档提交 |
| 安装方式 | profile `desktop` 里以 `link:D:\AI-lain\code-learning\dsh-lazy-tools` 安装，entry id `include:lazy-tools` |
| DSH | `@deepseek-ai/dsh 0.2.2-rc.5` / Desktop `2.0.24-next` / Electron 44.7.0（宿主 Node 24.21.0）/ PATH Node 24.19.0 |
| 测试 | `npm test` → 30/30；`npm run check` 通过 |

改完 `index.js` 必须让插件**重新加载**才生效（配置改动同样靠这一步）：

```
plugin_manager({ action: "set_plugin", target: "include:lazy-tools", enabled: false })
plugin_manager({ action: "set_plugin", target: "include:lazy-tools", enabled: true })
```

重载后**立刻**调一次 `toolbox_status`，确认 `restricted: true`，且 `awaiting` 与 `gated` 没有互相串台。

## 2. 心智模型（先看这一节，代码是照着它写的）

### 2.1 四层 + 会话激活

```
常驻层 = ② 普查结果 ∪ ③ visible ∪ ④ 装插件时采纳的
① 内置 DEFAULT_VISIBLE 只在还没有 ② 时兜底
每次请求发给模型的工具 = 本会话装配面 − (不在常驻层 且 本会话没 toolbox_load 过)
```

- `toolbox_load` 是**会话级**的：续聊还在（从会话日志重放），新会话没有；本会话已加载的**收不回来**（`addition-only` 路由丢弃 `tool_removal`）。
- 插件用 `agent.ctx.tools.restrict({deny})`（per-agent）隐藏其他工具：**只能取消隐藏，不能创造工具**。

### 2.2 普查（每月自动重算）

- 数据源：DSH 的 `sessionQuery` 服务（`listSessions` + `inspectSession`），数 `tool/call` 与 `tool/ptc-dispatch`；
- 判定：日均 ≥`minCallsPerDay`(3) 且 schema ≤`maxSchemaChars`(1500) → 常驻；日均 ≥`dominantCallsPerDay`(50) → 无论 schema 都常驻；
- 分母是**实际覆盖天数**（不是固定 30），样本上限 `maxSessions`(200)；
- 计时锚在「跑完一次普查」：`lastAt + intervalDays`；没记录时加载后 30 秒跑第一次；`intervalDays: 0` = 只手动；
- 结果存 `~/.dsh/lazy-tools/census.json`，重启采用不重扫；阈值一变旧结果作废。

### 2.3 新工具采纳（④）

- 插件运行时注册的**全局**新工具直接进常驻层，记在 `~/.dsh/lazy-tools/registry.json`（`known` + `adopted`）；
- 「新」= **从没在任何一次运行里见过**（不是「加载之后出现」）；第一次运行只写基线，不采纳；
- 普查测到它就把它从 `adopted` 移除，交回普查；`adopted` 超过 32 个整体忽略并告警。

### 2.4 平台条件工具（gated）

注册时带 `{ when: ({agent}) => ... }` 的工具（agent-team 的 `team_task_*`、`remote_*`、`web_fetch`、`web_search`、
`exit_plan_mode` …）：`definitions()` 会列出，但**每一步是否放行由它主人决定**。插件把它们记在 `state.gated`：

- **照常隐藏**（与非条件工具一样进 deny），但**不推销**：不进 `awaiting`、不进提示词目录、`toolbox_search` 搜不到；
- `toolbox_load` 归到 `platformGated`；`toolbox_status.gated` 列出它们；
- **不要**为了「不碰它们」把它们排除出 deny 表——0.1.9 第一版这么做，22 个条件工具全放行，`restricted` 直接变 `false`。

### 2.5 提示词目录

- `ctx.systemPrompt.section('lazy-tools-catalog')`，按**组装上下文里的 agent** 生成（`{agent, scope}`），只列该 agent 的延迟工具；
- 每 agent **冻结**在首次组装（变更系统提示词会被「追加」整份 prompt）；组成变化（装插件、切预设）时才重建。

## 3. 代码地图（`index.js` 单文件，零依赖）

| 位置（约） | 内容 |
| --- | --- |
| 1–60 | 模块注释、`DEFAULT_VISIBLE`、`DEFAULT_CENSUS`、`ADOPTED_LIMIT` |
| 60–180 | `normalizeConfig`（含 `visible` / `newTools` / `census.*` 的钳制） |
| 190–250 | `residentSet()`（四层叠加）、`layerOf`、`adopt` 辅助 |
| 250–345 | `absorb` / `globalDefinitions` / `snapshotFor` / 采纳判定 + 基线写入 |
| 345–470 | `denyFor` / `restrictAgent` / `gatedNamesOf` / `manageable` / `liftRestriction` / `settleRestriction` / `applyRestriction` |
| 470–560 | `stateFor` / `ensureState` / `agentView` / `poolFor` / `awaitingNames` |
| 560–660 | `agentOfAssembly` / `catalogFor` / `personalCatalog` / `installationCatalog` |
| 660–1000 | census：`dshHome` / `loadRegistryRecord` / `flushRegistry` / `countCalls` / `runCensus` / `scheduleCensus` |
| 1000–1350 | 四个工具注册：`toolbox_search` / `load` / `census` / `status` |
| 1350–末尾 | 提示词段注册、`loadCensusRecord()`、活 agent 扫描、`scheduleCensus()` |

## 4. 六个已经踩过的坑（改动前务必对照）

| 版本 | 事故 | 现在靠什么防住 |
| --- | --- | --- |
| 0.1.1 | 用进程级「全集」判断可加载 → 把别的预设的工具报成已激活，调用报 `unknown tool` | 只用 `agent.ctx.tools.definitions(agent)` 的快照 |
| 0.1.2 | 插件重载释放限制后不再补回，老会话静默跑全量 | 加载时扫描 `ctx.agents.list()` 补限制 + `ensureState` |
| 0.1.3 | `toolbox_status.visible` 用 `pool` 过滤，报告本步调不了的幽灵工具 | 改用 `view`；不变量 `visible ⊆ callable`、`awaiting ∩ callable = ∅` |
| 0.1.5.1 / 0.1.6.1 | 提示词目录按进程生成、且装插件后不重建 | 按 agent 生成、冻结、组成变化时失效缓存 |
| 0.1.8 | 把启动期异步注册的 MCP/CUA 工具当成「新装插件」，一次采纳 93 个 → deny 表空、`restricted:false` | `known` 跨运行记忆 + 首次只建基线 + 32 上限 |
| 0.1.9 | 带 `when` 条件的工具被当成可加载 → load 成功、调用 `unknown tool` | `state.gated`：照常藏、不推销（见 §2.4） |

**共同教训**：这个插件的错误几乎都长成「报告的和实际的不一致」。任何新功能都要回答：
「`definitions()` 说有 / 我们以为能调 / 平台真的放行」这三者是否一致？

## 5. 本机当前状态（2026-12-12 实测）

| 项 | 值 |
| --- | --- |
| 普查记录 | 109 会话 / 10,069 次调用 / 覆盖 29.9 天；`lastAt` 2026-11-27T14:45Z，下次到期 **2026-12-27** |
| 普查常驻层 | `pwsh` `edit` `read` `write` `read_image` `todo_write` `grep` `web_fetch` `job_output` |
| 钉住的 `visible` | `web_search` `fl_bash`（写在 profile patch，见 §6） |
| 采纳 | `remote_list_host_web_services`（`registry.json` 的 `known` 112 项） |
| 结果 | `residentCount: 12`、`gated: 22`、某会话 `restricted: true` |

## 6. 常驻层怎么改（完整流程在 README）

永久改动写在 profile 的 `~/.dsh/profiles/desktop/cordis.patch.yml`：

```yaml
- id: lazy-tools
  config:
    promptSection: true
    searchLimit: 8
    statusTool: true
    resumePreserve: true
    newTools: resident
    visible: [web_search, fl_bash]     # ← 只改这一行
    census:
      enabled: true
      intervalDays: 30
      windowDays: 30
      minCallsPerDay: 3
      maxSchemaChars: 1500
      dominantCallsPerDay: 50
      maxSessions: 200
      apply: true
      startDelayMs: 30000
```

**这个 patch 方言是整块替换 `config`**：只写 `visible` 会把 `census.*` 冲回默认，所以永远重述整块。
改完停用→启用一次 `include:lazy-tools`，再用 `toolbox_status` 看 `visible` / `residentCount`。

## 7. 发版规则（`CONTRIBUTING.md` 有完整版）

| 情况 | 做法 |
| --- | --- |
| 小修（文案、边界、单个返回值） | 当前线打四段 tag：`v0.1.9.x`，`package.json` 的 `version` 不动 |
| 大问题 / 新功能 / 破坏兼容 | 次版本 +1：`0.1.10`，同步 README 安装片段，打 `v0.1.10` |

发版前 `git tag` 看一下当前最新 tag，别照抄本文的数字。发布只走 GitHub tag，`private: true` 保持。

## 8. 每周维护任务（已挂在**这个会话**上）

| 项 | 值 |
| --- | --- |
| 任务 id | `schedule-fecfd776-bcc1-4d5f-9052-9ca319f9c77c` |
| 时间 | 每周六 08:00（Asia/Shanghai），下次 **2026-12-19 08:00** |
| 投递目标 | `session-258e897a-…`（即本会话）；换会话要 `schedule_edit` 改 target，否则仍投回这里 |
| 流程 | 环境 → `npm run check`/`npm test` → 真实会话冒烟（复用 `weekly-smoke` 角色）→ 修 bug 发版 → 写 `docs/MAINTENANCE.md` 并推送 |
| 报告 | `docs/MAINTENANCE.md` 顶部表格新增一行 + 分节；口径见 CONTRIBUTING |

冒烟必须**真的 load 一个非常驻、非 gated 的工具并调用它**——只 load 已常驻的工具测不到幽灵激活（0.1.9 就是因此漏了两周）。

## 9. 接手第一步清单

1. `cd D:\AI-lain\code-learning\dsh-lazy-tools`，`git status` 干净、`git describe --tags` = 最新 tag；
2. `npm run check && npm test`（应 30/30）；
3. 本会话调 `toolbox_status`，确认 `restricted: true`、`awaiting` 与 `gated` 不重叠；
4. 读 [MAINTENANCE](MAINTENANCE.md) 最新一节 + [VERIFICATION](VERIFICATION.md) 里最新两节，知道最近两次事故；
5. 有活就按 §7 发版，并在 `MAINTENANCE.md` 记一笔（即使无改动也要记「可用，无改动」）。

## 10. 已知未验证 / 待办

- 条件当下为 true 的 gated 工具是否被平台正确放行（插件现在完全不碰它们）；
- 其它预设里是否还有非 `when` 形式的「声明了但调用被拒」；
- 真实 30 天普查跨越尚未发生（第一次到期 2026-12-27），到期后要确认结果自动生效；
- 想按工作区/会话分别改工具层级：**没做**（评估过，需要额外状态；`visible` + `toolbox_load` 目前够用）。
