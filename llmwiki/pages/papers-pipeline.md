# 错题本管线（docs/17 实现）

> 2026-11-20 · 类别：overview · 仓库：cijian-agent / cijian-api / cijian-mp · 状态：第 1 步已上线

## 是什么

「习题整理」：试卷拍照投递 → AI 识别切题判错 → 本机错题库 → 一句话出复习卷
（原题重组 / AI 变式）→ 企微文件消息直发。设计真相源 `docs/17-exercise-plan.md`。

**隐私铁律**：真相源是 Mac mini，服务器只是 ≤7 天缓存/通道（判据=随时删腾讯云不丢数据）。

## 已落地（2026-11-20 第 1 步）

- 模块 `cijian_agent/papers/{store.py,watch.py}`；背景能力名 **`papers`**
  （`registry.BACKGROUND`，`CIJIAN_HANDLERS` 需含 `papers`）。
- 本地库 `~/.local/share/cijian-agent/papers/papers.db`（stdlib sqlite，WAL）：
  `children / papers / questions / sheets / meta`；`papers.child_id` 允许 NULL
  （识别前不知道是谁），`files_dir` 记原图目录。
- 孩子种子：布丁 `ch_buding` entry_year=2022、奶茶 `ch_naicha` entry_year=2024；
  年级 = 当前学年 − entry_year + 1，**9/1 自动进级**（`grade_for`，永不手工改）。
- 扫描：inbox 默认 `~/Downloads`（AirDrop 落点），图片后缀
  `.jpg/.jpeg/.png/.heic/.heif/.webp`；稳定判定同 checkin（首见静置 >60s，
  或连续两轮同大小且静置 5s）；水位线 `last_seen-600` 防吞历史。
  **落地时间 `arrival=max(mtime,birthtime)`**——AirDrop 会保留拍摄 mtime，
  只看 mtime 会把「昨天拍的卷今天投」当历史文件跳过。
- 分组：相邻图片 **mtime 间隔 ≤180s**（`CIJIAN_PAPERS_GROUP_GAP`）= 同一份卷的多页；
  每页命名 `p01__原名` 保证页序；移入 `<papers>/inbox/<pp_id>/`；
  建 `papers` 行 `status=ingesting`，等第 2 步识别归属。
- 幂等：处理即移出 inbox；启动 `reconcile` 认领残留 `pp_*` 目录（移文件后崩溃不丢卷）。
- 配置：`CIJIAN_PAPERS_DIR`（默认 `<state>/papers`）、`CIJIAN_PAPERS_INBOX`、
  `CIJIAN_PAPERS_SCAN_INTERVAL`（30s）、`CIJIAN_PAPERS_GROUP_GAP`（180s）。

## 已落地（2026-11-20 第 2 步，本地引擎）

- `cijian_agent/papers/ingest.py` + `ai/prompts/paper-ingest.md`（agent 名 `paper-ingest`）：
  多页多图（`runner.run(images=[...])`，≤8 页）→ 严格 JSON（`runner.extract_json`）→
  校验（题号/题干/对错/标签，重复题号保留首条）→ 归属 → 写库 `status=preview`。
- 归属顺序：卷面姓名/昵称（归一化、去「同学/的卷」）→ 印刷年级唯一匹配当前学年 →
  `asked`（预览里问「回『布丁的』…」）。**姓名优先于年级**。
- 单元归一：`第X单元`/`Unit X`（中文数字 1~99）→ int；期中/期末 → None。
- 写库：`questions` 覆盖式（重识别不累加）；`stats` 存 total/wrong/uncertain/attribution/name_hint；
  归属确定后原图 `inbox/<pp>/` → `originals/<child>/<yyyy-mm>/<pp>/`，未归属留在 inbox。
- 预览文案：`奶茶 · 3年级数学 · 第4单元：5 题错 3—— 分数加减×2、口算×1。` +
  不确定题号 + 「回『入库』或告诉我哪里认错了」。
- 本地联调：`cd ~/work/cijian-agent && python3 -m cijian_agent.papers.ingest <pp_id>`
  （自动读 `~/.config/cijian/agent.env`，不需要 export）。
