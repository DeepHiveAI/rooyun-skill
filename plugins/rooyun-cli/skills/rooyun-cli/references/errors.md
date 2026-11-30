# 错误处理详版

> RooYun Skill 参考文档（从 SKILL.md 拆出）· 主文件：[SKILL.md](../SKILL.md)
> **何时读**：撞上非 2xx、任务失败、或与浏览器同时编辑起冲突时

## 错误处理指引

**一律按 `error.code` 分支，不要按 HTTP 状态码，更不要按 `message` 文案**（文案随时会改措辞）。
`dj.mjs` 失败时 stdout 仍是完整信封，stderr 给人读提示（含服务端的 `suggestion`）。
`error.message` 是按错误码统一的固定说明；**这一次具体错在哪在 `meta.detail`**（缺哪个字段、该用哪个
taskId、截短的节点 id 对应哪张卡），stderr 里以「详情：」打出。改请求前先看它。

错误对象还带 `retry`：`safe` = 原样重试有意义 / `backoff` = 等一会再试 / `futile` = 原样重试没用，
必须改东西。下表没列到的码按它处置。`message` / `suggestion` 是给终端用户看的中文，可以直接转述；
`suggestion` 里的网址（充值页、令牌页）原样给用户。

**新旧码并存（至 2027-04）**：`upstream_rejected` → `model_rejected`、`llm_upstream_failed` →
`llm_failed`、`creator_upstream_failed` → `platform_fetch_failed`。过渡期 `error.code` 仍是旧码、
新码在 `error.nextCode`；两个都要认，处置相同。

### 慢端点会先回 HTTP 200 再报结果（心跳保活）

`analyze/storyboard` 拆一集分镜要 2–15 分钟。为了不被中间层按「空闲超时」掐断，
服务端在等待期会周期性吐 JSON 合法的空白字节保活——**响应头因此提前发出，
HTTP 状态码恒为 200**，真实状态码改放在信封的 `meta.httpStatus`。

对你没有影响：判成败本来就该看 `ok` 与 `error.code`（上面第一条纪律），
`dj.mjs` 也已按 `meta.httpStatus` 还原退出码。只有绕开 `dj.mjs` 直接 curl 的脚本
需要注意：**别只看 HTTP 状态码**，且别设「总耗时」型超时——要设也设成
「多久没收到字节」（`dj.mjs --request-timeout` 就是这个语义，默认 120 秒）。

### 两个 402 千万别合并处理

| code | 真实含义 | 该怎么办 |
|---|---|---|
| `insufficient_credits` | **账户余额**空了（或只剩不覆盖该模型的赠送积分） | 把两条路摆给用户：**换低价备选**（`dj models --capability <cap> --tag budget` 的对应能力行，报名称与目录单价、重新报价）或**去网页端充值**（https://www.rooyun.com/billing，纪律 12）。别自己换模型盲重试 |
| `token_limit_exceeded` | **这枚令牌**的消费限额用尽（账户里可能钱还多得很） | 请用户去 `/profile#api` 调额度或换一枚令牌。**绝不能引导用户充值**——充了照样跑不动 |

### 渠道故障平台自动切换（对调用方无感）

同一模型挂着多条供给渠道时，平台在两个时点自动兜底，**都在同一模型（同一 SKU）之内**：

- **提交被拒**（渠道鉴权 / 欠费 / 限流 / 5xx 等）：自动换下一条渠道提交，你拿到的是成功的
  `taskId`，或所有渠道都失败后的同一个错误码——状态码与错误码口径不变。
- **上游受理后失败或超时**：终态收口前自动换渠道重提（每单最多 2 次）。`taskId` 不变、
  轮询状态保持 `queued` / `running`（只是多等一会儿），**不另扣费、单价不变**；提示词或参考图
  被审核拦截、参数非法这类确定性失败不会换。

所以轮询到 `failed` 时平台已经换过渠道了——按 `failure.code` 处置，别自己「换个渠道」式地
反复重提同一笔；也别把「这单比平时慢」当成卡死去取消。

### 其余高频码

