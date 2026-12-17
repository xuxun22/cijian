# 此间家庭助手 · 架构与流程

> 更新：2026-11-15 · 状态：现行（对应 cijian-agent v0.3.6）
> 相关：`docs/13-ai-agent-plan.md`（AI 任务平面）、`docs/14-assistant-plan.md`（助手/编码通道设计）

## 0. 一句话

家里人在微信里说一句话，**服务器**负责认人、排队、落数据和回消息，**家里的 Mac mini**负责真正干活（打印、跑模型、改代码、归档打卡）；两边只通过 HTTP 任务队列协作，agent 不需要公网入口。

## 1. 三个参与方与三种身份

```
家庭用户（微信）  ──消息──▶  企业微信  ──回调──▶  cijian-api（公网 HTTPS）
                                                    ▲        │
                                             长轮询领取     │ 直接回微信
                                                    │        ▼
                                              cijian-agent（Mac mini，launchd 守护）
```

| 身份 | 谁持有 | 能做什么 | 有效期 |
|---|---|---|---|
| **家庭用户身份** | 微信 userid（`wecom_users`，role=`dad`/`mom`/…） | 决定「谁在说话」：查谁的数据、谁能批仓库 | 常驻 |
| **agent key** | `~/.config/cijian/agent.env`，只在本机 | 心跳、领取任务、报果、拉素材/打卡同步 | 长期，可吊销 |
| **能力令牌（cap token）** | API 每次入队对话任务时临时签发，塞进 payload | 只用于 `/api/assistant/cap/*`，代表「某个说话人」 | 15 分钟（打印凭条 10 分钟） |

**为什么要有能力令牌**：对话进程（opencode 子进程）不拿 agent key，也不拿数据库。它拿到的只是一枚「只代表这个人、只能调这些接口、15 分钟就过期」的临时票。这样模型/MCP 被带偏也越不了权。

**三权分立**：
- 对话模型没有文件、shell 权限；除经 MCP 调家庭能力 API 外，公网只走 OpenCode 原生 `websearch`（AnySearch 中文源）这一条出口；
- 编码模型只能读写自己那套 worktree，命令走白名单；
- 真正的 commit / push、状态落库、发消息，全部由 worker 或 API 做。

## 2. 部署拓扑

| 组件 | 位置 | 形态 | 说明 |
|---|---|---|---|
| `cijian-api` | 腾讯云 `43.173.111.191` | Docker Compose `app-api-1`，宿主 Caddy 反代 | `https://api.whereami.cn`；SQLite `/data/cijian.db` |
| `cijian-agent` | 本机 Mac mini | launchd `com.cijian.agent` | handlers=`print,checkin,ai`；日志 `~/Library/Logs/cijian-agent.err.log` |
| 打印机 | Mac mini | CUPS `Mi_All_in_One_Inkjet_Printer` | agent 用 `lp` 提交、`lpstat` 跟踪 |
| 家庭 wiki | GitHub `cijian-family-wiki` | 本机克隆 `~/.local/share/cijian-agent/ai/wiki` | 记忆条目 + 技能（有历史、可回滚） |
| 企业微信 | 云端 | 应用回调 → API | 入站消息、出站文本 |

```mermaid
flowchart LR
    subgraph WX["微信"]
        U["家人"]
    end

    subgraph CLOUD["腾讯云 43.173.111.191"]
        CADDY["Caddy<br/>api.whereami.cn"]
        API["cijian-api 容器<br/>Hono + node:sqlite"]
        DB[("/data/cijian.db")]
        CADDY --> API
        API --- DB
    end

    subgraph MAC["Mac mini（家）"]
        AG["cijian-agent<br/>launchd 守护"]
        OC["opencode 子进程<br/>对话 / 编码"]
        MCP["mcp_server.py<br/>33 个能力工具"]
        CUPS["CUPS"]
        PRT["打印机"]
        WIKI["wiki 仓<br/>记忆 + 技能"]
        INBOX["~/Downloads<br/>AirDrop 落点"]
        WT["dev worktree<br/>ai/dev/&lt;dt_id&gt;"]
        AG --> OC
        OC --> MCP
        AG --> CUPS --> PRT
        AG --> WIKI
        AG --> INBOX
        AG --> WT
    end

    U -->|发消息| WX
    WX -->|回调| CADDY
    API -->|出站文本| WX
    AG -->|心跳 / 长轮询领取 / 报果| CADDY
    MCP -->|能力令牌 /api/assistant/cap/*| CADDY
```