- **未接线**：AirDrop 分组封口后不会自动识别，也没有微信预览/确认——属第 3 步
  （api 微信图入口 + 通知通道 + 企微文件直发）。

## 已落地（2026-11-20 第 3 步，微信入口 + 确认回路）

- **入口**：微信连发照片后回「收卷 / 收一下卷 / 识别试卷 / 这是试卷 / 收错题」。
  api 取该用户 **15 分钟**内 `wecom_messages` 的图片（`paper_intake` 按 MsgId 幂等，
  同张照片只进一份卷），按发送时间升序 → 页序。
- **中转**：照片下载进 `files` 表（`saveFile` 支持自定义 TTL，错题本用 **1h**），
  payload 只带 `file_id`；worker 取走后，识别成功 → `deliverChat` 里**立即删文件 + 行 + intake**；
  失败则靠 1h TTL + sweeper 兜底。删服务器不丢数据（本地已落盘）。
- **任务类型**：`paper.ingest`（priority 12，maxAttempts 1，serialized）、
  `paper.confirm`（14，2，serialized）；worker 心跳能力已包含二者。
- **预览**：`deliverChat` 对 paper.* 直接发结果文本给 `payload.from_user`；
  成功时把 `result.paper_id` 写 `paper_sessions`（每用户最近一份卷）。
- **确认**：同一用户有 session 时，「入库」「第N题没错」「布丁的/奶茶的」→ `paper.confirm`；
  worker 用 `confirm_paper()` 改 `is_wrong`/归属/原图迁移，`status=ready`。
- **vision**：`CIJIAN_PAPERS_VISION_MODEL=deepseek/deepseek-flash` 实测可读多页试卷
  （correctly 识别姓名/年级/单元/错题）；GLM 周额度打满时 deepseek 不受影响。
- 仍待：出卷第 4 步（参数解析 + A4 模板 + Chrome PDF + 企微文件直发）、paper.query。

## 已落地（2026-11-21 照片自动分流 + 口算打卡）

- **不再需要「收卷」**：每张图入 `photo_batches`（due_at = 最后一张 +45s）；
  `createPhotoBatchLoop`（index.ts，5s tick）到期 → 下载 `files`（1h TTL）→
  `paper.ingest`（`silent_other: true`）。「收卷」保留为立即处理的后门。
- **vision 一次调用同时分类 + 切题**：`kind = exam | oral | other`。
  - `oral`：口算题卡，**逐题验算孩子写的答案**（不依赖红叉），tags 是错误类型
    （进位/退位/口诀/除法/混合）；合成卷实测：12 题准确找出 3 道错（45÷9=6、
    36+27=62、54÷6=8），归属「奶茶」。
  - `other`：本地删卷删图、服务器中转即删、**不回微信**（安静）。
- **确认词**：「收 / 收吧 / 收了 / 确认 / 入库」→ 入库；「不收 / 不要 / 丢掉 / 算了」
  → `paper.confirm {discard:true}` 删卷删原图并清 session；仍有「第N题没错」「奶茶的」。
- **口算自动打卡**：`paper.confirm` 成功且 `kind=oral` → agent 调
  `POST /api/agents/checkin/manual`（`{project_name:"每日口算", child:"奶茶"}`；
  服务端按名+孩子找 `media_type=none` 项目，`manualCheckin` 当日幂等）→
  回复「… 口算打卡成功（奶茶 · 11-21）」或「今天已经打过口算卡了」；打卡失败不推翻入库，
  回复里给出补救说法。
- 新增 api 表 `photo_batches`；papers 表新增 `kind`（老库 `ALTER` 自动补，默认 exam）。
- 测试：api 152、agent 132 全绿（含批次到期/下载失败释放/口算确认打卡/丢弃删卷）。

## 坑：扫描器认领 vs 微信任务 staging 竞态（2026-11-21 实测）

