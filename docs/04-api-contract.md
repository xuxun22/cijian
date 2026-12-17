# 04 · API 契约 v1

> 三个代码仓共同遵守的接口契约。改接口先改本文档，再改代码。
> Base URL：`https://api.whereami.cn`（过渡期方案见 06-security §传输）

## 通用约定

- 内容类型 `application/json`（文件上传除外）
- 认证方式：
  - 站点用户：`Authorization: Bearer <jwt>`
  - 地点 agent：`X-Agent-Key: <agent_key>`
- 时间一律 ISO 8601 UTC 字符串
- 错误响应统一：`{ "error": { "code": "<machine_code>", "message": "<人可读>" } }`

| HTTP | code | 场景 |
|---|---|---|
| 400 | `bad_request` | 参数缺失/格式错误 |
| 400 | `need_child` | 同名项目分孩子、但没说哪个孩子（先问清楚再记） |
| 401 | `unauthorized` | 未登录 / token 过期 / agent key 无效 |
| 403 | `forbidden` | 签名文件 URL 无效或不属于本 agent |
| 404 | `not_found` | 资源不存在 |
| 409 | `conflict` | 文件已过期等状态冲突 |
| 413 | `too_large` | 文件超 20MB |
| 415 | `unsupported_media_type` | 非白名单类型 |
| 429 | `rate_limited` | 触发限速 |
| 503 | `unavailable` | 磁盘水位保护中 |

## 健康检查

```
GET /api/health                          （无认证）
→ 200 { "ok": true }
```

## 站点侧接口（JWT）

### 登录

```
POST /api/auth/login
{ "passphrase": "..." }
→ 200 { "token": "<jwt>", "expires_at": "2026-10-28T08:00:00Z" }
→ 401 unauthorized   ← 口令错误
→ 429 rate_limited   ← 同 IP 每分钟 >5 次
```

JWT：HS256，有效期 7 天，payload `{ "sub": "family", "iat": …, "exp": … }`。无刷新令牌，过期重输口令。

### 微信小程序登录（v1.3）

```
POST /api/auth/wx-login
{ "code": "<wx.login 的 code>", "invite": "邀请码（首次绑定必填）", "name": "称呼（首次可选，≤20 字）" }
→ 200 { "token": "<jwt>", "expires_at": "…", "user": { "id": "u_…", "name": "…", "is_new": true } }
→ 401 wx_invite_required   ← openid 未绑定且未带/错邀请码
→ 401 wx_code_invalid      ← code 无效或已被使用（客户端重新 wx.login 后重试）
→ 403 banned               ← 该微信已被禁用
→ 429 rate_limited         ← 同 IP 每分钟 >10 次
→ 503 unavailable          ← 服务端未配置 WX 或微信接口不可用
```

- 服务端以 code 调微信 `jscode2session` 换 **openid**，与 `users` 表一一对应
- **邀请码复用站点口令**（`CIJIAN_PASSPHRASE_HASH`），仅首次绑定时校验一次，之后静默登录
- JWT 与口令登录同构（`sub` 为 `u_…` 用户 id）；轮换口令不影响已绑定用户

### 上传文件

```
POST /api/files                         （multipart/form-data，字段名 file；可选字段 name=展示用原始文件名）
→ 201 { "file_id": "f_ab12…", "orig_name": "合影.jpg", "mime": "image/jpeg",
       "size": 18321, "expires_at": "2026-10-22T09:00:00Z" }
→ 415 / 413 / 429（登录用户每分钟 ≤10 次）
```

服务端校验 magic bytes，不信任扩展名；文件名随机化存储，原名仅入库。
可选 `name` 字段用于 `wx.uploadFile` 场景（它无法自定义 multipart 文件名，临时路径
只能是 tmp_xxx）：服务端清洗（路径分隔符换 `_`、去控制字符、限长 120）后优先作为
`orig_name`；未传则回退 multipart 文件名。存储扩展名始终由 mime 决定，与 name 无关。

### 打印机列表

```
GET /api/printers
→ 200 { "printers": [
  { "id": "p_laowu", "name": "老家打印机", "location": "外婆家",
    "online": true, "handlers": ["print"],
    "color": true, "duplex": false,
    "deviceState": "unreachable",
    "last_seen_at": "2026-10-21T07:59:40Z" } ] }
```

`online` = `last_seen_at` 距今 ≤60 秒；`deviceState` 是 agent 心跳上报的**打印机硬件状态**
（`ok` 在线正常 / `unreachable` 打印机不可达 / 空=未知）。三态展示：
**在线**（online+ok）、**打印机未响应**（online+unreachable，可排队但提示）、**离线**（!online）。

`online` = `last_seen_at` 距今 ≤60 秒。

### 创建打印任务