## 3. 代码模块

### 3.1 cijian-agent（Python 纯标准库）

| 模块 | 职责 | 关键点 |
|---|---|---|
| `agent.py` | 主进程：崩溃恢复 → 心跳线程 → 领取/处理循环 | 只跑 `print` 这类 claim 任务；错误绝不弄崩进程 |
| `registry.py` | `REGISTRY`（任务型 handler）/ `BACKGROUND`（能力型线程） | 心跳上报的能力列表 = 两者并集 |
| `client.py` | `ApiClient`：心跳、claim、报果、AI 平面、打卡 sync | 所有出站 HTTP 收敛在这里 |
| `config.py` | `agent.env` → `Config` 数据类 | 目录/超时/模型/白名单路径的单一来源 |
| `state.py` | 本地崩溃恢复状态（`state.json`） | 防重复打印：`phase=submitted` 只等出队，不重提 |
| `handlers/print.py` | `lp` 提交 + `lpstat` 轮询 + 打印机状态机 | 提交即成功；离开队列=完成 |
| `checkin.py` | 打卡管线（后台线程） | 扫描→ffprobe→whisper 分类→上报→归档→预览转码→sync |
| `ai/worker.py` | AI 任务消费与分派（`AiWorker.handle`） | 见 §3.2，是本仓最厚的一块 |
| `ai/runner.py` | opencode 子进程壳：准备 home/workspace、装 MCP、隔离配置、跑、抽文本 | `run`（对话/分析）、`run_dev`（编码） |
| `ai/devwork.py` | 编码通道工作区：项目白名单、worktree、diff、commit、verify、cleanup | 提交与清理只在 worker 侧调用 |
| `ai/skills.py` | 技能库：文件读写、lint、使用遥测、改动台账、回滚、归档/pin | 遥测与台账在本地状态目录，不进 wiki |
| `ai/skillmount.py` | 技能装配：把技能仓里 shared + 本项目 scope 的技能拷进一次性工作区，必读技能内联进消息，解析计划的【能力拆分】 | 技能仓 `~/work/cijian-skills`（`CIJIAN_SKILLS_DIR`）；get 的工作区只挂 shared + get（P9） |
| `mcp_server.py` | MCP stdio 服务，33 个工具：31 个走 `/api/assistant/cap/*`，`dev_commits` 读本机白名单仓的 git log（联网搜索已迁到原生 `websearch`） | 不直连数据库；小模型丢参数时用原文兜底 |
| `ai/prompts/assistant-chat.md` | 对话人格 + 能力使用规则 + 不谈实现 | 随 `prepare_home` 每次拷进工作区 |
| `ai/prompts/dev.md` | 编码 agent 人格 + 权限白名单 | 只认 worktree，禁止 commit/push/网络 |

### 3.2 AiWorker 分派表

| 任务类型 | 方法 | 干什么 |
|---|---|---|
| `chat.reply` | `_chat` | 人格对话；命中固定意图走 worker 兜底（见 §5.2） |
| `shine.analyze` | `_analyze` | 看图片/文本，产出闪光条目结构化结果 |
| `shine.daily` | `_daily` | 每天 20:30 从打卡/观察/反馈生成一张卡；失败退观察任务 |
| `digest.daily` / `digest.weekly` | `_digest` | 出日报/周报，写 wiki 视图 |
| `assistant.wiki.write` | `_memory_write` | 写一条家庭记忆（偏好/事实/流水），commit+push wiki |
| `assistant.skill.review` | `_skill_review` | 回合后回顾：维护归档 + 模型出 JSON + lint/写盘/台账/提交/通知 |
| `shine.wiki.*`（ingest/redact/lint） | `_wiki` | 家庭 wiki 维护 |
| `dev.task` | `_dev_task` | 建 worktree → 跑编码 agent → 出 summary/diff/测试结果 |
| `dev.commit` | `_dev_commit` | worker 侧 `git add/commit`，保留分支，清工作区 |
| `dev.discard` | `_dev_discard` | 删 worktree，不留分支 |
| `dev.repo.add` | `_dev_repo_add` | 校验后把仓库写进 `repos.json`（项目维度） |

所有任务共用一套骨架：领到 → 起心跳线程（20s，收到 cancel 就杀子进程）→ 执行 → `report_ai_result`；失败走 `fail_ai`（标可重试）。