`paper.ingest` 原来先建 `papers/inbox/<pp_id>/` 再下载照片、最后建卷行；
但 `PapersWatcher._reconcile` 每 30 秒会把「有目录没行」的 `pp_*` 目录当成残留认领，
抢先插入同一 `paper.id`，worker 随后 `create_paper` 撞 `UNIQUE constraint failed: papers.id`。
**修法**：先建卷行、再建目录/下图（扫描器看到 ingesting 行就跳过）；下载失败删行+删目录。
回归测试 `test_paper_row_created_before_download` 固定这个顺序。

## 纠错双向（2026-11-21）

- 「第N题没错」→ `wrong_off`（is_wrong=0）；「第N题错了 / 算错了」→ `wrong_on`（is_wrong=1）；
  两者都会把该题从 `uncertain` 移除，并重算 wrong。
- 实测：84 题口算里第 21 题不确定，确认「收」后其余 8 题如实入库，口算打卡成功。

## 口算误分类导致漏打卡（2026-11-22）

**症状**：11-21 奶茶的「三上口算练习（12）」发图 → 预览说「回『收』入库」→ 回「收」后
只回复「记好了：…全对」，没有「口算打卡成功」；`checkin_records` 里当天只有布丁，没有奶茶。

**根因**：vision 把 75 道纯算式的口算卡判成 `kind=exam`（可能被姓名栏/页眉误导）。
`paper.confirm` 只在 `kind=oral` 时调 `POST /api/agents/checkin/manual`，exam 分支只入库，
所以不报错、也不打卡。

**修复**：
- prompt `paper-ingest.md`：标题含「口算/口算练习/计算练习/速算」→ `oral`，有卷头也算；
  ≥20 题、≥85% 是 `calc` → `oral`。
- `parse_payload()` 兜底：标题含口算/计算练习 → `oral`；标题含单元/期中/期末/测试/试卷
  → `exam`（口算词优先）；无明确标题时 ≥20 题且 ≥85% 是 `calc` → `oral`；
  `answered_count` 仍保留（用于「还没做」判定）。
- API 确认词补 `存 / 存吧 / 存了 / 保存 / 保存吧`（用户口述「存」也能确认）。
- 数据修复：补录 `2026-11-21` 奶茶 `每日口算`（`cr_fcf0f38c411c053c`）；
  本地 `pp_21e5dd5b2a57fd3c` 的 `kind/stats.kind` 从 `exam` 改为 `oral`。

**预防**：口算卡的「标题」比题型更可靠；只靠模型分类会偶发误判，必须有确定性兜底。
排查时先看 `papers.kind` 和 `paper.confirm` result 的 `kind`，没有 `checkin` 字段基本就是走了 exam。

## 微信意图路由：登记表 + chat 工具兜底（2026-11-23）

- **路由登记表**（api `routes/intents.ts`）：七条文本意图集中声明、顺序即优先级——
  `paper.ingest`（收卷）→ `paper.confirm`（收/不收/第N题/算式）→ `paper.query`（错题查询）
  → `paper.sheet`（出复习卷）→ `paper.typeset`（排 PDF）→ `daily.feedback`（每日看见）
  → `outing.feedback`（出门）；都不中才落 `chat.reply`。新增意图 = 加一行 + 原句回归测试；
  测试固定了顺序。
- **chat 工具兜底**（agent `mcp_server.py`）：`paper_wrongs`（本地 papers.db 直读，
  与 paper.query 同文案）与 `paper_review_sheet`（POST 能力面 `/api/assistant/cap/papers/sheet`
  → 入队 paper.sheet，避免在 chat 里嵌套 opencode）。提示词硬规则：问错题必须先调工具、
  不许拿打卡记录编（2026-11-23 实测「汇总下最近布丁错的题」没命中正则，chat 编了
  「具体哪几道没记」——现在正则命中走快路，漏了也有工具兜底）。
- 原则：**命令走确定性规则，问题走工具**；破坏性操作（收/丢弃/纠错）永不交给模型。

## 复习单原文排版 PDF（2026-12-13）

- **目标**：把家长发来的完整复习单文字**逐字**排成多页 A4 PDF，只做分行/分页/字号/间距，
  不改写、不增删、不改标点。字号 11.5pt、硬下限 10.5pt——装不下就多分页，宁可不缩字号。
