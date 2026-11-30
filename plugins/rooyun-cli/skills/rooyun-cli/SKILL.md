---
name: rooyun-cli
display_name: RooYun 命令行工具箱
display_name_en: RooYun CLI Toolbox
description_zh: RooYun 精简版（自由模式）：只告诉智能体终端里的 dj.mjs 能调哪些能力——文生图、图生图、图生视频、首尾帧、参考生视频、数字人口播、配音、音乐、音效、视频高清、上传与下载素材、站内一键应用，以及可选的画布读写和平台 LLM 辅助。不预设创作流程，提示词原样提交，用哪个模型由用户决定。生成会花积分，任何生成前先报价，用户确认或事先明确授权花钱后才提交。与完整版 RooYun 二选一安装。
description_en: Lightweight free-form RooYun toolbox - tells the agent which capabilities the bundled dj.mjs CLI exposes - text-to-image, image editing, image-to-video, first/last frame, reference video, talking avatar, voice-over, music, sound effects, upscaling, asset upload and download, one-click apps, plus optional canvas access and platform LLM helpers. No fixed workflow - prompts are sent verbatim and the user picks the model. Generation spends credits; every paid step is quoted and confirmed first. Install either this or the full RooYun skill, not both.
version: 1.70.0
releasedAt: 2026-11-30
description: RooYun 精简版（CLI 自由模式）：只告诉你终端里的 dj.mjs 能调哪些能力、各产出什么——文生图、图生图/编辑、图生视频、首尾帧、参考图生视频、数字人口播、配音、音乐、音效、视频高清、视频转白模、上传素材、下载产物，以及可选的画布读写和平台 LLM 辅助（提示词优化、参考图/参考片反推提示词、剧本拆解）。不预设创作流程：提示词怎么写、先做什么后做什么、用哪个模型、要不要画布，全由用户决定。当用户说「用 RooYun 生成一张图 / 一段视频」「我自己写提示词」「别走固定流程」「直接调 RooYun 的工具」「rooyun-cli」，或提到 RooYun、ROOYUN_API_TOKEN 且想自己掌控创作时使用。生成会花用户的真钱，任何生成前先报价，用户确认或事先明确授权花钱后才提交。
---

# RooYun · CLI 自由模式

这是一个**工具箱，不是流水线**。你的职责是把用户的意图翻译成正确的命令和参数：

- **用户说了算**：提示词怎么写、先出图还是先出视频、用哪个模型、要不要建画布，都听用户的。
  你可以给建议（「这一镜加个参考图人物会更稳」），但**不要因为没走某个流程就拒绝或拖延生成**。
- **提示词逐字直达**：用户给的提示词原样提交。不带画布提交时平台一个字都不改；
  想润色、翻译、扩写，先问用户要不要，或者用下面的辅助命令产出一版给他挑。
- 用户想要「剧本 → 角色/场景设定板 → 分镜 → 定嗓 → 出片」那套完整工程流程时，
  告诉他装完整版 `rooyun` skill 更合适（两个版本**二选一安装**，同时装会抢着触发）。

## 安装与登录

```sh
# 安装（解压后落点是 ~/.claude/skills/rooyun-cli/）
curl -fsSL -o /tmp/rooyun-cli.zip "https://www.rooyun.com/api/skill/bundle?variant=cli"
unzip -o /tmp/rooyun-cli.zip -d ~/.claude/skills

SKILL=~/.claude/skills/rooyun-cli
dj() { node "$SKILL/scripts/dj.mjs" "$@"; }   # 用函数不用变量：zsh 不对变量做单词拆分

dj login        # ① 打开浏览器，把输出里的链接转给用户请他点「授权」
dj login        # ② 再跑一次：等待授权并保存令牌（退出码 6 = 用户还没点，提醒后再跑）
dj me --pretty  # 开工第一件事：确认令牌有效、scope 够用
```