```
POST /api/print-jobs
{ "file_id": "f_ab12…", "printer_id": "p_laowu",
  "copies": 1, "color_mode": "auto", "duplex": "auto" }
→ 201 { "job_id": "j_9f3…", "status": "queued", "created_at": "…" }
→ 404 not_found（file 或 printer 不存在）
→ 409 conflict（file 已过期）
```

`copies` ∈ 1–20；`color_mode` ∈ auto|color|mono；`duplex` ∈ auto|on|off。
允许向离线打印机提交（前端负责提示，后端不拦）。

### 任务列表 / 详情

```
GET /api/print-jobs?limit=50&status=queued
→ 200 { "jobs": [ { "id": "j_9f3…", "status": "printing",
      "file": { "orig_name": "合影.jpg" },
      "printer": { "id": "p_laowu", "name": "老家打印机", "location": "外婆家" },
      "user_name": "外婆",                    ← 提交者称呼（v1.3；网页口令登录/历史任务为 ""）
      "copies": 2, "attempts": 1, "last_message": null,
      "created_at": "…", "updated_at": "…" } ] }

GET /api/print-jobs/:id
→ 200 { …同上单条…, "events": [
      { "state": "queued",  "message": null,              "source": "user",        "created_at": "…" },
      { "state": "claimed", "message": null,              "source": "agent:p_laowu","created_at": "…" },
      { "state": "printing","message": null,              "source": "agent:p_laowu","created_at": "…" } ] }
```

### 打卡（每日练习，v1.4）

> 设计背景见 docs/10-checkin-plan.md。所有「当日」按 Asia/Shanghai；记录日期以 agent 上报的当地日期为准。

```
GET /api/checkin/projects
→ 200 { "projects": [ { "id": "cp_ab12…", "name": "每日阅读",
      "media_type": "any",                 // video|audio|any（偏好提示，指派兜底规则用）
      "days_of_week": [1,2,3,4,5,6,7],     // 应打日（周一=1…周日=7），仅统计分母/高亮
      "fields_schema": [ {"key":"book","label":"书名","type":"text","required":true},
                         {"key":"pages","label":"页码","type":"text"} ],
      "archive_template": "{date}_{project}_{orig}",
      "classifier_hint": "朗读中文故事，人声",
      "active": true, "sort": 0 } ] }

POST /api/checkin/projects
{ "name": "二胡练习", "media_type": "video", "days_of_week": [1,3,5],
  "fields_schema": [...], "classifier_hint": "二胡演奏，民乐，几乎无人声" }
→ 201 { "project": { … } }        ← name 必填，其余可选

PATCH /api/checkin/projects/:id                          // 同上，小程序走 POST
{ "name"?: …, "media_type"?: …, "days_of_week"?: …, "fields_schema"?: …,
  "archive_template"?: …, "classifier_hint"?: …, "active"?: bool, "sort"?: number }
→ 200 { "project": { … } }
```

```
GET /api/checkin/today
→ 200 { "date": "2026-11-05",
  "items": [ { "project": {…同上…}, "should": true,          // 今天是否应打日
      "status": "none" | "done",                             // done=当日有 matched 媒体
      "record": null | { "id": "cr_…", "fields": {…},
        "media": [ { "id": "cm_…", "type": "video", "duration_seconds": 1250.3,
                     "preview_status": "ready",               // none|pending|ready|failed|expired
                     "archive_name": "2026-11-05_二胡_良宵x5.mp4",
                     "created_at": "…" } ] } } ],
  "pending": [ {…同上媒体对象, "status": "pending_assign",
                "classifier": {"method": "asr", "evidence": "…"} | null } ] }
```

```
POST /api/checkin/media/:id/assign
{ "project_id": "cp_erhu", "date"?: "2026-11-05" }   // date 缺省=当天；改派时忽略 date，沿用原记录日期
→ 200 { "media": {…}, "record": {…} }
← 404 not_found（媒体或项目不存在 / 项目 inactive）

POST /api/checkin/media/:id/dismiss
→ 200 { "ok": true }                                   // 误投忽略

PATCH /api/checkin/records/:id                          // 小程序走 POST（wx.request 不支持 PATCH）
{ "fields"?: {…}, "date"?: "2026-11-04" }              // 补字段/改日期；fields 变更触发归档重命名
→ 200 { "record": {…} }

GET /api/checkin/records?project_id=cp_erhu&from=2026-11-01&to=2026-11-05
→ 200 { "records": [ { "id","project_id","date","fields","media":[…], "created_at" } ] }

GET /api/checkin/stats?project_id=cp_erhu&days=30
→ 200 { "streak": 12, "done_days": 18, "days": 30,
        "completion_rate": 0.857,                       // 已完成应打日 / 应打日（0~1）
        "practice_seconds": 45600,                      // Σ duration（展示用）
        "history": [ {"date":"2026-11-05","status":"done"} , … ] }

GET /api/checkin/media/:id/url                          // 预览片播放地址
→ 200 { "url": "/media/<token>", "expires_at": "…" }    // token 12h
→ 409 conflict                                          // preview_status ≠ ready
```