| code | HTTP | 处置 |
|---|---|---|
| `creator_upstream_failed`（新码 `platform_fetch_failed`） | 502 | 抖音那边没取到（多半是播放地址过期或临时频控）。退避 1–2 分钟重试；**连续失败别再密集打**——那是全站共享的出口 |
| `archive_limit_reached` | 409 | 未过期的转存原片满了。没有参数可改、重试也没用——等最早一份过保留期后名额自动回收 |
| `insufficient_scope` | 403 | 令牌缺 scope，请用户重建一枚勾上对应权限的。不要重试 |
| `radar_not_enabled` | 403 | 账号没开通「选题雷达」。**与 scope 无关——重建令牌不解决任何问题**，要管理员给账号开通。雷达 / 简报 / 文案库三个域共用这一个权益，任一域被拒都是这个码 |
| `token_revoked` / `token_expired` / `token_invalid` | 401 | 请用户重新签发并更新环境变量 |
| `invalid_request` | 400 | 参数不合法，整批 fail fast，没有半批落盘。改参数，别重试。参考素材超出模型目录声明的张数 / 段数 / 合计（`video.referenceImages` 等）也会在提交时被拒（400/422，未扣费）——删减参考或换上限更高的模型 |
| `not_found` | 404 | 不存在**或不属于本令牌**（刻意不区分，防资源探测） |
| `rate_limited` | 429 | 退避后重试。下载端点上它还有第二种成因：**在途签名授权预算（512 MiB/令牌）被并发拉大件占满**，此时带 `meta.retryAfterSeconds`（秒），等一等或把并发降下来即可——别当成配额耗尽去换令牌。导演式拆镜提交时还有第三种：带 `meta.running` / `meta.maxRunning` = 每账号同时在跑的拆镜作业已满（3 个，与站内共用），处置是等在跑的作业结束（`dj storyboard-job get <jobId> --wait`）再提交，未扣费 |
| `version_mismatch` | 409 | 你给的 `ifVersion` 已过期 → 重读 `structure` 拿新 version 再写。**盲目重试无意义** |
| `version_conflict` | 409 | CAS 重试 3 轮仍冲突（多半是用户正在浏览器里编辑）→ 重读结构后重试 |
| `ops_failed` | 422 | 参数合法但执行不成立；整批未落盘，看 `meta.results` 逐条定位 |
| `node_limit_exceeded` / `doc_too_large` | 422 | 单画布 5000 节点 / 32 MiB 上限。**不是抖动**，请拆到多张画布 |
| `document_nodes_dropped` | 422 | 云端文档过不了无损读护栏。**不要重试**，请用户在浏览器里打开确认 |
| `model_unsupported` | 400 | 模型不存在/下架/不支持该能力 → `models --capability <cap>` 重挑。带 `referenceVideoAssetIds` 时还有一种成因：**该模型未声明参考视频能力**（目录不投影这条细分能力）→ 换支持参考视频的 `ref2v` 模型 |
| `asset_unresolved` | 422 | 素材引用解析失败（不属于你 / 未同步 / 签名失败），或 `v2a` / `blockout` 源片与参考视频的**时长解析不出**（按秒计价的路不猜时长）。重试解决不了，**换模型也解决不了**——去查素材 |
| `mask_unsupported` | 422 | 该模型所在**渠道**承载不了局部重绘蒙版。与上一行处置相反：**换个图片模型就好**，素材没问题 |
| `image_aspect_unsupported` | 400 | 参考图 / 首帧 / 尾帧**宽高比或尺寸超限**（Seedance 系：宽高比 0.4–2.5，横竖都不超过 2.5:1；宽、高都在 300–6000 像素之间）。**未建任务、未扣费**。`meta.detail` 说明是第几张、实际尺寸（如「第 2 张参考图 宽高比 3:1（2736×912）」「第 8 张参考图 尺寸 285×517，边长不足 300 像素」）。参数没写错，是**图片形状或大小**不被接受：改提示词、换同系模型都没用。告诉用户是哪张图，征得同意后把它裁剪、补边或放大到范围内（如 `sips` / `ffmpeg`），重新上传，用新 assetId 再提交 |
| `node_not_found` | 404 | 定向落卡的画布或节点不存在。**未提交任何任务**。原样重试必然再 404：`dj canvas structure <canvasId>` 重读画布，按卡名 / 镜号找回正确的 nodeId 再提交 |
| `canvas_busy` | 409 | 画布正被并发修改，标记生成中失败。**未提交任何任务**，重读结构后重试 |
| `node_busy` | 409 | 目标卡上已有在跑的生成（用户自己发起的，或你上一笔）。**未提交任何任务**。与 `canvas_busy` 不同，**重读结构没用**——等它跑完，或换一张卡。别写成同一条重试分支，会死循环。`dj generate` 会自动等这张卡空出来再提交（`--busy-timeout` 秒，缺省 600）；等不到时 `dj tasks --canvas <canvasId>` 看有没有在跑的任务，查不到就是卡停在了「生成中」，请用户在网页上取消这张卡或换一张卡，**别循环重复提交** |
| `reference_job_active` | 409 | 你（这个账号）的拆解队列满了：1 条在跑 + 3 条排队。**未提交、没有扣费**。`meta.activeJobId` 是在跑的那条、`meta.queued` 是排队数：`dj reference-analysis <activeJobId>` 等它到终态（5–15 分钟）后再发。**不是参数错误**，别放弃也别换令牌绕 |
| `quote_required` | 428 | 令牌开了「花钱须先报价」（新建令牌默认开），提交没带 `quoteId`。**未提交、没有扣费**。同一请求先 `dryRun:true`（生成用 `precheck`）拿 `quoteId`，告诉用户价格、确认后带上它原样提交。`dj generate` 会自己做这一步；其余 dj 花钱命令带 `--yes` 时做 |
| `quote_mismatch` | 409 | 报价凭证与本次请求不符（凭证只对报价时那一份请求体有效，含 canvasId / nodeId / 参考素材；最常见的是**一张凭证用到了多张卡**），或本次金额超过报价（`meta.quotedCredits` / `meta.credits`：报价后价目变了）。**未提交、没有扣费**。`dj generate` 会自动按当前参数重新报价再提交，不用处理；其他命令用当前参数重新报价、带新凭证再提交。多张卡逐张用各自的 `items[i].quoteId`。只有批次真的变了（加镜头 / 加时长 / 换贵模型）才要重新征得用户同意 |
| `quote_expired` | 410 | 报价凭证过期（15 分钟）。**未提交、没有扣费**。`dj generate` 会自动重新报价再提交；其他命令重新报价后再提交 |
| `quote_used` | 409 | 报价凭证已被一次正式提交用掉（**每个 `quoteId` 只能正式提交一次**）。**未提交、没有扣费**。`dj generate` 会自动重新报价再提交；若是同一次提交的网络重试，用**原 `requestId`** 原样重发即可拿回原结果（不重复扣费），别换 requestId |
| `cancel_unsupported` | 409 | 该任务没有取消通道。诚实告诉用户：等它自然结束，钱照付 |
| `asset_not_in_cloud` | 404 | 不是 id 错了，是东西没上云 → 请用户在原设备导出 |
| `download_quota_exceeded` | 429 | 令牌当日下载配额 5 GiB 耗尽（UTC 00:00 重置）。与上面那种 429 不同：**这个等不来**，只能等次日或换令牌（管理员账号的令牌不受此配额约束，也不回 `x-download-quota-remaining`）。302 的响应头 `x-download-quota-remaining`（当日余额）与 `x-download-grant-remaining`（在途预算余额）可用来提前节流 |
| `upstream_rejected`（新码 `model_rejected`） | 4xx/5xx | 模型拒绝了这次请求或暂不可用。另带 `failureKind`，取值与处置同上面「任务失败」那张表 |
| `llm_upstream_failed`（新码 `llm_failed`） | 502 | 分析端点这次没跑成。**已自动退款**，可直接重试 |
| `llm_empty_output` | 502 | 模型正常收尾却没吐字。**已自动退款**，可直接重试 |
| `llm_unparsable_output` | 502 | 有输出但结构不对。**已计费不退款**（token 真烧了），通常重试即可——但要知道这一次已经付过钱 |
| `llm_output_truncated` | 502 | 产物撞输出上限被截断，残缺。**已计费不退款**，且**重试徒劳**（同样的输入与上限必然截在同一处）。拆短剧本分批处理，或换输出上限更高的模型 |
| `session_consumed` | 409 | 编辑会话已被用掉（用户已提交过），撤销不了。改为 `edit-session status` 取回 `result` 里的蒙版继续流程 |
| `agent_run_state` | 409 | 委托 run 当前状态不受理这个动作（在跑时批准、actionId 已过期、已取消后插话、插话队列满）。**未执行、没有扣费**。先 `dj agent-run get <runId>` 看最新状态：在跑就等；待批就用**最新**的 actionId / quoteId 重新请用户确认；已取消就新开一个 run。别拿旧 actionId 原样重试 |
| `agent_run_plan_only` | 409 | 只出计划的委托 run（`autoGenerate:false`）批准了花钱的动作。**未执行、没有扣费**。先问用户要不要花钱：同意就 `dj agent-run steer <runId> --auto-generate "…" --yes` 升级后逐项报价确认；不同意就 reject。别自作主张升级 |
| `agent_run_unavailable` | 403 | 创作助手对这个账号暂不可用（灰度 / 平台暂停）。令牌没问题，重建令牌没用：如实告诉用户，改用原子命令（ops + 逐项 generate）或稍后再试 |
| `agent_run_limit_exceeded` | 429 | 这枚令牌的委托 run 数量到上限。**未执行、没有扣费**。`meta.kind=daily_runs`（今天新建满 30 个）→ 在已有 run 上 `dj agent-run steer` 继续或明天再开；`active_runs`（同时在跑满 3 个）→ `dj agent-run get <runId> --wait` 等其中一个这一轮跑完。别换令牌绕过 |
| `template_runs_disabled` | 403 | 按模板出片还没对这个账号开放（灰度）。**未执行、没有扣费**。令牌没问题、重建令牌没用：如实告诉用户；已有作业照样能查、能取消 |
| `film_editor_unavailable` | 403 | 成片剪辑（或一键剪辑）还没对这个账号开放（灰度）。令牌没问题、重建令牌没用：如实告诉用户，改用剪映草稿导出或本地 ffmpeg 拼接 |
| `revision_conflict` | 409 | 剪辑工程已被别处改过，请求带的 revision 不是最新。**未写入**：`dj edit get` 读最新时间线（`meta.latestRevision`），合并你的改动后再 put，别拿旧时间线覆盖 |
| `edit_job_active` | 409 | 同类剪辑任务（渲染 / 字幕 / 一键剪辑）在跑的已满。**未提交、没有扣费**：等 `meta.statusUrl` 那条结束再发 |
| `template_version_superseded` | 409 | 指定的模板版本不是当前版本（`meta.currentVersion`）。**未执行、没有扣费**。`dj templates get` 看新版输入有没有变，按当前版本重新报价确认 |
| `template_input_invalid` | 422 | 模板输入不合法（缺必填 / 未知键 / 类型不符 / 素材不属于你 / 选项值不在可选值里）。**未执行、没有扣费**。按 `meta.issues` 逐条改，数字选项用 `--input key:=10` |
| `template_not_runnable` | 422 | 模板当前没法在服务端执行（`meta.reason`）。**未执行、没有扣费**。不是参数问题，换模板或把原因码告诉平台方 |
| `template_run_limit_exceeded` | 429 | 模板作业数量到上限（`meta.kind`：`account_active` / `token_active` 同时在跑满 3 个，`token_daily` 今天新建满 50 个）。**未执行、没有扣费**。等在跑的结束或明天再来，别换令牌绕过 |
| `template_run_state` | 409 | 作业状态不受理这个动作（已结束再取消 / 执行中就转正 / 没有可重投的 Webhook 事件）。**未执行、没有扣费**。`dj template-run get` 看状态再操作 |
| `webhook_secret_missing` | 409 | 带 `--webhook-url` 提交，但这枚令牌还没有 Webhook 签名密钥。**未执行、没有扣费**。先 `dj webhook-secret --yes`，或去掉回调改用 `--wait` 轮询 |
| `request_id_conflict` | 409 | 同一个 requestId 已用于另一组参数。**未执行、没有扣费**。网络重试参数要原样；新的提交换新 uuid |
| `conversation_busy` | 409 | 多轮会话正被另一个写方占用（`meta.lockedBy`：`api` = 上一轮还没跑完 / `web` = 用户正在网页端写同一段）。按 `meta.retryAfterSeconds` 退避，**同一个 `conversationId` + 同一个 `requestId` 原样重发**。这一轮还没扣钱；**别新建会话、别并发再打一轮**（纪律 13） |
| `agent_not_conversational` | 400 | 该 Agent 开不了会话（编排型，要在画布里跑）。`dj agents` 里挑 `conversational: true` 的，别换个 id 盲试 |
| `agent_unknown` | 400 | `agentId` 不在目录里、已下线，或这段会话没绑定 Agent。先 `dj agents` 抄准 id——会话建好后 Agent **不可改**，换 Agent = 新建一段会话 |
| `turn_incomplete` | 502 | 一轮跑完了却没能落库成消息。用**同一个 `requestId`** 重发（幂等，不重复扣费）；仍失败就 `dj chat history` 看会话停在哪一 `seq` |
| `app_not_available` | 403 | 站内应用对本账号暂不可用（`meta.reason`：`coming_soon` / `disabled`）。**未执行、没有扣费**，重建令牌没用；换 `dj apps list` 里 ✓ 的 |
| `consent_required` | 403 | 换装缺有效的肖像授权。**未执行、没有扣费**。请用户本人在网页端确认授权后带 `--consent` 提交，**不要替用户确认** |
| `slot_not_retryable` | 409 | 要重做的格还在做 / 已做好 / 结算中（`meta.slots`）。**未执行、没有扣费**。`dj apps status` 看完再只重做 failed（实扣 0）与 skipped |
| `adaptation_state` | 409 | 改编作业当前状态不受理这个控制动作。**未改作业、没有扣费**。`dj adapt get <id>` 看 status / pausedReason 再决定 |
| `memory_limit_reached` | 409 | 项目记忆满了（30 条），一条都没写进去。和用户商量合并或删几条再加 |
| `revert_not_possible` | 409 | 撤回条件不成立（`meta.reason`：超过 24 小时 / 已撤 / 不是最近一轮 / 冲突…），画布没改动。如实告诉用户，超时或已撤的让用户去版本历史找回 |
| `request_replayed` | 409 | 文本卡运行的 requestId 已执行过（已按那次扣费）。**本次未执行、没有扣费**，也拿不回原产物：先读卡确认正文，要再跑换新 requestId 重新报价 |
| `text_step_not_enabled` | 403 | 文本卡运行未对该账号开放。**未执行、没有扣费**，重建令牌没用 |
| `service_unavailable` | 503 | 服务暂时不可用（含官方直连线路临时拒单，如「官方价格刚调整」）。**未扣费**。`dj generate` 会等 20 秒自动重试一次；还不行就**别原样循环重试**：几分钟后再试一次，急用就 `dj models --capability <cap>` 换一个同能力的模型 |
| `prompt_compile_unavailable` | 422 | 提示词转成该模型专用格式失败（如 MiniMax H3）。**未扣费**。`message` 说「太长」时原样重试必然再失败：把提示词精简、拆成两段分别生成，或换 Seedance 等不需要转格式的模型；其余情况（服务暂不可用）等一会再试一次 |
| `ledger_refresh_required` | 409 | 「按此复刻」落下的有台词的视频卡要先按逐句台词更新。**未提交、没有扣费**，卡上**没有**在跑的任务——别当 `node_busy` 干等：请用户打开画布让它自动更新，或在拆解卡里点「按逐句版更新」，之后再生成 |
| `internal_error` | 500 | 服务内部错误。等 1–2 分钟再试；多次出现就停下，把错误里的 `error.traceId`（追踪号，不是任务号）给用户请他联系我们 |