令牌保存在本机 `~/.rooyun/credentials.json`，之后每条命令自动带上。环境变量 `ROOYUN_API_TOKEN`
优先级更高。**无交互 / 沙箱 / 自动化环境**（没人能点授权）走环境变量：由运行环境注入 `ROOYUN_API_TOKEN`
（网页端 `/profile#api` 创建令牌），不要反复重跑 `login` 把授权码耗到过期；拿不到令牌就停下来说明被挡住的步骤，
**不编造任何接口结果**（画布链接、产物、报价都只取自真实响应，估算要标明「未经报价接口核实」）。
`dj models` 未登录也能查公开模型目录与单价（与官网价目页同口径），没令牌时据此答「用哪个模型、多少钱」。
`dj login` 签的令牌默认全权限、不限额、365 天，别的来路的令牌以 `dj me` 为准。`ROOYUN_API_BASE` 默认 `https://www.rooyun.com`。说不清的怪状况先跑 `dj doctor --pretty`；
`dj` 落后时会自动更新自己（`ROOYUN_SKILL_AUTO_UPDATE=0` 关闭）；看到「线上已是 vX」的提醒就 `dj update --pretty`。每条命令的完整参数：`dj --help`。

## 四条铁律（只有这四条，不可放宽）

### 1. 先报价，等用户确认，再生成

```sh
dj precheck --model <模型id> --capability t2i --params size=2k --pretty   # 单项
dj precheck -f /tmp/batch.json --pretty   # 整批（≤100 项）：{"items":[{"model":"…","capability":"…","params":{…}}]}
```

把「合计 X 积分，可用 Y」告诉用户（Y 取响应的 `available`，不是 `balance`），等一个明确的「继续」。
`precheck` 每项可直接用 `generate` 的请求体；报价只看 `durationSec` / `resolution` / `size` / `targetResolution`、
配音的 `text`、参考视频与 `referenceAudioMode`，提示词等其余键会被忽略。
看 `ok` 与每项的 `priced`，任一为假就别提交。用户确认的是**这一批**；批次变大、换更贵的模型、
加时长都要重新报价。「你看着办」只授权创作决策，不授权花钱。
用户明确说到钱（「100 积分以内直接跑」或「钱的事不用请示」）时算预授权：报价照跑、凭证照带，
只报一行「合计 X（可用 Y，给了上限再写上限）」就提交，做完报实耗；超上限、`ok=false`、未配价、
批次比用户说的大或换更贵的模型时再停下等确认。没提钱的「你看着办」不算。

### 2. 每个生成任务一个幂等键，重试复用同一个

```sh
RID=$(dj uuid)   # 存下来（比如写进「镜号 → requestId」的本地 JSON）
dj generate --request-id "$RID" --model … --capability … --params-json '{…}'
```

- 提交没成功（网络断了、没拿到回执）→ **原样重发同一个键**，只扣一次钱。
- 改了提示词要重生成、或任务已 `failed` 想再来一次 → **换新键**（同键只会返回旧任务）。
- 映射丢了别盲目重发：先 `dj tasks --status all --pretty` 把现场捞回来。

### 3. 令牌与签名链接不碰明文

只让 `dj.mjs` / `download.mjs` 自己读令牌：不 `cat` 凭据文件、不 `echo $ROOYUN_API_TOKEN`、
不写进任何文件/日志/commit、不在 curl 里内联。用户把令牌贴进对话 → 告诉他已泄漏、去
`/profile#api` 吊销，再 `dj login --force`。下载用的签名地址、`edit-session` 的编辑链接同理。

### 4. 轮询用 `--watch`，不自己写循环、不自己判死

`dj task <taskId> --watch --pretty` 已按服务端建议间隔退避。视频是分钟级、图片十几秒到两分钟；
`--watch` 默认等 30 分钟后退出码 6（还在跑，不是失败）。服务端看门狗判死才会全额退款，
你自己判的「死」不退钱。

