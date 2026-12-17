# 19 · Agent 技能化升级：技能上升为 agent 级能力

> 状态：**已批准（2026-12-17，默认决策）· 已落地**——P0–P4 已上线（2026-12-17，进度见 §12） · 日期：2026-12-17
> 参考：anthropics/skills `skill-creator`（Apache-2.0，上游 b9e19e6）；Karpathy llmwiki（`llmwiki/HOME.md`）
> 相关：`docs/13`（AI 任务平面）、`docs/14 §9.3 / §9.7`（技能、技能自改进）、`docs/15 §4.6`、`docs/16 P9`（公司↔家庭隔离）
> 决策记录：`adr/ADR-010-agent-level-skills.md`

---

## 1. 要解决什么

| 现状 | 证据 |
|---|---|
| 「做法」写死在代码里，与代码同仓同节奏 | `cijian_agent/ai/prompts/` 15 个 profile 共 1481 行：权限、角色、做法混写；改一个字就是一次 agent 代码提交（部署链还会重启 agent） |
| 技能散落、同一份流程三处拷贝 | `cijian/.opencode/skill/llmwiki`、`get-dev/.opencode/skill/llmwiki`、`~/.config/opencode/skill/llmwiki`；曾因此分叉出「提交只 commit」事故（`pages/devflow-commit-push.md`） |
| wiki → 规则靠人手搬 | 12-09/12-10 三次事故的教训，是手改进 prompt 的三个提交（b9e2e62、e1b075d、1a0981d） |
| 技能只有「家庭」一种形态 | `SkillStore` 只认 `family-` 前缀、单文件、禁命令禁路径；没有评测，回顾改坏过好技能（`docs/14 §9.7`） |

**目标**

| # | 目标 | 对应你的要求 |
|---|---|---|
| G1 | 任何新需求的计划必含【能力拆分】：代码 / 技能 | 要求 1 |
| G2 | 技能是 agent 级的：统一技能仓，所有项目挂载 | 要求 2 |
| G3 | agent 能用 skill-creator 的闭环创建、改进、评测技能 | 「have the capabilities of creating skills」 |
| G4 | 定期回顾从 wiki 增量演进技能，带评测回归闸门 | 要求 3 |
| G5 | 现有核心能力逐项盘点：该拆的拆、该留的留 | 要求 4 |

**非目标（一期）**：不做模型训练；不把确定性逻辑交给模型；不动家庭对话的硬规则；不放宽 P9 隔离；agent 核心保持零 pip（ADR-003）；产品类提示词（闪光/错题本/出门）的拆分放二期。

---

## 2. 拆分判据（以后每个计划都按这个写）

计划阶段先问五个问题：

1. **错了有没有副作用或安全问题？** 有（写库、提交、推送、打印、凭证、权限）→ 代码。
2. **对错能不能用测试判定？** 能（解析、计算、排版、状态机、迁移）→ 代码；或技能里随附的 `scripts/`。
3. **做得好不好靠经验改进吗？** 是（纠正、wiki 条目、评测反馈）→ 技能。
4. **是不是每次都必须生效？** 是 → 写进 profile 正文或 worker 兜底，**不靠技能触发**。
5. **要跨项目复用、不发版就演进吗？** 是 → 技能（shared）。

两边都沾时：**判据进技能，执行与 IO 留代码**。例：「计划怎么写」是技能；计划的校验、重试、入库是 worker。

三个反模式：把硬规则做成技能（漏触发就是事故）；把事实做成技能（那是 wiki）；把一次性任务做成技能（直接做）。

**计划里新增的固定段落**（所有 plan profile 与交互式计划通用）：

```
【能力拆分】
代码：cijian-agent runner / devwork（装配、校验）；cijian-api 调度种子
技能：新建 get-ownership（get）；把 dev-plan-get 的通用做法拆到 plan-a-change（shared）
评测：get-ownership 2 条（事故重放）
不拆：MCP 工具面是薄封装，保持代码
```

---

## 3. 能力盘点与拆分结论（要求 4）

### 3.1 结论总表

