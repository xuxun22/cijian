# get 产品线接管调研（get-dev → cijian-agent）

> **get 侧流程/规则/坑的正本在 get-dev 仓 `wiki/concepts/cijian-dev-loop.md`**（2026-12-10 起）；本页是 cijian 侧的调研与落地记录。

> 日期：2026-11-18 · 仓库：cijian（本文）/ get-dev · 类别：overview · 状态：现行（**一期已于 2026-11-19 实现、2026-11-20 E2E 跑通；现状与缺口见文末「2026-12-09 更正」**；设计正本 `docs/16-get-takeover-plan.md`，落点见本文「一期落地清单」）

## 是什么

评估「get 产品系列 repo 能否由 cijian agent 接管开发」的调研结论 + 一期设计指针。
正式方案：`docs/16-get-takeover-plan.md`（API 契约、repos.json 扩展、prompt 草稿、实施步骤）。

## 关键事实

- **get 产品线**：自建 GitLab `http://git.getneuton.com:8090`（API 明文 HTTP、git 走 SSH，
  本机 key 已验证可达），group `get-aico`，9 个仓。release 分支：get-models=`fast-ray`，其余 main。
  有 CI 的：get-models / get-quick-model / get-ui / model-explainer。
- **`~/get` 下不是所有目录都属 get-aico**：qlib（微软 GitHub clone）、patent-xai / pocs /
  qlib_data / quant-connect 是本地杂物，白名单别收。
- **get-dev（原 agent）已停摆**：本机 launchd 未装载（`launchctl list | grep getdev` 空）、
  `.log/gate.log` 与 `state.json` 不存在、heartbeat master 是另一台机 RacheldeiMac.local
  且租约 2026-11-18 06:30Z 已过期、wiki 最后活动 2026-10-09。
- **get-dev 资产可复用**：wiki（9/9 仓页面 + system-architecture 跨仓影响表 +
  verification-loops + local-e2e + dev-principles）、`agent/verify.d/*.sh` 12 个实测验证脚本、
  `agent/gitlab.py` 纯 stdlib GitLab 客户端。
- ~~**get-dev 有自己的项目级 llmwiki skill**（`~/get/get-dev/.opencode/skill/llmwiki/SKILL.md`，
  2026-11-19 建）~~ **已过时（2026-12-17）**：项目级副本已删，并入 agent 级技能仓
  `~/work/cijian-skills/shared/llmwiki`（全局挂载，cijian 与 get 共用一份正文；见 ADR-010 与
  [agent-skills-plan](agent-skills-plan.md)）。原文：交互会话在 get-dev 目录里维护 wiki 用（查/记/lint/桩整备，
  英文条目、log 带 HH:MM）；它只进交互会话——自动 dev 通道的一次性 workspace 不装 skill（P9 隔离不变）。

## 一期落地清单（2026-11-19，全部 harness 绿）

- **cijian-api**：`dev_tasks.source_key/source_url`（v1.8 迁移 + 唯一部分索引）；
  `POST /api/agents/dev/intake`（X-Agent-Key，幂等建单，默认 requester=dad，issue≤5/次、
  description 截 4000）；dev.task 三个 payload 构造点带 source 字段；accept payload 补
  plan/tests/summary（MR 描述用）。测试 `test/dev-intake.test.ts`（7 项，全套 126 绿）。
- **cijian-agent**：`devwork.ProjectSpec`（repos.json 扩展字段：plan_agent/dev_agent/model/
  verify_timeout/verify/setup/release_branches/push/knowledge/wiki_repo）；
  `verify(per_repo=…)` 命令表优先、npm 回退；`setup_repos`（npm-ci-gitlab-registry：registry
  host 从仓库 .npmrc 的 @scope:registry 行自举）；`copy_knowledge`（index/log/concepts/repos
  → workspace KNOWLEDGE/ + 根 AGENTS.md）；`push_branch` / `deposit_issue_stub`（P4.7 桩）；
  `reportable_repos`（上报过滤，默认只有 cijian）；`cijian_agent/gitlab.py`（移植：projects
  分页缓存 / create_draft_mr（Draft: 前缀 + remove_source_branch）/ issue_note）；
  worker 按 spec 选 profile/model、execute 前 setup、commit→push→MR→wiki 桩。
  prompts：`dev-plan-get.md` / `dev-get.md`。测试 +14（82 绿）。
- **get-dev 仓**：`agent/handoff.py`（接单评论 + POST intake + state 标 sent-to-cijian）；
  agent.sh wake 分支改为 handoff；gitlab.py AGENT_TAG 更名 cijian assistant；AGENTS.md 顶部
  接管注记。gate 的 launchd 装载与 .env 补齐**未做**（见下）。
- **机器配置**：`~/.config/cijian/repos.json` 加 get 项目（9 仓 + verify 表 + setup +
  fast-ray/main + knowledge 指向 ~/get/get-dev/wiki）；agent.env 加了
  CIJIAN_GITLAB_URL/GROUP（**token 未加**）。

## 剩余阻塞（E2E 前必须）——已过时：2026-12-09 核对四条均已解决，见文末更正

1. `~/get/get-dev/.env` 在本机**不存在**（原在 RacheldeiMac）：需要 GITLAB_URL/GITLAB_TOKEN
   + 新增 CIJIAN_API_URL/CIJIAN_AGENT_KEY；