### 看见闪光（v1.5）

> 设计见 docs/12-shine-plan.md（产品/UX）+ docs/13-ai-agent-plan.md（AI 执行与记忆，**本文的权威**）。
> AI 一律由 agent 任务完成：提交后 `ai_status=pending`，前端轮询；agent 不在线条目照存、任务排队。
> 三种判断 `kind`：`praise`（值得具体肯定）/ `notice`（描述看见，不评价）/ `listen`（先倾听，不夸）。

```
POST /api/shine/entries
{ "child_id"?: "sc_default",                  // 缺省 = 默认孩子
  "client_id": "0f0c…",                       // 幂等（同 user 重放返回已有）
  "date"?: "2026-11-11",                      // 缺省 = 上海今天
  "raw_text"?: "今天数学题遇到一道难题，想了很久，最后自己做出来了。",   // 0~500 字
  "image_file_id"?: "f_ab12…",                // 先走 POST /api/files（24h TTL）
  "source": "web" | "mp" }
→ 202 { "entry": { "id": "sh_…", "ai_status": "pending", … }, "task_id": "at_…" }
→ 400 bad_request（文字与图片都空 / 文字>500 / date 非法 / 模型看不了图片）
→ 404 not_found（child 或 image_file 不存在/过期） / 413 / 415 / 429（10/min，60/day）

GET /api/shine/entries?child_id&from&to&tag&q&limit=30&before=…      // 时间线（软删不返回；v1.6 省略 child_id = 全部孩子）
→ 200 { "entries": [ { "id","date","kind","raw_text","highlight","say_this","tags":["思考"],
        "said_at","feedback","ai_status","wiki_status","created_at" } ], "next": "sh_…|null" }

GET /api/shine/entries/:id
→ 200 { "entry": { …, "task": { "id": "at_…", "status": "running" } } }   // 前端轮询用

POST /api/shine/entries/:id/retry            // 重新分析（新 dedupe 序号）
→ 202 { "task_id": "at_…" }

PATCH /api/shine/entries/:id                 // 小程序走 POST（wx.request 无 PATCH）
{ "say_this"?, "lighter"?, "highlight"?, "tags"?, "date"?, "said"?: bool }
→ 200 { "entry": { … } }                     // raw_text 不可改；said=true→now，false→null

DELETE /api/shine/entries/:id                // 软删 + 入队 shine.wiki.redact（agent 清记忆引用）
→ 200 { "ok": true }

POST /api/shine/entries/:id/feedback         // "too_much" | "not_like" | "good"（prompt 迭代数据）
→ 200 { "ok": true }
```

```
GET /api/ai/tasks/:id                        // 前端轮询 AI 任务状态（JWT）
→ 200 { "task": { "id","type":"shine.analyze","status":"queued|claimed|running|succeeded|failed",
        "error"?: "…", "created_at","started_at","finished_at" } }

GET /api/shine/growth?child_id=              // 读 agent 发布的 growth 视图（非 wiki 原文）
→ 200 { "view": { "child_id","period","evidence_count",
        "dimensions": [ { "key":"thinking","label":"思考与学习策略","summary":"…",
          "trend":"emerging|repeating|stable|uncertain","confidence":"low|medium|high",
          "evidence":[ {"entry_id":"sh_…","date":"…","quote":"…"} ],
          "counter_evidence":[…],"next_observation":"…" } ],
        "open_questions":[…], "review": "…月度回顾（markdown 摘要）",
        "ai_note": "…", "commit_count": 42, "updated_at": "…" } }
→ 200 { "view": null }                       // 尚无视图：前端显示「AI 正在建立成长档案」

POST /api/shine/review   { "period": "2026-11" }        // 入队 shine.review.monthly（5/min）
→ 202 { "task_id": "at_…" }

GET /api/shine/export?format=md              // 条目导出（wiki 在私有 GitHub 仓，不经 API）
→ 200 text/markdown（Content-Disposition: attachment）
```

### 每日看见（v1.6）

> 设计见 docs/12 §0。每天 20:45 agent 生成一张卡，API 完成后立即通过企业微信推给爸妈；
> 小程序不再设「闪光」tab，微信是主入口；网页 `/tools/shine/` 只读档案。

```
GET /api/shine/daily?limit=30&before=YYYY-MM-DD&child_id=     // JWT：网页档案
→ 200 { "dailies": [ { "id":"sd_…","date":"2026-11-20","child_id":"sc_buding",
        "child_name":"布丁","mode":"praise|notice|listen|invite",
        "headline","evidence","say_this","lighter","ask_back","deeper",
        "practice_id","practice","practice_source","avoid",
        "observation_prompt","observation_options":["…"],"confidence":"low|medium|high",
        "evidence_refs":["checkin:cr_…"], "assigned_user","assigned_name",
        "ai_status":"ok|degraded","wiki_status":"ok|skipped|failed","sent_at",
        "feedback":[ { "user_name","said":true|false|null,
                       "reaction":"bright|shy|neutral|resistant|more","child_quote" } ] } ],
        "next": "YYYY-MM-DD|null" }
```