| 能力 | 现在在哪 | 结论 | 去向 / 理由 |
|---|---|---|---|
| 任务平面：领取、心跳、报果、租约、重派 | `worker.py` / `client.py` | 保持代码 | 确定性、可审计 |
| opencode 执行器：超时、进程组、env 白名单、配置隔离 | `runner.py` | 保持 + 改 | 加技能装配与通用遥测（§4.3） |
| 工作树、验证、提交、发布链、GitLab 客户端 | `devwork.py` / `gitlab.py` | 保持代码 | 有副作用、持凭证；模型子进程永不见凭证 |
| get-dev gate（零 LLM） | `~/get/get-dev/agent` | 保持代码 | 零 token |
| MCP 能力面（38 个工具） | `mcp_server.py` | 保持 + 改 | 薄封装；`skill_*` 加 scope，行为默认不变 |
| 打印、打卡、错题本的存储/排版/扫描 | `handlers/` `checkin.py` `papers/` | 保持代码 | 确定性、可单测 |
| worker 兜底正则与罐头回复 | `CANNED_REPLIES` `BOARD_*` `DECIDE_*` `SEARCH_*` `DEV_*` | 保持代码 | **刻意**不交给模型的闸门；小模型下必须每次生效 |
| **编码通道：计划怎么做** | `dev-plan.md` `dev-plan-get.md` 正文 | 拆 | 通用做法 → `plan-a-change`；get 专属规则 → 三篇 get 技能 |
| **编码通道：执行怎么做** | `dev.md` `dev-get.md` 正文 | 拆 | → `execute-a-plan`、`get-pr-iteration` |
| **交互会话的开发流程** | 三份 llmwiki、`engineering-standards.md`、HOME | 拆 | → `llmwiki`（一份正文 + 每项目 references）、`verify-and-ship` |
| 家庭对话硬规则（打卡/打印/错题本/排 PDF/不谈实现） | `assistant-chat.md` | 保持 | 小模型、`steps: 8`、必须每次生效 |
| 家庭对话软性做法（搜索技巧、记忆写法） | `assistant-chat.md` | 二期候选 | 先用遥测证明值得，再拆 |
| **技能库与技能回顾** | `skills.py`、`_skill_review` | 改 | 升级为多 scope + 评测闸门的演进引擎（§6） |
| 产品类提示词：闪光、错题本、出门、日报、记忆回顾 | 9 个 profile | 二期候选 | 随家庭偏好演进却冻结在代码里；已有 30 条黄金集可直接当 evals |
| 每日看见的 Python 兜底 | `_fallback_daily` 等 | 保持代码 | 确定性降级 |
| **新增：创建技能、拆分需求、wiki→技能回顾** | — | 新建 | `skill-creator`（移植）、`requirement-decomposition`、回顾引擎 |

### 3.2 第一批技能（原样搬运，行为不变，先不演进）

| id | scope | 固化什么做法 | 来源（正本） | 验收用例 |
|---|---|---|---|---|
| `requirement-decomposition` | shared | §2 的判据与【能力拆分】写法 | 本文 §2 | 「修 CORS 白名单」→ 技能：无；「把新坑固化」→ 纯技能 |
| `plan-a-change` | shared | 读现状、最小改动落点、备选、验证口径、计划格式 | `dev-plan.md` 正文 | — |
| `execute-a-plan` | shared | 最小改动、先验证再收尾、截断话术、`.cijian-ask.json` | `dev.md` 正文 | — |
| `llmwiki` | shared | 查/记/整理 wiki 的工作流 | 三份 llmwiki SKILL.md | — |
| `verify-and-ship` | shared | 提交前 Harness 清单、「提交」语义、契约先行与 ADR | llmwiki §5、`engineering-standards.md` | — |
| `skill-creator` | shared | 创建/改进/评测技能的完整循环 | 上游 | — |
| `get-ownership` | get | 归属 = 渲染链路；证据优先；不为文案 fork 组件 | `dev-plan-get` 规则 5/6、wiki Ownership 段 | 重放 model-explainer#1 |
| `get-library-release` | get | 改 `model-explainer/frontend` 必须 bump；发布链四步 | `dev-plan-get` 规则 7、`cijian-dev-loop.md` | 重放 12-10 发布链 |
| `get-pr-iteration` | get | 只改评论涉及处；提问不改码；改错仓的举证与承接；无人值守自己决策并记理由 | 两个 get profile 的 PR 段 | 重放 get-ui!12 评论 |

get 三篇是「薄技能」：正文只写步骤与判断，事实以工作区里的 `KNOWLEDGE/` 为准（正本仍在 get-dev 仓，遵守 12-10 的决定）。

---

## 4. 技能仓与挂载（要求 2）

### 4.1 仓库：新建私有仓 `cijian-skills`

本地 `~/work/cijian-skills`。技能是 agent 的「程序性记忆」，与家庭 wiki（事实性记忆）一样独立成仓，不和代码同部署节奏。

```
cijian-skills/
├── README.md                      # 规约：scope、frontmatter、生命周期、评测
├── shared/<id>/SKILL.md           # 所有项目共用
├── projects/cijian/<id>/SKILL.md  # cijian 专属（id 以 cijian- 开头）
├── projects/get/<id>/SKILL.md     # get 专属（id 以 get- 开头）
├── archive/<scope>/<id>-<时间戳>/ # 与技能目录同级（递归扫描坑，勿嵌套）
├── evals/<id>/evals.json          # 用例 + 断言；benchmark.json/md
├── proposals/                     # 没过闸门的提案，等人采纳
└── log.md                         # 技能演进时间线
```

每个 scope 目录是一个挂载单位（`<source>/<id>/SKILL.md` 的技能 ID 就是 `<id>`），所以 ID 全局唯一，项目 scope 强制前缀。技能可以是目录式：`SKILL.md`（≤500 行）+ `references/` + `scripts/`。

**frontmatter 约定**（opencode 只认 `name` / `description`，其余放 `metadata`——这也是上游 `quick_validate.py` 允许的字段集）：

```markdown
---
name: get-ownership
description: get 产品线改 UI 文案、或要判断「这段字在哪个仓渲染」时必用：归属以渲染链路为准（grep 原文再追 import），issue 建在哪个仓、review 说归哪个仓都可能是错的；只为改文案绝不把 npm 库组件复制进本项目。
metadata:
  scope: get
  audience: all         # all = 交互会话 + 自动通道；interactive = 只进交互会话
  state: active         # draft → active → pinned；draft 用 opencode/autoinvoke: false 藏起来
  sources:              # 正本指针：回顾时按它把 wiki 增量路由到技能
    - ~/get/get-dev/wiki/concepts/cijian-dev-loop.md
  evals: evals/get-ownership/evals.json
---
```