- **正文来源**：api `parsePaperTypeset` 只切指令、绝不 normalize 正文；`resolveTypesetBody`
  优先用同一条消息里的正文，只发「排成 PDF」时取最近 30 分钟入站原文（跳过指令本身）。
- **排版核心**（agent `papers/typeset.py`）：行首正则分标题/大题/题号/小项 → 成块且
  `break-inside: avoid`；填空下划线与空括号包 `.nowrap` span；@page 页脚页码；Chrome
  headless 出 PDF；HTMLParser 抽 `.ln` 文本与原行数组严格比对（逐字校验）；浏览器量横向
  溢出/超页高块，拿不到 Chrome 时退回保守估算。
- **交付**：工具 `paper_typeset` → `/api/assistant/cap/papers/typeset` 入队；agent 直传
  `/api/agents/ai/papers/typeset/:id/content?to=&filename=`，api 按自定义文件名发企微
  `sendFile`（不落服务器盘）。回执固定报文件名、总页数、有无内容溢出。
- 测试：`tests/test_papers_typeset.py` + api `test/paper.test.ts`（指令切割、正文回看窗口、
  文件名校验、意图顺序）。

## 错题闭环：答案留存 + 复习卷 + 提醒 + 看见（2026-11-23）

- **答案留存**：`questions.child_answer`（孩子最终作答原文，≤120 字；应用题存答句结论，
  不存整篇过程）。正确答案不存——查答案时纯算式用 `papers/calc.py` 确定性求值，
  复习卷的答案键在出卷时算好存 `sheets.spec`。
- **跨卷聚合**：`wrong_items`（UNIQUE(孩子, 归一题干)，`norm_stem` 取等号左边）——
  `confirm_paper` 时 upsert，同卷重复 confirm 不重复计数（last_paper_id）；
  同时带入 `questions.difficulty`（1-5，历史缺失为空）、`review_count` 记录复习卷判分次数。
  历史卷用 `python3 -m cijian_agent.papers.backfill` 回填题型与难度（幂等，先 --dry-run）。
- **复习卷**（`paper.sheet`）：**PDF 固定一页 A4，题量由一页容量决定**——正文 13pt、
  作答线不动；按题干字数估行数（题干行 + 作答线 + 间距），265mm 内容高扣卷头后成对选
  「原题+变式」，装不下从优先级最低的一对起整对少出。时间窗配额（1 周 10、两周 20，
  口算 4 题算 1 题，一对按 2×权重）只当上限；估算在调模型前，变式只为选中的原题生成。
  渲染后数 PDF 页数，超过一页就去掉末尾一对重新编号重排；只剩一对仍超页则回失败提示，
  不发 PDF、不写 sheets 行。选题（mastery<2，错得多/久没碰优先）→ LLM 出同结构变式+答案
  → A4 HTML → Chrome PDF → `POST /api/agents/papers/sheets/:id/content` 内存直传 →
  企微 `sendFile`。卷首印 `复习卷 #<id8>`；**PDF 不落服务器盘**（隐私铁律）。
- **回传判分**：识别时标题里的 #id8 关联 sheets 并直接用卷子归属（attribution=sheet）；
  回「收」→ `apply_review_result`：原题+变式全对 mastery+1（D+3、D+7，满 2 毕业），
  有错 mastery=0、wrong_times+1、明天再来。
- **提醒**（2026-11-27 改版）：schedule `sch_paper_review` 每天 19:00 → agent 巡检到期 →
  按「到期 → 逾期越久 → wrong_times 多 → 难度高 → review_count/mastery 少 → 上次错误早」
  挑 3-5 道（到期不足 3 道用最近到期的补），**直接推题干文字**，家长让小朋友纸上/口头做，
  不用拍照；无到期空文本不打扰。api 按企微 2048 字节分片发送，防止长题干截断。
  「布丁复习」仍走 `paper.sheet` 出 PDF 复习卷，原能力不变。