```
GET /api/agents/ai/shine/daily-input?date=YYYY-MM-DD          // X-Agent-Key：agent 备料
→ 200 { "date":"2026-11-20",
        "child": { "id":"sc_buding","name":"布丁","birth_year":2016 } | null,
        "checkins":[ { "record_id","date","project":{"id","name","child"},
                       "fields":{},"media_count","media_types","duration_seconds" } ],
        "recent_checkins":[ … ],                                // 近 7 天，用于基线
        "checkin_stats":[ { "project_id","name","media_type","today":"done|none","streak",
                            "completion": { "last7": { "done_days","expected_days","rate" },
                                            "prev7": { … }, "trend":"up|down|same|unknown" },
                            "accuracy": { "last7","prev7","trend","days_last7","days_prev7" } | null } ],
                                                            // 按 active 项目；近 14 天无记录 = []
        "recent_entries":[ … ],                                 // 近 7 天手动观察
        "growth": { … } | null,                                 // agent 发布的 growth 视图
        "recent_dailies":[ … ], "recent_feedback":[ … ] }
```

- 任务 `shine.daily`（priority 55，`serialized`，maxAttempts 2）：scheduler 每天 20:45 入队，payload 带计划日的上海日期；agent 报果后 API 落 `shine_dailies`，并给 `wecom_users` 里 active 的家人各发一条文本。

- 每天指定一位家长「今天你来说」，按日期轮换；另一人回「换我说」可改。家长回「说了 / 还没说 / 他笑了 / 他没啥反应 / 他不太想听」由 API 确定性处理，不经过模型；36 小时内有效。
- 21:30 API 侧跟催一次：只发给指定的人、只在「已推送且没有任何反馈」时发，`app_state` 去重；不回不再催。
- `mode` 四值：`praise`（有过程证据）/ `notice`（只描述）/ `listen`（先接住情绪）/ `invite`（无素材，给观察任务）。
- API 不存 wiki 原文；每日卡由 agent best-effort 写家庭 wiki（`children/<id>/daily/<date>.md|json`），API 这份是缓存/展示。

### 周末亲子活动（v1.8）

```
GET /api/agents/ai/outing/input?date=YYYY-MM-DD               // X-Agent-Key：周六日期
→ 200 { "date":"2026-11-28",
        "weekend":{ "saturday":"2026-11-28","sunday":"2026-11-29" },
        "children":[ { "name":"布丁","age":11 } ],
        "history":[ { "date","chosen_no","chosen_title","reason",
                      "options":[ { "no","title","type","indoor","minutes" } ],
                      "feedback":[ { "user","choice","comment" } ] } ] }   // 最近 6 次

GET /api/agents/ai/outing/feedback-input?outing_id=ou_…       // X-Agent-Key：反馈固化
→ 200 { "date","chosen_no","chosen_title","options","feedback" } | 404
```

- 任务 `outing.suggest`（priority 25，maxAttempts 2）：scheduler 每周五 19:00 入队，
  入队时把计划日（周五）转成**本周六**写入 `payload.date`；agent 查周六/周日天气后报果，
  API 校验 0-5 个选项（`minutes` ≤60、按 `minutes` 升序、0 个必须有 `reason`）并落 `outings`，
  再发给 active 爸妈；文案超企微 2048 字节时按约 1800 字节分片。
- 选项字段：`minutes`（单程分钟数）、`cost`（`免费` / `收费：…` / `收费情况以现场为准`）、
  `booking`（预约要求与截止时间）。
- `outings.date` 存本周六；反馈窗口覆盖周五到周日，`outing_feedback.choice` 为 1-5。
- 任务 `outing.prefs`（priority 26，maxAttempts 3）：爸妈回复反馈后立即入队
  （dedupe=`outingprefs:<feedback_id>`），agent 拉本次反馈并追加进家庭 wiki
  `family/assistant/outing.md`；不推送任何微信文本。
- 老库迁移：`sch_outing_suggest` 旧值 `weekly 6 08:30` 自动改为 `weekly 5 19:00` 并重置
  `next_run_at`。

## Agent 侧接口（X-Agent-Key）

### 打卡媒体上报（v1.4）

```
POST /api/agents/checkin/media
{ "type": "video" | "audio", "orig_name": "IMG_1240.MOV",
  "duration_seconds": 1250.3, "size": 483211234,
  "sha256": "…（可空，去重用）", "date": "2026-11-05",
  "classifier": { "method": "asr", "project_hint": "cp_erhu",
                  "confidence": 0.92, "evidence": "3段片段均无人声/器乐" } }
→ 200 { "media_id": "cm_ab12…", "duplicate": false,
        "assigned": true, "project_id": "cp_erhu", "record_id": "cr_…",
        "archive_name": "2026-11-05_二胡_IMG_1240.mov" }   ← 指派成功：归档名，agent 即刻重命名
→ 200 { "media_id": "cm_…", "assigned": false }            ← 进待指派，agent 移入 holding
```

