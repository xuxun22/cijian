# 17 · 错题本（习题整理）设计

> 状态：设计定稿（2026-11-20，三个关键决策已由爸爸确认） · 依赖：docs/13/14 任务平面、docs/10 checkin 扫描模式、docs/08? 打印不涉及
> 铁律约束见 llmwiki `pages/privacy-iron-law.md`。

## 1. 目标与约束

把小朋友的试卷（特别是错题）收集、识别、整理，按需生成复习卷（原题重组 / AI 变式），
全程微信交互。

**第一约束（隐私铁律，已细化）**：服务器只是缓存/通道——短期（≤7 天）存在可以，
判据是「**随时删除腾讯云主机，数据不丢失**」。真相源 = Mac mini。

已确认的三个决策：
1. 微信直接发图可用（图片字节短途过服务器，转发后即删，兜底 sweeper ≤1h）；
2. 复习卷 PDF 经**企微文件消息**直发（服务器作为发送通道，**即发即删**）；
3. 识别/变式调用外部大模型 API（图片发给模型服务商处理）。

## 2. 总体架构

```
投卷（三入口）
  a. 微信发图 ──► 企微回调(服务器) ──内存/≤1h TTL──► 任务 payload 带签名 URL
  b. AirDrop → Mac mini papers-inbox（checkin 扫描模式，零上云）
  c. 二期：本地 Web 上传（零上云）
                    │
                    ▼
        ai_task: paper.ingest（Mac mini worker）
        vision 读卷头 → 自动归属 → 切题判错 → 微信预览 → 确认
                    │
                    ▼
        Mac mini 本地 SQLite（错题库，唯一真相源）
        原卷图：<state>/papers/<child>/<yyyy-mm>/<paper_id>/*.jpg（永久）
                    │
     ┌──────────────┴──────────────┐
     ▼                             ▼
ai_task: paper.query        ai_task: paper.sheet（出卷）
（微信问：多少错题…）        参数解析 → 选题（原题/变式）→ HTML 模板
                             → chrome --headless --print-to-pdf
                             → PDF 存 Mac mini + 上传服务器(即发即删)
                             → 企微文件消息直发 → 微信收到 PDF
```

## 3. 儿童建模（年级自动成长）

表 `children`（agent 本地）：

```sql
CREATE TABLE children (
  id         TEXT PRIMARY KEY,            -- ch_…
  name       TEXT NOT NULL,               -- 卷面手写姓名的匹配目标（可多个，逗号分隔）
  nicknames  TEXT NOT NULL DEFAULT '',    -- 布丁/奶茶/英文名等口语称呼
  entry_year INTEGER NOT NULL             -- 入学年份（一年级那年的 9 月所在公历年）
);
-- 种子：布丁 entry_year=2022（本学年 5 年级）；奶茶 entry_year=2024（3 年级）
```

年级 = `school_year(today) - entry_year + 1`；`school_year`：9 月 1 日前算上一学年
（2026-11 → 2026 学年 → 布丁 5、奶茶 3；2027-09-01 起自动 6、4）。**永不手工改。**

**自动归属（能不问就不问）**：
1. 卷头手写姓名 → 精确/模糊匹配 name/nicknames → 直接归属；
2. 卷面印刷年级+科目 → 对当前学年各孩子年级做唯一匹配 → 直接归属；
3. 都失败 → 微信问（附识别出的卷头文字），回「布丁的」即入。

## 4. 数据模型（Mac mini 本地 SQLite，`<state>/papers/papers.db`）