> 跑不动（`ok=false` / 402 `insufficient_credits` / 任务 `failed`）时，**别自己换模型或降档重试**——
> 把选项（换哪个模型、多少钱 / 去充值）摆给用户，让他选。换模型是创作决策，归用户。用户事先明确说过
> 「钱不够就换便宜的」除外：换目录里 `budget` 标记的那一行，重新报价，仍在上限内才提交，汇报里写明换成了谁。

## 能力地图：想要什么 → 调什么

### 生成（花钱，先过铁律 1）

| 想要 | capability | 必填 `params` | 常用可选 |
|---|---|---|---|
| 文生图 | `t2i` | `prompt` | `size`、`aspectRatio`、`quality`、`seed`（可选档看目录 `image` 块）；`outputFormat`(png/gif/svg，仅声明了的模型)；顶层 `--reference` 带参考图即按图编辑 |
| 图生图 / 编辑 / 放大 / 抠图 | `i2i` | `image` | `prompt`、`operation`(edit/upscale/removebg/look)、`size` |
| 局部重绘 | `t2i` | `prompt` + `mask` | `--reference <源图>`；蒙版可让用户在 `dj edit-session create` 签的链接里涂 |
| 图生视频 | `i2v` | `firstFrame` | `prompt`、`durationSec`、`resolution`、`aspectRatio`、`audio` |
| 首尾帧视频 | `flf2v` | `firstFrame` + `lastFrame` | 同上 |
| 参考生视频 | `ref2v` | 顶层 `--reference` / `--reference-video` / `--reference-audio` 至少一项（只给音频须模型 `video.referenceAudioOnly`；张数 / 段数上限看目录，见下） | 同上；`--reference-audio` 锁音色、`--reference-video` 动作/运镜参考 |
| 数字人口播 | `avatar` | `drivingAudio`(wav/mp3) + `firstFrame` 或 `motionVideo` | `prompt`、`aspectRatio` |
| 配音 | `t2a` | `text` + `voiceId`(系统音色) 或 `voiceName`(用户音色)（必填，`dj voices` 挑；不传 = 400）。`provider:"gemini"` 的音色（`kore` 这类预置、`voice_` 开头的设计音色）一律填 `voiceId`，只配 GM 模型 | `speed`、`emotion`；GM / VoxCPM2 用 `styleText`（一句风格指令，≤100 字、不含括号，GM 不认 `emotion`） |
| 音乐 | `music` | `text` | `lyrics`、`instrumental`、`durationSec` |
| 音效 | `sfx` | `text` | `durationSec`(0.5–30) |
| 视频高清 | `upscale` | `video` | `targetResolution`(1080p/2k) |
| 视频抽音轨 | `v2a` | `video` | `dryVoice`、`transcribe` |
| 视频转白模 | `blockout` | `sourceVideo` | `mode`、`keepAudio`；产物当 `ref2v` 的 `--reference-video` 用 |

```sh
dj models --capability t2i --pretty          # 有哪些模型、单价多少（pricing 为 null = 未配价，提交必被拒）
dj voices --q 温暖少女 --pretty               # 配音前挑音色（voiceId 原样回传，别 trim；带 expiresAt 的 GM 设计音色 30 天到期）
dj voices --q ja-jp --pretty                  # GM 地区音色（2000+，外语口音，没有中文）排在最末，按语种圈：--q 日语 / ja-jp
dj upload ./ref.png                           # 本地素材 → assetId（≤200MB）；所有素材参数都只收 assetId
RID=$(dj uuid)
dj generate --request-id "$RID" --model "$MODEL" --capability t2i \
  --params-json '{"prompt":"<用户的提示词，原样>","size":"1k"}' --pretty
dj task <taskId> --watch --pretty             # 终态拿 assetId 与 chargedCredits（实扣）
node "$SKILL/scripts/download.mjs" --asset <assetId> --out ./out --pretty
```

不带 `--canvas` / `--node` 时产物落进用户的资产库（回执 `landedTo:"assets"`），在网页端资产页也能看到。

### 文本辅助（可选工具，不是必经步骤）

