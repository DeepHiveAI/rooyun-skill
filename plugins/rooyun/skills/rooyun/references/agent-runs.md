# 委托画布创作助手（agent-runs）

> RooYun Skill 参考文档（从 SKILL.md 拆出）· 主文件：[SKILL.md](../SKILL.md)
> **何时读**：要把多步的画布创作整件交给站内创作助手时（`dj agent-run`；花钱规则见纪律 1）

## 它是什么，什么时候用

一个 **run** = 把一件事委托给画布创作助手（`canvas-assistant`）：它在你指定的画布上读卡、搭卡、写提示词、出计划，
遇到要花钱的生成就**停下来等用户批准**。一轮怎么跑、计费口径与用户在网页端用创作助手完全相同。

| 场景 | 用哪个 |
|---|---|
| 从剧本搭整套画布、按分镜批量出图出片、「把这一集做出来」 | **委托**：`dj agent-run start` |
| 改一张卡、重出一张图、调一个参数、补一条连线 | **原子命令**：`dj ops` / `dj generate`——更快更省 |
| 只要文字产出（改稿、A/B 双稿） | **会话**：`dj chat`（纪律 13；会话不能落卡、不能生成） |
| 用户只给一句话、要一条成片，不想先建画布 | **一句话出片**：`dj agent-run start --quick-film "<一句话>"`（见下「一句话出片」） |

所需 scope：起 run / 插话 / 批准 / 拒绝会让助手起一轮读写画布，需 `llm` + `projects:read` + `canvas:write`；
查询 / 取消只需 `llm`（只带 `llm` 的令牌查询时待批项全部不可批准、也不会顺带注入排队插话）；批准**花钱**的项另需 `generate`。

额度与归属：

- 委托助手每轮的**模型费也计入发起该轮的令牌**的总上限 / 日上限（与生成费合并判定，在途的轮按每轮上限预留）；放不下本轮上限就 402，不起轮、不扣费。
  `dj whoami` 看到的令牌已用**不含**这部分模型费，余量以起轮时的判定为准。
- 每个令牌每天（北京时间）最多新建 30 个 run、同时在跑最多 3 个 → 429 `agent_run_limit_exceeded`。
- run 归属**账号**而不是令牌：同一账号的其他令牌（具备上述 scope）也能查询、插话、批准、取消它；每一轮的花费计到发起那一轮的令牌上。
- 支持交互界面的 MCP 宿主会在 `get_agent_run` 上渲染审批卡，让用户亲手点批准 / 拒绝；命令行里没有界面，服务端也无法分辨是不是用户本人在批，
  所以 `approve` 前**必须**把描述与价格原样告诉用户、拿到逐项明确答复。

## 命令一览

```sh
dj() { node "$SKILL/scripts/dj.mjs" "$@"; }

# 起 run：不带 --yes 只报价首轮模型费上限；--yes 时 dj 自动先报价拿凭证再委托，幂等键缺省现取一个
dj agent-run start <canvasId> "<要助手做的事>" [--auto-generate] [--yes] [--request-id <uuid>] [--wait]

# 查：--wait 按 pollAfterMs 轮询，停在 awaiting_approval 或终态（awaiting_approval / completed 退出码 0，failed / cancelled 退出码 7）
dj agent-run get <runId> [--wait] [--timeout <秒>] [--pretty]

# 批准（必须显式 --quote-id，用户本人确认后）/ 拒绝（免费）
dj agent-run approve <runId> <actionId> --quote-id <quoteId> [--cap <积分>] [--note "…"]
# --cap 只用于「确认开工」：把授权上限改小，不低于该项 estimatedSpend、不高于 credits（改小先砍余量、再砍返工上限）
dj agent-run reject  <runId> <actionId> [--note "原因"]

# 一句话出片：不传画布（服务端建隐藏画布），其余同 start
dj agent-run start --quick-film "<一句话描述成片>" --auto-generate [--yes] [--wait]

# 计划动作：计划停下 / 有段等用户决定时执行（取自 get 里列出的「可做的计划动作」）
dj agent-run plan <runId> <continue|retry|reconfirm|review_continue|accept_segment|redo_segment|cancel> [--node <nodeId>] [--yes]

# 插话（起一轮扣模型费，默认只报价）/ 软取消
dj agent-run steer  <runId> "<补充要求>" [--auto-generate] [--request-id <幂等键>] [--yes] [--wait]
dj agent-run cancel <runId>
```