### 4.2 挂载矩阵：所有项目都挂，按 scope 给

| 通道 | 看到的技能 | 机制 |
|---|---|---|
| 交互会话（任何目录、任何仓） | shared + cijian + get | `~/.config/opencode/opencode.json` 的 `skills` 数组列三个目录（全局配置对所有项目生效） |
| 微信对话（assistant-chat） | family（现状不变） | `install_mcp(skills_dir=…)` + profile 只放 `family-*` |
| 编码通道 · cijian（dev-plan / dev） | shared + projects/cijian | worker 装配进工作区 `.opencode/skills/`，profile 放行 `skill` |
| 编码通道 · get（dev-plan-get / dev-get） | shared + projects/get | 同上；**不含** cijian、family、interactive 专用技能 |
| 回顾与评测 | 按需 | worker 把正文内联进消息，或在临时工作区挂草稿副本 |

两点设计取舍：

- **一次性工作区用拷贝，不用活挂载**（同 `KNOWLEDGE/` 的做法）：不需要给 `external_directory` 开新口子，scope 与 audience 的过滤靠「拷什么」天然保证，get 工作区的被动注入面仍然只有 shared 与 get（P9 不变）。
- **必读技能由 profile 点名，不靠模型自己想起**：profile 正文保留一句「先加载 `get-ownership`、`get-library-release`」；worker 从事件流核对是否真的加载，没加载就带提示重跑（同现有搜索/工具重试提示的做法）。描述负责 opportunistic 触发，点名负责必须触发。

### 4.3 cijian-agent 改动点

| 文件 | 改动 |
|---|---|
| `config.py` | `CIJIAN_SKILLS_DIR`（默认 `~/work/cijian-skills`） |
| `devwork.py` | `ProjectSpec.skills: list[str]`（scope 名，`repos.json` 里写，默认 `["shared"]`） |
| `runner.py` | `install_skills(workspace, scopes)`：按 scope 与 audience 拷进 `.opencode/skills/`；`run_dev(..., skills=...)`；`extract_skill_ids` 从只认 `family-` 改成认所有已挂载 ID，遥测落到 `<state>/ai/skills-usage.json` |
| `skills.py` | `SkillStore` scope 化：路径、前缀、lint 规则按 scope 取（family 规则原样保留；开发 scope 允许 scripts/references 与 metadata）；台账与 blob 推广到所有 scope |
| `prompts/dev-plan*.md` `dev*.md` | frontmatter 在 `*` deny 之后放行 `skill`；正文瘦身成「角色 + 工作区事实 + 必读技能 + 输出格式」 |
| `worker.py` | `_dev_plan` 校验【能力拆分】并解析成 `result.decomposition`；`_dev_execute` 计划里有技能时开技能车道并跑评测（§5.3）；`_skill_review` 泛化（§6） |
| `mcp_server.py` | `skill_*` 加可选 `scope`（默认 family，家人无感）；开发 scope 一期只读可见 |
| `repos.json` | cijian 项目 `repos` 加 `cijian-skills`、`skills: ["shared","cijian"]`；get 项目 `skills: ["shared","get"]` |
| cijian-api | `dev_tasks.decomposition`（JSON 列）；调度种子 `sch_skill_evolve`（每周）→ 复用 `assistant.skill.review` 类型，payload 带 `scopes` 与游标 |
| cijian-mp | 开发详情页把【能力拆分】分「代码 / 技能」两栏展示 |

迁移后删除三处旧 llmwiki 拷贝（`cijian/.opencode/skill/`、`get-dev/.opencode/skill/`、`~/.config/opencode/skill/`），`llmwiki/SKILL.md` 指针与 README 同步改。

---

## 5. skill-creator 落地（要求「creating skills」）

### 5.1 移植

上游目录整体放进 `shared/skill-creator/`，保留 `LICENSE.txt` 并在 `metadata.upstream` 记来源提交。核心循环不动：意图 → 草稿 → 测试用例 → 有/无技能对照跑 → 评分与基准 → 人审 → 改进 → 触发描述优化 → 打包。

| 上游文件 | 对 Claude Code 的依赖 | 处理 |
|---|---|---|
| `SKILL.md`（33KB） | Claude Code / Cowork / claude.ai 专属段落 | 保留方法论；加一节「OpenCode 适配」 |
| `scripts/run_eval.py` | `claude -p` + `.claude/commands/` 技巧 | 重写为 opencode 版触发评测执行器 |
| `scripts/improve_description.py` | `claude -p` | 改调 `runner.run`（无工具 profile） |
| `scripts/run_loop.py` | 上面两个 + `webbrowser` | 保留循环；去 `webbrowser`，产静态报告 |
| `scripts/aggregate_benchmark.py` `generate_report.py` `package_skill.py` | 纯标准库 | 直接用 |
| `scripts/quick_validate.py` | 依赖 PyYAML | 不用；以 `SkillStore.validate` 为准 |
| `eval-viewer/generate_review.py` | 本地 HTTP + 浏览器 | 交互会话直接用；无人值守走 `--static` |
| `agents/{grader,analyzer,comparator}.md` | 子代理 | 装成 opencode profile，由 worker 调用 |

