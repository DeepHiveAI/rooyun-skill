# 站内一键应用（apps）

> RooYun Skill 参考文档（从 SKILL.md 拆出）· 主文件：[SKILL.md](../SKILL.md)
> **何时读**：用户要「商品换场景 / 换装 / 白底主图 / 老照片修复 / 扩图 / 抠图 / 高清 / 配音 / 写歌 / 音效 / 封面」这类一键出结果、不想自己写提示词时（`dj apps`；花钱规则见纪律 1）

## 它是什么，什么时候用

站内现成的一键应用，在开放 API 上与网页端走**同一个内核**：同一台报价机、同一条开做编排（建作品 → 逐格冻结并提交生成 → 失败自动全额退回）、同一个进度视图。
**提示词由站内按应用拼好、模型由站内选好**，你只给素材 assetId 和少量选项。

| 用户想要 | 用哪个 |
|---|---|
| 「把这张商品图换个场景 / 出白底主图 / 抠图 / 扩成 16:9 / 修复老照片」 | **应用**：`dj apps run <appId>` |
| 自己写提示词、自己挑模型、要落到画布卡上 | **原子生成**：`dj generate`（纪律 11 / 12） |
| 一整条成片 | **委托**：`dj agent-run start --quick-film`（见 [agent-runs.md](agent-runs.md)） |

## 命令

```sh
dj apps list --pretty                       # 目录：✓ 可用 / ✗ 不可用及原因（即将上线 / 未开放）
dj apps get <appId> --pretty                # 这个应用的 params JSON Schema（素材类字段填本账号的 assetId）

# 报价（不扣费）：credits = 扣掉每日免费后用户实际要付的
dj apps run cutout --params-json '{"sourceAssetId":"<assetId>"}' --pretty
# 用户确认后正式开做（参数与报价时一字不差；幂等键必须显式给并存下来）
dj apps run cutout --params-json '{"sourceAssetId":"<assetId>"}' --yes --request-id "$(dj uuid)" --wait --pretty

dj apps status <runId> [--wait] --pretty    # 每格状态与产物 assetId
dj apps retry <runId> --slots 1,3 --pretty  # 重做失败（实扣 0）/ 跳过的格：先报价
dj apps retry <runId> --slots 1,3 --yes --request-id "$(dj uuid)"   # 用一个新的 uuid
```

产物用 `node "$SKILL/scripts/download.mjs" --ids <assetId>` 取。每格就是一条普通生成任务：`dj task <taskId>` 也能单独查。

## 要点

- **先报价、用户确认、再 `--yes`**（纪律 1）。报价回执给逐格明细 `lineItems[]`、合计 `total`、实付 `credits`、扣费拆分（每日免费 / 赠送 / 付费）、
  余额够不够（`enough` / `shortBy` / `affordableCount`）。`--slots 0,2` 只做其中几格（格号见报价的 `lineItems[].slot`）。
- **价格以报价为准，别自己乘**：各格不同价时 `unitPrice` 为 null。报价后今日免费被别处用掉、或价目涨了，提交时 409 `quote_mismatch` → 重新报价让用户确认。
  余额不够 402，凭证不作废，充值后有效期内可以接着用。
- **幂等**：同一 `--request-id` 重放返回同一结果、只扣一次（`meta.replayed`）；同一键换了应用 / 参数 / 格 → 409 `request_id_conflict`。重做必须用**新的**键。
- **可用性**与网页端同一判定：封面制作没上线时只对管理员可用，其余跟着站内开关走；不可用的照样列出，提交 403 `app_not_available`（重建令牌没用，如实告诉用户）。
- **换装要肖像授权**（`requiresConsent: "portrait"`）：正式提交带 `--consent <consentId>`，授权的必须正是这张人物照且未撤回。
  授权由**用户本人**在网页端确认登记；开放 API 目前没有登记授权的入口，**不要替用户确认**（403 `consent_required`）。
- 某一格提交即被拒（令牌额度不够、素材不可用）不会让整次开做失败：那一格 `failed`、实扣 0，可重做。
- `--end-user` 标记会落到每一格的生成任务上；令牌消费上限对每一格都生效。

## 错误码

| 码 | HTTP | 处置 |
|---|---|---|
| `app_not_available` | 403 | 应用对本账号暂不可用（`meta.reason`：`coming_soon` / `disabled`）→ 告诉用户，换 `apps list` 里可用的 |
| `consent_required` | 403 | 缺有效肖像授权 → 请用户本人在网页端确认授权，拿到 id 后 `--consent` 提交 |
| `slot_not_retryable` | 409 | 要重做的格还在做 / 已做好 / 结算中（`meta.slots`）→ 先 `apps status`，只重做 failed（实扣 0）与 skipped |
| `quote_mismatch` / `quote_expired` / `quote_used` | 409 / 410 / 409 | 重新报价、重新确认 |
| `request_id_conflict` | 409 | 新的提交换一个新 uuid；网络重试才原样复用 |