## run 视图（`agent-run get` 的 `data`）

| 字段 | 说明 |
|---|---|
| `status` | `queued` / `running` / `awaiting_approval` / `completed` / `failed` / `cancelled` |
| `finishing` | 已取消、但在跑的那一轮尚未结束时为 `true` |
| `autoGenerate` | `false` = 只出计划（缺省）；`true` = 允许生成（仍逐项批准） |
| `turns` | 已起的轮数 |
| `reply` | 助手最近一轮对外可见的回复文字 |
| `recentSteps[]` | 最近一轮的工具步骤 `{tool, state}` |
| `pendingActions[]` | 待批项（下表） |
| `steerQueued` | 排队等本轮结束后注入的插话条数 |
| `spentCredits` | `{total, generation, conversation}`：本 run 累计实扣 |
| `lastError` | 最近一次失败说明 |
| `pollAfterMs` | 建议查询间隔；终态为 `null`（计划还在跑时即使 run 已 `completed` 也会给间隔） |
| `question` | 助手在等用户回答的问题 `{text, options[]}`（最近一轮以提问收尾且没有待批项时出现）→ 原样给用户，用 `steer` 把回答发回去 |
| `plan` | 计划现况（一句话出片的成片计划，或画布助手的整批分镜生成；线程里没有计划时缺席），见下「计划与计划动作」 |
| `endUserId` | 起 run 时带的终端用户标记（`--end-user`），没带则缺席 |

待批项 `pendingActions[i]`：

| 字段 | 说明 |
|---|---|
| `actionId` | 批准 / 拒绝时用 |
| `type` | `spend`（花钱的生成）/ `plan`（执行计划）/ `memory`（记住偏好）/ `canvas_changes`（破坏性改画布）/ `external_content`（引入外部内容）/ `confirm` |
| `description` / `title` / `items[]` | 给用户看的说明；计划卡带步骤，`items[].costly` 标出花钱的步骤 |
| `credits` | 动作本身的报价（免费确认项 = 0；`null` = 读不出，不能批准） |
| `turnCredits` | 批准后续跑一轮的模型费上限 |
| `quoteId` / `quoteExpiresAt` | 批准用的报价凭证（积分 = credits + turnCredits，15 分钟有效）；不可批准时缺席 |
| `decided` | 已做出、尚未生效的决定（同批全部答完才提交） |
| `approvable` / `blockedReason` | 能否批准；不能时给原因（只出计划 / 令牌缺 `generate` / 报价读不出） |

## 一句话出片（`--quick-film`，OpenAPI 2.66.0）

不用先建画布：`dj agent-run start --quick-film "帮我做一条 30 秒的猫粮带货成片，竖屏，分三段" --auto-generate --pretty` 先报价首轮模型费，
用户确认后加 `--yes`（`--wait` 可直接等）。响应里的 `canvasId` 是服务端建的**隐藏画布**（不进项目列表，`dj canvas structure` 照常可读）；
同一 `--request-id` 重试复用同一张隐藏画布。审批、插话、取消、计费与画布助手完全相同，区别在待批项的说明：

| 视图里出现 | 含义 | 怎么办 |
|---|---|---|
| `question`，或回复是一句追问 | 助手要更多信息（如默认视频模型不能不带图直接出视频，问要不要先出一张图） | 原样问用户，`steer` 把回答发回去 |
| 待批项 `type: confirm`，说明以「确认创作简报」开头 | 片型、时长、画幅、卖点、避免项，`items[]` 逐项列出 | 给用户看；没问题就批准（免费，续跑一轮只花模型费），不对就 `reject --note "要改什么"` |
| 待批项 `type: spend`，说明以「确认开工」开头 | 整份成片计划的授权：`credits` 是**最多**花多少（含返工与质检上限） | **用户本人确认后**带 `--quote-id` 批准；要求 `--auto-generate` 且令牌有 `generate` |
| 待批项 `type: spend`，说明以「生成报价」开头 | 单次直出（一张图 / 一段视频 / 一段配音） | 同上 |
| `plan.state: running` | 已开工，服务端在做设定图、分段视频 | 继续 `get --wait`（dj 会等到计划停下或做完） |
| `plan.state: done` 且 `plan.film` 有值 | 成片好了 | `download.mjs` 取 `plan.film.assetId`；各段在 `plan.segments[].assetId` |
| `plan.state: stopped` 或 `plan.actions` 不为空 | 停下了 / 有段在等用户决定 | 把可做的动作给用户选，用 `agent-run plan` 执行（下节） |

