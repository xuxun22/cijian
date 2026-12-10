# get：免审批直通 + PR 评论迭代

> 日期：2026-12-09 · 仓库：cijian-api / cijian-agent / get-dev(gate) · 类别：howto|decision
> 状态：已实现（随当批代码一起提交上线） · 契约正本：`docs/16-get-takeover-plan.md` §9
>
> **⚠️ 分工（2026-12-10 爸爸定）**：get 产品线的知识正本在 **get-dev 仓**
> `~/get/get-dev/wiki/concepts/cijian-dev-loop.md`（get-dev 是 get 的入口，爸爸有时绕过 cijian
> 直接在 get-dev 上开发）。本页只留 **cijian 侧实现笔记**；流程、规则、坑的用户视角描述以
> get-dev 为准，别在这里重复维护第二份。

## 是什么

get 项目的开发**不再有「批准计划」「回『提交』」两步人工等待**：

- issue（`agent-take`）→ **GLM 出方案** → 不等人不批准，**直接 deepseek 执行** →
  验证过就**自动开 Draft PR**；
- PR 上有人评论 → 这也是任务：**带完整上下文**（PR 描述、`Closes #N` 关联的原始 issue、
  相对 target 的提交/改动概况、此前的评论往来）再迭代 → **推回原 PR 并回帖**（🤖 前缀）；
- 如此往复，直到 PR 被合并或关闭（合并/关闭后 gate 不再报工，agent 也不会再推）。
- review 全部发生在 PR 上：合并或评论本身就是 review；**人工交互只在 GitLab UI**，
  微信只做通知、从不讨要操作（本地验证没过也照开 PR，结果写进 MR 描述）。

## 流程与状态（get 项目，`auto=1`）

```
issue → dev_tasks(planning) → dev.task(plan, GLM)
  └─ 计划完成 ─api autoAdvance─> dev.task(execute, deepseek, 新会话)
       └─ dev.commit（本地验证结果只写进 MR 描述，不阻塞）
             ├─ issue 任务：push 分支 → 开 Draft MR（描述含 Closes #N + 计划 + 验证）
             └─ MR 迭代：push 回 MR 分支 → MR 回帖「已按评论更新 + 本地验证」

PR 上有人评论 → gate 每小时 → intake {mrs:[{repo,iid,notes:[{id,…}]}]}
  → 新 dev_tasks（mr=JSON, auto=1）→ 计划 → 执行 → 推回 + 回帖
  评论说「改错仓」→ 工作区里所有仓都在：先拿代码证据核对（渲染链路/import/grep），
  证据支持才跨仓——正确仓的改动开新草稿 PR，原 MR 回退/说明，原 issue 上贴「由哪个 PR 承接」。
  12-10 教训：review 对归属的判断也可能错，证据优先（见 gotcha-get-ui-copy-ownership）

我们 PR 的 CI 红了 → gate 每小时 → intake {mrs:[{repo,iid,ci_failure:{pipeline_id,failed_jobs}}]}
  → 新 dev_tasks（source_key=…#ci<pipeline_id>）→ 计划 → 执行 → 修好推回；
  连修 2 轮还是红 → gave_up：停手 + 微信告诉爸爸（gate 记 ci_gave_up，不再报工）
```

- 评论只是提问、这轮没改代码：`reply_only`，只回帖不推。
- CI 红任务先判断是不是这次改动引起的：是就修到绿推回；判断与环境无关就在回帖里说明原因。
- 执行失败：不自动重来，微信只通知。
- 执行中卡在需要人选的决定：**不问**——按约定自己做决定，理由写进最后一条消息（进 MR 描述/回帖）。

## 关键契约（详见 docs/16 §9.3）

| 层 | 变更 |
|---|---|
| api DB | `dev_tasks` 新列 `mr`（JSON：repo/iid/title/source_branch/target_branch/url）、`auto`（0/1） |
| api intake | 请求可带 `mrs`；响应恒定带 `mrs:{created,skipped,busy}`（gate 靠它判断版本） |
| api 幂等 | 评论批次 `source_key = get-aico/<repo>!<iid>#n<本批最后一条评论id>`；CI 批次 `…#ci<pipeline_id>`；同一 pipeline 重送 skipped；**同一 MR 同时只允许一轮迭代**（在跑 → `busy`）；CI 连修 `CI_AUTO_MAX`(2) 轮还红 → `gave_up` |
| api 推进 | 只在 dev.task 报果后：`waiting_plan`+plan → 直接排队执行；`done`+`verify_ok!==false` → 直接入队提交 |
| agent payload | `auto`（话术+收尾）、`mr`；result：`verify_ok`（true/false/null）、`reply_only` |
| agent 模型 | repos.json `plan_model`（glm-5.4）≠ `model`（deepseek-flash）；`verify_informational` 列本地坏环境仓（get-quick-model 的 mvn） |
| agent 工作区 | MR 迭代在 MR 的 source branch 上建 worktree（`checkout_mr_workspace`），只动那一个仓 |
| gate | 水位线 `last_notes` 只在「api 认 mrs 且评论批次无 busy」时推进；`check` 只看 **opened** 的 agent MR（分支前缀 `assistant/` 或 `agent/`）；`mr_ci_failures` 扫最新 pipeline `failed` 的，`ci_gave_up` 名单里的不再报工 |
| 配置 | `CIJIAN_DEV_AUTO_PROJECTS`（默认 `get`，`-` 关闭） |