### 5.2 评测执行器（cijian-agent 新模块 `ai/skilleval.py`，纯标准库）

```
run_case(技能目录 | None, 用例, 输入文件) → outputs/ + timing.json + 是否真的加载了技能
grade(用例, outputs)                      → grading.json（expectations: text / passed / evidence）
aggregate(iteration 目录)                  → benchmark.json / md（上游脚本）
```

- **确定性断言用脚本判**（计划文本是否指向某个仓、是否出现禁用做法）；主观断言交给 grader profile。
- **强制断言 `skill_loaded`**：with-skill 运行必须真的调用了 `skill` 工具（事件流可判），否则说明描述没触发，转入描述优化而不是改正文。
- **基线**：新建技能 = 无技能；改进技能 = 改动前快照。同一轮里 with 与 baseline 一起跑。
- **成本护栏**：每次迭代 ≤ 3 用例 × 2 配置；串行跑，不抢 Mac mini；用付费便宜模型（`deepseek/deepseek-flash`），不碰免费共享额度；工作区命名符合 `cleanup_workspaces` 规则，自动清理。

### 5.3 三个入口

| 入口 | 怎么走 | 谁审 |
|---|---|---|
| 交互会话 | 在 OpenCode 里说「做个 X 技能」，走上游原版循环 | 爸爸在会话里看 viewer |
| 编码通道 | 计划的【能力拆分】里有技能 → 执行阶段开技能车道：技能仓工作树里起草 + 写 evals → worker 跑评测 → 结果带基准摘要 | cijian 项目回「提交」才落仓；get 项目评测不回归才自动落，否则只出提案 |
| 定期回顾 | §6，同一套评测闸门 | 见 §6 |

---

## 6. 定期回顾：wiki → 技能（要求 3）

**触发**：每周一次（`sch_skill_evolve`，建议周日 22:30，进 wiki 串行组）+ 微信「回顾一下技能」人工触发。现有每天 21:40 的家庭技能回顾并入同一引擎，行为不变。

**输入：wiki 增量具体指什么**

| scope | 来源 | 取什么 |
|---|---|---|
| shared / cijian | `~/work/cijian/llmwiki/` | 上次回顾之后 `log.md` 新增的条目全文（decision / gotcha / howto） |
| get | `~/get/get-dev/wiki/` | `log.md` 新增条目 + 被改动页面的 diff |
| family | family wiki 的 notes / preferences + 纠正对话 | 现有 `_skill_review` 的输入 |

外加技能索引（id、description、sources、上次评测分、使用次数）、候选技能全文、现有 evals。

**流程**（模型只出提案，落盘全在 worker）：

1. **确定性预处理**：解析 log 增量（游标存 `<state>/ai/skill-review.json`）；按 `sources` 把条目路由到技能；无主条目 → 新技能候选；使用遥测 → 60 天未用且未 pin 归档（现有逻辑）、相关 wiki 有料但零触发 → 描述候选。
2. **回顾模型**（无工具、只出 JSON）：`{note, ops:[{action, id, scope, markdown, eval_cases, sources}]}`，action ∈ create / update / merge / split / archive / description。
3. **闸门**（任一不过 → 进 `proposals/`，不落盘）：
   - lint + 现有的 `_drops_specifics`（不许删工具名与具体步骤）；
   - **评测回归**：update / merge / split 新旧版本各跑一遍，新不低于旧且关键断言不退；create 必须优于无技能基线；description 的触发率不低于原值；
   - 限额：新建 ≤ 1、改动 ≤ 2；pinned 技能只出提案。
4. **落盘**：台账 → 技能仓 commit + push → wiki `log.md` 追加一条「review | 技能演进：…」→ 微信告诉爸爸（改了哪篇、因为哪条 wiki、评测分前后、怎么回滚）。没改动不发。

**闭环的关键一步**：每条「改变了规则」的 wiki 条目，回顾同时建议一条 eval 用例，把当时的事故重放一遍。例：`pages/gotcha-get-ui-copy-ownership.md` → `get-ownership` 的一条断言「计划指向 `model-explainer/frontend`，且不出现复制组件」。这样「不重蹈已记录的覆辙」从纪律变成可执行的回归测试。

---

## 7. 本需求自己的能力拆分

| 能力 | 类型 | 落点 |
|---|---|---|
| 技能仓与挂载机制 | 代码 + 规约 | `runner.py` `devwork.py` `config.py`、`repos.json`、技能仓 README |
| skill-creator | 技能 + 代码 | 技能（移植）；代码（`skilleval.py`：起子进程、管工作区、超时——有副作用） |
| 能力拆分 | 代码 + 技能 | 代码（worker 校验、解析、API 列、小程序展示）；技能（`requirement-decomposition`：判据） |
| 定期回顾 | 代码 + 技能 | 代码（调度、wiki 增量解析、闸门、台账、通知）；技能（回顾流程与提案格式，内联给回顾 profile） |
| 现有 prompt 拆分 | 技能 + 代码 | 技能（5 篇：`plan-a-change`、`execute-a-plan`、get ×3）；代码（profile 瘦身与权限） |
| MCP `skill_*`、SkillStore 泛化 | 代码 | 确定性 IO 与校验 |

---

## 8. 实施步骤（每步独立可验证）