### 3.3 cijian-api

| 层 | 文件 | 职责 |
|---|---|---|
| 入站 | `routes/wecom.ts` | 企业微信回调：去重（msg_id）→ 记 `wecom_messages` → 签能力令牌 → 入队 `chat.reply` |
| 任务平面 | `routes/agentAI.ts` | `/tasks/claim`（长轮询）、心跳、报果、失败、素材下载、报果后**直接回微信**（`deliverChat`） |
| 能力面 | `routes/assistantCap.ts` | `/api/assistant/cap/*`：31 个能力端点，按令牌里的说话人鉴权 |
| 提交上报 | `routes/agentDev.ts` | `/api/agents/dev/activity`（X-Agent-Key，幂等）+ `/api/assistant/dev/activity`（JWT，仅爸爸） |
| 打印平面 | `routes/agents.ts` | agent 心跳 / claims / print_jobs 报果 |
| 打卡 | `routes/agentCheckin.ts` | 媒体上报、项目清单、sync 差量、重命名确认 |
| 领域 | `services/*.ts` | `ai`（任务类型/租约/重试/组队）、`dev`（编码任务状态机）、`capability`（JWT）、`print`、`checkin`、`shine`、`shineDaily`（每日卡/反馈/21:30 跟催）、`reminders`、`subscriptions`、`wecom`、`scheduler`、`sweeper` |
| 存储 | `db.ts` | 22 张表 + 迁移（含 `dev_tasks.project`） |

**两个平面不要混**：
- **打印平面**（`print_jobs`）：短任务、重试少、`/api/agent/claims` 领取，防重复打印靠租约 + 本地 `phase`；
- **AI 平面**（`ai_tasks`）：长任务、可串行（`serialized`）、心跳续租、失败按 `maxAttempts` 重试、终态 90 天清理；写 wiki 的任务（含 `shine.daily`）跨类型同组串行。
  agent 侧默认 3 个并发槽（`CIJIAN_AI_CONCURRENCY`）：**1 个后台槽**（dev/digest/技能/记忆等非对话任务，保持原来的串行安全）+ **2 个对话槽**，长编码任务不再堵微信对话；槽位只影响领取类型，`serialized` 仍由 API 侧保证。

| 任务类型 | 优先级 | 重试 | 串行 |
|---|---|---|---|
| `chat.reply` | 5 | 2 | 否 |
| `shine.analyze` | 10 | 2 | 否 |
| `shine.daily` | 55 | 2 | 是 |
| `dev.task` | 15 | 1 | **是**（同一时刻只跑一个编码任务） |
| `dev.commit` | 16 | 2 | 否 |
| `assistant.wiki.write` | 40 | 3 | 是 |
| `digest.daily/weekly` | 60/70 | 2 | 是 |

## 4. 主流程

### 4.1 微信一句话 → 回复

```mermaid
sequenceDiagram
    autonumber
    participant U as 家人
    participant WX as 企业微信
    participant API as cijian-api
    participant DB as SQLite
    participant AG as AiWorker
    participant OC as opencode<br/>assistant-chat
    participant MCP as mcp_server.py

    U->>WX: 「今天读了 20 分钟」
    WX->>API: 回调（msg_id、from_user、text）
    API->>DB: 去重 + 记 wecom_messages(in)
    API->>API: 签能力令牌（15 分钟，sub=说话人）
    API->>DB: 入队 ai_tasks(chat.reply)，payload 带上下文 + 令牌
    AG->>API: POST /tasks/claim（25s 长轮询）
    API-->>AG: 任务
    AG->>AG: 组装 <当前时间>/<说话的人>/<最近对话>/<家庭日程>/<可改的项目>/<家庭记忆>
    AG->>OC: opencode run --agent assistant-chat
    OC->>MCP: 工具调用（查打卡 / 建提醒 / 看板 …）
    MCP->>API: /api/assistant/cap/*（Bearer 能力令牌）
    API-->>MCP: 数据
    MCP-->>OC: 工具结果
    OC-->>AG: 文本（可含 <reminder>/<memory> 结构块）
    AG->>API: POST /tasks/:id/result
    API->>API: deliverChat：发微信 + 记 wecom_messages(out)
    WX-->>U: 「记上了：每日阅读 20 分钟」
```

