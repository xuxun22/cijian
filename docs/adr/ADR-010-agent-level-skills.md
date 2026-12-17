# ADR-010 · 技能上升为 agent 级能力：统一技能仓 + 能力拆分 + 评测闸门

日期：2026-12-17 · 状态：已接受（用户批准 `docs/19` 的默认决策）

## 背景

「怎么做」的知识一直写死在两个地方：代码仓里的 agent profile（`cijian_agent/ai/prompts/`，
15 个共 1481 行，权限、角色、做法混写），和散落三处的 llmwiki skill
（`cijian/.opencode/skill/`、`get-dev/.opencode/skill/`、`~/.config/opencode/skill/`——
曾经分叉出「提交只 commit」事故）。后果：

- 改一条规则 = 改 agent 代码 = 提交、推送、重启；
- wiki 里沉淀的教训要靠人手搬进 prompt（12-09/12-10 三次事故对应三个手改提交）；
- 技能只有「家庭」一种形态（`family-` 前缀、单文件、禁命令），没有评测，
  自动回顾改坏过好技能（`docs/14 §9.7`）。

用户要求（2026-12-17）：每个新需求先拆成「代码 / 技能」；技能是 agent 级的、所有项目挂载；
定期回顾从 wiki 演进技能；现有能力逐项盘点该拆的拆。方案与分期见 `docs/19-agent-skills-plan.md`。

## 决策

1. **拆分判据**：有副作用、是安全边界、能用测试判对错、或必须每次生效 → 代码；
   靠经验（纠正 / wiki / 评测）改进、要跨项目复用、不发版演进 → 技能。
   两边都沾时判据进技能、执行与 IO 留代码。每个计划必含【能力拆分】段落，worker 校验。
2. **统一技能仓**：新建私有仓 `cijian-skills`（`~/work/cijian-skills`）。scope 目录即挂载单位：
   `shared/`、`projects/cijian/`、`projects/get/`；ID 全局唯一，项目 scope 强制前缀。
   技能可以是目录式（`SKILL.md` + `references/` + `scripts/`）；frontmatter 的
   `metadata` 带 `scope` / `audience` / `state` / `sources` / `evals` / `upstream`。
   `archive/`、`evals/`、`proposals/` 放在 scope 目录之外（opencode 递归扫描挂载目录）。
3. **挂载**：交互会话经全局 `skills` 数组挂三个 scope；自动通道由 worker 把
   `shared`（`audience: all`）+ 本项目 scope **拷贝**进一次性工作区的 `.opencode/skills/`，
   get 的工作区看不到 cijian 与家庭相关技能（`docs/16` P9 不变）；微信对话照旧只挂 family 技能。
4. **必读技能由 profile 点名**，不依赖描述触发；worker 从事件流核对是否真的加载。
   每次都必须生效的硬规则不进技能。
5. **skill-creator 移植**为 shared 技能（Apache-2.0，保留 LICENSE 与来源提交号）；
   依赖 `claude -p` 的两个脚本改写为 opencode 版；评测执行器放 agent 侧，纯标准库。
6. **定期回顾**（每周 + 人工触发）读 wiki 增量，提出技能改动；闸门 = lint + 评测回归 +
   限额 + pinned 只出提案；通过才落盘，否则进 `proposals/`。改变规则的 wiki 条目同时产出 eval 用例。
7. **家庭技能**一期不搬仓，只并入同一个回顾引擎。

## 备选与否决

- **放进 `cijian-agent/cijian_agent/ai/skills/`**：少一个仓，但技能演进与代码同仓同节奏，
  自动回顾的提交会触发部署链与 agent 重启。
- **放进 `~/.config/opencode/skills/`**（OpenCode 全局目录）：免挂载，但没有版本管理，
  自动通道隔离配置后也看不到。
- **保留项目级 skill**：就是现状——三份拷贝、各自分叉。
- **get 工作区全挂**：违背公司 ↔ 家庭的隔离边界。
- **回顾直接落盘**：已经发生过「回顾把好技能改坏」。

## 后果

- ✅ 一份正文管两个项目；技能改动不发版、不重启，下一次任务生效
- ✅ wiki 里的事故可以变成可执行的回归评测，「不重蹈覆辙」有了抓手
- ⚠️ 技能靠描述触发会漏：必读的靠 profile 点名 + 事件流核对，其余靠描述触发评测
- ⚠️ 评测有模型成本：每轮上限、串行、用便宜的付费模型
- ⚠️ 多一个仓要维护；opencode 的技能加载规则可能随版本漂移——留探针脚本，升级后复跑
- ⚠️ P2–P4 落地之前，自动通道仍然看不到技能（与现状一致）