简报里出现「设定图出好后先停下给你看」时，计划会停在 `review`，用户看过设定图后 `agent-run plan <runId> review_continue`。
确认开工之后的全部生成都计入**批准开工的那枚令牌**的总额度与日额度；不够时计划停下（`stopReason: failed` 或 `insufficient`）。
未开放的账号 403 `agent_run_unavailable`（与站内首页同一个开关）。

## 计划与计划动作（`agent-run plan`，OpenAPI 2.67.0）

计划（一句话出片的成片计划，或画布助手确认开工的整批分镜生成）开工后由服务端一步步做。`plan` 字段：
`planId`、`state`（`proposed` / `running` / `stopped` / `done`，取值会增加，不认识的按「还没结束」处理）、`stopReason`、`detail`、
`shortfall`（还差约多少积分）、`budget` / `spent` / `remaining`、`delivered`、`assets[]`（设定图）、`segments[]`（`no` / `nodeId` / `title` / `state` / `assetId`）、
`film`（`{assetId}` 或 `null`）、`actions[]`（此刻可做的动作：`type` / `nodeId?` / `segmentNo?` / `credits` / `needsQuote`）。

| 动作 | 什么时候 | 效果 | 花钱 |
|---|---|---|---|
| `continue` | `stopReason: over_budget` | 把额度升到够做完为止，接着做 | **增加授权**：先不带 `--yes` 报价，用户确认后 `--yes --approved-credits <报价里的数> --quote-id <凭证>` |
| `retry` | `stopReason: failed` | 重做没做成的（失败的没扣钱） | 在已批准额度内 |
| `reconfirm` | `insufficient` / `agent_edited` / `timeout` / `error` | 重新确认后接着做 | 在已批准额度内 |
| `review_continue` | `stopReason: review` | 设定图看过了，接着出视频 | 在已批准额度内 |
| `accept_segment --node <id>` | 某段 `state: wait` | 这一段就用现在这版 | 不花钱 |
| `redo_segment --node <id> --yes` | 某段 `state: wait`、次数没用完、剩余授权够 | 从剩余授权里重做这一段（约 `actions[].credits`） | 直接扣，**要用户确认后 `--yes`** |
| `cancel` | 计划在跑 / 余额不足停下 | 只停这份计划，剩余授权作废；run 仍可继续对话 | 不花钱 |

- dj 自动取当前 `planId`（也可 `--plan-id` 显式给）；计划已换成新的 → 409，重新 `get` 再操作。
- 提额时 `approvedCredits` 低于服务端现算的数 → 409 `agent_run_state`，`meta.reason: "price_changed"`（未扣费），把新数重新给用户确认。
- 拒绝时 `meta.reason` 给原因码（`plan_not_stopped` / `plan_cancelled` / `plan_in_review` / `not_waiting` / `redo_limit` / `insufficient_authorization` / `price_changed` …）→ 重新 `get` 按最新的 `actions` 再来。
- 权限：除 `cancel` 外须 `projects:read` + `canvas:write` + `generate`；只出计划的 run → 409 `agent_run_plan_only`。
- `redo_segment` 计入**发起本次调用的令牌**；其余动作拉起服务端继续做，花费仍计入**批准开工的那枚令牌**。
- 动作靠计划状态防重：重复提交得到 409 或 `meta.replayed: true`，不会重复扣费，所以没有 `--request-id`。
- `actions` 为空（如 `stopReason` 是 `user` / `missing` / `gone`）= 这份计划不能接着做 → `steer` 让助手重新出计划并报价。
- `agent-run cancel` 会一并停掉这个 run 开过工的全部计划；只想停计划、保留 run → `agent-run plan <runId> cancel`。

## 审批：一项一项问用户

1. `get --wait` 停在 `awaiting_approval` → 把**每一项**的 `description` 与报价（`credits` + `turnCredits`）原样告诉用户；
2. 用户本人说「批准这一项」→ `approve <runId> <actionId> --quote-id <该项的 quoteId>`；不要的 → `reject`（`--note` 交给助手）；
3. 同一批全部答完，助手自动继续 → 回到第 1 步。