要点：
- **回消息不在 agent 侧**。agent 只报结果，API 负责发——避免「重复发送」和「agent 离线时没人回」两种坑。
- 对话失败也有兜底话术（`这次没想好，等下再问我一次。`），不会静默。
- 消息去重靠企业微信 `msg_id` + `atsk:wecom:<msg_id>` 的 dedupe key。

### 4.2 对话里的能力调用与「worker 兜底」

33 个能力工具分七组（技能 8 个是本地文件操作，`memory_search` 与 `dev_commits` 读本机文件，其余走 `/api/assistant/cap/*`；联网搜索不是 MCP 工具，走 OpenCode 原生 `websearch`）：

| 组 | 工具 |
|---|---|
| 打印 | `printers` `print_preview` `print_submit` `print_jobs` |
| 打卡 | `checkin_today` `checkin_records` `checkin_stats` |
| 闪光 | `shine_recent` `shine_growth` |
| 日程 | `reminder_list` `reminder_create` `reminder_cancel` `subscription_get` `subscription_set` |
| 技能 | `skill_list` `skill_read` `skill_write` `skill_delete` `skill_stats` `skill_history` `skill_restore` `skill_pin` |
| 记忆 | `memory_search`（只查长期/归档记忆；现役记忆直接注入对话） |
| 编码 | `dev_task` `dev_approve` `dev_continue` `dev_status` `dev_board` `dev_submit` `dev_discard` `repo_add` `repo_approve` `dev_commits` |

联网搜索用 OpenCode 原生 `websearch` 工具：插件 `opencode-search-plugin` 提供，provider 是 AnySearch 中文源（`zone=cn`、`language=zh-CN`、最多 5 条），由 `runner.install_mcp` 写进隔离配置（全局插件不进助手环境）。小模型有时不调 `websearch` 就直接回「查不到/不确定」：worker 用 `_needs_search_retry` 判断公开/实时问题，追加通用提示重试一次；不按天气/新闻分领域，也不绕过模型直接答。

小模型（`opencode/mimo-v2.6-flash-free`）会漏参数、把工具当技能、甚至不调工具。所以**固定意图不交给模型**：

```mermaid
flowchart TD
    A["chat.reply 到达"] --> B{"一句话固定话术？<br/>身份/模型类"}
    B -->|是| Z1["直接回 canned"]
    B -->|否| C{"「批准」且有待批仓库/方案？"}
    C -->|是| Z2["worker 直接 approve"]
    C -->|否| D{"问在改/等批/等回话/已提交？"}
    D -->|是| Z3["worker 查 /dev/board<br/>格式化回六档"]
    D -->|否| E{"裸「提交 / 算了」<br/>且有可处理任务？"}
    E -->|是| Z4["worker 直接 accept / discard"]
    E -->|否| F["交给模型 + MCP"]
    F --> G{"回复像「做不到」<br/>且确实是编码需求？"}
    G -->|是| H["重试一次 + 明确指向<br/>cijian_dev_task"]
    G -->|否| Z5["按人格回复"]
```

### 4.3 打印（两段式，防误打）

```mermaid
sequenceDiagram
    autonumber
    participant U as 家人
    participant OC as 对话模型
    participant MCP as 能力 MCP
    participant API as cijian-api
    participant DB as app_state / print_jobs
    participant AG as agent(print)
    participant CUPS as CUPS

    U->>OC: （发图）「打印这个」
    OC->>MCP: print_preview(media_id)
    MCP->>API: POST /cap/print/preview
    API->>API: 下载企业微信素材 → files 表
    API->>DB: 存 print_intent（10 分钟）
    API-->>MCP: intent + 一句话摘要（份数/彩色/单双面/哪台）
    MCP-->>OC: 摘要
    OC-->>U: 「A4 一份彩色，要打吗？」
    U->>OC: 「打」
    OC->>MCP: print_submit()（可不传参）
    MCP->>API: POST /cap/print/submit
    API->>DB: 校验 intent（说话人一致、未过期）→ 建 print_jobs
    AG->>API: POST /api/agent/claims
    API-->>AG: 任务 + 文件
    AG->>CUPS: lp
    AG->>API: 报果（离开队列=完成）
    API-->>U: 结果/失败原因
```

### 4.4 打卡（投递即打卡）