| 阶段 | 内容 | 验收 | 估算 |
|---|---|---|---|
| **P0 实测与地基** | opencode v2.3.0 技能加载探针（附录 A 逐条，临时目录）；建仓 `cijian-skills`；`repos.yaml` 登记 | 探针脚本可重跑，结论写进 llmwiki；仓可见 | 0.5 天 |
| **P1 迁移 + 全项目挂载** | `llmwiki` 合三为一；`verify-and-ship`；全局 `skills` 数组；删三处旧拷贝 | 在 `~/work/cijian`、`~/work/cijian-api`、`~/get/get-dev` 起会话，技能列表一致；全仓 grep 无第二份 skill 正文 | 1 天 |
| **P2 编码通道：拆分 + 挂载** | 【能力拆分】与 worker 校验；profile 放行 `skill`；`install_skills`；`repos.json` 加 `skills`；搬 6 篇技能（`plan-a-change`、`execute-a-plan`、`requirement-decomposition`、get ×3）；profile 瘦身 | agent 单测新增 ≥ 15 项全绿；cijian 需求全链路回归；get 工作区技能列表只有 shared + get | 2 天 |
| **P3 skill-creator 落地** | vendor + 移植；`skilleval.py`；交互入口；给第一批技能补 evals 并跑出基线 | `get-ownership` 的 with / without 基准里 with 明显占优；报告 HTML 可打开 | 2 天 |
| **P4 定期回顾** | 调度种子；回顾引擎泛化；遥测泛化；提案目录 | 用 12-09 ~ 12-10 的真实 wiki 增量回放：能提出 `get-ownership` 的更新与对应 eval；「删工具名」类坏提案被拦；全量单测绿 | 2 天 |

一期约 7 个工作日。P1–P4 大部分可以走编码通道自己完成——这次升级的计划本身就按【能力拆分】写。二期（另议，按一期数据排）：产品类提示词拆分、家庭软性做法技能化、家庭技能并仓、小程序技能看板。

---

## 9. 验收（DoD）

- [ ] 任意一个新需求（cijian 与 get 各一）的计划里都有【能力拆分】，小程序详情页分两栏可见
- [ ] 在任何仓起交互会话，`llmwiki` 只有一份，且能定位到该项目的 wiki
- [ ] get 自动通道的工作区里，技能列表只有 shared 与 get；`grep` 不到 cijian 与 family 的技能正文
- [ ] 说「做个 X 技能」能走完 草稿 → 评测 → 基准 → 反馈 → 迭代
- [ ] 回放 12-09 ~ 12-10 的 wiki 增量，回顾产出正确的技能更新提案与 eval
- [ ] 回顾故意喂一个「删掉工具名」的提案，被闸门拦下并进 `proposals/`
- [ ] 技能改动不需要重启 agent；下一次任务即生效
- [ ] `python3 -m compileall -q cijian_agent && ruff check cijian_agent` 与全量单测绿；api `typecheck && test && build` 绿

---

## 10. 风险与回退

| 风险 | 对策 |
|---|---|
| 漏触发：该加载的技能没加载 | profile 点名必读技能 + worker 核对事件流；描述做触发评测；硬规则不进技能 |
| 回顾把好技能改坏（已发生过） | 评测回归闸门 + `_drops_specifics` + 台账回滚 + pinned |
| 评测烧额度、拖慢 Mac mini | 每轮上限、串行、付费便宜模型；回顾每周一次 |
| 公司 ↔ 家庭边界被技能打穿 | 一次性工作区拷贝装配；scope × audience 两个轴；get 技能只写步骤、事实指向 get-dev wiki |
| 技能 ID 冲突或被递归扫描 | ID 全局唯一由 lint 强制；`archive/` `evals/` `proposals/` 都在 scope 目录之外 |
| opencode 技能加载规则随版本漂移 | P0 探针留作回归脚本；升级 opencode 后复跑 |
| 上游 `claude -p` 依赖 | 两个脚本重写为 opencode 版；`quick_validate.py` 不用（PyYAML） |
| get 技能自动落盘无人审 | 只自动落「评测不回归的 update」；create 以 draft 藏起来等下次回顾转正；每周微信摘要 + 一句「改回去」可回滚 |
| 回退 | 技能仓与挂载是增量：删全局 `skills` 条目、还原三份旧 llmwiki、profile 的 `skill` 放行去掉即回到现状；代码改动全部 project-gated |

---

## 11. 已确认的决策（2026-12-17 批准，全部按推荐）

| # | 决策 | 推荐 | 备选 |
|---|---|---|---|
| 1 | 技能放哪 | 新建私有仓 `cijian-skills` | 放 `cijian-agent/cijian_agent/ai/skills/`：少一个仓，但技能演进与代码同仓，自动回顾的提交会触发部署与重启 |
| 2 | 交互会话挂载范围 | 全局配置列全部三个 scope | 按 `~/work`、`~/get` 分别挂：上下文更干净，多两处配置 |
| 3 | get 自动通道 | 只挂 shared + get（保 P9） | 全挂：get 工作区会看到 cijian 与家庭相关技能 |
| 4 | 回顾节奏 | 每周 + 人工触发 | 跟随 llmwiki 的 30 天全量整理 |
| 5 | 自动落盘权限 | 评测不回归的 update 自动落；create 进 draft；pinned 只出提案 | 全部只出提案，人工采纳 |
| 6 | 家庭技能 | 一期不搬仓，只并入演进引擎 | 一期就搬进 `cijian-skills/family/` |
| 7 | 一期范围 | P0–P4；产品类提示词二期 | 一期一起拆 |

