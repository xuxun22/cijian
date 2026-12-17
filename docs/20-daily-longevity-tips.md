# 20 · 每日健康小贴士（全家广播）

> 状态：v1.9 已实现（2026-12-17）· 依赖：docs/04/05/13/14 任务平面、企业微信通道、HowToLiveLonger 子模块

## 1. 目标

每天早上 08:00（北京时间）给全家所有 active 的企业微信成员（含孩子账号）发一条简短、
可执行的健康小贴士：

- 每次执行前先 `git pull` 上游 `geekan/HowToLiveLonger`，永远用最新证据，不固定上游 commit；
- 从上游证据里选一个家庭日常向主题，写成 1 个主题 + 2-3 条今天就能做的小行动；
- 只做一般健康科普，不是医疗建议；排除药物、疾病治疗、临床人群、物质使用等主题；
- 模型不可用时用上游中文素材兜底，保证每天都有内容。

## 2. 素材来源

上游以 **git submodule** 形式挂在 cijian 仓 `external/HowToLiveLonger`
（见根目录 `.gitmodules`），不是拷贝固定 commit 的 vendored 文本。

- 子模块记录的是 cijian 接入时的初始指针；**每天任务运行时会先 `git pull --ff-only origin main`**，
  所以内容随后续上游提交更新；
- 默认路径 `~/work/cijian/external/HowToLiveLonger`，可用 `CIJIAN_LONGEVITY_DIR` 覆盖；
  目录不存在或不是 git 仓时，agent 会先 `git clone https://github.com/geekan/HowToLiveLonger.git`；
- 拉取失败直接让任务失败重试，**不发送旧内容**；
- 使用上游 `data/evidence.json`、`locales/readers/zh.json`；
  借鉴 `skills/howtolivelonger/SKILL.md` 的作答原则，但不把该技能原样挂进 `cijian-skills`
  （其前缀、lint 结构和「最新拉取」语义都与当前技能仓不一致）。

## 3. 链路

```
scheduler（daily 08:00，Asia/Shanghai，dedupe sched:sch_longevity_tip:<next_run_at>）
   └─ 入队时把计划时间的上海日期写入 payload.date
   └─ ai_task: longevity.tip（priority 65，maxAttempts 2，serialized）
        agent：
          1) git pull --ff-only origin main（失败 → RunnerError，任务重试）
          2) 按日期从家庭向白名单稳定轮换一条（同日重跑同题）
          3) opencode「longevity-tip」profile：只输出 JSON，无工具
          4) 模型失败/JSON 不合规 → 用中文 summary + takeaway/action 兜底
        上报 {date, record_id, upstream_commit, title, tips, evidence, source_url, fallback}
   └─ API 校验结果（2-3 条建议、日期/标题/依据/来源齐全）并落 ai_tasks.result
   └─ deliverChat → 发给 wecom_users 里所有 active = 1 的成员（含孩子）
        文案超 2048 字节按现有 chunkText 分片；同任务已发过不重发
```

## 4. 结果与文案

agent 报果字段：

- `date`：`YYYY-MM-DD`（上海日期）；
- `record_id`：上游条目 id；
- `upstream_commit`：本次拉取后 HEAD 的短 commit；
- `title`：今日主题（≤80 字）；
- `tips`：2-3 条建议（每条 ≤200 字）；
- `evidence`：依据说明（≤300 字）；
- `source_url`：来源链接；
- `fallback`：是否使用确定性兜底（可选）。

API 文案格式：

```
【每日健康小贴士 · M月D日】
<title>

1. ...
2. ...

依据：...
来源：...
```

API 不存独立内容表：结果在 `ai_tasks.result`，发送记录在 `wecom_messages`
（`task_id` 用于 alreadySent 去重）。**不落任何家庭私有内容**，来源是公开研究资料。

## 5. 提示词与配置

- 提示词：`cijian_agent/ai/prompts/longevity-tip.md`；只输出 JSON，无工具权限；
- 硬规则：不编造研究/数字/剂量/疗效；不劝人停药换药或自行补剂节食；语气像家人聊天，
  孩子和长辈都能看懂；只写今天可做的小行动；
- 模型：默认 `CIJIAN_AI_MODEL`，可用 `CIJIAN_LONGEVITY_MODEL` 单独指定；
- 超时：`CIJIAN_LONGEVITY_TIMEOUT`，默认 180s；
- 准入门槛：agent `capabilities()` 必须包含 `longevity.tip`，API 心跳能力路由才会派发；
- 家庭向白名单在 `cijian_agent/ai/longevity.py` 的 `FAMILY_TOPIC_IDS`，每次上游新增条目需人工评估
  是否加入白名单，不自动放开药物/疾病类主题。

## 6. 验收（DoD）

- [x] 每天 08:00 种入 `sch_longevity_tip`，`ai_tasks` 入队带上海日期；
- [x] 每次 `longevity.tip` 执行先 `git pull --ff-only origin main`；拉取失败任务失败重试；
- [x] 只从家庭向白名单选题，同日稳定、跨日轮换；
- [x] 模型失败/输出不合规时走中文兜底，仍满足 2-3 条建议；
- [x] API 校验结果后广播给所有 `wecom_users.active = 1` 成员（含孩子），停用成员不收；
- [x] 同任务重复报果不重发；文案超长分片；
- [x] 不直接挂载上游 `skills/howtolivelonger` 到 `cijian-skills`。