```sql
CREATE TABLE papers (
  id         TEXT PRIMARY KEY,           -- pp_…
  child_id   TEXT REFERENCES children(id), -- 识别/归属前为 NULL（第 1 步只建卷）
  subject    TEXT NOT NULL,              -- math | chinese | english
  source     TEXT,                       -- 卷头识别的卷名原文
  unit_no    INTEGER,                    -- 归一单元号（第4单元→4；期中/期末/专项→NULL）
  grade_hint INTEGER,                    -- 卷面印刷年级（归属用，非真相）
  shot_at    TEXT,                       -- 拍摄/投递时间
  status     TEXT NOT NULL DEFAULT 'ingesting',  -- ingesting|preview|ready|failed|discarded
  stats      TEXT,                       -- JSON：{total, wrong}
  files_dir  TEXT NOT NULL DEFAULT '',   -- 原图目录（inbox 分组 → 归属后迁 originals）
  created_at TEXT NOT NULL
);

CREATE TABLE questions (
  id          TEXT PRIMARY KEY,          -- q_…
  paper_id    TEXT NOT NULL REFERENCES papers(id),
  child_id    TEXT NOT NULL,
  subject     TEXT NOT NULL,
  q_no        INTEGER NOT NULL,
  stem        TEXT NOT NULL,             -- 题干（识别文本）
  q_type      TEXT,                      -- choice|fill|calc|word|geometry|reading|…
  tags        TEXT,                      -- JSON：知识点粗标 ["分数加减","约分"]
  difficulty  INTEGER,                   -- AI 按题目复杂度评 1-5（不看年级/单元；2026-11-27）
  is_wrong    INTEGER NOT NULL DEFAULT 0,
  wrong_count INTEGER NOT NULL DEFAULT 1, -- 同题去重后累计（二期）
  mastery     INTEGER NOT NULL DEFAULT 0, -- 0 未掌握 | 1 复习过 | 2 已毕业（二期）
  page_no     INTEGER, page_ref TEXT,    -- 原卷图定位（一期整页缩略卡用）
  child_answer TEXT NOT NULL DEFAULT '', -- 孩子最终作答原文（口算得数/答句结论；2026-11-23）
  created_at  TEXT NOT NULL,
  UNIQUE(paper_id, q_no)                 -- 幂等：重识别不重入库
);

-- 跨卷聚合错题本（复习闭环真相源；2026-11-23）：UNIQUE(孩子, 归一题干)
CREATE TABLE wrong_items (
  id, child_id, subject, stem_norm, stem, tags, child_answer,
  difficulty,                            -- 从 questions.difficulty 带入（1-5，历史缺失为空）
  wrong_times, mastery,                  -- 0 未掌握 | 1 复习中 | 2 毕业
  review_count,                          -- 复习卷判分回写次数（纸上/口头完成系统感知不到）
  last_paper_id, last_wrong_at,          -- 同卷重复 confirm 不重复计数
  next_review_at,                        -- 艾宾浩斯：D+1/D+3/D+7 → 毕业
  created_at, updated_at,
  UNIQUE(child_id, stem_norm)
);

CREATE TABLE sheets (
  id          TEXT PRIMARY KEY,          -- sh_…
  child_id    TEXT NOT NULL,
  subject     TEXT NOT NULL,
  spec        TEXT NOT NULL,             -- JSON：items[]{no,stem,answer,kind:original|variant,wrong_item_id}
  question_ids TEXT NOT NULL,            -- JSON：来源 wrong_item id 列表
  pdf_path    TEXT NOT NULL,             -- Mac mini 本地路径
  sent_at     TEXT,                      -- 企微文件消息发送时间
  created_at  TEXT NOT NULL
);
```

## 5. 任务契约（走现有 ai_tasks 平面，worker 新增三类）

> 微信文本意图由 `routes/intents.ts` 登记表按序分发（收卷 → 确认/纠错 → 查询 → 出卷 →
> 每日看见 → 出门），都不中才落 `chat.reply`；chat 侧另有 `paper_wrongs` /
> `paper_review_sheet` 两个 MCP 工具兜底（规则漏掉的错题问题由模型调工具，不许编）。

### 入口（已实现，2026-11-20 第 3 步；2026-11-21 自动分流）

**自动分流（默认）**：微信发照片后不再需要「收卷」——服务器把照片挂进 `photo_batches`，
最后一张后**静默 45 秒**，把这一批下载成一份材料（`files` 中转，TTL 1h），入队 `paper.ingest`。
vision 先分类 `kind = exam | oral | other`：

- `oral`（口算题卡，逐题验算答案）→ 回预览「这是奶茶的口算：12 题错 3——…」；
- `exam`（有卷头/题号/题型混合）→ 回现有试卷预览；
- `other` → **安静不处理**（本地/服务器临时副本都清掉）。

**确认**：回「收 / 存 / 收吧 / 入库 / 保存」→ 入库；回「不收」→ 删除；
「第2题没错」→ 纠错；「奶茶的」→ 补归属。
**口算确认后自动打当天「每日口算」卡**（项目 `cp_math` 布丁 / `cp_math_nc` 奶茶，
`media_type=none`），并回复「口算打卡成功（奶茶 · 11-21）」或「今天已经打过口算卡了」。