指派规则（优先级）：① classifier.project_hint 为 active 项目且 confidence≥0.6 → ② 当天恰有一个
无记录的 active 项目且 media_type 兼容 → ③ 待指派。sha256 与近 7 天内已有媒体重复 → 返回已有
media 且 `duplicate: true`（agent 不再处理）。

```
POST /api/agents/checkin/media/:id/content      （请求体 = 预览片字节，≤120MB；
                                                Content-Type: video/mp4 | audio/mp4）
→ 202 { "preview_status": "ready" }             ← preview_expires_at = now + 7 天
→ 413 too_large / 415 unsupported_media_type / 503 unavailable（磁盘水位）

GET /api/agents/checkin/projects                ← 分类用项目清单（agent 缓存，每轮刷新）
→ 200 { "projects": [ { "id", "name", "media_type", "classifier_hint", "active" } ] }

GET /api/agents/checkin/sync                    ← agent 每轮同步：matched（及待指派）媒体
→ 200 { "media": [ { "media_id": "cm_…",       的期望归档名 / 已确认名 / 预览状态，
      "archive_name": "…| null",                 agent 自行差量：
      "current_archive_name": "…| null",          · current ≠ 期望 → 执行重命名
      "preview_status": "none|ready|…",           · preview_status = none → 转码补传
      "type": "video", "date": "2026-11-05" } ] } ← 待指派仅补预览（null 归档名）；date 供按月归档

POST /api/agents/checkin/renames/:media_id/done
{ "archive_name": "2026-11-05_二胡_良宵x5.mp4", "archive_path": "/Users/xx/cijian-archive/2026-11/…" }
→ 200 { "ok": true }                            ← 确认后的名字/路径入库（界面可显示归档位置）
```

### AI 任务平面（v1.5）

> agent 的 `ai` 能力线程专用（docs/13-ai-agent-plan.md §3/§7）。AI 任务与打印任务**不同队列**：
> 长轮询领取、心跳续租、报果；写家庭 wiki 的任务（`shine.wiki.*` / `shine.review.*` / `shine.daily` / `assistant.wiki.write` / `assistant.skill.review`）同属一个 **wiki 组**，跨类型全局同时只有一单在跑。

```
POST /api/agents/ai/tasks/claim
{ "types": ["shine.analyze", "shine.daily", "shine.wiki.ingest"] }   // 按 agent 实际能力上报（无 wiki key 的机器报 analyze/daily，不报 wiki 类）
→ 200 { "task": { "id": "at_…", "type": "shine.analyze", "payload": { "entry_id": "sh_…",
          "child_id": "sc_default", "prompt_version": "shine-analyze-v1" },
          "lease_expires_at": "…", "attempt": 1 } }
→ 204                                          // 长轮询挂起 ≤25s 后无任务
```

```
POST /api/agents/ai/tasks/:id/heartbeat       // 20s 一次；续租 +60s
→ 200 { "cancel": false, "lease_expires_at": "…" }   // cancel=true → agent 中止并报 failed

POST /api/agents/ai/tasks/:id/result          // analyze 报果（幂等；重派后旧 agent 上报 → 409）
{ "result": { "kind": "praise", "highlight": "…", "strength": "…", "growth_note": "…",
              "say_this": "…", "lighter": "…", "avoid": "…", "tags": ["思考","坚持"],
              "need_more": "" },
  "model": "…", "prompt_version": "shine-analyze-v1",
  "tokens": { "in": 1200, "out": 300 }, "duration_ms": 9500 }
→ 200 { "ok": true }                           // wiki.ingest 成功由 API 在此事务内自动入队

POST /api/agents/ai/tasks/:id/fail
{ "error": "opencode exit 124（超时）", "retryable": true }
→ 200 { "ok": true }                           // attempts<max → 重派；analyze 失败 → 条目 ai_status=failed

GET /api/agents/ai/tasks/:id                   // 崩溃恢复：查任务当前状态/租约
→ 200 { "task": { … } }
```

```
GET /api/agents/ai/entries/:id                 // analyze 的输入（文本 + 图片地址 + 口吻上下文）
→ 200 { "entry": { "id": "sh_…", "raw_text": "…", "date": "2026-11-11", "input_type": "text|image" },
        "image_file_id": "f_…" | null,
        "image_url": "/api/agents/ai/files/f_…" | null,   // 用 X-Agent-Key 直接拉字节（agent 已鉴权，无需签名 token）
        "analyze_context": { "tone": "…", "age_band": "6-9岁", "notes": "…" } | null }

GET /api/agents/ai/files/:id                   // 任务图片字节（X-Agent-Key；仅 image/jpeg|png，过期 404）
→ 200 image/*
```