### 任务终态的三个坑

- `landedTo: "assets"` **不算失败**：目标卡片被删了，产物真的做出来了，从 `/v1/assets` 照样取。
- `landedTo: null` 且非终态 = 还没落，下次轮询自动重试，别当异常。
- **`succeeded` 但没有 `assetId`**：任务成功了但产物代取转存失败。**钱已经花了**。
  去 `assets list` 里按时间找一找，**别当成失败直接重抽**（那是第二次付钱）。

> ✅ **这两种情况都能自己收尾**：用 `attachAsset` 把产物绑回画布——
> 目标卡还在就直接绑，卡被删了就先 `createCard` 建一张同类型的空卡再绑。
> **绝对不要重新生成一次**，那是让用户第二次付钱。
>
> ```json
> { "ops": [
>   { "op": "createCard",  "params": { "kind": "image", "title": "镜3 推近" } },
>   { "op": "attachAsset", "params": { "nodeId": "<上一批返回的 id>", "assetId": "<64 位 hex>" } }
> ] }
> ```
>
> 建卡与绑定必须**分两批**：节点 id 由服务端生成，同一批里引用不到刚建的卡。
> `attachAsset` 只接受**空卡**（已有产物 / 版本链 / 在途任务一律 `card_not_empty`）——
> 覆盖会让原产物脱离资产引用集、被回收误删，所以这个口子不开；正解永远是「新建一张再绑」。