> **2026-11-22 漏打卡复盘**：vision 把「三上口算练习（12）」误判成 `exam`，
> 确认后只入库、不走打卡分支。现在加两道兜底：① prompt 明确「标题含口算/计算练习，
> 即使有姓名栏/得分格也算 oral」；② `parse_payload` 按卷头纠正分类：标题含口算/计算练习
> → `oral`；标题含单元/期中/期末/测试/试卷 → `exam`（口算词优先）；无明确标题时
> ≥20 题且 ≥85% 是 `calc` → `oral`。2026-11-21 奶茶漏掉的打卡
> 已补录（`cr_fcf0f38c411c053c`）；「存」也补进确认词。

手动路径仍保留：回「收卷」可立即处理最近 15 分钟照片（跳过 45 秒等待）。

### paper.ingest
```
payload: { source: "wecom"|"wecom-auto", from_user, requester,
           silent_other: true,              # 自动分流时 other 不回消息
           note?: "随图文字",                # 第一张照片前 1 分钟内同一用户的文本（归属线索）
           media: [{file_id}…] }            # file_id = api files 表（1h 中转）
worker:  下载图 → 本地 inbox 分组 → vision（deepseek/deepseek-flash）
         → kind 分类 → 归属/切题判错 → 写 papers(kind, status=preview)
result:  { ok, kind, paper_id, child_id, subject, unit, total, wrong,
           attribution: "name|note|grade|note_grade|asked", text: 微信预览文案 }
```
- 归属顺序：卷面姓名 → 随图文字里的孩子名（「奶茶的」）→ 印刷年级唯一匹配 →
  随图文字里的年级唯一匹配（「三年级口算」「三上」）→ 问一句。家长嘴里的年级
  就是归属线索，别浪费（2026-11-22 太太说明了「3年级」还被追问是谁的）。
- 预览文案格式（微信）：试卷 `奶茶 · 3年级数学 · 第4单元：6 题错 2——…`，
  口算 `这是奶茶的口算：12 题错 3——口诀×2、除法×2。`，后面接错题分块。
- 错题**分块**（试卷/口算共用）：每题一块、块间空一行，
  `第 N 题 题目 · 写了 X · 正确答案 Y`；没写答案写「没写」，没有正确答案就只列题目/孩子作答。
  超过 10 题或 1500 字节写「还有 N 题」（企微单条 2048 字节，预览不分片）。
- 正确答案来源：口算/纯算式一律本地 `eval_calc` 重算（模型算术不可靠）；
  选择/填空/应用题靠识别模型给（拿不准留空，旧卷没有这个字段）。
- 标签统计（小数点×2）保留在汇总行，但不能代替明细：家长要对着卷子讲题。
- 口算不确定题（认不出孩子写的答案）：**「第N题 算式」并列**——口算卡常不印题号，
  序号+算式互为锚点（序号供后续「第N题错了」沟通，算式帮家长在卷面上定位），
  单位比较题（2千克○2200克）也能用题号纠错；有认不出的题时不说「全对」，
  改说「N 题里认出的 M 题全对」。

### paper.confirm
```
payload: { from_user, paper_id, discard?: true, wrong_off: [2], child_name: "奶茶",
           wrong_off_stems: ["54÷6"],     # 按算式指题（口算卡没印刷题号）
           wrong_on_stems: ["45÷9"] }     # 「45÷9错了」「36+27=5 不对」
worker:  discard → 删本地卷与原图；wrong_off → 对应题 is_wrong=0；child_name → 归属并迁移原图；
          算式按「等号左边归一」对题（45÷9 / 45÷9= / 45÷9=5 都算同一题）；
         归属仍未知 → 回一句追问（不落 ready）；否则 status=ready。
         kind=oral 且确认成功 → 调 api 手动打卡「每日口算」（当日幂等），回复打卡结果。
result:  { ok, paper_id, kind, child_name, total, wrong, checkin?, text: 「记好了… 口算打卡成功」 }
```

