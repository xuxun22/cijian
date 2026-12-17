# Agent 技能化升级：盘点结论与实施进度

> 日期：2026-12-17 · 仓库：cijian（设计）/ cijian-skills / cijian-agent / cijian-api / cijian-mp / get-dev · 类别：overview · 状态：**已批准，已落地**（P0–P4 已上线 2026-12-17）
> 正本：`docs/19-agent-skills-plan.md`（方案、挂载矩阵、回顾流程、实施步骤）与 `adr/ADR-010-agent-level-skills.md`；
> 本页只留盘点结论、已实测的事实与查证入口。

## 是什么

把「做法」从代码和提示词里拆出来，变成 agent 级技能库：统一仓库存放、所有项目挂载、
用 skill-creator 的评测闭环创建和改进、定期回顾从 wiki 增量演进。代码只留确定性部分。

## 技能过去散落在 6 处（2026-12-17 盘点）

| 位置 | 内容 | 级别 | 现状 |
|---|---|---|---|
| `cijian/.opencode/skill/llmwiki` | cijian 开发 wiki 维护流程 | 项目级 | 已删，并入技能仓 |
| `get-dev/.opencode/skill/llmwiki` | get 的 wiki 维护流程（英文条目） | 项目级 | 已删，并入技能仓 |
| `~/.config/opencode/skill/llmwiki` | 全局拷贝，还停在 11-18 的旧版（含「推送等推送」） | 全局 | 已删 |
| family wiki `family/assistant/skills/` | `family-skill-authoring`、`family-blocker-report` | agent 级 | 不变 |
| `cijian-agent/cijian_agent/ai/prompts/*.md` | 15 个 profile，1481 行，权限 + 角色 + 做法混写 | 代码级 | P2 起拆 |
| `~/work/.agents/skills` + 内置 | OpenCLI ×5、find-skills、opencode、report | 外部 | 不归我们管 |

## 拆分判据（一句话版）

有副作用 / 是安全边界 / 能用测试判对错 / 必须每次生效 → 代码；
靠经验和 wiki 改进、要跨项目复用、不发版演进 → 技能。两边都沾时判据进技能、执行留代码。
完整五问与反模式见 docs/19 §2。

## opencode 技能加载事实（v2.3.0，2026-12-17 探针实测）

探针：`~/work/cijian-skills/scripts/probe_skill_loading.py`（3 个 `opencode run`，约 5 秒，合计约 $0.0007）。
升级 opencode 后复跑。完整条目见 docs/19 附录 A。动技能前最该记住的六条：

- **profile 的 `*` deny 会把 skill 一起挡住**：dev / plan 四个 profile 现在即使挂了技能也加载不了
  （实测 `tool_use skill` → `status=error`）；要放行必须写在 deny 之后。
- **一次性工作区可以用 `.opencode/skills/`**：隔离 `XDG_CONFIG_HOME` 后照常被发现、加载，
  目录式技能的 `references/` 能用 `read` 读到——所以 worker 用拷贝装配就够，不用开 `external_directory`。
- **全局 `skills` 数组对所有目录生效**，和项目级同 ID 时全局数组胜；没有项目配置的目录也能加载。
- **`isolate_config` 之后全局配置不可见** → 自动通道的技能只能由 worker 装配。
- **frontmatter 自定义 `metadata` 不报错**；`opencode/autoinvoke: false` 的技能不出现在可加载列表。
- **事件流可判「真的加载了没」**：`tool_use(tool=skill)` 的 `state.status` / `state.output`；
  `step_finish` 带 tokens 与 cost。`runner.extract_skill_ids` 现在只认 `family-` 前缀（P2 要泛化）。

查某个目录实际注册了哪些技能（零 token，只对该服务开过的目录有结果）：
`opencode api get '/api/skill?location[directory]=<绝对路径>'`。

## 挂载现状

- 交互会话：`~/.config/opencode/opencode.json` 的 `skills` 数组列了 `~/work/cijian-skills/` 下的
  `shared`、`projects/cijian`、`projects/get`（改前备份 `opencode.json.backup-skills-mount-20261217`）。
- 微信对话：不变，只有 family 技能。
- 编码通道的一次性工作区（P2）：worker 把 `shared` + 本项目 scope 拷进 `.opencode/skills/`
  （`cijian_agent/ai/skillmount.py`；项目名就是 scope 名，不用配置）；
  frontmatter `required_for: plan|execute` 的必读技能由 worker **直接内联进消息**，不靠模型想起；
  计划固定带【能力拆分】，worker 解析成 `dev_tasks.decomposition`。

## 评测与每周技能演进（P3 / P4，2026-12-17 已上线）