### 任务失败按 `failure.code` 处置

`GET /v1/generations/:id` 终态 `failed` 时带 `failure` 对象。**按 `failure.code` 分支，别读 `error` 文案**。
失败的生成一律已退款（`failure.charged: false`）。`dj task --watch` 失败时 stderr 会给出下面这张表的处置。

| `failure.code` | `retry` | 处置 |
|---|---|---|
| `content_rejected` | futile | 内容没过审核。**别原样重试**（同样的输入必然再被拒）。看 `failure.reason`：`copyright` = 删去提示词里点名的作品、歌曲、人物；`real_person` = 参考图被识别为真人，换插画 / 3D / 非真人素材或换支持真人参考的模型，改提示词没用；`moderation` = 和用户一起改提示词或逐张换参考素材 |
| `invalid_input` | futile | 参考素材不符合模型要求（尺寸、格式、时长、清晰度）。换素材再提交 |
| `invalid_params` | futile | 参数不被该模型支持。先 `precheck` 验参数，或换支持它的模型（重新报价） |
| `service_busy` | backoff | 生成服务繁忙。等 1–5 分钟后换新 `requestId` 原样重提；**连续 3 次**仍繁忙才按纪律 12 摆两条路 |
| `model_unavailable` | futile | 该模型暂时不可用。按纪律 12 把换模型摆给用户（重新报价），别反复重提同一个模型 |
| `interrupted` | safe | 生成过程被中断，与输入无关。换新 `requestId` 直接重提 |
| `no_output` | safe | 模型这次没产出有效结果。重提一次；反复出现再微调提示词 |
| `generation_failed` | backoff | 原因未归类。等几分钟重试一次；仍失败就停下，把 `taskId` 给用户请他联系我们 |