- `quoteId` **只在查询里签**（批准 / 插话 / 取消的回执都不带）。过期 410 `quote_expired`、用过 409 `quote_used` → 重新 `get` 拿新的；
  价格变了必须重新征得同意。凭证积分低于当前报价 → 409 `quote_mismatch`。
- 免费确认项（计划、记忆、破坏性改画布）也要带 `quoteId`（积分只含续跑一轮的模型费），同样先告诉用户。
- **用户事先说「全部批准」「你看着办」也不能替他逐项批准花钱项**（纪律 1）；dj 也不会自动替用户取凭证批准。
- 执行时服务端会再核一次价：价格涨了不扣费、重新出待批项。

## 只出计划 vs 允许生成

- `start` 缺省 `autoGenerate:false`：助手只出计划、搭卡、写提示词，花钱项一律批不了（409 `agent_run_plan_only`）。
- 用户明确要生成：`start --auto-generate`，或对已有 run `steer <runId> --auto-generate "可以开始生成了" --yes` 升级（**只升不降**）。
  升级前先征得用户同意——这是「愿不愿意花钱」的决定，不是创作决定。

## 插话（steer）

- 助手**空闲**（`awaiting_approval` / `completed` / `failed`）→ 立即起一轮，并**作废尚未处理的待批项**（未提交、未扣费）；
- 助手**在跑** → 进队列（最多 5 条），本轮结束后由下一次 `get` 注入——所以插话后要接着 `get --wait`；
- 已取消，或 run 遇到永久性失败（跑满轮数 / 画布已删除 / 助手对该账号不可用，`status: failed`，原因见 `lastError`）→ 409 `agent_run_state`，要继续就新开一个 run；
- 起一轮扣模型费：不带 `--yes` 只报价，确认后 `--yes`；
- 幂等：`--request-id`（≤128 字，缺省 dj 现取一个并打印）——网络中断重试时原样带上，同一句不会重复入队 / 注入（回执 `meta.replayed: true`）；
- **插话报错（4xx / 5xx）= 这句没有被注入**，可以用同一个 `--request-id` 重试。

## 取消（cancel）

软取消：在跑的一轮跑完即止（视图带 `finishing: true`），之后不再起轮；未批准的花钱项永不执行；开过工的计划一并停下、剩余授权作废
（计划暂时没停下来时返回 503，原样再取消一次）。
**已批准并提交的生成照常完成、按实结算**——要中止它们，对相应任务 `dj cancel <taskId>`。重复取消幂等。

## 错误码

| 码 | HTTP | 处置 |
|---|---|---|
| `agent_run_state` | 409 | 状态不受理（在跑时批准、actionId 过期、已取消后插话、插话队列满）→ 先 `get` 看最新状态再决定 |
| `agent_run_plan_only` | 409 | 只出计划的 run 批准花钱项 → 问用户；同意就 `steer --auto-generate` 升级，否则 reject |
| `agent_run_unavailable` | 403 | 创作助手对这个账号暂不可用 → 如实告诉用户，改用原子命令 |
| `quote_expired` / `quote_used` / `quote_mismatch` | 410 / 409 / 409 | 重新 `get` 拿新 `quoteId`，价格变了重新确认 |
| `insufficient_scope` | 403 | 起 run / 插话 / 批准 / 拒绝需要 `llm` + `projects:read` + `canvas:write`（`meta.requiredScopes` 列出缺的）；批准花钱项另需 `generate` → 请用户重建带这些权限的令牌 |
| `token_limit_exceeded` / `token_daily_limit_exceeded` | 402 | 委托 run 的模型费与批准后的生成费都记进**发起该请求的令牌**的总上限 / 日上限；放不下本轮就不起轮（未扣费），原因也会出现在 `get` 的 `lastError` → 告诉用户调高令牌额度、换令牌或明天再试（充值不解决）|
| `agent_run_limit_exceeded` | 429 | 令牌的委托 run 数量到上限：`meta.kind=daily_runs`（今天新建满 30 个）→ 在已有 run 上插话或明天再开；`active_runs`（同时在跑满 3 个）→ 等其中一个这一轮跑完。别换令牌绕过 |

## 轮询

按 `pollAfterMs`：`queued` 约 2 秒、`running` 约 3 秒、`awaiting_approval` 约 10 秒（在等人）；终态为 `null`，停止。
`dj agent-run get --wait` 已按这个节奏退避，超时（退出码 6）不代表失败，用同一条命令续查。
