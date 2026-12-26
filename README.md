# dsh-lazy-tools

**定位：本插件不改变任何工具的可用性，只改变它何时出现在工具表里** —— 被藏起来的工具，模型下一步就能用
`toolbox_load` 装回来，不需要人工干预。

> **TL;DR** — A zero-dependency DeepSeek Harness (DSH) bundle that keeps a
> curated tool surface resident and hides everything else behind a per-agent `tools.restrict({ deny })` restriction.
> Hidden tools are discovered with `toolbox_search` and activated with `toolbox_load`; the activation travels through
> the DeepSeek `tool_addition` channel, so no tool definition is ever resent. On the reference profile this cut the
> per-request tool declarations from **39,429 to 14,496 characters (−63%)** without removing any installed tool.
> It never makes a tool unavailable: it only changes when a tool appears in the tool table, and the model can restore
> any hidden tool in one step.
>
> Install: **Plugin Manager → Install bundle → `github:lain312ly/dsh-lazy-tools#v0.2.0`**

## 它解决的问题

装满插件的 profile，工具声明（`request/header.tools`）很容易到 4 万字符：这些 schema 随每个请求一起发送，进了前缀缓存，
而绝大多数会话实际只用到其中 5–10 个工具。

`dsh-lazy-tools` 把工具面拆成两层：

- **常驻层**：按参考环境近 30 天 200 个会话、17,166 次工具调用的统计挑选，非延迟工具里月调用 ≥100 次且 schema <1.5k 字符的保留常驻
  （`read` `write` `edit` `glob` `grep` `pwsh` `bash` `read_image` `web_fetch` `todo_write` `ask_user_question` `skill`
  `present` `job_list` `job_output` `job_kill` `exit_plan_mode`），可用 `visible` 增补；
- **延迟层**：其余全部已安装工具。它们不在初始工具表里，只在系统提示词里留一段紧凑目录，模型用 `toolbox_search` 查找、
  用 `toolbox_load` 激活。目录按**该 agent 自己的**工具表生成（不列别的 preset 才有的工具，也不列本会话已加载的），
  并在会话首次组装时固定下来——DSH 对变化的系统提示词是「追加」而不是原地重写，目录若随每次激活缩水，每激活一次就
  要多付一份完整提示词。

`run_code`（PTC 传输层）无法被 `tools.restrict()` 命名，因此天然常驻。

## 工作机制

1. `agent/created` 时，插件先读取**该 agent 自己的**工具视图（此时还没有本插件的限制），把「不在常驻层」的名字组成 deny 表，
   再调用 `agent.ctx.tools.restrict({ deny })`。用 deny 而不是 allow：preset 以 scope 局部注册的核心工具
   （`read`/`write`/`pwsh` 等）不在全局注册表里，allow-list 会把它们一起藏掉；
2. 模型调用 `toolbox_load(["name"])` 后，名字进入该会话的激活集合，插件撤销旧限制、重新读取该 agent 的工具视图，按新集合重建 deny 表；
3. 工具表变化后，agent-loop 自动写入一条 `developer/message`（source `tool-registry`，含 `tool-addition` 块）；
4. 路由声明了 `toolUpdate` 能力时，DeepSeek 适配器把该块序列化为 `tool_addition` 并给本次请求加上
   `anthropic-beta` 的 tool-changes 头——追加激活块，而不是重写前缀；
5. 路由没有声明该能力时，DSH 会剥掉 developer 消息、让工具直接在下一次的工具表里生效：功能仍然可用，只是省下的是
   初始工具表而非增量通道。

激活状态不落盘：恢复会话时从 `session.toolHistory()` 推导（会话日志是唯一真相），因此续聊、fork 都一致。
`resumePreserve`（默认开启）把历史里已声明过的非常驻工具视为已加载，避免续聊后工具突然消失。

不修改 DSH 内核，不引入任何依赖，工具定义就是 `ctx.tools.register` 认识的普通对象。

## 安装

前置条件：DeepSeek Harness Desktop 或 `dsh web`，且会话使用 DeepSeek 路由（只要路由支持工具更新即可，见「兼容性」）。

**方式一：GUI**（推荐）— 打开插件管理，安装 bundle，填：

```
github:lain312ly/dsh-lazy-tools#v0.2.0
```