- **skill-creator（P3）**：`cijian-skills/shared/skill-creator/` vendor `anthropics/skills@b9e19e6`
  （Apache-2.0）；`run_eval.py` / `improve_description.py` / `run_loop.py` 改写为 `opencode run`；
  删 PyYAML 依赖的 `quick_validate.py`。cijian-agent `ai/skilleval.py` 提供 `run_case` / `grade` /
  `aggregate` / `run_eval_set`：确定性 checks + `skill_loaded` 触发闸门 + grader profile
  （`skill-eval` / `skill-grader`）+ `runner.extract_metrics()`；默认串行、≤3 用例 × 2 配置、付费便宜模型
  `deepseek/deepseek-flash`。
- **第一批基线**（`evals/<id>/evals.json` + fixtures + `iterations/iteration-1/` 含 `benchmark.json/md`、
  静态 `review.html`）：`get-ownership` 2 条（文案归属重放、API 字段改名跨仓影响）with 100% vs
  without 83.33%；`requirement-decomposition` 2 条（纯 bug 写「技能：无」、可重复做法新建 shared 技能）
  with 100% vs without 80%。两篇 frontmatter 补 `metadata.evals`；lint 0 错误、其余 4 篇 active 技能
  尚无 evals（警告）。
- **每周回顾引擎（P4）**：`assistant.skill.review` 带 `reason=weekly`（API 种子 `sch_skill_evolve`，
  周日 22:30，payload `scopes: [shared, cijian, get]`）→ worker `_skill_evolve`：
  1. 读 `~/work/cijian/llmwiki/log.md` 与 `~/get/get-dev/wiki/log.md` 的增量，游标
     `<state>/skill-review.json` 存每个 scope 上次标题；
  2. 按 `metadata.sources` 路由到技能，无主条目作新技能候选；回顾 model（`skill-evolve` profile，
     无工具、`steps: 1`）只出 JSON `{note, ops}`；
  3. 闸门：结构 lint + 元数据保留 + `drops_specifics`（不许删反引号具体细节/`skill_*`）+
     评测回归（`judge_gate`：update 跑 `old_skill` 对照，新不低于旧且旧通过断言不退；create 必须严格优于
     `without_skill` 且 `skill_loaded` 通过）；`create` 只能落隐藏草稿（`state: draft` +
     `opencode/autoinvoke: false`）；pinned 与 `merge/split/archive/description` 只进
     `proposals/<stamp>-<action>-<id>.md`；
  4. 放行的改动写技能仓 → 追加 `log.md` 的 `review | ...` → 只提交触及路径并推送；没改动不发通知；
     模型输出非 JSON 时保游标下轮重试。
- **回放验证**：12-09~12-10 真实 wiki 增量 → 放行 `get-ownership` 更新并把重放用例追加到
  `evals/get-ownership/evals.json`；删 `` `dev_pr_context` `` 的坏 op 被拦进 `proposals/`；游标推进后
  二次运行 no-op；`tests/test_skill_evolve.py` 15 项 + agent 全量 370 项绿；api 231 项绿。
  `get-library-release.sources` 补 `~/get/get-dev/wiki/repos/model-explainer.md`。
- **上线**：技能仓 `541b625`、agent `9b726df`、api `d620745`；rebase 过当天合入的 longevity 改动后
  agent 382 项、api 238 项测试全绿，CI 绿、agent 已重启。
- **遗留**：get wiki 被改动页面 diff 与微信人工触发「回顾一下技能」本期未接（先看每周 log 增量）。

## 手工联调编码通道（不碰生产）

`python3 ~/work/cijian-agent/scripts/dev_channel_probe.py plan-exec cijian "<需求>"`——直接调工作树里的
`_dev_plan` / `_dev_execute`，真模型、真仓库的 worktree，工作区和遥测都放临时目录，跑完自动清。
改了 prompt / 技能 / 执行流程后、提交前用它验一遍（2026-12-17 P2 就是这么验的：get 重放 12-10 文案事故，
计划正确定位到 model-explainer/frontend）。

## 改生产 agent 代码的规矩（P2 学到的）

`~/work/cijian-agent` 的主检出就是生产 agent 的代码目录（launchd 从那里启动；prompt 与 MCP 子进程每次任务
从磁盘读），也是编码通道 `ship_to_main` 的合并目标。交互式开发一律在 worktree 里做
（`git worktree add -b feat/x ~/work/.worktrees/cijian-agent origin/main`），提交时再合并进主检出并重启；
主检出脏了会让微信里的「提交」在那一仓失败。api、mp 同理（脏主检出 → 合并失败）。

## 相关

- [engineering-standards](engineering-standards.md)：提交前检查清单（可执行版本现在是技能 `verify-and-ship`）
- [devflow-commit-push](devflow-commit-push.md)：三份 llmwiki 分叉事故
- [assistant-architecture](assistant-architecture.md)：家庭技能自改进现状
- [gotcha-skill-archive-recursive](gotcha-skill-archive-recursive.md)：归档目录不能嵌在技能目录里
- [gotcha-get-ui-copy-ownership](gotcha-get-ui-copy-ownership.md)：wiki → prompt 靠手搬的典型例子