- **看见联动**：`shine.daily` 输入附加 `papers`（近 3 天错题摘要+到期数），提示词允许
  挑**一条**具体说（如「小数除法又错两道，都是商的小数点」）。2026-11-27 起再附
  `papers.progress`：近 14 天每份卷 total/wrong/正确率 + 近 7 天 vs 上一 7 天按 tag 的错题数
  （improved/persistent/new）+ 错题样本与 AI 复杂度。难度不用卷面年级/单元/卷名代理：
  `paper-ingest` 提示词按题目复杂度给每题 `difficulty` 1-5（存 `questions.difficulty`），
  每日看见再比较近/上一窗口错题的复杂度讲变化。近 14 天没有 ready 卷时不输出该字段，
  提示词不提试卷。
- 测试：agent 245（calc/norm/answer/聚合/复习卷/回写/提醒/看见上下文）、api 192。

## paper.query：微信一句话查错题（2026-11-23）

- api `parsePaperQuery`（确定性，不走模型）：必须同时含「错题/错了什么」+ 查询语气词，
  解析孩子（布丁/奶茶，可空=全部）与时间窗（本周 7 / 本月 30 / 全部 3650）→
  `paper.query` 任务（不串行，WAL 读不阻塞 ingest）。
- agent `papers/query.py`：查 `status=ready` 且 `COALESCE(shot_at,created_at)` 在窗内的卷，
  按卷列「第N题 算式」（≤8 题/卷），附标签统计 top4；无指定孩子分孩子两段。
- 文案示例（真实数据）：`布丁近 7 天错题：5 份材料错 17 题。\n- 11/23 计算练习（6）75 题错 3：…`
- 注意：**只算 status=ready**——preview（没回「收」）不计入；时间窗用 shot_at 不是建卷时间。

## vision 偶发空输出 + 失败话术不可懂 + 追问连锁失败（2026-11-23）

**症状**：爸爸 19:48 发布丁口算照片 → 回「这次没认成。照片我先留一会儿，重新发一次再回『收卷』。」
→ 爸爸问「什么叫没认成？」→ 该回复也失败（「这次没想好」）。三连差评。

**根因**（三个独立问题，一次暴露）：
1. **vision 偶发空输出**：deepseek-flash 返回合法 JSON 但 `questions` 为空 →
   `IngestError("没有识别到题目")`；`paper.ingest` maxAttempts=1 无重试，一次抽风即终败。
   同一张照片重跑 20 秒出全量结果（75 题、五年级计算练习（6）、printed_grade=5 自动归属布丁）。
2. **失败话术**：「没认成」不是人话；且指引错误——旧照片已被消费，回「收卷」取不到，
   正确动作就是重发照片（45s 自动分流，无需收卷）。
3. **chat 看图后缀 bug（真 bug，83726c5 起必挂）**：`_fetch_chat_image` 把文件写在
   **无扩展名**的 `ai/tmp/chat-<file_id>`，返回的却是 `with_suffix('.jpg')` 的**不存在路径**，
   opencode 报 `File not found`，带图对话全挂。追问「什么意思」正好带了 recent 图 → 连锁失败。

**修复**：
- worker `_fetch_chat_image`：落盘后 `dest.replace(dest.name + ext)` 改名成带扩展名真实路径；
  回归测试 `ChatImageFetchTest` 固定「返回路径必须存在」。
- api `paper.ingest` maxAttempts 1→2（失败不 cleanup 中转文件，1h TTL 内重试可再取）。
- 失败话术改为「这张照片我没认出来。重新发一次这张照片就行（不用回『收卷』）…」。
- 顺手修 `test_dev_commits.py` 固定日期腐烂（2026-11-16/18 + days=7，11-23 越界）→ 改相对时间。

**预防**：runner 不落盘模型原始输出，排障复现用
`python3 - <<'EOF'` 直调 `runner.run`（同 prompt 同图）抓 RAW；
文件路径类 bug 的回归测试必须断言「返回的路径真实存在」，不能只比字符串。

## 口算预览三连坑：追问归属 / 虚题号 / 「没看清对错」（2026-11-22）

**症状**：太太拍口算并说明「3年级」，回复却是「归属未定 + 第 4、25、59… 题没看清对错
+ 这是谁的口算？」三处都糟心。

**根因**（三个独立问题）：
1. **随图文字从未进入管线**：photo_batches → `paper.ingest` payload 只带 `media`，
   微信里打的「3年级口算」落在 `wecom_messages` 就没了；归属只认卷面姓名/印刷年级。
