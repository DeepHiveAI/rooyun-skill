# 成片剪辑：不用剪映出成片（`dj edit` / `dj sfx`）

> 灰度开放中：返回 `film_editor_unavailable`（403）= 这个账号还没开通，令牌没问题、换令牌也没用。
> 如实告诉用户，退回老路：剪映草稿导出（`download.mjs --jianying`）或本地 ffmpeg 拼接（[`local-compose.md`](local-compose.md)）。

一个**剪辑工程**就是一份时间线 JSON（EditTimeline v1）+ 一个 `revision` 版本号。整条链路都在服务端：
建工程 → 一键剪辑或手改时间线 → 云端渲染 → 下载 mp4。没有浏览器也能完整出片。

## 流程一：一键剪辑（★收费，必须先报价、等用户确认）

```bash
# 1) 建工程（免费）：画布分组 / 资产库素材 / 一条上传视频，三选一
#    画布来源一律带 --reuse：这一组已有工程就直接返回（data.created=false），重跑不会建出一堆工程
dj edit create --canvas "$CANVAS" --group "$GROUP" --reuse
#    → data.project.projectId、data.project.revision、data.created、data.skipped（没铺进去的素材和原因，照实告诉用户）
#    不知道 projectId 时先 `dj edit list --canvas "$CANVAS" --group "$GROUP"` 找，别重新建

# 2) 报价（不带 --yes 只报价，未扣费）
dj edit auto "$PROJECT" --duration 30 --style tight --versions 3
#    → credits / breakdown。把「本次 X 积分」原样告诉用户，等一个明确的「继续」

# 3) 用户确认后才提交：自动带报价凭证、扣费、等到出结果（通常几分钟；失败整笔退回）
dj edit auto "$PROJECT" --duration 30 --style tight --versions 3 --yes
#    → result.versions[]：key / name / summary / durationMs / changes（每条改动带理由）
#    把每版的 name + summary + 时长列给用户，**让用户选**，别替他决定

# 4) 采用选中的版本（带工程当前 revision）
dj edit apply "$PROJECT" "$JOB" --version A --revision 1

# 5) 渲染（首期免费）并等成片
dj edit render "$PROJECT"
#    → result.assetId 就是成片

# 6) 下载
node download.mjs --asset "$ASSET_ID" --out ./out
```

- 一键剪辑参数：`--duration auto|15|30|60`、`--style tight（剧情紧凑）|sell（带货口播）|slow（情绪慢节奏）`、
  `--versions 1-3`；细项开关（裁废帧、删坏镜头、压停顿、字幕、配乐、音效、卡点）用 `--file params.json` 传 `options`。
- 报价返回 503 且说「功能未就绪」= 平台还没上线一键剪辑：告诉用户，改走流程二。
- 采用之后照样可以继续手动精修（流程二），再渲染。

### 建工程时的声音（与站内「剪辑成片」的四个预设对应）

| 用户要的 | 旗标 |
|---|---|
| 仅原声（缺省） | 不带 |
| 静音，进去再配 | `--mute-source` |
| 原声 + 配乐 | `--bgm-asset <配乐 assetId>` |
| 配音 + 配乐（关原声） | `--mute-source --voice-asset <配音 assetId> --bgm-asset <配乐 assetId>` |

配音 / 配乐用画布上音频卡的 `assetId`（`dj canvas structure <canvasId>` 读出来；只有外链、没进资产库的音频用不了）。
读不到的进 `skipped`，照实告诉用户。`--reuse` 命中已有工程时这些旗标不生效。

### 从画布到成片：多场合成一集

`createStoryboard` 带 `layout:"grouped"` 时每场一个分组。整集要一起剪：先用 ops `groupCards` 把各场的分组再包成一个「集」分组，
`edit create` 用这个外层分组的 id。剪辑按「分组顺序 → 镜号」收集组内所有层级的视频卡。

## 流程二：手动精修（读时间线 → 改 JSON → PUT → 渲染）

```bash
dj edit get "$PROJECT" --out tl.json          # 时间线写进 tl.json，stderr 打出当前 revision
# …改 tl.json（规则见下）…
dj edit put "$PROJECT" --revision 3 --file tl.json
#    校验不过：HTTP 400，stderr「详情：」一行列出前几条，完整列表在响应顶层的 meta.errors
#    （不在 error 对象里），每条是一个可读路径，例如
#      tracks[2].clips[5].trim.outMs 超出素材时长 6000
#    照着改再 put，别瞎猜；revision_conflict = 别处改过，重新 get 合并后再 put
dj edit captions "$PROJECT"                   # 可选：识别字幕写进字幕轨（免费，完成后 revision +1，要重新 get）
dj edit render "$PROJECT"
```

### 时间线写法要点