2. `~/.config/cijian/agent.env` 缺 `CIJIAN_GITLAB_TOKEN`（加后重启 com.cijian.agent）；
3. 本机装载 `com.getdev.agentpoll` plist；RacheldeiMac 卸载；
4. cijian-api 部署（推 main 自动上线）后 intake 才可用。
- **两边架构同构**：worktree 隔离、验证环、llm-wiki、人审门、commit 由 worker。接管 =
  把 get-dev 的触发/知识/验证/MR 四部件搬进 cijian dev 通道。

## cijian-agent 侧的三个硬缺口（方案 P1-P4 对应）

1. `devwork.verify()` 只认 package.json（npm typecheck/test）——Python/Java 仓被静默跳过。
2. dev 任务从不 push、无 MR——commit 只落本地 `assistant/<dev_id>` 分支。
3. 无 GitLab 客户端；触发源只有企微文本（需要 gate→intake 桥）。

## 2026-12-09 更正：「剩余阻塞」四条已全部解决，一期已 E2E；现状见本节

> 本节取代上面「待 E2E」「剩余阻塞（E2E 前必须）」的描述（原文保留不删）。

- `.env` 已在（GITLAB_* + CIJIAN_API_URL / CIJIAN_AGENT_KEY），`agent.env` 已有 `CIJIAN_GITLAB_TOKEN`；
  `com.getdev.agentpoll` 已在本机装载（RacheldeiMac 2026-11-19 07:00Z 后不再 tick）。
- E2E 2026-11-20 跑通：get-ui#2 → 计划 → 批准 → 执行 → 「提交」→ 草稿 MR get-ui!11。

### 现在到底 watch 什么

| 对象 | 谁在看 | 多久 | 看到后做什么 |
|---|---|---|---|
| issue（group get-aico，`state=opened` + label `agent-take`） | get-dev gate：launchd `com.getdev.agentpoll` → `agent.sh poll-gate --wake` | 每小时整点（`StartCalendarInterval Minute=0`），单次 ~20s | 不在 `state.json` 的新 issue → `agent/handoff.py`：评论「已接手」+ `POST /api/agents/dev/intake` → 建 dev 任务（auto=1）→ GLM 出方案 → **不等批准**直接 deepseek 执行 → 验证过自动开草稿 PR（docs/16 §9，见 [get-mr-loop](get-mr-loop.md)） |
| MR 评论（agent 自己开的、仍 opened 的） | 同上（自 `state.json.last_notes` 起的人类评论；`assistant/` 与 `agent/` 分支都算自己） | 同上 | intake 带 `mrs` → 新 dev 任务（带 MR 上下文）→ 计划 → 执行 → 推回原 MR + 回帖；直到合并/关闭（12-09 晚落地，修掉缺口 1、2） |
| MR 的 CI 结果（agent 自己开的、仍 opened 的） | 同上（`mr_ci_failures`：最新 pipeline `failed`） | 同上 | intake 带 `ci_failure` → 自动修直到绿；连修 2 轮还红 → gave_up（停手 + 微信告诉爸爸） |

- cijian-agent 自己不轮询 GitLab：只有开草稿 MR、读 MR/issue/评论、回帖（不再有没调用方的 issue_note）。
- 模型：get 项目 `plan_model: zai-coding-plan/glm-5.4`（方案）+ `model: deepseek/deepseek-flash`（执行），各自落额度兜底链。
- 查证：`tail ~/get/get-dev/.log/gate.log`（每小时一行 idle / WORK / api-error + handoff 输出）、
  `cat ~/get/get-dev/state.json`（已交接的 issue + `last_notes` 评论水位线）、`heartbeat.json`（谁是 master）。

### 缺口（2026-12-09 晚核对后）

1、2 **已修**（MR 评论迭代落地，见 [get-mr-loop](get-mr-loop.md)）。剩下的：

3. CI 红连修 2 轮还红就**停手等人**（不会无限烧额度）；方案 / 结果仍不回帖到 issue（只有「已接手」）。
4. issue 交接先评论后 intake：intake 网络失败时 `state.json` 不落盘，下一小时重试会重复评论「已接手」。
5. 同一 issue 只交接一次：dev 任务失败/丢弃后 intake 按 `source_key` 一律 skipped，要重做得人工重新发起。
6. E2E 残留待清理：get-ui#2 仍 open + `agent-take`；草稿 MR get-ui!10（旧 get-dev）、get-ui!11（cijian）仍 opened。

## 实施时容易踩的


- **get-ui 的 `npm ci` 需要 GITLAB_TOKEN 做 npm registry 认证**
  （`//git.getneuton.com:8090/:_authToken`，见 verify.d/get-ui.sh）——装依赖必须 worker
  侧带 token 做（临时 NPM_CONFIG_USERCONFIG），模型子进程 env 白名单（SAFE_ENV_KEYS）
  天然没有 token，装好依赖后 `npm run build` 无需 registry。
- get-quick-model 本地 `mvn compile` 是坏的（Lombok 预处理，pre-existing）；真 gate 是 MR CI。
- get-models pytest 套件 known-stale（API 漂移），verify 只做 flake8+make。
- 信任边界：get 是公司资产；`collect_commits` 定时上报要按项目过滤，别把公司提交标题
  发进家庭日报（方案 P4.6）。
- **opencode 的 `external_directory deny` 只管原生 read/edit/glob/grep，管不到 shell**：
  dev.md 白名单里的 `cat *`/`rg *`/`find *` 是软边界，模型可读机器上用户可读的任何文件
  （含 agent.env 密钥）。get 版 profile 已删通配读命令——看文件走原生工具；硬边界需
  opencode bash sandbox（Seatbelt，落地核对）。
- 双 agent 打架：接管后必须卸载所有机器上的 com.getdev.agentpoll（含 RacheldeiMac）。
