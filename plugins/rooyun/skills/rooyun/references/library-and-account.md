# 画布安全、项目记忆、目录、素材检索、账单与通知

> RooYun Skill 参考文档（从 SKILL.md 拆出）· 主文件：[SKILL.md](../SKILL.md)
> **何时读**：要撤回你或助手对画布的写入、运行生成型文本卡、记「本作约定」、找风格 / 情绪词表、按描述找素材、控制改编作业、看本月花了多少或站内消息时

## 画布安全：活动流与撤回

你（令牌）和创作助手对画布的每一笔写入都留在活动流里，**24 小时内可撤回**。改错了先撤回，别手工逐张改回去。

```sh
dj canvas activity <canvasId> --pretty          # ↺ = 此刻可撤回；含写方（开放 API / 创作助手）、摘要、涉及的卡、花的积分
dj canvas revert <canvasId> <activityId>        # 撤回一条外部写入（canvas:write，免费）
dj agent-run revert <runId> [--turn <wrun_…>]   # 撤回委托 run 最近一轮对画布的写入
```

- 写入之后被**用户手改过**的卡受保护：撤回时跳过并在 `skipped` 里列出，如实告诉用户哪些没还原。
- 撤不了 → 409 `revert_not_possible`，`meta.reason` 给原因：撤单条活动是 `activity_revert_expired`（超过 24 小时）/ `activity_already_reverted`（已撤）/
  `activity_nothing_to_revert`（卡都被用户改过）/ `activity_not_revertable`；撤委托 run 一轮是 `revert_not_latest`（不是最近一轮）/ `revert_expired` / `revert_already` / `revert_conflict` …。超时或已撤的原样重试没用，让用户去网页端版本历史找回。
- 委托 run 只能撤**最近一轮**、且这轮已结束；在跑时 409 `agent_run_state`。

## 运行生成型文本卡（★扣积分）

生成型文本卡 = 卡上写了「生成指令」的文本卡（`updateCard` 的 `gen` 字段）。运行时按指令、上游正文与图片写出正文并写回卡片——与网页端卡片上的「运行」同一个内核，
**请求里不收内容**，指令与上游全部从云端画布现采。

```sh
dj canvas run-text <canvasId> <nodeId> --pretty                                   # 报价（按次）
dj canvas run-text <canvasId> <nodeId> --yes --request-id "$(dj uuid)" [--if-version N] --pretty
```

- 写回规则同网页端：旧正文存进卡片版本记录、直接下游标「待更新」（`staleNodeIds`），活动流留一条可撤回记录。
- `written: false` = 运行期间卡被删 / 改了 / 写入失败：**钱已按次扣**，产物在 `content` 里，告诉用户。
- 同一 `--request-id` 重发 → 409 `request_replayed`（不调模型、不扣费，但拿不回原产物）：先读卡确认正文是否已写回，要再跑换新键重新报价。
- 不是生成型文本卡 / 没写指令 → 400（`meta.reason`: `not_text_step` / `no_instruction`）；功能未对账号开放 → 403 `text_step_not_enabled`。

## 项目记忆（本作约定）

项目级的长期约定，创作助手与平台 LLM 在这个项目里都会遵守。用户说「以后这部剧女主都别穿红色」「品牌口吻要克制」时记下来。

```sh
dj memories list <projectId> --pretty
dj memories add <projectId> "女主不穿红色" --kind taboo
dj memories edit <projectId> <memoryId> "女主不穿红色和粉色" --kind taboo
dj memories rm <projectId> <memoryId>
```

- `--kind`：`taboo` 禁忌 / `character` 角色设定 / `voice` 品牌口吻 / `style` 风格约定 / `rejected` 已否决 / `other`。
- 每项目最多 30 条、每条 ≤200 字；同类同文不重复记；满了 409 `memory_limit_reached` → 和用户商量合并或删掉几条。
- 读需 `projects:read`，写需 `canvas:write`。只记用户明确说的，别把你自己的推测写进去。

## 只读目录

```sh
dj styles [--kind image|video] --pretty   # 上架风格：prompt 片段拼进生成提示词即可套用（任何令牌）
dj emotions --pretty                      # 配音情绪标签：台词里写【tag】时用这里的词（任何令牌）
dj copy sets --pretty                     # 文案库语料集：id 填 copy search --set，vertical 填 --vertical（copy:read + 文案库权益）
```

`copy sets` 后端读失败时与站内一样回空列表，空不一定代表没有集，可稍后重试。

## 素材检索

```sh
dj assets search "女主雨夜那张" --kind image --pretty   # 在自己已自动打标的素材里按描述找（assets:read）
dj assets similar <assetId> --pretty                   # 语义相近 / 近似重复的素材
```

- `mode: semantic` = 向量检索；`mode: text` = 素材向量暂停用或向量化失败，已降级为描述 / 标签字面检索，分数口径不同。
- 刚上传 / 刚生成的素材要等自动打标完才搜得到，搜不到用 `dj assets list` 按时间兜底。

## 改编作业控制

```sh
dj adapt list [--active] [--novel <novelId>] --pretty
dj adapt pause|cancel <adaptationId>
dj adapt resume|retry <adaptationId>          # 不带 --yes 只打出剩余最多还会花多少（未执行）
dj adapt resume|retry <adaptationId> --yes    # 用户确认后
```

| 动作 | 什么时候 | 说明 |
|---|---|---|
| `pause` | running | 当前批跑完后停 |
| `resume` | paused（`user` / `budget_exhausted`） | 重新起跑；额度不足暂停的先核验余额够下一批，不够 402 |
| `retry` | paused（`batch_failed`） | 失败批放回待办、重新起跑 |
| `cancel` | running / paused | 已落的集保留 |

`resume` / `retry` 会接着扣费，但**不超过建作业时用户确认的上限**（服务端逐批硬闸），服务端没有报价步骤；dj 不带 `--yes` 时只打出「剩余最多还会花多少」，把这个数告诉用户、确认后再加 `--yes`。
令牌开了「花钱须先报价」也不要求凭证；同账号的令牌也能继续用户在网页端手动暂停的作业，**继续前务必先问用户**。
状态不受理 → 409 `adaptation_state`，重新 `dj adapt get <id>` 看 status / pausedReason 再决定。

## 账单汇总与站内消息（billing:read，只读）

```sh
dj billing summary [--month 2026-11] --pretty      # 本月（或指定月）已用 / 退回；--pretty 顺带今日免费
dj billing daily-free --pretty                     # 今日免费一张图：可用 / 已用 / 不可用（只查询，不领取）
dj billing export --month 2026-11 --out ledger.csv # 某月明细 CSV；被截断时 stderr 警告
dj notifications [--unread] [--group system|ticket|announcement] --pretty
dj notifications read <id…> | --all
```

站内消息正文含充值 / 退款金额，所以挂 `billing:read`。积分口径：1 元 = 66 积分（2026-11-23 起）。