## 部署顺序（防不兼容）

1. **api 先上线**（intake 响应带 `mrs`；老 gate/老 agent 忽略新字段）；
2. **重启 cijian-agent**（新 payload 语义生效）；
3. gate 改动 ack 安全、可先行：旧 api 不回 `mrs` 字段 → 水位线不推进，下小时重送。

## 查证

```bash
# 任务链路
grep -E "dev\.task|dev\.commit" ~/Library/Logs/cijian-agent.err.log | tail
tail ~/get/get-dev/.log/gate.log            # 每小时一行 + handoff 输出
# 回帖（GitLab API，只读）
cd ~/get/get-dev/agent && python3 -c "import gitlab as g; print(g.mr_notes_since('2026-12-01T00:00:00Z'))"
# 单测：api 16 项（test/dev-auto.test.ts）、agent 29 项（tests/test_dev_mr_flow.py）、gate 9 项（agent/test_handoff.py）
```

## 仍没有的（按当时决策，见 get-takeover 缺口）

- CI 红连修 2 轮还红就**停手等人**（不会无限烧额度）；
- 方案 / 结果**不回帖到 issue**（issue 上只有 gate 那句「已接手」）；
- get-quick-model 本地 mvn 编译是坏的（pre-existing），列进 `verify_informational`，失败只记文案。

## 库改动发布链（model-explainer/frontend，全自动，docs/16 §10）

改到 npm 库源码的 MR：①同一 MR 里 bump 版本（`npm version patch --no-git-tag-version`）；
②merge 后系统自动在 merge 提交上打 `v<版本>` tag → CI 自动 npm publish；③worker 轮询
registry 就绪后在 get-ui 升依赖、开草稿 PR（描述埋 `<!-- cijian-issue: repo#iid -->`）；
④issue 上跟踪两个 PR 状态并提醒「两个都要 merge 才生效」，B merge 后贴「已生效 ✅」。
人工只 review + merge；get-ui CI 自动 build 部署。gate 的 `merged_seen` 首跑先种子基线。

## 发布链首跑踩的实现坑（cijian-agent / gate 侧，均已修）

用户视角的表在 get-dev `concepts/cijian-dev-loop.md`；这里是代码落点：

| 坑 | 现象 | 修在哪 |
|---|---|---|
| gate merge 事件首跑种子 | 新 gate 第一次 `check` 把所有已 merge 的 MR 记进 `merged_seen`，刚 merge 的 !26 被吞 | 手工种基线（排除新 MR）再 wake；机制本身保留 |
| 读 merge 提交前没 fetch | `git show <sha>:frontend/package.json` 找不到对象 → 误报「没 bump 版本」 | `_publish_library_tag` 先 `devwork.fetch_ref(repo, "main")`（a6d30c3） |
| npm registry 元数据 ~15 分钟缓存 | 发布 pipeline 成功了，`npm view` 仍只有旧版本 → 就绪轮询假阴性 | `gitlab.package_version_exists` 走 Packages API；`npm_install_package` 遇 `No matching version`/404 重试（e86f94f） |
| `npm install --save` 先改文件再解析 | notarget 失败但 package.json 已写成新版本 → 提交扫进改动，PR 描述却写「升级失败」 | 同上（先确认就绪再装） |
| post-merge 短路写在模型执行器之后 | 每轮收尾白跑一次 opencode（A 轮 ~8 分钟），`duration_ms=0` 掩盖；setup 的 npm install 兜底动 lockfile → B 轮意外提交、走错回帖分支 | `_dev_execute` 在知识装配/setup/模型之前短路（bd98acc） |

## 重新处理一个已交接的 issue（去重键已被占用时）

gate 按 `source_key` 幂等、`state.json` 记 sent-to-cijian，所以同一个 issue 只会建一次任务。
要让它按新行为重跑一遍（12-09 model-explainer#1 实测）：

1. 生产库删掉旧 dev 任务行（走 Tailscale 内网：`ssh ubuntu@100.78.101.104`，公网 43.173.111.191:22 晚上经常不通）：
   `docker exec app-api-1 node -e "…delete from dev_tasks where id='dt_…'"`；
2. 本机清旧工作区与分支（用现成的清理函数，别手删）：
   `python3 -c "from cijian_agent.ai import devwork; devwork.cleanup(…dev_dir, dev_id, spec.repos, branch, keep_branch=False)"`；
3. `~/get/get-dev/state.json` 里删掉 `issues['<pid>/<iid>']` 条目；
4. `cd ~/get/get-dev && ./agent/agent.sh poll-gate --wake`（不用等整点）：重新评论「已接手」+ 重新 intake。

注意：gate 的 `pull_self` 每小时 `--autostash`，get-dev 工作区里未提交的人工笔记不受影响、也不会被我的提交卷走（只 stage agent/ 路径）。

## 相关

- [get-takeover](get-takeover.md)：watch 现状与剩余缺口
- [devflow-push-main](devflow-push-main.md)：cijian 项目的「提交」语义（get 不受影响）