- 时间一律**整数毫秒**；`tracks` 数组越靠后叠得越上层。
- 第一条 `kind: "video"` 的轨是**主轨**：片段首尾相接（`startMs` 依次累加 `durationMs`），删一段要把后面的 `startMs` 全部前移；
  转场 `transitionIn` 只能从第 2 段起，且不超过相邻两段较短者的一半。
- 视频 / 音频片段：`durationMs = (trim.outMs − trim.inMs) / speed`（`speed` 0.25–4）；`trim.outMs` 不能超过素材时长。
- 轨道类型：`video`（第一条是主轨）/ `overlay`（画中画叠加）/ `text`（`asset: { type:"text", text, style:"title"|"subtitle"|"label" }`）/
  `caption` / `voice` / `bgm` / `sfx`；同一条非主轨上的片段不能重叠。
- 字幕：`caption` 轨里一个片段，`asset: { type:"caption", cues:[{ startMs, endMs, text, clipId? }], style:{ preset:"outline"|"box"|"karaoke", position:"bottom"|"middle", size:"S"|"M"|"L" } }`；
  cue 的时间是**时间线绝对毫秒**、互不重叠、落在字幕片段范围内。改字幕文字直接改 `text`。
- 音效：`dj sfx 敲门` 拿 `assetId`，在 `sfx` 轨加 `{ id, startMs, durationMs, asset:{ type:"audio", assetId } }`（`durationMs` 不超过音效时长）；
  保存时平台会把音效复制进用户资产库，不用先上传。库里没有的音效用 `generate`（能力 `sfx`）生成。
- 配乐：`bgm` 轨，配乐片段可比素材长（循环铺满）；`audio.duckBy` 缺省 `speech`（有人声时自动压低）。

## 朗读：文字 / 字幕 → 配音（★收费，必须先报价、等用户确认）

```bash
# 1) 报价（不带 --yes 只报价，未扣费）：文字片段逐段、或一段字幕逐条合成配音
dj edit tts "$PROJECT" --caption "$CAPTION_CLIP" --cues 0-9 --voice female-shaonv
dj edit tts "$PROJECT" --texts t1,t2 --voice male-qn-jingying --speed 1.1
#    → credits / segments[]（每段 sourceRef、startMs、chars、credits）。把「本次 X 积分」原样告诉用户，等明确的「继续」

# 2) 用户确认后才提交：自动带报价凭证，每段一笔配音生成，等到全部出来
dj edit tts "$PROJECT" --caption "$CAPTION_CLIP" --cues 0-9 --voice female-shaonv --yes
#    stderr 打出每段「sourceRef 起点 startMs → taskId」；结果 tasks[]：succeeded 的段带 assetId 与 durationMs
#    中断了用 `dj edit tts-get "$PROJECT" <taskId,taskId…>` 续查（别重新提交）
```

- 音色用 `dj voices` 里 `provider` 为 `minimax` 的 `voiceId`；不传 `--model` 用平台默认配音模型。
- 配音**不会自动进时间线**：`edit get` → 在 `kind:"voice"` 轨加片段
  `{ id, startMs:<该段 startMs>, durationMs:<配音时长>, asset:{ type:"audio", assetId }, trim:{ inMs:0, outMs:<配音时长> }, ai:{ reason:"朗读", sourceRef:<该段 sourceRef> } }`，
  和同轨已有片段重叠就新建一条 voice 轨 → `edit put`。
- 一次最多 30 段、单段 1000 字；`failed[]` 里的段没提交、没扣费；合成失败的段平台整笔退回。

## 计费与限制

| 动作 | 费用 |
|---|---|
| 建工程 / 读 / 写 / 采用 / 音效检索 | 免费 |
| 字幕识别、云端渲染 | **首期免费**（以后若收费，dryRun 报价会显示） |
| AI 一键剪辑 | 按报价扣费，失败整笔退回 |
| 朗读（文字 / 字幕配音） | 按报价扣费（按台词估算，与生成配音同价），失败的段整笔退回 |

- 每账号同时最多 3 个渲染、3 个字幕识别、2 个一键剪辑（满了 409 `edit_job_active`，等 `meta.statusUrl` 那条结束）。
- 渲染 / 字幕识别**期间别改工程**：它们按提交时的 revision 执行，期间工程被改过就会失败（不会悄悄用别的版本），需要重新发起。
- 成片带 AIGC 角标与元数据标识（合规要求）。

## MCP 客户端

同一套能力的 MCP 工具：`create_edit_project` · `list_edit_projects` · `get_edit_project` · `update_edit_project` · `auto_edit` · `get_auto_edit` ·
`apply_auto_edit` · `render_edit_project` · `get_render` · `search_sfx` · `transcribe_captions` · `get_caption_job` · `read_aloud` · `get_read_aloud`。成片下载用 `get_asset_download_url`。