---

## 12. 实施进度

| 阶段 | 状态 | 备注 |
|---|---|---|
| P0 | ✅ 2026-12-17 | 探针 7 项全过；`cijian-skills` 已建（私有；远端为空，首次推送等「提交」） |
| P1 | ✅ 2026-12-17 | `llmwiki` 合三为一、`verify-and-ship` 拆出；全局挂载；三处旧拷贝已删（get-dev 那处随首批提交） |
| P2 | ✅ 2026-12-17 上线 | 技能仓 `aa10c32`、api `7c5bced`、mp `34ff93a`、agent `fdb3aad`、cijian 文档 `78ce284`；CI / Deploy 绿，agent 已重启，worktree 已清 |
| P3 | ✅ 2026-12-17 上线 | 技能仓 `541b625`、agent `9b726df`；`skill-creator` 移植 + `ai/skilleval.py` + 2 篇技能 evals 与基线；agent 新增 13 项测试 |
| P4 | ✅ 2026-12-17 上线 | 技能仓 `541b625`、agent `9b726df`、api `d620745`；`ai/skillevolve.py` + worker `_skill_evolve` + API `sch_skill_evolve`；12-09~12-10 wiki 增量回放通过；agent 新增 15 项、api +1 项测试；CI / Deploy 绿，agent 已重启，worktree 已清 |

**首批提交（2026-12-17）包含**：

1. `cijian-skills`：首次 commit + push；确认 GitHub Actions `CI` 绿。
2. `cijian`：commit + push 本批 diff；同一提交里给 `repos.yaml` 登记 `cijian-skills`（`source: ""`）。
3. `get-dev`（整点前后 5 分钟内不做，gate 每小时会提交暂存区）：删 `.opencode/skill/llmwiki/SKILL.md`，
   改 `AGENTS.md` 第 13 行指向技能仓；只 `git add` 这两个文件，commit + push。
   同一批在 cijian 的 `llmwiki/pages/get-takeover.md` 顶部补一条更正。
4. 没有 agent 代码改动，不用重启 agent。

**P2 实测**（真模型，`cijian-agent/scripts/dev_channel_probe.py`，不碰生产）：

- cijian「打卡页加本周合计」：计划 343s（GLM-5.4）带【能力拆分】（技能：无，并说明「口径是确定性规则、
  留在页面代码里」）→ 执行 49s → 改 cijian-mp 3 个文件 → typecheck 通过；worktree 与分支已清。
- get 重放 12-10 的标题文案事故：计划 217s，正确定位到 `model-explainer/frontend/src/lib/ExplainerView.jsx`、
  get-ui 标「查过不用改」并给出证据（import 与 lockfile）、同 PR bump 版本，还发现 KNOWLEDGE 记录与
  worktree 现状对不上并给出两种分支的处理。工作区技能列表只有 shared + get 六篇。
- 自动化：agent 342 项（新增 20）、api 230 项（新增 1）、ruff / compileall / typecheck / build 全绿。

**P2 落地时与原计划的出入**：

1. **必读技能由 worker 直接内联正文**（frontmatter `metadata.required_for: plan | execute`），
   不是「profile 点名 + 事件流核对，没加载就重跑」。保证一样，但是确定性的：省一步、不用重跑。
   挂载照做——随附文件可读，没声明必读的技能模型按需加载。
2. **项目挂哪些 scope 不写进 `repos.json`**：项目名就是 scope 名（`shared` + `projects/<项目名>`），
   没有配置也就没有配错的机会；部署不用动 `repos.json`。
3. 计划没写【能力拆分】：带提示重跑一次；还没有照常放行，微信标题标「没写能力拆分」，
   `decomposition` 为空。技能仓不可用时退到最小骨架，任务不失败。
4. cijian 的计划多了【验证】一段（原来只有 get 有）。`get-ownership` 同时承接原 prompt 的
   「跨仓影响分析（MANDATORY）」。
5. 开发在 worktree 里做，不碰主检出：主检出是生产 agent 的代码目录，也是编码通道 `ship_to_main`
   的合并目标，脏了会让微信里的「提交」失败。

**P2「提交」时要做的**：

1. `cijian-skills`：commit + push（6 篇技能、README、lint）；CI 绿。
2. `cijian-api`：worktree 分支提交 → 合并进 `~/work/cijian-api` main → push（自动上线，之后抽查 health）。
3. `cijian-mp`：同上 → push（CI 传开发版）。
4. `cijian-agent`：worktree 分支提交 → 合并进 `~/work/cijian-agent` main → push →
   `launchctl kickstart -k "gui/$(id -u)/com.cijian.agent"` 重启 → 看日志正常起来。
   先合并、紧接着重启，缩短「新 prompt + 旧代码」的窗口。
5. `cijian`：commit + push 本批文档。删三个 worktree 与 `feat/agent-skills` 分支。
6. 不用改 `repos.json` / `agent.env`（`CIJIAN_SKILLS_DIR` 默认 `~/work/cijian-skills`）。
7. 上线后看第一条编码任务日志里有「工作区已装配技能」。

落地时与原计划的出入：