| 想要 | 命令 | 计费 |
|---|---|---|
| 口语描述 → 电影级生图提示词 | `dj rewrite optimize --text "…"` | 扣积分（按轮） |
| 按要求改写 / 中译英 / 写歌词 | `dj rewrite edit --text "…" --instruction "…"` · `translate` · `lyrics` | 扣积分 |
| 参考图 → 画面描述（反推提示词） | `dj caption image <assetId>` | 扣积分（按次；单价以报价 / 回执 `meta.credits` 为准） |
| 参考片 → 镜头脚本（自己抽 2–8 帧逐张 upload） | `dj caption video --frames a,b,c --duration 8` | 扣积分（按秒、时长向上取整；单价以报价 / 回执 `meta.credits` 为准） |
| 剧本 → 角色/场景/道具结构 | `dj extract characters --script ep1.txt` | 扣积分 |
| 小说 → 分集剧本 | `dj adapt novel.txt`（异步；`dj adapt get <id> --wait --out ./eps` 逐集落盘） | 扣积分（不带 `--yes` 只报价） |
| 剧本 → 导演式拆镜（设定 + 场→片段→镜，每段带视频提示词） | `dj storyboard-job ep1.txt`（异步；`dj storyboard-job get <id> --wait`） | 扣积分（不带 `--yes` 只报价）；旧 `dj storyboard` 已弃用 |
| 判断一张图有没有崩、像不像 | `dj inspect <assetId> --prompt "…"` | 扣积分（按次，失败退回；实扣看 `meta.credits`） |

扣积分的辅助命令也是花钱：先告诉用户「这一步要扣积分」再跑。你自己直接写提示词不花钱，
很多时候比调辅助命令更直接——由用户选。

### 其它（按需）

- **账务**：`dj wallet`（余额）· `dj ledger --token-id self`（本令牌花了多少）· `dj billing summary`（本月已用）· `dj billing export --month YYYY-MM --out x.csv` · `dj notifications`（站内消息）
- **站内一键应用**（商品换场景 / 换装 / 白底主图 / 老照片修复 / 扩图 / 抠图 / 高清 / 配音 / 写歌 / 音效）：`dj apps list` → `dj apps get <appId> --pretty` 看参数 → `dj apps run <appId> --params-json '{…}'`（只报价）→ 用户确认后加 `--yes --request-id <uuid> --wait`；换装要用户本人在网页端确认肖像授权
- **撤回与记忆**：`dj canvas activity <canvasId>` / `dj canvas revert <canvasId> <activityId>`（24 小时内撤回你写的）· `dj memories add <projectId> "…"`（本作约定）· `dj canvas run-text <canvasId> <nodeId>`（运行生成型文本卡，扣积分、先报价）
- **目录与检索**：`dj styles` / `dj emotions` / `dj copy sets` · `dj assets search "<描述>"` / `dj assets similar <assetId>`
- **任务**：`dj tasks`（在途）· `dj cancel <taskId>`（只有排队中的能真停）
- **抖音素材**：`dj video-url <单条视频分享链接>` → 视频直链，`curl -L` 下到本地看片（不花钱）
- **换人重演**：`dj remake --source <视频assetId> --keyframe <参考帧assetId>[:帧位[:序号@x]]`（1–2 人，保留场景 / 动作 / 原声；参考帧要先用 t2i + 源帧 + 角色图画好；不带 `--yes` 只报价，正式提交带 `--request-id`；查进度 `dj task <taskId>`）
- **用模板出片**：`dj templates list` / `dj templates get <templateId>`（看输入，需 templates:read）→ `dj template-run precheck <templateId> --input key=value …`（报价，不扣费）→ 用户确认后 `dj template-run create <templateId> … --yes --request-id <uuid> --wait`（扣积分）→ `node "$SKILL/scripts/download.mjs" --ids <assetId>` 取成片；数字选项写 `--input duration:=10`；`dj template-run open-canvas <runId>` 把隐藏画布转正
- **爆款复刻 → 剪映草稿**：`dj video-analyze <链接> --quote`（报价，确认后去掉 `--quote` 提交）→ `dj recreate <canvasId> --analysis <id>`（免费落卡、不生成）→ 出片 → `node "$SKILL/scripts/download.mjs" --jianying <canvasId> --group <groupId>`（导出剪映草稿）
- **一句话出片**（用户明确要整条交给站内助手做时）：`dj agent-run start --quick-film "<一句话>" --auto-generate`（只报价）→ 确认后加 `--yes --wait`；「确认创作简报」「确认开工」两项都要用户本人批准（`dj agent-run approve <runId> <actionId> --quote-id …`）；计划停下用 `dj agent-run plan <runId> <动作>`（`continue` 提额要先报价再确认）；成片在 `plan.film.assetId`
- **共用账号对接**：全局 `--end-user <你方用户编号>`（或 `ROOYUN_END_USER`）给请求打终端用户标记，`dj tasks` / `dj chats` / `dj template-run list` 同时按它过滤；`dj me --pretty` 看账号档位限额
- **多轮 Agent 会话**、**选题情报**（简报 / 雷达 / 文案库）、**参考视频拆解**：见 `dj --help` 对应段落