```
PUT /api/agents/ai/views                       // agent 编译后的视图发布（wiki 原文永不来 API）
{ "child_id": "sc_default", "kind": "growth",  // growth | analyze_context
  "content": { …渲染契约见 04 §看见闪光 growth… },
  "commit_count": 42 }                         // git rev-list --count HEAD，单调递增
→ 200 { "ok": true }
→ 409 conflict                                 // commit_count ≤ 已存值（旧视图防回退）

POST /api/agents/ai/tasks/:id/artifacts        // 产物（报告/diff/log；无 wiki 全文），30 天 TTL
（multipart，字段 file）→ 201 { "artifact": { "id": "aa_…", "kind": "report", "size": 2048 } }
```

### 心跳（30 秒一次）

```
POST /api/agents/heartbeat
{ "handlers": ["print"], "version": "0.2.0",
  "status": "ok",                              // ok | printer-unreachable
  "printer_state": "unreachable",              // 可选：printing|idle|unreachable|paused|unknown
  "ai_capabilities": { "types": ["shine.analyze"] },   // v1.5：ai 能力线程上报；无则省略
  "detail": { "cups_queue_len": 0,
              "printer_state": "unreachable",
              "printer_message": "Looking for printer." } }
→ 200 { "now": "2026-10-21T08:00:00Z" }
```

副作用：刷新对应 printer 的 `last_seen_at` / `handlers` / `device_state` / 能力字段 / `ai_capabilities`（v1.5）。
`printer_state=unreachable`（CUPS "Looking for printer."）表示 **agent 在线但打印机硬件不可达**（断电/离线）——与 agent 掉线是两种不同的故障。

### 领取任务

```
POST /api/agents/claims
{ "handler": "print" }
→ 200 { "job": {
        "id": "j_9f3…", "handler": "print",
        "params": { "copies": 2, "color_mode": "color", "duplex": "off" },
        "file": { "url": "/files/<token>", "orig_name": "合影.jpg",
                  "mime": "image/jpeg", "size": 18321 } },
      "lease_expires_at": "2026-10-21T08:02:00Z" }
→ 204   ← 无可领任务
```

领取条件：`status='queued'` 且 `printer_id=本机` 且（`lease_expires_at` 为空或已过期）且 `attempts<3`，按 `created_at` 最旧优先。领取后 `status='claimed'`、`attempts+=1`、`lease=now+120s`。

`file.url` 的 token 为 HMAC 签名短时凭证（15 分钟），仅本任务本 agent 有效。

### 上报状态

```
POST /api/agents/jobs/:id/report
{ "state": "printing", "message": null, "result_code": null }
{ "state": "done",  "message": null,          "result_code": 0 }
{ "state": "failed","message": "卡纸：纸路堵塞", "result_code": 2 }

→ 200 { "ack": true }
→ 409 conflict   ← 租约已过期或任务已被重派（agent 应放弃该任务）
```

- `printing`：status→`printing`，租约顺延至 now+10 分钟
- `done`：status→`done`，租约清空
- `failed`：`attempts<3` → 回 `queued`（租约=now+30s 作退避）；`attempts≥3` → `failed` 终态
- 每次上报追加一条 `job_events`

### 查询任务（agent 崩溃恢复用）

```
GET /api/agents/jobs/:id
→ 200 { "id": "j_9f3…", "handler": "print", "status": "claimed", "attempts": 1,
        "lease_expires_at": "…", "params": {…},
        "file": { "url": "/files/<新签名的token>", "orig_name": "…", "mime": "…", "size": 123 } | null }
→ 404 / 403   ← 任务不存在 / 不属于本机
```

agent 重启时据此判断：租约仍有效 → 恢复处理（file.url 为**新签名的下载地址**）；
已过期或已被重派 → 放弃本地副本，由服务端重派。

### 签名文件下载

```
GET /files/:token
→ 200 <文件字节>（Content-Type 按真实类型）
→ 403 forbidden   ← 签名无效 / 非本任务 agent
→ 410 gone        ← 文件已过期清理
```

token = base64url(`file_id.job_id.printer_id.exp`) + HMAC-SHA256 签名，密钥为 `FILE_URL_SECRET`（env）。

### 媒体播放（v1.4）

```
GET /media/:token                              （无认证头——播放器组件发不了 header）
→ 200/206 <预览片字节>                          ← 支持 Range（seek/拖进度条）
→ 403 forbidden    ← 签名无效
→ 410 gone         ← 预览片已过期清理（保留 7 天）
```

token = base64url(`media_id.exp`) + HMAC-SHA256（同 `FILE_URL_SECRET`），有效期 12h，绑定单个 media。

## 变更流程

接口不兼容变更：先在本文档加「v1.x 变更记录」小节，三仓同步实现后再合入；家庭规模不引入 URL 版本号。

## v1.9 变更记录（2026-12-13 · 复习单排版 PDF）

