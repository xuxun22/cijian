# Agent 技能化升级：盘点结论与实施进度

> 日期：2026-12-17 · 仓库：cijian（设计）/ cijian-skills / cijian-agent / cijian-api / cijian-mp / get-dev · 类别：overview · 状态：**已批准，实施中**（P0–P2 已落地；P2 代码在 worktree 待提交部署，P3、P4 待做）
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