## 提示词：用户写什么就交什么

默认就是逐字提交。下面是**写法参考**，用户问「怎么写更好」时再拿出来，不是格式要求：

- **图片提示词**：主体（谁/什么、外观）→ 场景（地点、时间、天气）→ 光线与色调 → 镜头（景别、机位、焦段）
  → 风格（写实/动漫/胶片…）。带参考图时用 `<image1>`…按 `--reference` 的顺序指派每张的用途
  （如「<image1> 的人物穿上 <image2> 的外套」）。
- **场景提示词**：先定空间（室内外、规模、陈设）和时间光线，再写氛围与关键道具；要做多镜复用的场景图，
  不写人物、不写动作，构图留空间。
- **视频提示词**：画面（谁在做什么、镜头怎么动）→ 台词 → 限制。带参考时开头写
  「<Picture 1> 是林小满。<Picture 2> 是深夜便利店。」——编号 = `--reference` 的顺序（`<Video k>`、
  `<Audio j>` 同理，各自从 1 编号）。台词写成 `台词：林小满（清冷女声·压着火气）：“这批货今晚必须出城。”`
  （中文弯引号里的字会被对口型；内心独白写 `OS：…`、音效写 `OV：…` 不加引号）。
  需要多镜头硬切可写 `【镜头1｜00:00-00:03】…【镜头2｜00:03-00:08】…`。末尾 `【限制】` 列 3–8 条本镜最容易出错的点。
  完整说明见 [`references/video-prompt.md`](references/video-prompt.md)。

**平台什么时候会动提示词**：只有带 `--canvas` + `--node` 提交视频时，平台会按画布上下文**追加**
（只追加、不改写）参考声明 / 台词 / 【限制】，回执 `meta.promptCompile.applied` 如实列出补了什么。
用户要逐字可控就在 `params` 里加 `"promptCompile":"off"`。`i2v` / `flf2v` / `ref2v` 没传 `params.prompt`
时，带 `--node` 平台会读卡上的提示词（回执 `meta.promptSource`），不带 `--node` 则 `dj generate` 直接报错。个别模型提交时会把
`<Picture i>` 这类标签翻成模型自己的语法——那是格式适配，不改内容。

## 默认模型（用户没点名时的建议，用户点名就听用户的）

本技能不列具体模型：有哪些、默认是谁、多少钱、支持哪些档位，**每次现查** `dj models`。

- **默认**：`dj models --capability <cap> --tag default` 的第一行（目录 `tags` 含 `"default"`；
  按 capability 各取各的）。别按模型名前缀匹配、别硬编 uuid——后台换默认只改标记。
  没有 default 标记就把几个已配价候选（名称、单价、`description`）摆给用户挑。