- 新增任务类型 `paper.typeset`：把入站原文**逐字**排成多页 A4 PDF（只分页/调间距，不改写、不增删、不改标点）；正文 11.5pt，硬下限 10.5pt，装不下就多分页
- 微信意图「排成 PDF / 排版成 PDF / 导出 PDF」：正文优先取同一条消息；只发指令时取最近 30 分钟入站原文（`parsePaperTypeset` / `resolveTypesetBody`）。没有正文直接回提示，不入队
- 新增助手能力面 `POST /api/assistant/cap/papers/typeset`：模型工具 `paper_typeset` 调它，不传正文，由 API 取原文入队
- 新增 `POST /api/agents/ai/papers/typeset/:id/content?to=&filename=`：PDF 内存直传，按 `filename` 发企微文件消息（不落服务器盘）
- 排完回执固定报：文件名、总页数、有无内容溢出

## v1.7 变更记录（2026-11-20 · 打卡分孩子）

- `checkin_projects` 新增 `child` 列（项目归属小朋友；空 = 全家/未分组），API 项目对象返回 `child`
- 同名项目每个孩子一行：每日口算 = `cp_math`（布丁）/ `cp_math_nc`（奶茶），跳绳 = `cp_rope` / `cp_rope_nc`；记录 `UNIQUE(project_id,date)` 天然按孩子隔离
- 微信能力面 `checkins/do|undo` 新增 `child` 参数；同名项目不带 child 返回 400 `need_child` 并列出可选孩子；`checkins/stats` 项目标签为 `孩子·项目`
- 种子归属：布丁 = 每日阅读 + 每日口算 + 跳绳；奶茶 = 二胡练习 + 每日口算 + 跳绳

## v1.6 变更记录（2026-11-19 · 手动打卡项目）

- 打卡项目 `media_type` 新增 `none`（手动打卡，不投媒体）；项目表单可选「手动打卡」
- 新增 `POST /api/checkin/records`：手动项目建当日记录（已存在则原样返回，幂等）
- 新增 `POST /api/checkin/records/:id/cancel`：撤销打卡，仅无媒体的记录可删（有媒体 409）
- 新增助手能力面 `POST /api/assistant/cap/checkins/do`、`/checkins/undo`：微信对话按项目名打卡/撤销（可带字段）
- 「完成」判定统一为**当天该项目有记录**（投递打卡仍由媒体自动建记录）；统计新增 `completion_rate`（已完成应打日/应打日）
- 自动指派（AI 提示 / 唯一未完成）跳过 `media_type=none`，媒体不能被指派到手动项目
- 部署时幂等种入两个手动项目：`cp_math` 每日口算（字段 题数/错题）、`cp_rope` 跳绳（字段 个数/组数）（固定 id，重复执行不重复插入）

### 每日健康小贴士（v1.9）

- 任务 `longevity.tip`（priority 65，maxAttempts 2，serialized）：scheduler 每天 08:00 入队，
  payload 带计划日的上海日期；agent 每次先 `git pull --ff-only origin main` 上游
  `HowToLiveLonger`（submodule 位于 `external/HowToLiveLonger`），再按家庭向白名单选题生成
  1 个主题 + 2-3 条建议。
- 报果字段：`date`、`record_id`、`upstream_commit`、`title`、`tips`（2-3 条）、`evidence`、
  `source_url`、可选 `fallback`。
- API 校验后发给所有 `wecom_users.active = 1` 成员（含孩子账号），超 2048 字节按现有
  `chunkText` 分片；结果只存 `ai_tasks.result`，不新增内容表。拉取失败任务失败重试，不发送旧内容。
- 素材每次拉取最新上游；不把上游 `skills/howtolivelonger` 原样挂进 `cijian-skills`。

## v1.8 变更记录（2026-11-27 · 周末亲子活动）

- 「周六出门建议」改为「周末亲子活动」：每周五 19:00 推送，查周六/周日天气，从浦东 1 小时交通圈推荐 0-5 个
- `GET /api/agents/ai/outing/input` 增加 `weekend`（周六/周日日期）与 `options[].minutes`；排程计划日（周五）入队时转成周六
- `outings` 新增 `reason`（0 个选项时说明原因）；`options[]` 新增 `minutes`（≤60）、`booking`（预约截止）；`cost` 统一免费/收费口径
- 回执支持 1-5，越界编号不落库；文案显示周末日期、费用、预约，超 2048 字节按约 1800 字节分片
- 老库 `sch_outing_suggest` 由 `weekly 6 08:30` 迁移为 `weekly 5 19:00`，重置 `next_run_at`

## v1.7 变更记录（2026-11-21 · 周六出门建议）