### paper.sheet（出复习卷，2026-11-23 落地；2026-12-09 改一页 A4）
```
payload: { from_user, child?: "布丁"|"奶茶"|"", days?: 7 }
         # api 确定性解析（parsePaperSheet）：「出复习卷」「布丁复习」「复习错题」
         # days = 复习时间窗：默认 7（10 题配额）；两周 14（20 题）；本月 30（封顶 20）
worker:  wrong_items 选题（mastery<2，错得多/久没碰优先）
         → 题量以「一页 A4 装得下几对原题+变式」为准：13pt 正文、作答线不动；
           按题干字数估行数（题干行 + 作答线 + 间距），265mm 内容高扣卷头后成对选，
           装不下从优先级最低的一对起整对少出
         → 时间窗配额（TYPE_WEIGHT：口算 4 题=1 题、应用题/英语阅读 1 题=1 题，
           一对按 2×权重）只当上限；封顶 20 原题。估算在调模型之前，只为选中的原题生成变式
         → LLM 生成同结构变式 + 全部正确答案（prompt paper-sheet.md，严格 JSON）
         → A4 HTML（原题/变式标签+答题空位；卷首印「复习卷 #<id8>」）→ Chrome headless PDF
         → 渲染后数 PDF 页数；超过一页就去掉末尾一对、重新编号重排，直到一页；
           只剩一对仍装不下（超长题干）→ 回失败提示，不发 PDF、不写 sheets 行
         → 定稿后才写 sheets 行 → POST /api/agents/papers/sheets/:id/content?to=<user>
           （内存直传，服务器不落盘）
         → api 企微文件消息直发（sendFile，复用 media/upload type=file）
result:  { ok, sheet_id, count, text: 「布丁的复习卷好了（一张 A4）：4 道原题 + 4 道变式，
           共 8 道，PDF 已发你。这一页装不下，少出了 2 对题，下次再出。」 }
备注：sheets.spec 存每题 {no, stem, answer, kind: original|variant, wrong_item_id}——
      answer 是出卷时算好的答案键（不回填 questions），判分与变式都用它；
      孩子做完拍照回传，卷首 #id8 自动关联，回「收」后按错题回写 mastery。
```

### paper.typeset（复习单原文排版 PDF，2026-12-13）
```
payload: { from_user, text, filename? }
         # 意图解析在 api（parsePaperTypeset）：「排成 PDF」「把这段排成多页 A4」
         # 正文优先取同一条消息；只发指令时取最近 30 分钟入站原文，模型不转写
worker:  逐行分类（标题/大题/题号/小项/正文）→ block 内尽量不跨页
         → 填空下划线与括号占位包不可断 span
         → A4 HTML（@page 页码）→ Chrome headless PDF
         → 逐字校验：HTML .ln 文本必须与原文行数组完全一致，否则报失败
         → 数 PDF 页数 + 浏览器量横向/超页高溢出（拿不到浏览器就保守估算）
         → POST /api/agents/ai/papers/typeset/:id/content?to=&filename=
result:  { ok, id, filename, pages, overflow, overflow_details, font_pt, line_count,
           text: 「排好了：<文件名>，共 N 页，没有内容溢出。」 }
备注：    字号 11.5pt、硬下限 10.5pt；装不下多分页，绝不缩字号或删字。
          极端超宽下划线不截断，明确报「横向溢出」，PDF 照原文生成。
```

### paper.review（每日复习提醒，2026-11-23；2026-11-27 改直接推题干）
```
schedule: 每天 19:00（sch_paper_review）→ agent 巡检本地 wrong_items
worker:   mastery<2 且 next_review_at <= 今天的题（D+1/D+3/D+7）；
          按「到期 → 逾期越久 → wrong_times 多 → 难度高 → review_count/mastery 少 →
          last_wrong_at 早」排序，取 3-5 道；到期不足 3 道用最近到期的题补足。
          无到期 → text 为空不打扰。
交付:     直接推题干文字（纸上/口头做，不用拍照），api 按企业微信 2048 字节分片广播家长。
文案:     「布丁 3 道：\n1. 45÷9=\n2. …\n想单独要 PDF 复习卷，回「布丁复习」。」
备注:     手动出 PDF 复习卷仍走 paper.sheet，能力与文案不变。
```

### paper.query
```
payload: { from_user, child?: "布丁"|"奶茶"|"", days?: 7 }
         # 意图在 api 侧确定性解析（parsePaperQuery），不经过模型：
         # 「布丁这周错了什么」「奶茶有多少错题」「所有的错题」
         # 时间词：本周/近7天→7；本月/近30天→30；全部/历史→3650
worker:  本地查 papers.db：status=ready 且 COALESCE(shot_at,created_at) 在窗口内
         → 按卷列错题（第N题 算式，单卷 ≤8 题，超了「等 N 题」）+ 标签统计 top4
result:  { ok, text, child, days }   # 指定孩子一段；不指定则每个孩子一段
```