- **更便宜的选择**：`--tag budget` 的对应能力行（只摆给用户选，别自己换）。
- **档位**：用户没说就用最低价档（`pricing.tierMultipliers` 倍率最小、且在该行可选档内的那档）并在 `precheck` 与
  `generate` 两边显式带（图片 `size`、视频 `resolution`）；要高档才升，单价以 `precheck` 为准。
  图片 `image.qualities` 只有一项就别传 `quality`；时长看 `video.durationSec`。
- **参考素材上限**：一律以目录为准、各模型不同，别硬编张数——图片看 `image.maxReferenceImages`，
  视频看 `video.referenceImages` / `referenceVideos` / `referenceAudios` 与三类合计 `referenceTotal`、
  参考音视频时长 `referenceMediaMaxSec`——具体数字以 `dj models --capability <cap>` 当下的目录为准，
  别沿用记忆里的数。**超出即被拒（400/422）、不建任务不扣费，不会静默截断**——先删减或换模型。
- **动图 / 矢量图**：只有 `image.outputFormats` 含 `gif` / `svg` 的模型能出，传
  `params.outputFormat`（其余模型 400）。GIF / SVG **不能**作视频的首尾帧或参考图（422）。
- 同一模型有多条供给渠道时，渠道故障平台会自动换渠道重提：`taskId` 不变、只是多等一会儿、不另扣费。

```sh
MODEL=$(dj models --capability t2i --tag default | jq -r '.data.models[0].id')
VIDEO=$(dj models --capability ref2v --tag default | jq -r '.data.models[0].id')
dj models --capability ref2v --tag budget --pretty   # 低价备选
```

## 画布是可选的

不建画布也能生成。用户想要「能在网页上接着编辑」的成果时再建：

```sh
dj projects create "雨夜便利店" --pretty          # → projectId / canvasId / url
dj ops <canvasId> -f batch.json --pretty           # 建卡、连线、改卡（1–50 个 op，整批原子）
dj generate … --canvas <canvasId> --node <nodeId>  # 产物自动落到这张卡上
dj canvas structure <canvasId> --pretty            # 读回结构拿 nodeId / assetIds
```

最常用的两个 op：`{"op":"createCard","params":{"kind":"image","title":"海报","clientRef":"@poster"}}`、
`{"op":"connectCards","params":{"sourceId":"@a","targetId":"@b"}}`（同批内用 `clientRef` 互相引用）。
全部词表见 [`references/ops-vocabulary.md`](references/ops-vocabulary.md)。写用户**已有**的画布前先提醒他：
他那边二十秒内会自动出现改动，如果他手上有没同步的编辑，会弹横幅让他处理。
建完把响应里的 `url` 拼上站点地址交给用户。

## 两条硬限制（一开始就说清）

- **API 拼不了成片**：只能做到「每段一个视频」。要整片，请用户在画布上点「合成成片」，
  或你把各段下载后用本机 ffmpeg 拼。
- **单个上传 ≤ 200MB**：更大的视频先在本地压缩（白模/动作参考压到 720p 就够）。

## 错误速查

- **两个 402 处置相反**：`insufficient_credits` = 账户没钱（换模型或充值，让用户选）；
  `token_limit_exceeded` = 这枚令牌限额用完，账户可能还有钱——去 `/profile#api` 调额度，**别劝充值**。
- **`succeeded` 但没有 `assetId`**：产物做出来了、钱已花，只是转存失败——`dj assets list` 按时间找，**别重新生成**。
- **`rate_limited`**：按提示退避；提交生成是 30 次/分/令牌，批量就逐条提交，别并发轰。
- **`invalid_request` / `asset_unresolved`**：参数或 assetId 有问题，改了再发，重试没用。
- 其余见 [`references/errors.md`](references/errors.md)；各命令响应字段见 [`references/endpoints.md`](references/endpoints.md)。

> `references/` 里的文档与完整版共用，里面提到的「纪律 N」「按顺序搭画布」是完整版的工程流程建议；
> 在本精简版里，**只有上面四条铁律是强制的**，其余都是可选的参考。