**方式二：让 agent 装** — 对 agent 说「安装 `github:lain312ly/dsh-lazy-tools#v0.2.0` 这个 bundle」，
它会调用 `plugin_manager` 的 `install_bundle`（target 同上）。

**方式三：手动** — 往 `~/.dsh/profiles/<profile>/package.json` 加依赖与 bundle 条目：

```json
{
  "dependencies": {
    "dsh-lazy-tools": "github:lain312ly/dsh-lazy-tools#v0.2.0"
  },
  "dsh": {
    "profile": {
      "bundles": ["...已有序列表...", "dsh-lazy-tools"]
    }
  }
}
```

然后在 profile 目录执行 `pnpm install`（或让 DSH 重启时补装），重启 DSH。

安装后，**新对话立刻**生效；已经开着的会话会在插件加载时被补上限制（0.1.2 起），但如果该会话日志里已经声明过
全量工具，这些工具会按「已加载」保留（`resumePreserve`，否则模型手里有名字却调不动）。想看到完整的「首请求只剩
常驻层」，新开一个对话即可。

装好之后想调整「哪些工具常驻」——包括怎么改、怎么让它立刻生效、怎么确认改对了——见
[「改工具层级：一次改到底的完整流程」](#改工具层级一次改到底的完整流程)。

## 配置

默认值写在 `cordis.patch.yml` 的 `lazy-tools` 行；在 profile 级 patch 里覆盖同一个 `id` 会整体替换该行的 `config`：

```yaml
- id: lazy-tools
  config:
    visible: [subagent, web_search]
```

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `visible` | `[]` | 追加到常驻层的工具名；不存在的名字会被忽略（普查不会覆盖它）。详见[「改工具层级」](#改工具层级一次改到底的完整流程) |
| `promptSection` | `true` | 是否注入「延迟工具目录」提示词段 |
| `promptOrder` | `3150` | 该段的排序号（在 MCP_SERVERS 与 TOOLS_SDK 之间） |
| `searchLimit` | `8` | `toolbox_search` 默认返回条数，上限 50 |
| `statusTool` | `true` | 是否注册 `toolbox_status` |
| `resumePreserve` | `true` | 续聊时把历史里已声明的工具视为已加载 |
| `newTools` | `"resident"` | 装插件时新注册的工具放哪层：`"resident"`（直接常驻）/ `"deferred"`（先藏起来等普查） |
| `adoptionBatchLimit` | `5` | 150ms 内出现超过这么多「从未见过」的新工具时不直接常驻，先扣在 `census.pendingNew` 等普查；`0` 关闭 |
| `aliases` | `{}` | 给 `toolbox_search` 配的额外搜索词，如 `{ "schedule_list": ["定时任务"] }` |
| `census.enabled` | `true` | 是否定期自动普查 |
| `census.intervalDays` | `30` | 两次普查的间隔天数，**`0` = 只手动跑**（`toolbox_census`） |
| `census.windowDays` | `30` | 统计窗口 |
| `census.minCallsPerDay` | `3` | 日均调用低于此值 → 延迟 |
| `census.maxSchemaChars` | `1500` | schema 大于此值就不常驻（除非满足下一条） |
| `census.dominantCallsPerDay` | `50` | 日均高于此值 → 不论 schema 多大都常驻 |
| `census.maxSessions` | `200` | 最多看多少个最近会话（样本上限） |
| `census.apply` | `true` | 是否把普查结果真的写进常驻层；`false` 只记录不生效 |
| `census.startDelayMs` | `30000` | 首次普查在加载后多久开跑 |

## 常驻层会自动按你的用量重算（每月）

装好之后什么都不用配：插件会数你自己会话里的工具调用，据此决定哪些工具留在常驻层、哪些进延迟层。

- **计时锚在「跑完一次普查」，不是装插件那一刻**：每次普查结束写一个时间戳，下次在它之后
  `census.intervalDays`（默认 30 天）到期。全新安装时没有记录，所以加载后约 30 秒先跑一次，之后再按间隔轮转。
  重启 DSH 不会把到期时间推后（读的是记录里的时间戳）。
- **周期随你改**：`census.intervalDays` 支持 1–365 天；设 `0` 就完全关掉自动普查，只留手动。
- **改了阈值会重算**：`windowDays` / `minCallsPerDay` / `maxSchemaChars` / `dominantCallsPerDay`
  任一变了，旧结果作废、下一次到期时按新规则重跑。
- **`visible` 永远是加号**：无论普查算出什么，你写进 `visible` 的工具一定常驻——它不会被某个月的统计悄悄挤掉。
- **想在生效前先看结果**：`toolbox_census({dryRun: true})` 只报数字不改任何东西；
  `census.apply: false` 则每月照常测、写进记录，但不改动常驻层。

判定规则（与 `scripts/tool-census.py` 一致）：

- 日均 ≥`minCallsPerDay`（默认 3）且 schema ≤`maxSchemaChars`（默认 1500 字符）→ 常驻；
- 日均 ≥`dominantCallsPerDay`（默认 50）→ 无论 schema 多大都常驻（`pwsh` 就是这一条保住的：schema 5.0k，
  但日均 60 次，藏它只会给每个会话加一步加载）；
- 其余 → 延迟层；`run_code` 永远常驻且不能写进 `visible`；`toolbox_*` 五个工具（含 `toolbox_why`）自动可用；
- **新装插件的工具不参与这条判定**，它们直接常驻（见下）。

装插件时新注册的工具没有历史可查，所以 `newTools`（默认 `"resident"`）让它们当场进常驻层，并记进
`~/.dsh/lazy-tools/registry.json`（重启后仍然常驻）。等普查真的测到它——也就是它在窗口里被调用过——就从记录里删掉，
交回上面那条规则判定（用得少就掉回延迟层）。

「新」的判定很关键，0.1.7 就是在这里翻车的：只按「加载之后出现的名字」算新，会把**启动期异步注册**的 MCP 服务器、
CUA 驱动的工具（本机 90 多个）全当成新插件采纳，常驻层覆盖整个工具面，插件等于自我关闭。现在改成：

- 记录里保存**历次运行见过的全局工具名**（`known`），只有「这次运行出现的、且从没在任何一次运行里出现过」才算新装；
- 只有**全局注册表**里的名字参评：预设自己 scope 里注册的（`read`/`write`/`pwsh` 之类）每个新会话都是第一次出现，
  算成新工具会让普查的结论每次被冲掉；
- **第一次运行只建立基线**（那一次不采纳任何东西），从第二次运行起才判断「新」；
- 采纳记录超过 32 个就整体忽略并告警——正常装插件不会一次加几十个工具，超过只可能是又踩回启动期那一类错误。

想恢复旧行为（先藏起来、等普查）就设 `newTools: "deferred"`。

统计口径（诚实版）：只读本机会话日志，只统计窗口内、最近的 `maxSessions` 个会话（默认 200，够覆盖一个月的常规使用）；
分母用**实际覆盖的天数**而不是固定 30 天，所以刚用几天的新机器不会因为「除以 30」而把所有工具都判成低频；
统计里会混进你已卸载插件留下的工具名（`ops_*`、`compress` 之类），它们本来就不在本预设的工具面里，不会造成影响。
结果落在 `~/.dsh/lazy-tools/census.json`（DSH_HOME 不在默认位置时跟着 DSH_HOME 走），可以自己看、删了就重算。

> 想知道「我现在到底该改哪个键、改完怎么确认」，直接跳到[「改工具层级：一次改到底的完整流程」](#改工具层级一次改到底的完整流程)——那里有决策表、逐步操作和常见坑。

## 手动触发 / 手动核对

| 方式 | 用法 |
| --- | --- |
| 让模型跑一次 | `toolbox_census`（`dryRun: true` 只报不改），会顺手把结果写进记录并重置间隔 |
| 查某个工具为什么在/不在常驻层 | `toolbox_why({ "name": "fl_bash" })`（来源、调用量/阈值、census 判定、是否被采纳刹车拦下） |
| 看当前状态 | `toolbox_status` 的 `census` 字段：`source`、`lastRunAt`、`nextRunAt`、`measuredDays`、`sessions`、`calls`、`residentCount`、`record` |
| 不开 DSH 先看看 | `python scripts/tool-census.py`（只读日志、不写文件，需要 Python 3.10+ 与 `zstandard`） |

```bash
python scripts/tool-census.py            # 最近 30 天，日均 ≥3 次算 resident
python scripts/tool-census.py --days 60 --min-calls-per-day 5
python scripts/tool-census.py --json     # 机器可读，便于自己再加工
```

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `--days` | `30` | 统计窗口（天） |
| `--min-calls-per-day` | `3` | 日均调用低于此值 → `defer` |
| `--max-schema-chars` | `1500` | schema 超过此值就不常驻（除非满足下一条） |
| `--dominant-calls-per-day` | `50` | 日均高于此值 → 无论 schema 多大都 `resident` |
| `--sessions` | `~/.dsh/sessions` | 日志根目录（DSH_HOME 不在默认位置时用） |
| `--json` | 关 | 输出完整 JSON（含每个工具的 `rows`） |

> 脚本在仓库的 `scripts/tool-census.py`；从 GitHub 安装的 bundle 里它位于
> `~/.dsh/profiles/<profile>/node_modules/dsh-lazy-tools/scripts/`（0.1.5 起随包发布）。
> 插件内部的普查不依赖 Python，走 DSH 的 `sessionQuery` 服务读同一批日志。

本机实测（2026-11-27，`toolbox_census` 真实运行）：109 个会话、10,069 次调用、覆盖 29.9 天、耗时 3.7 秒，
算出常驻层 9 项（`pwsh` `edit` `read` `write` `read_image` `todo_write` `grep` `web_fetch` `job_output`）；
同期 `subagent`（日均 0.8 次、schema 2.3k）、`skill`、`present`、`glob` 进了延迟层。

## 改工具层级：一次改到底的完整流程

这一节把「让某个工具常驻 / 让它回到延迟层 / 整层重排」的完整操作写清楚：改哪个文件、写什么、怎么生效、
怎么验证、改错了怎么退。如果只想记一句话——**永久改动都写在 profile 的 `cordis.patch.yml` 里的 `visible`**。

### 0. 先弄清一个工具为什么现在在这一层

常驻层是四个来源叠加出来的，看 `toolbox_status.census.source` 能确认当前走的是哪一个：

| 来源 | 存在哪里 | 什么时候生效 | 怎么改 |
| --- | --- | --- | --- |
| ① 内置默认 `DEFAULT_VISIBLE`（17 项） | 代码里 | **只在还没有任何普查结果时**（`source: default-list`） | 不需要改；它只是首次运行的兜底 |
| ② 每月普查结果 | `~/.dsh/lazy-tools/census.json` | 普查跑过一次之后（`source: census`） | 改阈值，或手动跑 `toolbox_census` |
| ③ 你钉住的 `visible` | profile 的 `cordis.patch.yml` | 插件加载时 | **最常用的手动开关，本文主体** |
| ④ 装插件时采纳的工具 | `~/.dsh/lazy-tools/registry.json` | 插件在运行时注册新工具后 | `newTools` 开关，或等普查测到它 |

**常驻层 = ② ∪ ③ ∪ ④**（有 ② 时不再看 ①），**其余全部进延迟层**。每次请求发给模型的工具面是：

```
本会话装配到的工具  −  （不在常驻层 且 本会话没 toolbox_load 过）  =  这一次发给模型的工具
```

`toolbox_load` 是**会话级**的：它只影响当前这个会话（续聊还在，因为从会话日志推导），不写进上面任何一层。
想让改动对所有会话长期有效，就得改 ③。

### 1. 让某个工具永久常驻（最常见操作）

以 `web_search`、`fl_bash` 为例，四步：

**第 1 步：找到 profile 的补丁文件**

```
<DSH_HOME>/profiles/<profile>/cordis.patch.yml
例如  C:\Users\lain\.dsh\profiles\desktop\cordis.patch.yml
```

**第 2 步：加一条 `lazy-tools` 覆盖块**（如果已经有一条，就改它的 `visible`）

```yaml
# dsh-lazy-tools: 把常用工具钉进常驻层
- id: lazy-tools
  config:
    promptSection: true
    searchLimit: 8
    statusTool: true
    resumePreserve: true
    newTools: resident
    visible: [web_search, fl_bash]      # ← 只改这一行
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

> ⚠️ **这个 patch 方言是「整块替换 `config`」**：如果只写 `visible: [web_search]`，其余键会被重置成插件内置默认
> （也就是上面这张表里的值）。两者现在恰好相同，但以后版本改了默认值就会对不上——所以**永远重述整块**。
> 改之前先备份：`Copy-Item cordis.patch.yml cordis.patch.yml.bak`。

**第 3 步：让它生效**

在 GUI 里打开插件管理，把 `dsh-lazy-tools` 停用再启用即可（不用重启 DSH）。这一步的作用是让插件重新读取
`cordis.patch.yml`——只改文件不重载，运行中的实例还用着旧配置。

如果让 agent 代劳，就是这一对调用（`target` 是 profile 里的行 id）：

```
plugin_manager({ action: "set_plugin", target: "include:lazy-tools", enabled: false })
plugin_manager({ action: "set_plugin", target: "include:lazy-tools", enabled: true })
```

从 GitHub 安装的 bundle 也一样；只有改了 `index.js` 里的**代码**才必须重启 DSH，改**配置**只需重载这一行。

**第 4 步：验证**

```
toolbox_status()
```

看三个字段：

- `visible` 里出现你钉的名字（这里是 `web_search`、`fl_bash`）→ 成功；
- `residentCount` 比之前多了相应的项数（本机示例：9 → 11）；
- `awaiting`（延迟清单）里不再有它。名字写错时不会报错，只会**静默消失**，所以一定要回来看 `visible`。

想确认「新会话真的带上」而不是只看本会话：开一个新对话再看它的首个 `request/header` 工具数，或在新会话里
调 `toolbox_status` 看 `visible`。

**改错了怎么退**：把 `visible` 改回原值（或删掉整块），再做一次第 3 步；也可以用备份文件覆盖回去。

**本机实测**（2026-12-09，按上面四步加了 `visible: [web_search, fl_bash]`）：重载后 `visible` 从 9 项变 11 项、
`residentCount: 11`、`awaiting` 只剩 `team_task_create/get/list/update` 四项，全程没重启 DSH。

### 2. 只在当前会话临时用一下

不用改任何文件：

```
toolbox_load({ "names": ["web_search"] })
```

下一步就能调；本次会话后续都可用，**续聊也还在**（从会话日志重放）。但新开一个对话就没有了——
这正是「临时」和「永久」的区别。反过来，本会话里已经 load 过的工具**收不回来**（`addition-only` 路由会丢弃
`tool_removal`），想让某个工具在本会话变回延迟，只能开新会话。

### 3. 让某个工具回到延迟层

插件**没有「排除名单」这个配置**（`visible` 只能加、不能减），所以有三条路：

1. **等普查**：它在窗口内的日均掉到 `minCallsPerDay`（默认 3）以下，下一次普查就会把它判回延迟层；
2. **立刻重判**：`toolbox_census()` 手动跑一次，按当前窗口重新计算并生效（先 `dryRun: true` 看数字）；
3. **整层收口**：把 `census.apply` 设成 `false`，此时普查只记录不生效，常驻层退回「内置默认 17 项 ∪ `visible`」
   （外加 ④ 里尚未被普查测到的采纳项）——没被钉的工具全部进延迟层。这是「我只想留自己指定的那批」的做法，
   代价是每月的统计不再自动起作用。

### 4. 整层重排（改阈值 / 手动重算）

阈值决定普查怎么判，改完不需要重跑代码，下一次普查（或下一次手动 `toolbox_census`）就按新规则来：

| 想要的效果 | 改哪个键 |
| --- | --- |
| 更多工具常驻 | 调低 `census.minCallsPerDay`（比如 3 → 1.5）；或调高 `census.maxSchemaChars`（1500 → 3000） |
| 更少工具常驻、省更多字符 | 调高 `census.minCallsPerDay`；调低 `census.maxSchemaChars` |
| 「用得很多但 schema 很大」的工具更容易留下 | 调低 `census.dominantCallsPerDay`（50 → 20） |
| 统计窗口更长/更短 | `census.windowDays`（30 → 60） |
| 完全关掉自动普查 | `census.intervalDays: 0`（只保留手动） |

顺序建议：**先 `toolbox_census({dryRun: true})` 看按当前阈值会得到什么**，再决定改哪个键，最后正式跑一次确认。

### 5. 常见坑（改完发现「没效果」先看这里）

| 现象 | 原因 |
| --- | --- |
| 改了 `visible` 没变化 | 只改了文件，没做第 3 步的重载 |
| 改完常驻层少了别的工具 | patch 只写了 `visible`，整块 `config` 被替换，`census.*` 回默认 |
| 写了工具名但没生效 | 名字拼错（静默忽略），或该工具根本不在这个预设的装配面里 |
| 本会话里工具还在 | 它已经被 `toolbox_load` 激活过，`resumePreserve` + `addition-only` 让它留在本会话；看新会话 |
| `run_code` 写进 `visible` 没反应 | PTC 传输层，`tools.restrict()` 不能命名它，天然常驻 |
| `toolbox_load` 说激活了，调用却报 `unknown tool` | 0.1.8 及以前的老毛病：该工具带步骤条件（`when`），平台按条件放行，本插件却把它当「可加载」。0.1.9 起这类工具进 `toolbox_status.gated`，`toolbox_load` 回 `platformGated` 而不是假装激活 |
| 常驻层看起来比 `visible` 多 | 正常：还有普查结果（②）和装插件采纳的工具（④），看 `toolbox_status.census.source` |

### 6. 一页速查

| 我想…… | 改哪里 | 生效方式 |
| --- | --- | --- |
| 让某工具永久常驻 | `cordis.patch.yml` 的 `visible` | 停用→启用 `include:lazy-tools` |
| 让某工具只在本会话可用 | `toolbox_load` | 立即 |
| 让某工具不再常驻 | 等普查 / `toolbox_census` / `census.apply: false` | 下一次普查或手动 |
| 整层按新阈值重排 | `census.*` 阈值 | 下一次普查或手动 |
| 先看看会变成什么样 | `toolbox_census({dryRun: true})` | 只报不改 |

几条经验（避免把好工具藏起来）：

- **延迟层最划算的是「schema 大、频率低」的工具**（`subagent`、`workflow`、`office_*`、`cua_driver_native__*`）——
  它们一年也用不了几次，却每次都在占位置；
- **不要为了省字符把高频小工具藏起来**：`read`/`grep`/`todo_write` 这种几百字符、一天几十次的，藏了只会多一步加载；
- **一次普查的结论不要当成铁律**：某个月你把某个工具用得少了，它就会掉回延迟层——需要时 `toolbox_load` 一次就回来，
  或者直接写进 `visible` 钉住；
- 连「延迟工具目录」提示词段都不想要可以设 `promptSection: false`，但模型就不知道还有哪些工具可加载，只会在明确知道名字时才 `toolbox_load`——通常不建议。

## 工具

| 工具 | 作用 |
| --- | --- |
| `toolbox_search(query, limit?)` | 在**当前预设能拿到的**已隐藏工具里按分词后的关键词搜索，返回名称、一句话描述 |
| `toolbox_load(names[])` | 激活指定工具；返回参数名与必填项，下一步即可调用。本预设没装配的名字会出现在 `unavailable` 里，不会被伪造成"已激活"；带步骤条件的注册（见 `platformGated`）不在本插件管理范围，会单独报出来而不是假装激活 |
| `toolbox_status()` | 诊断：provider/model、路由 `toolUpdate` 能力、`composedToolCount`（本会话真实工具面）、`visible`（本步真能调用的常驻工具，`visible ⊆ agentToolCount`）、常驻/已加载/未加载清单、`gated`（带 `when` 条件、由平台自己决定可用性的工具，本插件不碰）、`dropped`（因切预设而失效的激活）、`census`（上次/下次普查时间、样本量、常驻项数、记录文件路径） |
| `toolbox_census(dryRun?)` | 立刻数一遍工具调用并重算常驻层；`dryRun: true` 只报 `resident`/`inForce`/`added`/`removed` 和 top 15，不改任何东西 |

名字已经知道时只需一步：`toolbox_load(["schedule_list"])`。`toolbox_search` 是「只知道意图、不知道名字」时的兜底。

## 实测数据

测试环境：DSH Desktop 2.0.23-next / 2.0.24-next、`@deepseek-ai/dsh@0.2.2-rc.3` / `0.2.2-rc.5`、Windows、`desktop` profile。

| 场景 | 首个 `request/header` | 字符 |
| --- | --- | --- |
| 未启用插件 | 42 个工具 | 39,429 |
| 已启用插件 | 18 个工具 | 14,496 |
| 禁用回归 | 41 个工具 | 38,941 |

- 18 = 常驻层 16 项里当时已注册的 15 项 + 3 个 toolbox 工具（`exit_plan_mode` 由 preset 在首个请求后注册）；
  其余约 24 个工具进入延迟层，`toolbox_status` 报告 `awaitingCount: 87`（含只在其它 agent 视图里的工具）；
- 路由能力实测 `toolUpdate: "addition-only"`，`toolbox_load` 后会话日志出现 `developer/message(tool-addition)`，
  被加载的工具紧接着就能调用；
- 单轮 `inputTokens` 约 6,795（子会话实测）。

完整证据（22 条事实、10 项自检、复现命令）见 [docs/VERIFICATION.md](docs/VERIFICATION.md)。

**PTC 预设（`ptc`）实测**（2026-11-18，同一任务跑两次 + 一次对照）：`request/header.tools` 恒为 `[run_code]`，
工具面在系统提示词的 `ToolArgsMap` SDK 块里——对照 57,065 字符 / 31 个工具，开插件后 **19,907 字符 / 16 个工具
（−65.1% / −59% 系统提示词）**；每步平均 input token 从 1,506.9 降到 891.3 / 1,123.3，三个会话的工件（测试、报告）
全部通过。细节与偏差记录见 `_lazy-test/EVAL.md`（工作区，不随仓库发布）。

## 兼容性

**先看你的预设是哪种工具呈现方式**，这决定插件能省在哪里、怎么省：

| 呈现方式 | 典型预设 | 模型看到的工具面 | 插件的作用 |
| --- | --- | --- | --- |
| **native**（默认） | `standard`、`cordis`、`minimal`，以及没声明 executor 的自定义预设 | 每个工具一个 schema，进 `request/header.tools` | 首条请求直接少发几十个 schema；`toolbox_load` 走**增量 `tool_addition`**，追加而不重写前缀 |
| **PTC** | `ptc`（挂 `tool-executor-ptc`）、`flash-lean-ptc-v3`（挂 `tool-presentation: {mode: ptc}`） | 只有 `run_code`，其余工具以 `ToolArgsMap` SDK 块写在**系统提示词**里 | 省的是系统提示词（实测 −59%）；header 不变，**没有 `tool_addition` 可用**，每次 load 会改写一次系统提示词 → 触发一次前缀缓存失效，建议集中加载 |

- 在 `@deepseek-ai/dsh@0.2.2-rc.3` 与 `0.2.2-rc.5` 上验证（rc.5 是 2026-11-19 的兼容冒烟：全新子会话首个
  header 18 工具，`toolbox_load` 后 19 并写出 `tool-addition`，`toolbox_search` / 加载后的工具调用全部成功）；
  插件只用到 `ctx.tools.restrict`、`ctx.systemPrompt.section`、
  `ctx.on('agent/created' | 'agent/disposed' | 'tools/change')`、`ctx.agents.list()`、`session.toolHistory()`、
  `agent.model.current()` 这些公开面；
- native 呈现下路由的 `toolUpdate` 能力决定增量通道形态：`addition-only` / `in-history` 走 `tool_addition`；
  `null` 时加载仍然有效，只是工具在下一份完整工具表里生效；
- `tools.restrict()` 只能**取消隐藏**本预设已装配的工具，不能创造工具——所以 `toolbox_load` 只对本会话的工具面生效，
  其余名字会返回 `unavailable`（这就是 0.1.1 修掉的那个坑）；
- 其它平台（macOS / Linux）未实测；`bash` 只在存在该工具时才会留在常驻层，Windows 上不会出现。

## 已知限制

- **能不能立刻省，取决于会话里已经声明过什么。** 插件加载时会扫描 `ctx.agents.list()`，给当时活着的 agent 补上限制
  （0.1.2 起）；但 `resumePreserve` 会把会话日志里已经声明过的工具视为已加载（否则模型手里有名字却调不动），
  所以插件启用前就已经见过全量工具表的老会话不会被「倒扣」回去——想要完整节省，新开一个对话。
- `tools.restrict()` 只能命名该 agent 继承链上的工具；agent 自身 scope 注册的工具无法被命名，插件会自动过滤掉这类名字
  （刻意保留的安全边界）。
- `addition-only` 路由会丢弃 `tool_removal`，所以**已加载的工具在本会话内无法再收回**（没有会话内 unload）：
  它只在本次对话里占用常驻额度，对后续对话没有影响。注意这与「卸载插件」无关——插件随时可以在插件管理里禁用或移除，
  见下方「卸载插件」。
- 与其它同样使用 `tools.restrict` 的插件叠加时，限制取交集，可能过度隐藏；出现异常禁用本插件即可恢复。
- `visible` 里写错的名字会被静默忽略（用 `toolbox_status` 的 `visible` 字段核对）。

## 排障

1. 新会话里调用 `toolbox_status`，确认 `restricted: true`、`toolUpdate` 为 `addition-only` 或 `in-history`；
2. 若 `toolUpdate` 是 `null`，在 profile 的 `cordis.patch.yml` 给路由声明能力后重载：

```yaml
- id: llm-deepseek-account
  config:
    modelOverrides:
      deepseek-flash:
        toolUpdate: 'addition-only'
```

3. 若出现 HTTP 400 或 `tool_addition` 相关报错，先禁用本插件并删除上面的 override；
4. 改了 `index.js` 后必须对 bundle 做一次 disable → enable：已装载的 JS 模块不会热替换。
   启停会释放所有已有 agent 上的限制，0.1.2 起插件加载时会自动给它们补回（`ctx.agents.list()`）；
   如果某个老会话日志里已经声明过全量工具，它会按「已加载」保留，看起来就像没生效——那是对该会话的正确行为；
5. `toolbox_status` 的 `restricted` / `composedToolCount` 是**调用那一刻**的读数，不是配置快照：切预设后
   `composedToolCount` 会跟着变；`activated` 里列出一堆名字，通常说明该会话日志里已经声明过它们
   （`resumePreserve`，用于恢复会话），不是插件乱激活。

## 卸载插件

插件管理里禁用或移除 `lazy-tools` 行即可，随时可做，不需要改任何代码：

- 每个 agent 上的限制随插件 fiber 与 agent scope 一起销毁，**新开一个对话就恢复完整工具面**
  （实测：禁用后新会话 41 个工具 / 38,941 字符）；
- 当前已存在的会话不受影响，它们本来就没被本插件限制过，或在禁用时保持原样；
- 用链接方式（`link:`）安装的，删除 profile `package.json` 里对应的 `dependencies` 与 `bundles` 条目后重装依赖即可。

## 目录结构

```
dsh-lazy-tools/
├─ index.js                    # 插件本体（单文件、零依赖）
├─ cordis.patch.yml            # bundle 默认行配置
├─ locale/{en,zh}.json         # 插件管理里的标题/描述/详情文档指针
├─ icon.svg                    # 插件图标
├─ docs/
│  ├─ DETAIL.zh.md             # 中文设计文档（插件详情页）
│  ├─ DETAIL.en.md             # 英文设计文档
│  ├─ VERIFICATION.md          # 实测证据与复现步骤
│  └─ MAINTENANCE.md           # 每周维护记录（可用性检测结论）
├─ test/
│  └─ lazy-tools.test.mjs      # 内存 harness 的行为测试（npm test）
├─ scripts/
│  ├─ check-package.mjs        # 清单/资源自检（npm run check）
│  ├─ tool-census.py           # 按自己的用量算 visible 建议
│  └─ verify-session-tools.py  # 从会话日志验证效果
├─ CONTRIBUTING.md             # 本地检查与发版流程（维护者文档，不随包发布）
└─ .github/workflows/ci.yml
```

## 开发

```bash
npm run check     # node --check + 清单/资源自检
npm test          # 内存 harness 行为测试：隐藏/激活/unavailable/分词搜索/切预设清理/重载补限制/提示词目录
npm run verify    # 读取 ~/.dsh/sessions 最新日志，断言首个工具表足够小且出现 tool_addition
python scripts/tool-census.py --days 30   # 按自己的历史调用频率，给出 visible 建议
```

`verify` 需要 Python 3.10+ 与 `zstandard`（`pip install zstandard`），只读取 `*.jsonl.zstd` 会话日志，不写任何文件；
DSH_HOME 不在默认位置时用 `--sessions <path>` 指定。

本仓库以链接方式安装（`link:`）时改动立即生效，但要重载 bundle 才会重新加载 JS 模块。

发版流程（改版本号、打 tag、推送）见 [CONTRIBUTING.md](CONTRIBUTING.md)；每周可用性检测的结论记在
[docs/MAINTENANCE.md](docs/MAINTENANCE.md)。

## License

[MIT](LICENSE) © 2026 lain