```mermaid
flowchart LR
    A["AirDrop → ~/Downloads"] --> B["CheckinWatcher 扫描<br/>（30s，忽略早于水位线）"]
    B --> C{"时长 ≥ 60s？"}
    C -->|否| X["跳过，原地保留"]
    C -->|是| D["ffprobe 元数据<br/>whisper.cpp 分类"]
    D --> E["POST /api/agent/checkin/media<br/>（含分类结果、指纹）"]
    E --> F{"API 能指派到项目？"}
    F -->|能| G["按 API 返回的名字归档<br/>~/cijian-archive/YYYY-MM"]
    F -->|不能| H["进 holding（文件名内嵌 media_id）"]
    G --> I["预览转码上云"]
    H --> I
    I --> J["GET /sync 差量：重命名 / 补传"]
```

幂等：处理完就移出 inbox；holding 文件名带 `media_id`，归档名以 API 为准，sync 每轮收敛——**崩溃重启也不需要状态文件**。

### 4.5 编码通道（计划 → 批准 → worktree → 提交）

> 2026-12-17 起（`docs/19` P2，ADR-010）：plan / execute 的工作区会装配技能仓里 `shared` + 本项目 scope 的技能
> （拷进 `.opencode/skills/`，profile 放行 `skill`）；frontmatter 带 `required_for` 的必读技能由 worker
> 直接内联进消息。计划固定带【能力拆分】（代码 / 技能 / 评测 / 不拆），worker 解析成
> `dev_tasks.decomposition`，小程序详情页分「代码 / 技能」两栏。profile 只剩角色、工作区事实、输出格式。

```mermaid
sequenceDiagram
    autonumber
    participant U as 家人
    participant OC as 对话模型
    participant API as cijian-api
    participant W as AiWorker
    participant DW as devwork.py
    participant PLAN as opencode<br/>dev-plan（只读）
    participant DEV as opencode<br/>dev agent

    U->>OC: 「cijian 里帮我加个本周合计」
    OC->>API: dev_task(prompt, project=cijian)
    API->>API: 建 dev_tasks(status=planning, project)
    API->>W: 入队 dev.task(phase=plan，串行)
    W->>DW: create_workspace(ai/dev/dt_x, 项目仓库, assistant/dt_x)
    DW-->>W: worktree（不动主工作树）
    W->>PLAN: opencode run --agent dev-plan（只读 + 只读命令）
    PLAN-->>W: 计划（目标 / 涉及 / 步骤 / 风险）
    W->>API: 报果（plan）
    API->>U: 方案 +「回『批准』就开始改」
    U->>OC: 「批准」
    OC->>API: dev_approve()
    API->>W: 入队 dev.task(phase=execute, plan)
    W->>DEV: opencode run --agent dev（限工作区 + 命令白名单）
    DEV->>DEV: 按计划改文件、跑检查
    alt 遇到方向性选择
        DEV->>DW: 写 .cijian-ask.json 后停下
        W->>API: 报果（waiting_input + question/options）
        API->>U: 问题 + 选项（微信 / 小程序）
        U->>API: 小程序点选项 / 微信回一句
        API->>W: 入队继续（answer，复用会话）
    end
    W->>DW: stage_and_stat + verify
    W->>API: 报果（summary / diff_stat / tests）
    API->>U: 改动摘要 +「提交 / 算了」
    U->>OC: 「提交」
    OC->>API: dev_submit()
    API->>W: 入队 dev.commit
    W->>DW: commit（分支 assistant/dt_x 留档）→ cleanup
    W->>API: 报果
    API->>U: 「提交好了：cijian（分支 assistant/dt_x）」
```

**计划先行**：`dev_tasks.status` 为 `planning → waiting_plan → queued → (running) → waiting_input* → done → committed|discarded`，失败为 `failed`。`dev.task` 仍是唯一的执行任务类型，payload 的 `phase` 区分 `plan`/`execute`，避免两种任务跨类型并发撞 worktree。批准时用新会话执行、复用同一个 worktree，计划原文进入执行消息；计划会话只用于讨论，不用于改代码。

**执行中提问**：执行 agent 遇到「两种做法会显著改变结果」时，在工作区根目录写 `.cijian-ask.json`（2~4 个选项）后结束；worker 的 `devwork.take_question()` 读走并删除文件（不进入 diff/提交），报 `needs_input`，API 落 `waiting_input`。回答后继续同一个执行会话。

