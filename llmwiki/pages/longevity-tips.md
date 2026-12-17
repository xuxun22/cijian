# 每日健康小贴士 · HowToLiveLonger（docs/20）

> 2026-12-17 · 类别：overview · 仓库：cijian / cijian-api / cijian-agent · 状态：已实现（已提交）

## 是什么

每天 08:00（北京时间）给全家所有 `wecom_users.active = 1` 成员（含孩子）发一条健康小贴士：
1 个主题 + 2-3 条今天能做的小行动。素材来自 `geekan/HowToLiveLonger`。

## 关键事实

- **来源是子模块，不是 vendored 文本**：cijian 仓 `external/HowToLiveLonger` 为 git submodule；
  每天任务执行前 agent 都会 `git pull --ff-only origin main`，失败则任务失败重试，
  不发旧内容。默认路径 `~/work/cijian/external/HowToLiveLonger`，可用
  `CIJIAN_LONGEVITY_DIR` 覆盖；缺失时自动 clone。
- **上游 clone 可能 detached HEAD**（submodule 常态）：`pull_upstream` 先看
  `rev-parse --abbrev-ref HEAD == HEAD`，是 detached 就 `checkout main`（失败再
  `checkout -B main origin/main`），然后才 pull。
- **任务链路**：`schedules.sch_longevity_tip`（daily 08:00）→ `longevity.tip`
  （priority 65、maxAttempts 2、serialized）→ agent 拉取/轮换/生成/兜底 →
  API `normalizeLongevityResult` 校验 → 发给全部 active 成员（含孩子），
  超 2048 字节用现有 `chunkText` 分片；重复报果由 `alreadySent` 挡住。
- **主题白名单**：`cijian_agent/ai/longevity.py` 的 `FAMILY_TOPIC_IDS`（29 个家庭日常向 id），
  按上海日期 `toordinal % len` 稳定轮换；同日重跑同题。药物/疾病/临床人群/物质使用不广播。
  上游新增条目不会自动进入白名单。
- **兜底**：模型失败或 JSON 不合规时用 `locales/readers/zh.json` 的 `summary` +
  `takeaway/action`，结果带 `fallback: true`；模型失败不导致当天没内容。
- **技能处置**：上游 `skills/howtolivelonger/SKILL.md` 的作答讲原则可用，但原样挂进
  `cijian-skills` 会撞前缀/lint/最新拉取语义，改为把规则内化进 `prompts/longevity-tip.md`。
- **不新增表**：结果存 `ai_tasks.result`，发送记录复用 `wecom_messages`（`task_id` 去重）。

## 坑

- **新任务类型必须同时加 API `TASK_TYPES` 和 agent `AiWorker.capabilities()`**；
  漏了后者任务永远停在 queued（outing 踩过，本次已同时加）。
- 子模块的 `.git` 是文件而不是目录，存在性判断用 `(path / ".git").exists()`。
- `git pull --ff-only` 在 detached HEAD 下会失败，必须先切回 `main`。
- cijian 主仓的 submodule 指针不随每日 pull 自动更新：每日拉取只更新工作树，
  父仓可能出现子模块 modified；这是「不固定上游 commit」预期行为。

## 文件

- cijian：`docs/20-daily-longevity-tips.md`、`.gitmodules`、`external/HowToLiveLonger`
- cijian-api：`src/services/longevity.ts`、`src/services/ai.ts`、`src/services/scheduler.ts`、
  `src/db.ts`、`src/routes/agentAI.ts`、`test/longevity.test.ts`、`test/scheduler.test.ts`
- cijian-agent：`cijian_agent/ai/longevity.py`、`cijian_agent/ai/prompts/longevity-tip.md`、
  `cijian_agent/ai/worker.py`、`cijian_agent/config.py`、`tests/test_longevity_tip.py`

## 验证

- api：`npm run typecheck && npm test && npm run build`（237 tests）
- agent：`python3 -m compileall -q cijian_agent && ruff check cijian_agent && pytest tests/test_longevity_tip.py`（12 tests）；全量 354 tests