重提的是用户确认过的同一笔（失败那笔已退款），不必重新问价，但要告诉用户你在重试。
改了模型、档位或参数就是新报价（纪律 1）。

`dj.mjs` 退出码：`0` 成功 / 任务 succeeded ｜ `1` 用法或配置错误 ｜
`2` API 业务错误（`canvas lint` 另用它表示「体检有 error 级 finding」，处置一致：别往下走）｜
`3` 402（余额或限额）｜ `4` 429 ｜ `5` 网络异常 ｜ `6` `--watch` 超时（任务仍在跑，不是失败）｜
`7` 任务终态但非 succeeded。

### 取消的诚实语义

三态看 `cancelState`：`stopped` = 真停住（还在排队、算力尚未取走），冻结积分全额退回；
`recorded` = 已在跑，取消意向在案——优先按自然终态结算，**若约 10 分钟内仍无终态，
服务端主动收敛为 canceled 并全额退回**（继续轮询 GET 必能等到终态与 `chargedCredits`，
不会永远挂着）；`already_final` = 早已终态，幂等空操作。
如实告诉用户「已记录，若任务正常跑完这一单还是要付钱」，别让他以为必然省下了。

---

## 和浏览器同时编辑会发生什么（诚实说明）

不会损坏数据。用户开着画布时，浏览器会**自己发现**你的写入，通常不需要刷新页面。