1. **get-dev 的项目级副本与 `AGENTS.md` 第 13 行留到「提交」时再删改**，并一并推送。
   get-dev 的 gate 每小时会把暂存区里的一切连同 `heartbeat.json` 提交并推送
   （`agent/heartbeat.py` 的 `commit_and_push`），所以不能先 `git rm` 放着。全局挂载后新技能已经按
   ID 优先级盖住旧副本，功能上不受影响。
2. **`repos.yaml` 的登记随首次推送一起提交**：远端还是空的时候登记，会让 `bootstrap-repos.sh`
   在空仓上提交失败。
3. **两份旧 llmwiki 对「get wiki 何时提交」写得不一致**：cijian 版（12-10）说在 cijian 侧任务里写完就
   `git add <具体文件>` 提交推送；get-dev 版说等用户回「提交」。**已统一（2026-12-17 爸爸定）：都等「提交」**，
   「cijian 侧写完就推」的例外取消——公司仓，没经人看过的东西不推，和 cijian 各仓一致。

**P3 落地（skill-creator + 评测）：**

- `cijian-skills/shared/skill-creator/`：vendor `anthropics/skills@b9e19e6`（Apache-2.0，保留 LICENSE）；
  SKILL.md 加「OpenCode 适配」；`run_eval.py` / `improve_description.py` / `run_loop.py` 从
  `claude -p` 改调 `opencode run`；删依赖 PyYAML 的 `quick_validate.py`；`aggregate_benchmark.py`
  加 `--executor-model`。
- cijian-agent：`ai/skilleval.py`（`run_case` / `grade` / `aggregate` / `run_eval_set`，确定性 checks +
  `skill_loaded` 触发闸门 + grader profile `skill-grader`，成本护栏 ≤3 用例 × 2 配置、串行）；
  `prompts/skill-eval.md`、`prompts/skill-grader.md`；`runner.extract_metrics()` 与
  `run_dev(..., metrics_out=...)`；`tests/test_skill_eval.py` 13 项。
- 评测用例与基线（`cijian-skills/evals/<id>/evals.json` + fixtures + `iterations/iteration-1/`）：
  - `get-ownership` 2 条（文案归属重放、API 字段改名跨仓影响）：with 100% vs without 83.33%；
  - `requirement-decomposition` 2 条（纯 bug 写「技能：无」、可重复做法新建 shared 技能）：
    with 100% vs without 80%；
  - 两篇 frontmatter 补 `metadata.evals`；静态报告 `review.html` 由 `eval-viewer/generate_review.py` 生成。
  - lint 仍 0 错误、8 警告（其余 4 篇 active 技能尚无 evals）。

**P4 落地（每周回顾）：**

- cijian-agent `ai/skillevolve.py`（纯标准库）：`parse_log_entries` / `entries_after` 读两个 wiki 的
  `log.md` 增量（游标 `<state>/skill-review.json` 存每个 scope 上次标题）、`route_entries` 按
  `metadata.sources` 路由、`lint_skill_markdown`、`metadata_regressions`、`drops_specifics`、
  `validate_eval_cases` / `append_eval_cases`、`judge_gate`、`write_proposal`、`append_skill_log`、
  `render_prompt`。
- worker：`_skill_review` 在 `reason=weekly` / `mode=evolve` 时转 `_skill_evolve`；回顾 profile
  `prompts/skill-evolve.md` 只出 JSON `{note, ops}`；`_repo_skills` 汇总正文/遥测/evals/上次分；
  `_skill_eval_gate` 跑 `skilleval.run_eval_set` + `judge_gate`；`_commit_skills_repo` 只提交本次路径并推送。
- 闸门：lint + 元数据保留（scope/audience/state/required_for/evals/opencode/autoinvoke；update 不删旧
  sources）+ 不许删反引号细节/工具名 + 评测回归（update：≥ `old_skill` 且旧通过断言不退；create：
  严格优于 `without_skill` 且 `skill_loaded` 通过）；`create` 必须是隐藏草稿（`state: draft` +
  `opencode/autoinvoke: false`）；pinned 与 `merge/split/archive/description` 只进
  `proposals/<stamp>-<action>-<id>.md`；每次最多 4 个 op、新建 ≤1、update/create 必须带 `eval_cases`。
- 配置：`cijian_wiki_dir`（默认 `~/work/cijian/llmwiki`）、`get_wiki_dir`（默认
  `~/get/get-dev/wiki`）、`skill_eval_model`（默认 `deepseek/deepseek-flash`）；环境变量
  `CIJIAN_CIJIAN_WIKI_DIR` / `CIJIAN_GET_WIKI_DIR` / `CIJIAN_SKILL_EVAL_MODEL`。
- 回放验证（`tests/test_skill_evolve.py` 15 项 + 全量 agent 382 项绿，含 longevity 合入后的测试）：12-09~12-10 真实 wiki 增量
  → 放行 `get-ownership` 更新并把重放用例追加进 `evals/get-ownership/evals.json`；删 `` `dev_pr_context` ``
  的坏 op 被 `drops_specifics` 拦下进 `proposals/`；游标推进后二次运行 no-op；无效 JSON 保游标下轮重试；
  评测闸门失败进提案；pinned 只提案；create 落隐藏草稿并写 evals。