**小程序看板**：`/api/assistant/dev/*`（JWT），按「等你批计划 / 等你回话 / 改完等你定 / 在改 / 已提交 / 没改成」分组，支持批准、提意见、点选项、提交、继续改、算了。只有 `dad` 能看：小程序 `users.id` 与企业微信 UserID 通过 `users.wecom_user_id` 绑定（`wx-login` 按企微姓名自动匹配，匹配不到手动绑一次）。

**项目维度**：`~/.config/cijian/repos.json` 的 v2 结构（`default` + `projects.{name}.{root,repos}`）。任务落 `project`；没说项目且只有一个项目时自动用默认；多项目要求说清。新增项目只能人工改文件，微信里只能批**仓库**（且只有 `dad` 角色能批）。

**权限边界**：dev-plan 只读；dev agent 只允许读写自己 worktree、命令白名单（禁 commit/push/sudo/rm -rf/curl/ssh）、配置目录隔离；commit 与清理只由 worker 执行。

### 4.6 技能（可增删改、会自己改进、也能回滚）

> 2026-12-17 起开发类技能（llmwiki、verify-and-ship 等）迁到 agent 级技能仓 `cijian-skills`，由全局配置挂载给交互会话，
> 不在本节范围内；见 ADR-010 与 `docs/19-agent-skills-plan.md`。本节的家庭技能机制不变，`docs/19` P4 起并入同一个回顾引擎。

```mermaid
flowchart LR
    A["微信：以后周报按这个格式"] --> B["对话模型"]
    B --> C["skill_write(id=family-weekly, body)"]
    C --> D["MCP → 本地 wiki 仓<br/>family/assistant/skills/&lt;id&gt;/SKILL.md"]
    D --> E["worker 提交并 push wiki"]
    E --> F["下一轮对话：列表只有 id/name/description<br/>需要时再 skill_read 正文"]
```

- 技能本体在 **wiki 仓**（`git` 历史 = 可回滚），不进代码仓；
- id 必须 `family-` 前缀，与开发技能隔离（开发技能在全局配置里，对话子进程看不到）；
- 渐进式加载：列表只给摘要，正文按需读——省上下文；
- 写入前一律过 lint：描述 ≤ 60 字、正文 ≥ 40 字且 ≤ 20KB、禁止密钥/长哈希；坏内容不落盘；
- 删除 = **归档**到 `family/assistant/skills-archive/<id>-<时间戳>/`，永远可恢复。

**工具面（8 个）**：`skill_list` / `skill_read` / `skill_write` / `skill_delete`（归档）/ `skill_stats`（使用看板）/ `skill_history`（改动台账）/ `skill_restore`（回滚）/ `skill_pin`（固定，不被自动归档）。`restore` 与 `pin` 只有 `dad` 能做（`actor_role` 由 API 随消息带下来）。

**遥测不进 wiki**：`<state>/ai/skills-usage.json` 记 `use/view/patch` 计数与最后活动时间。`use` 由 worker 解析 opencode 事件流里的 `tool_use(tool=skill)` 得到——技能正文是 opencode 自己加载的，不经我们的 MCP，所以只能在事件流里看。

**回合后自动回顾（直接改、事后通知）**：

```mermaid
sequenceDiagram
    participant W as 微信
    participant API
    participant Worker
    participant R as 回顾 agent
    participant Wiki

    W->>API: 「你别每次都列一堆，先说结论」
    API->>Worker: chat.reply（带 recent_chat / actor_role）
    Worker->>W: 正常回复
    Worker->>Worker: 命中纠正词 → 动作 skill_review
    API->>Worker: assistant.skill.review（串行）
    opt 每天 21:40 兜底
        API->>Worker: assistant.skill.review（reason=daily，带近 24h 对话）
    end
    Worker->>Wiki: 先做确定性维护（60 天没用且未 pin → 归档）
    Worker->>R: 对话片段 + 技能清单/候选全文
    R-->>Worker: JSON {note, ops[{action,id,markdown}]}
    Worker->>Worker: lint → 写盘 → 台账 → 最多 1 新建/2 处改动，pinned 跳过
    Worker->>Wiki: 一次 commit + push
    Worker->>W: 「刚把「先说结论」记法改了一下：… 要是不对，跟我说「改回去」」
```