## 6. 识别设计（vision prompt 要点）

- 输入：一卷全部页图（`--file` 逐页）；输出**严格 JSON**（禁 markdown 围栏）：
  ```json
  { "header": {"name":"奶茶","printed_grade":3,"subject":"数学","title":"第四单元测试","unit":4},
    "questions": [{"no":1,"stem":"…","type":"fill","tags":["时间单位"],"difficulty":3,"answer":"…","wrong":true,"page":1}] }
  ```
- `difficulty`：每道题按**题目本身复杂度**评 1-5（步骤数、运算/概念数量、是否需要转化或多步推理、
  文字题条件多少）；1=一步口算，3=两步混合，5=多步应用题/综合推理。**不用年级/单元/卷名推断，
  不因孩子做错调高**；判断不了填 null。每日看见用它比较错题难度变化。
- `answer`：孩子最终作答原文（口算得数/填空内容/答句结论，≤120 字）；纯算式题的 `wrong:null`
  在 parse 阶段用本地确定性求值兜底（calc.py，不调模型）。
- 判错依据：红叉/红圈/扣分痕迹/订正痕迹；不确定 → `wrong:null` → 预览里列出让家长定。
- **口算「还没做」判定**：vision 额外输出 `answered_count`（孩子实际写了答案的题数）。
  未作答 ≥80% → 视为整页/大部分没做：删本地临时卷、不建错题、不打卡，回
  「这张口算还没做（或：还没做完，N 题里只写了 M 题），做完拍给我…」。
  `answered_count` 缺失时不触发（避免误判）；试卷不适用，空白题仍算错。
- 单元归一：`第X单元|Unit X` → X；期中/期末/专项/模拟 → null（靠题目标签）。
- 解析失败/字段非法 → 整卷 failed + 微信说明，不静默丢。
- 幂等：`UNIQUE(paper_id, q_no)`；重识别 = 覆盖式更新。

## 7. 出卷与排版

- 参数记忆：出卷偏好（默认 mode、默认题量）写 preferences（家庭 wiki 记忆层）。
- **变式题**：prompt 给原题（题干+标签+答案若有）→ 同知识点同结构新题；卷面标注
  「本题 AI 生成，请家长过目」；页脚列变式题的原题来源。
- 排版模板（HTML → A4 print CSS）：卷头（`{child}{subject}复习卷 · {范围} · 日期` +
  姓名栏 `____`），题目流式，按题型留作答区（选择 1 行/计算 3 行/应用 6 行/画图留白框），
  页脚页码 + 来源标注。**图题一期 = 题干文本 + 所在原页缩略图卡**（保真不重排）；
  三期 bbox 精裁。
- PDF：`chrome --headless --print-to-pdf`（Mac mini 本地，零外部依赖）。

## 8. 交付（企微文件消息，即发即删）

1. worker 把 PDF `POST /api/agents/papers/delivery`（X-Agent-Key，服务器临时文件，
   不进公开存储目录）；
2. 服务器调企微素材上传接口得 `media_id` → 发送**文件类型应用消息**给 requester；
3. 发送成功/失败都**立即删除**该临时文件；sweeper 兜底（≤1h）；
4. worker 记 `sheets.sent_at`。发送失败 → 微信文本兜底：「卷好了但在发送上失败了，
   已存 Mac mini `<path>`」。

删服务器不丢数据的验证：PDF 本体 + sheets 记录都在 Mac mini，随时可重发。

## 9. 分期

- **一期 MVP（约 4~5 天）**：微信发图入口 + AirDrop inbox、ingest/归属/预览/纠错、
  本地库、出卷（原题+变式）、chrome PDF、企微文件直发、paper.query。
- **二期（3~4 天）**：本地错题本 Web UI（家庭 Wi-Fi/Tailscale：浏览/修题/可视化出卷）、
  重做判定闭环（mastery 流转）、复习提醒（reminders + 艾宾浩斯）、同题去重（wrong_count）。
  ✅ 2026-11-23 已落地后半段：`child_answer` 留存、`wrong_items` 跨卷聚合（wrong_count/mastery）、
  原题+变式复习卷（标原题/变式，答案键存 spec）、拍照回传判分、D+1/3/7 提醒、看见联动。
  ✅ 2026-11-27 每日提醒改为直接推 3-5 道题干（按难度/复习次数/逾期排序），PDF 复习卷保留。
  Web UI 仍未做。