2. **题号是模型自编的**：prompt 允许「页面没有题号就自编连续题号」，预览却拿虚号
   问家长「第 59 题」，口算卡上没号，家长无从对起。
3. **模板措辞含混**：`wrong=null` 在口算场景=认不出孩子写的答案（验算不了），
   「没看清对错」说不清是认不出答案还是判不了；且 wrong=0 就说「全对」，
   无视 uncertain，误导家长。

**修复**：
- api：`recentPaperNotes`（第一张照片前 1 分钟内、未消费的入站文本）→ payload.note，
  `bindPaperNotes` 绑 task 防重复带走；手动「收卷」同样带。
- agent `match_child(header, note)`：卷面名 → note 里的孩子名 → 印刷年级 → note 年级
  （「三年级」「3年级」「三上」）→ asked；attribution 新值 `note`/`note_grade`。
- 口算预览：不确定题与错题都列**「第N题 算式」明细**（错题 ≤10、不确定 ≤6，超了「等 N 题」），
  序号是后续「第N题错了」沟通的锚点、算式帮家长在纸面上定位——单位比较题
  （2千克○2200克）也能用题号纠错；有认不出的题时不说「全对」。
- 确认回路支持**按算式纠错**：api 解析 `wrong_{on,off}_stems`（「45÷9错了」「36+27=5 不对」），
  agent `_norm_expr` 等号左边归一后对题；对不上的在回复里点名「没找到 X 这几题」。
- prompt：printed_grade 放开「三上/四下/五年级上册」。

**预防**：给家长的每句话术里的「指代」必须能在纸面上定位（题号+算式并列），
且建议的回复格式必须真的有解析路径——否则话术就是空头支票。
错题不能只给标签统计（「小数点×2」），必须列到题。
归属线索优先级：卷面 > 家长嘴里的名字 > 卷面年级 > 家长嘴里的年级。

**补丁（同日晚）**：首版只报算式原文不报题号，家长反馈两件事——① 单位比较题
（2千克○2200克）没法按算式回复；② 错题只报标签统计，不知道错的是哪题。
定稿格式：错题和不确定题都「第N题 算式」并列，回复建议用题号形式（任何题型都能解析）。
另注意部署竞态：18:39 发的照片被 17:26 的旧进程处理，18:45 重启才生效——
判断「fix 没生效」先查 `papers.created_at` 和进程启动时间谁先谁后。

## 口算「还没做」防谎报（2026-11-21）

- vision 对 `kind=oral` 额外输出 `answered_count`（真写了答案的题数，空着/只有印刷体不算）。
- agent 判定：`未作答 ≥ 80%` → 视为整页/大部分没做 → **删临时卷、不建错题、不打卡**，
  回「这张口算还没做…」或「还没做完（84 题里只写了 5 题），做完拍给我…」。
- `answered_count` 缺失/非法 → 不触发（宁可照常判，避免误伤）；试卷不受影响（空白=错）。
- 真实视觉实测：空白 12 题 → 「还没做」；只写 2 题 → 「还没做完（12 题里只写了 2 题）」，
  均未建卷、未生成打卡记录。

## 坑与决策

- `papers.child_id` 必须可空：第 1 步建卷时归属未知（docs/17 已同步，别照抄 v1 的 NOT NULL）。
- sqlite 连接 `check_same_thread=False`：watcher 在主线程构造、后台线程使用。
- 分组关闭按**墙钟 last_seen**，不按图片 mtime——否则老照片（拍摄时间早）会一页一份卷。
- 免费额度坑见 `gotcha-opencode-free-quota`；识别模型走付费档（每卷几分钱）。

## 下一步（docs/17 §11）

2. ingest worker + vision prompt + 归属规则（姓名 → 印刷年级唯一匹配 → 问一句）
3. api：微信图意图分流 + ≤1h 中转 + 企微文件消息直发（发完即删）
4. 出卷：参数解析 + A4 模板 + headless Chrome PDF + 交付
5. paper.query + 微信剧本联调；6. 按 DoD §10 验收