- 模型只产出 JSON，**没有文件和 shell 权限**；落盘、校验、提交都在 worker 做，写坏过不了 lint；
- 候选只从「用户说的话 + 最近用过的技能」里挑（不发我们自己通知里出现的 id）；update 时若删掉了原文里的反引号工具名/`skill_*`/`dev_*`，整条跳过——回顾只该增补，不该抹掉操作性细节；
- 没改就没文本，`deliverChat` 不发——**不拿「今天没什么要改的」打扰人**；
- 回滚一条命令：`skill_history` 看最近改动 → `skill_restore`（新建的改动 = 撤销新建并归档）；
- 回顾用便宜付费模型（默认 `deepseek/deepseek-flash`），不与对话抢免费额度；可用 `CIJIAN_AI_REVIEW_MODEL` 覆盖。

### 4.7 记忆分层（偏好 / 事实 / 流水）

```mermaid
flowchart TB
    M["对话回复里的记忆块"] --> K{"kind"}
    K -->|preference| P["family/assistant/preferences.md<br/>称呼、风格、忌口、禁忌（全量注入）"]
    K -->|fact| F["family/assistant/facts.md<br/>固定安排、东西放哪（注入最近 80 行）"]
    K -->|note 或不写| N["family/assistant/notes/YYYY-MM.md<br/>当月流水（只注入最近 40 行）"]
    P --> C["下一轮对话 &lt;家庭记忆&gt;"]
    F --> C
    N --> C
```

- 写入口：`<memory kind="preference|fact">…</memory>`，不写 kind 就是流水；API 把 `kind` 透传给 `assistant.wiki.write`；
- 偏好与事实写之前做完全重复检查，重复直接返回 `duplicate`，不产生提交；
- 注入顺序：`profile.md` → `preferences.md` → `facts.md`（最近 80 行）→ `notes`（最近 40 行），总长截 3500 字。

**长短期分层（2026-11-18）**：
- 注入时每行动态加 `[m-xxxx]`（内容 sha1 前 6 位），模型用到哪条就输出 `<used>m-xxxx</used>`；worker 剥掉标记并写本地 `memory-hits.log`（追加日志，worker 与 MCP 并发安全）。关键词二元词重合 ≥2 作为弱信号兜底。
- 每天 23:30 后 `_memory_review_loop` 读本地对话历史（`chat-history/YYYY-MM.log`，14 天滚动），提炼 ≤5 条候选写 wiki（`assistant-memory-review`）。
- 每周维护：notes/facts 行 60 天未命中 → `archive/notes.md` / `archive/facts.md`；preferences/profile 永不归档；默认 dry-run 只记日志。归档行 30 天内被 `memory_search` 搜中 ≥2 次自动晋升回现役。
- 长期检索：MCP `memory_search`（只读 wiki，二元词打分 top 5），提示词要求「问很久以前的事/当前记忆没有」才调用。

### 4.8 定时与提醒

- **定时任务**（`schedules` 表）：API 每 30s tick（固定 UTC+8），到点把 `ai_task` 丢进队列；内容生成仍由 agent 做。
- **提醒**（`reminders` 表）：对话里说「明早 7 点叫我」，模型通过 `reminder_create` 落库，或者回复里的 `<reminder>{...}</reminder>` 块被 worker 拆出来转成动作；到点由调度器发微信。
- **订阅**（`wecom_subscriptions`）：谁收日报/闪光推送。

## 5. 数据模型（与本架构相关的表）

| 表 | 用途 |
|---|---|
| `wecom_messages` | 微信收发全量流水（`direction=in/out`，带 `task_id` 回溯） |
| `wecom_users` | 家庭成员与角色（决定权限：如只有 `dad` 能批仓库） |
| `ai_tasks` / `ai_task_events` / `ai_artifacts` | AI 任务、状态流水、产物 |
| `dev_tasks` | 编码任务：`project` / `status`(planning→waiting_plan→queued→running→done→committed/discarded/failed) / `branch` / `summary` / `diff_stat` / `tests` / `committed` / `source_key` / `source_url` / `mr`(JSON，MR 迭代上下文) / `auto`(1=免审批直通，docs/16 §9) |
| `repo_requests` | 加仓库申请（pending→approved→done/failed，带 `project`） |
| `print_jobs` / `job_events` | 打印任务与事件 |
| `files` | 素材/打印文件 |
| `checkin_projects` / `checkin_records` / `checkin_media` | 打卡项目、记录、媒体 |
| `shine_children` / `shine_entries` / `shine_views` | 闪光域 |
| `schedules` / `reminders` / `wecom_subscriptions` | 定时、提醒、订阅 |
| `app_state` | 短生命周期状态（如 `print_intent:<actor>`） |