- **三期**：图题 bbox 精裁、答案页、语音速记、变式题库沉淀。

## 10. 一期验收（DoD）

- [ ] 微信连发 5 张卷图 → 预览文案正确（含自动归属姓名）→ 回「入库」→ Mac mini
      `papers/` 出现原图 + 本地库可查
- [ ] 微信发一张口算照片 → 45 秒内回「这是奶茶的口算：N 题错 M」→ 回「收」→
      错题入库 + 「口算打卡成功」；再发一张非试卷照片 → 安静不打扰
- [ ] 一份无姓名、印着「五年级数学」的卷 → 自动归属布丁，不问
- [ ] 一份匹配不上的卷 → 微信问，回「奶茶的」→ 入库
- [ ] 「出3年级第4单元到第6单元的数学复习卷」→ 微信收到 PDF 文件消息；服务器上
      该临时文件已删（`ls` 验证）；Mac mini 留有本体
- [ ] 「给布丁出 5 道分数错题，出类似的题」→ 变式卷，卷面有 AI 标注
- [ ] 「布丁现在有多少数学错题」→ 正确数字
- [ ] 删除服务器模拟：停 api 容器 → Mac mini 数据完好，恢复后 query/sheet 正常
- [ ] 纠错回路：「第②题没错」→ 该题 is_wrong=0

## 11. 实施顺序（走 dev 通道）

1. agent：children 种子 + papers.db 迁移 + inbox 扫描（借 checkin 稳定判定模式）
   - **2026-11-20 已落地**：`cijian_agent/papers/{store.py,watch.py}`，背景能力名 `papers`；
     库 `<state>/papers/papers.db`，扫描 `~/Downloads` 图片（HEIC/JPG/PNG/WEBP），
     mtime 间隔 ≤180s 聚成一份卷，页名 `p01__原名`，行 `status=ingesting` 等识别；
     单测 13 项（分组/稳定/水位线/重启认领/年级成长）。
2. agent：ingest worker + vision prompt + 归属规则（单测：归属/解析/幂等）
   - **2026-11-20 已落地本地引擎**：`cijian_agent/papers/ingest.py` + prompt
     `ai/prompts/paper-ingest.md`；多页多图 vision → 严格 JSON 校验 → 归属三级
     （姓名/昵称 → 印刷年级唯一匹配 → asked）→ `status=preview` + 覆盖式写题
     → 微信预览文案。归属确定后原图迁 `originals/<child>/<yyyy-mm>/<pp_id>/`。
     本地联调：`python3 -m cijian_agent.papers.ingest <pp_id>`；14 项单测。
     **待第 3 步**：微信发图入口、预览下发与「入库/改错」确认回路。
3. api：wecom 图意图分流 + 临时媒体转发（≤1h sweeper）+ 企微文件消息发送
   - **2026-11-20 已落地收集/确认通道**：微信「收卷」触发（15 分钟照片窗口、
     `paper_intake` 幂等、`files` 1h TTL）→ `paper.ingest`；预览/确认走任务结果直发，
     `paper_sessions` 记住最近一份卷；「入库/第N题没错/奶茶的」→ `paper.confirm`；
     识别成功即删服务器中转文件。vision 固定 `deepseek/deepseek-flash`（多模态，实测可用）。
   - **2026-11-21 自动分流**：照片最后一张后静默 45 秒 → `photo_batches` 到期 → 自动
     `paper.ingest`（`silent_other`）；vision 分 `exam|oral|other`，其他类不打扰；
     口算确认后 agent 调 `POST /api/agents/checkin/manual` 自动打当天「每日口算」卡
     （项目名+孩子，幂等），回复「口算打卡成功」。「收/不收」= 确认/丢弃。
     企微文件消息直发（出卷 PDF）仍属第 4 步。
4. agent：sheet 参数解析 + 排版模板 + chrome PDF + 交付
5. agent：paper.query ✅（2026-11-23，微信意图解析 + 本地查库文案）
6. E2E：按 §10 DoD 逐条过