- cijian-api：`src/db.ts` 种下 `sch_skill_evolve`（`weekly "7 22:30"`，task `assistant.skill.review`，
  payload `{"reason":"weekly","actor":"XuXun","scopes":["shared","cijian","get"]}`）；`scheduler.ts`
  对 weekly/evolve 不注入 `recent_chat`；`test/skill-review.test.ts` 补周任务用例；
  typecheck + build 通过，api 238 项绿（rebase 过 longevity 改动后）。
- `get-library-release.metadata.sources` 补 `~/get/get-dev/wiki/repos/model-explainer.md`（发布链条目
  在那一页），后续发布链 wiki 增量能路由到它。
- 与 §6 的出入：本期只接 `log.md` 增量（未解析 get wiki 被改动页面 diff）；微信人工触发
  「回顾一下技能」未单独接（每日 21:40 与纠正触发已有）；先观察几周再补。

**P3/P4「提交」清单（已于 2026-12-17 完成）：**

> 合入时主分支已前进（`637cd7d` 每日健康小贴士、`f5b58cc`），agent/api 在 worktree 里 rebase 过再
> ff-only 合并；worker.py 唯一冲突是 import 行（longevity + skilleval/skillevolve 都保留）。

1. `cijian-skills`：add + commit + push（`shared/skill-creator/`、两篇 evals/fixtures/iterations、
   `get-ownership` / `requirement-decomposition` 的 `metadata.evals`、`get-library-release` 的 sources、
   README、log）；确认 CI lint 绿。
2. `cijian-agent`：worktree `feat/skill-creator` 提交（P3+P4 改动：`runner.py`、`worker.py`、`config.py`、
   `prompts/skill-eval.md`、`skill-grader.md`、`skill-evolve.md`、`ai/skilleval.py`、`ai/skillevolve.py`、
   `tests/test_skill_eval.py`、`tests/test_skill_evolve.py`）→ 合并进 `~/work/cijian-agent` main → push →
   `launchctl kickstart -k "gui/$(id -u)/com.cijian.agent"` 重启并看日志。
3. `cijian-api`：worktree `feat/skill-evolve` 提交（`db.ts`、`scheduler.ts`、两个测试）→ 合并进
   `~/work/cijian-api` main → push（自动部署）→ 抽查 health 与 schedules 里有 `sch_skill_evolve`。
4. `cijian`：commit + push 本批文档（docs/19、llmwiki 两处）；清掉两个 worktree 与分支
   （`feat/skill-creator`、`feat/skill-evolve`），不要碰其他已存在的 worktree。
5. 不用改 `repos.json` / `agent.env`：新配置都有默认值。

---

## 附录 A · OpenCode 技能加载事实（v2.3.0）

来源：`opencode.ai/docs/skills`、`/docs/config`、本仓代码核对，以及 P0 探针
（`cijian-skills/scripts/probe_skill_loading.py`，2026-12-17 实测 7 项全过）。✅ = 实测确认。

- **发现位置**：全局 `~/.config/opencode/skills`（兼容 `~/.claude/skills`、`~/.agents/skills`）；
  项目 `.opencode/skills`（本机 v2.3.0 也加载单数 `.opencode/skill`）；外加任何配置里 `skills` 数组列的
  目录或 HTTP catalog。✅ 隔离 `XDG_CONFIG_HOME` 后，工作区自己的 `.opencode/skills/` 照常被发现并加载。
- **数组是合并不是覆盖**：每个发现的配置文件都贡献自己的 `skills` 条目。✅ 全局数组挂载后，
  `~/work/cijian`、`~/get/get-dev`、`~/work/cijian-api`（没有项目配置）加载到的是同一份技能。
- **优先级**：内置 → `.claude/skills` → `.agents/skills` → 全局 → 项目 → `skills` 数组；同一 ID 后者胜。
  ✅ 新的 `llmwiki` 盖住了项目目录里同 ID 的旧副本。
- **ID 由路径决定**，frontmatter 的 `name` 只是显示名；`<source>/<id>/SKILL.md`。
- **加载**：每步只把 ID + name + description 列给模型，模型调 `skill` 工具才载入正文。
  ✅ 返回的 `<skill_content>` 带 Base directory 和 `<skill_files>` 随附文件清单；目录式技能的
  `references/` 能用 `read` 读到。✅ frontmatter 里自定义的 `metadata`（scope / audience / state /
  sources / evals / upstream）不报错；`opencode/autoinvoke: false` 的技能不出现在可加载列表。
- **权限**：`skill` action，规则有序后匹配者胜，可以写在 agent profile 的 frontmatter 里。
  ✅ 只有 `*` deny 的 profile 调 `skill` → `status=error`；在其后放行 `skill` 才加载得了。
- **事件流**：`tool_use(tool=skill)` 的 `state.status` 与 `state.output` 可判「是否真的加载、加载了什么」；
  `step_finish` 带 tokens 与 cost，评测执行器可以直接取用。
- **本仓现状的三件事**：
  1. dev / plan 四个 profile 第一条是 `*` deny 且没有放行 `skill` → 即使挂了技能也加载不了 ✅；
  2. `runner.isolate_config` 把 `XDG_CONFIG_HOME` 指到工作区空目录 → 全局配置里的 `skills` 条目对自动通道不可见，必须由 worker 自己装配；
  3. `runner.extract_skill_ids` 只认 `family-` 前缀 → 其它 scope 的技能用了也不记遥测。