## 6. 已知约束与踩过的坑

| 坑 | 现象 | 结论 |
|---|---|---|
| **隔离配置丢工具** | 微信里让它建文件，回「我建不了文件 / 交不出去」 | 对话子进程把 `XDG_CONFIG_HOME` 指到工作区空目录做隔离，而 MCP 配置只写在工作区根——隔离后那份被忽略，26 个工具全没注册（当时）。修法：`install_mcp` 同时写 `.xdg-config/opencode/opencode.json`。**「小模型不稳」先查工具挂没挂上** |
| 模型把工具当技能 | 报 `Unable to load skill dev_task` | 提示词里写全名 `cijian_dev_task` 并注明「不是技能」；「做不到」类回复重试用一次 |
| 小模型漏参数 | 工具被调但参数空 | 注入微信原文 `CIJIAN_USER_TEXT` 兜底；固定意图由 worker 直接执行 |
| opencode 偶发卡死 | 对话 120s 超时 | 心跳/取消机制杀掉子进程；固定意图已有兜底，不影响主路径 |
| 路由遮蔽 | `GET /dev/repos` 被 `/dev/:id` 吃掉 | `/dev/repos`、`/dev/board` 必须注册在 `/dev/:id` 之前（有回归测试） |
| **归档技能仍被加载** | 收起（归档）的技能还在模型可用列表里 | opencode **递归扫描** skills 目录，`.archive/` 也会被当成技能；归档放同级 `skills-archive/`，并一起提交 |
| **小程序 JWT 用户 ≠ 企业微信用户** | 开发看板查不到任务 | `users.id` 是 `u_…`，`dev_tasks.requester` 是 `XuXun`；用 `users.wecom_user_id` 绑定，`wx-login` 按企微姓名自动匹配，匹配不到手动绑一次 |
| **AI 任务异常不走 applyDevResult** | 计划/执行超时后看板一直「在出方案」 | agent 超时/崩溃只走 `/tasks/:id/fail`；终态失败后补 `markDevTaskFailed`，可重试的失败等重派 |
| **能力面漏角色校验** | 孩子说「批准」也能批爸爸的计划 | 小程序 JWT 面有 `requireDad`，`/api/assistant/cap/dev/*` 也要统一 `requireDevDad` |
| **同毫秒任务排序不稳** | 计划/执行任务同一毫秒入库，`ORDER BY created_at DESC` 挑错 | 所有「最近一条」和看板查询加 `rowid DESC` 兜底 |
| **免费模型共享额度** | 连续调用后 `provider.quota: Free usage limit reached`，对话一起挂 | 回顾任务用便宜的付费模型（`deepseek/deepseek-flash`）；免费额度只留给日常对话 |
| 只看 stderr 会漏报错 | 子进程 exit 1 但错误信息为空 | provider 错误只出现在 stdout 事件流里；`runner._exit_error` 兜底解析 |
| 构建环境类型更严 | 本地 `tsc` 过、Docker 构建失败 | 行类型转换写 `as unknown as X[]` |
| 部署残留容器 | compose 改名后重名冲突 | `docker rm -f <旧容器>` 再 `systemctl start cijian-deploy.service` |

## 7. 运维速查

```bash
# agent 重启 / 看日志
launchctl kickstart -k gui/$(id -u)/com.cijian.agent
tail -f ~/Library/Logs/cijian-agent.err.log
tail -f ~/Library/Logs/cijian-mcp.log        # 每次工具调用及其参数

# API 部署（服务器 git 拉取 + compose）
ssh ubuntu@43.173.111.191 'sudo -n systemctl start cijian-deploy.service'
curl -s https://api.whereami.cn/api/health

# 能力令牌（排障用，15 分钟）
docker exec -i app-api-1 node --input-type=module -e "
import { mintAssistantToken } from '/app/dist/services/capability.js';
process.stdout.write(await mintAssistantToken(process.env.CIJIAN_JWT_SECRET,'XuXun'))"
```

**排障顺序**（对话答得不对时）：
1. `cijian-mcp.log` 有没有那次工具调用？没有 → 工具/提示词/兜底的问题；
2. 有调用但报错 → 看 HTTP 状态（401=令牌过期，400=参数，404=路由）；
3. 都正常但话不对 → 才是模型本身，考虑改提示词或加 worker 兜底。