| 情形 | 行为 |
|---|---|
| API 写入时云端版本已被推进 | 自动「重读 → 重放」最多 3 轮；仍冲突 `409 version_conflict` |
| 你给了 `ifVersion` 且不匹配 | 不重试，直接 `409 version_mismatch` |
| 用户开着这张画布、本地**没有**未同步改动 | 15–25 秒内**原地收敛**：新卡自己出现，提示「Agent 已更新画布」，**不刷新页面**、视口不动、资产自动补齐 |
| 用户开着这张画布、本地**有**未同步改动 | 顶部出一条**非模态横幅**提示云端有新变更（会点名是哪枚 API 令牌写的），带「处理 / 稍后」按钮，不打断他编辑；他把本地改动同步掉之后下一轮自动收敛 |
| 用户随后在浏览器里保存 | 上面两条已经把大部分冲突提前化解掉了；真撞上冲突才弹裁决对话框，由用户选保留哪边（对话框同样显示写方是哪枚令牌） |
| 你对某张卡发起了定向生成 | 那张卡在浏览器里显示为「云端生成中」只读态；任务终态后自动恢复可编辑 |

**发现机制只覆盖用户此刻正开着的那一张画布。** 用户不在画布页、你写的是别的画布、
或者你**新建**了一张画布时，他仍然要切过去/刷新才看得到。

所以纪律 2 才是纪律：**优先在自己创建的画布上工作**。
写了用户既有画布，如实说一句：「二十秒内你就会看到；要是你有没保存的改动，顶部会出条
横幅，处理一下再继续。」——**不要**再一律叮嘱「请刷新页面」，那已经不准确了。
唯一确实要提刷新的情形：你**新建**了画布（切换器里不会自己冒出来）。

---