- 新增 `GET /api/agents/ai/outing/input?date=`（X-Agent-Key，孩子年龄 + 最近 6 次选择/反馈）与 `GET /api/agents/ai/outing/feedback-input?outing_id=`（单次反馈）
- 新增任务类型 `outing.suggest`（每周六 08:30，联网搜索上海当天亲子选项，推 3 个）与 `outing.prefs`（反馈后固化家庭 wiki）
- 企业微信文本 `1/2/3`、`选N`、`都不想`、`反馈：……` 走确定性处理（只对今天/昨天刚发的最新一条生效；选完还能补反馈），不经过模型
- 数据模型新增 `outings` / `outing_feedback`；长期偏好真源为家庭 wiki `family/assistant/outing.md`
- `outing.prefs` 报果带 `synced_feedback_ids`；API 把已写进 wiki 的 comment 置空（choice 保留）

## v1.6 变更记录（2026-11-20 · 每日看见）

- 新增 `GET /api/shine/daily`（JWT，网页档案）与 `GET /api/agents/ai/shine/daily-input?date=`（X-Agent-Key，agent 备料）
- P1.1：每日卡新增 `deeper`（第二层问题）；`praise/notice` 即使只有完成数据也必须有 `ask_back` + `deeper`
- P1.2：每张卡标注一条最佳实践（`practice_id` + API 映射的 `practice`/`practice_source`）；来源可以是 OECD 2025 或《与青春期和解》；`suicide_prevention` 强制 `listen`
- 新增任务类型 `shine.daily`：每天 20:45 入队，agent 生成后 API 通过企业微信推给 active 家人；每天指定一位家长说
- 企业微信文本反馈 `说了 / 还没说 / 他笑了 / 他没啥反应 / 他不太想听 / 换我说` 走确定性处理，不经过模型；36 小时内有效
- 数据模型新增 `shine_dailies` / `shine_daily_feedback`；种子新增 `sc_buding` / `sc_naicha`（每日轮换用，历史条目仍可用 `sc_default`）
- `GET /api/shine/entries` 省略 `child_id` 从「默认孩子」改为「全部孩子」（网页档案；小程序已无闪光入口）
- 小程序移除「闪光」tab（docs/09 决策 7）；网页 `/tools/shine/` 增加每日看见只读档案

## v1.5 变更记录（2026-11-11 · 看见闪光 + Agent AI 任务平面）

- 新增站点侧「看见闪光」接口：entries 创建（**202 异步**，AI 由 agent 完成）/列表/详情/retry/更新（PATCH+POST）/软删（触发 redact）/feedback、`GET /api/ai/tasks/:id` 轮询、`GET /api/shine/growth`（读 agent 发布的视图）、`POST /api/shine/review`、导出（JWT）
- 新增 agent 侧 AI 任务平面：claim（**长轮询 ≤25s**）/heartbeat/result/fail/恢复、`GET /api/agents/ai/entries/:id`（分析输入 + 图片签名 URL + analyze_context）、`PUT /api/agents/ai/views`（视图发布，commit_count 防回退）、artifacts 上传（X-Agent-Key）
- 心跳新增可选 `ai_capabilities`（能力路由：无 wiki deploy key 的机器报 analyze/daily，不报 wiki 类）
- 数据模型新增 `shine_children` / `shine_entries` / `ai_tasks` / `ai_task_events` / `ai_artifacts` / `shine_views`；`printers` 增 `ai_capabilities` 列；**不建 wiki 表——API 零 wiki 原文**（ADR-008/009）
- AI 执行与家庭 Wiki 记忆的设计全文见 docs/13-ai-agent-plan.md；产品/UX 见 docs/12-shine-plan.md

## v1.4 变更记录（2026-11-05 · 每日打卡工具）

- 新增站点侧打卡接口：projects CRUD、today、media assign/dismiss/url、records PATCH/GET、stats（JWT）
- 新增 agent 侧打卡接口：媒体上报（含 AI 分类结果与指派规则）、预览片字节上传、projects 清单、sync 差量同步、重命名确认（X-Agent-Key）
- 新增 `GET /media/:token` 预览片播放（HMAC 签名、12h、支持 Range）
- 数据模型新增 `checkin_projects` / `checkin_records` / `checkin_media`（见 05 §打卡）；`data/media/` 预览片保留 7 天，sweeper 增两项清理
- 设计全文见 docs/10-checkin-plan.md；M-C2 实现时细化：agent 分类需项目清单（`GET /api/agents/checkin/projects`），renames 端点定稿为 `GET /api/agents/checkin/sync`（返回全部 matched 媒体的期望名/当前名/预览状态，agent 差量执行）

## v1.2 变更记录（2026-10-24）

- 心跳新增可选 `printer_state`（CUPS 硬件状态，unreachable=设备不可达），服务端存入 `printers.device_state`
- `GET /api/printers` 响应新增 `deviceState` 字段（前端三态：在线 / 打印机未响应 / 离线）

## v1.1 变更记录（2026-10-22）

- 新增 `GET /api/agents/jobs/:id`（agent 崩溃恢复查询，返回含新签名 file.url；cijian-api 已实现）。
