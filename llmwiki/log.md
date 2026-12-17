# 时间线（最新在前 · 追加式，勿改写历史条目）

## [2026-12-09] feat | 复习卷固定一页 A4：题量按一页容量成对取舍，超页从末对裁掉

`paper.sheet` 不再按时间窗配额硬塞 20/40 道：13pt 正文与作答线不动，按题干字数估行数，
265mm 内容高扣卷头后成对（原题+变式）选；时间窗配额只当上限，估算在调模型前，变式只为
选中的原题生成。渲染后按 PDF 字节数页数，超过一页去掉末尾一对重新编号重排；只剩一对仍
超页则回失败提示，不发 PDF、定稿后才写 sheets 行。回复说明一张 A4、共几道，因装不下少出
的题带「下次再出」。见 [papers-pipeline](pages/papers-pipeline.md) 与 `docs/17`。agent 245 测试绿。

## [2026-11-22] howto | 预启动 opencode 实测：HTTP API 0.6~0.8s vs 现状 1.5~1.9s，只省 ~1s 暂不做

`opencode serve` 可行（boot 0.17s，RSS 275~400MB）；`--server` CLI 变体只省 ~0.8s（CLI 自身 0.9s），
HTTP API 直连最省但要管会话/事件/中断/令牌轮换，且 31 个 MCP 工具与并发会打架。
典型对话 5~10s，固定开销只占 10~20%，性价比低于砍重试/工具轮。见
[opencode-latency-bench](pages/opencode-latency-bench.md)。

## [2026-11-22] howto | opencode 延迟基准：启动 0.7s 无辜，glm-5.3-flash ~5s 固定首响应税是对话慢主因

对照实验（坏模型/裸环境/无 MCP/带 MCP/长短生成）：opencode+MCP 共 ~1.4s；
zai 端点 glm 连「ok」都 5.6s+（生成快、首响应慢），deepseek 首响应 0.7s（长文生成慢）。
建议主对话切 deepseek。见 [opencode-latency-bench](pages/opencode-latency-bench.md)。

## [2026-11-22] fix | papers 扫描停摆：reconcile 只查 ingesting，preview 卷目录保留致 UNIQUE 每轮炸

AirDrop 卷进 preview 后目录保留（预览要用原图），known 缺席 → 每轮重复 INSERT 同 id →
异常炸掉整轮扫描，投递管线停摆。修复：known 覆盖所有状态 + 回归测试。agent 992a6be。

## [2026-11-22] feat | 图片 P0 落地：单图 8s 快速通路 + 对话看图 + 预下载前置（已部署）

api：自适应防抖（首图 8s/多页 45s）、首图即时回执、预下载中转、`consumePhotoForChat`
（对图说话→图归对话）、收卷/tick 复用预下载 + 用户级互斥；agent：`CIJIAN_CHAT_VISION_MODEL`
带图切模型、`recent_file_id`→附件、other 不再静默。缩图未做（识别质量风险，见条目）。
api 183 / agent 154 绿。见 [wechat-reply-latency](pages/wechat-reply-latency.md)。

## [2026-11-22] gotcha | 微信回复慢调查：图片无对话通路 + 45s 防抖 + 慢链路，改进计划 P0~P2

图片 ~1 分钟 = 45s 静默防抖 + vision 12~190s，且 chat 模型从未接入看图（回「看不到内容」）；
文字 15~30s = glm-5.3-flash 首轮 10~13s + 重试翻倍；家宽↔美国链路偶发 502 再 +60s。
见 [wechat-reply-latency](pages/wechat-reply-latency.md)。

## [2026-11-20] feat | 每日看见 v1.6 P1 实现：shine.daily + 20:45 推送 + 反馈/跟催 + 网页档案

api：`shine.daily` 任务、`shine_dailies`/`shine_daily_feedback`、scheduler 20:45、21:30 跟催、
`GET /api/shine/daily`、agent 备料端点、微信确定性反馈。agent：`_daily`/`shine-daily-v4`、
模型失败退观察任务、wiki best-effort 落档。site：每日看见档案 + 手动记录选孩子。mp：去掉闪光 tab。
测试：api 146 / agent 122 绿，site build / mp typecheck 绿。见 [shine-ai-plane](pages/shine-ai-plane.md)。

## [2026-11-20] decision | 闪光 v2「每日看见」：微信推送、小程序去 tab、指定说话人

爸爸从未主动用小程序记闪光 → 入口从「家长输入」改为「AI 从打卡/试卷/记录生成每日卡，20:45 企微推给爸妈」。
已确认：小程序去掉闪光 tab；每天指定一位家长说；允许 praise/notice/listen/invite 四种；14 天试运行。
产品/任务/schema 草案见主仓 `docs/12-shine-plan.md §0`；本条只记决策，实现时按 §0.9 同步 04/05。

## [2026-11-20] fix | 微信对话又见「这次没想好」= z.ai 周/月额度打满，已加自动兜底模型

`zai-coding-plan/glm-5.3-flash` 报 `Weekly/Monthly Limit Exhausted`（22:50 重置），chat.reply 两次重试后仍 failed，
api 按 failed 回兜底文案。worker 现在捕获额度类错误后自动换 `ai_review_model`（deepseek/deepseek-flash）重试，
实测 1.7s 正常回复。见 [gotcha-opencode-free-quota](pages/gotcha-opencode-free-quota.md)。

## [2026-11-20] gotcha | 打卡分孩子上线即 crash loop：列迁移在 migrate() 之后

M-C7 五仓上线（cijian/api/site/mp/agent），生产 api 秒崩：`no such column: child`。
根因：`openDb()` 先 `migrate()`（建表+种子），新列 `ALTER` 却按旧习惯写在 migrate 之后 → 老库种子先跑。
解法：依赖新列的 ALTER 必须放 `migrate()` 第一条。单测全新建库，永远测不出来；必须造「老表」验证。
手动 `systemctl start cijian-deploy.service` 热修（不等 5 分钟后 timer），E2E 全过。
见 [gotcha-migrate-order](pages/gotcha-migrate-order.md)。

## [2026-11-18] deploy | 生产机 reimage 完成（干净系统，Hermes 清除）

备份 5.8MB（数据+env+配置+密钥，integrity ok）→ 爸爸重装 Ubuntu 24.04 并接入 Tailscale
（新 IP 100.78.101.104，公网 IP 43.173.111.191 保留）→ 重建 docker/Caddy/deploy timer/authorized_keys
→ 恢复数据与 env → `DEPLOY_HOST` secret 更新。验证：HTTPS health 200、证书签发、CI 部署 28s、
agent 心跳恢复、数据计数一致（20 提醒/2 成员/200 消息/123 任务）。Hermes 不再恢复。详见
[cijian-api-deploy](pages/cijian-api-deploy.md) §reimage 实录。

## [2026-11-18] deploy | 生产机 Hermes gateway 已停（无运行时依赖）

生产机（VM-4-9-ubuntu）的用户级 `hermes-gateway.service` 从 11-11 起常驻（连同 weixinpay/lightclaw
插件），但 `hermes cron list` 为空、无定时任务。已 `systemctl --user disable --now` 停用并取消开机自启
（Linger=yes 下会随登录自启，必须先 disable）。数据 `~/.hermes` 4.4GB 保留，待后续 reimage 再清。
验证：api 健康、cijian-deploy.timer 正常、微信对话 7.7s 完成。现行架构（api/agent/site/mp）不调用 Hermes。

## [2026-11-18] deploy | 旧服务器销毁，文档纠正为生产机 VM-4-9-ubuntu（43.173.111.191）

爸爸在腾讯云销毁旧机 vm-0-4-ubuntu（43.159.141.66 / Tailscale 100.127.52.69）。生产一直是
VM-4-9-ubuntu（43.173.111.191 / 100.94.198.50，`api.whereami.cn`），旧机残留的 Hermes gateway
（AI 日报 08:07、产业专刊周一 08:37，和现行定时任务撞车）与 cijian-api 副本随销毁一并消失。
已更新 docs/00、06、07、CADDY.md、deploy.yml 注释，以及 llmwiki overview / deployment-tencent-vm /
cijian-api-deploy / gotcha-sslip-tls / gotcha-mp-domain-check 中的旧机引用。

## [2026-11-11] gotcha | whereami.com 是第三方网站；WW_verify 验证文件挂 cijian-site/public/

需求里的 `whereami.com` 系笔误（第三方 Cloudflare 站点，仓库 grep 零命中）；我们的域名为
whereami.cn 家族。企业微信验证文件放 `cijian-site/public/` push main，Vercel ~1 分钟上线，
裸域/www 双 200。见 pages/gotcha-whereami-com.md。

## [2026-11-05] experienced | M-C3：练习打卡网页端上线（/tools/checkin）

今日完成情况 / 待认领投递（预览→挂项目）/ 补字段 / 改派 / 项目管理（新建/编辑/启停）全在
一个纯客户端页；口令与打印工作台共用 localStorage JWT；签名 URL 直接喂 `<video>/<audio>`。
站点由 Vercel 自动发布（GitHub Actions 只做 build 校验）。另修 `[hidden]` 优先级问题。
见 pages/checkin-pipeline.md。

## [2026-11-05] experienced | M-C2：checkin 投递即打卡 agent 管线落地（v0.3.0）

能力线程扫描 AirDrop 投递 → ffprobe → whisper.cpp 分类 → 上报 → 归档/暂存 → 预览转码上云 →
sync 差量收敛。真机 E2E 全过（朗读音频/视频→阅读、器乐→二胡、改派/补字段两段式改名、Range 播放）。
两个关键坑：① whisper.cpp 1.9 的 `-oj` 没有 no_speech_prob（曾默认 1.0 → 全判器乐），
改 cjk 计数主判据；② 模型不完整时 SIGABRT 必须当「分类失败」而非「无人声」。
模型走 hf-mirror.com（HF 直连超时）。见 pages/checkin-pipeline.md。

## [2026-11-04] gotcha | 纸已打出但 CUPS 永不出队：完成事件丢失卡「打印中」

IPP 打印机打完即休眠，完成事件不回 CUPS，任务永卡 Waiting for job to complete，
agent 等 30 分钟后还会误报失败。v0.2.2 ConfirmClock：持续 300s 即 cancel 并按完成
上报（数据已全部送达）。见 pages/print-pipeline.md。

## [2026-11-04] deploy | v1.3：小程序去口令——wx.login 静默登录 + 邀请码首绑 openid

网页仍口令登录（双通道同构 JWT）；邀请码复用站点口令仅首绑校验一次；任务列表
归属标注 user_name；admin 增 users 管理。需服务器 cijian.env 配
CIJIAN_WX_APPID/SECRET（未配 wx-login 优雅 503）。契约见 docs/04、05、06。

## [2026-11-04] gotcha | wx.uploadFile 无法自定义文件名：orig_name 变 tmp_xxx

小程序上传相册/聊天文件后任务显示 tmp_xxx——UploadFileOption 没有 fileName，
multipart 文件名只能取临时路径尾段。解法：formData 传 name + 服务端清洗后优先
采用（api 343e5ae / mp c29b5ce），契约同步 docs/04。见 pages/gotcha-mp-upload-filename.md。

## [2026-11-04] gotcha | 打印机掉线三连：闪断致取消不触发、删队列误报完成、mDNS 失效按 IP 重建

任务卡「打印中」30 分钟 → CUPS 以 ~100s 周期闪断 ~10s 清零不可达计时，防补打取消
永远不触发（v0.2.1 UnreachableClock 改累计制）；排障中删队列致挂起任务消失、agent 误报
done；Bonjour 扫不到但 IP 可达，按 IP 重建队列绕过。见 pages/print-pipeline.md。

## [2026-11-04] gotcha | 小程序真机「连不上服务器」：域名未备案被微信域名校验拦截

真机输口令报连不上服务器，本地工具正常 → urlCheck:false 掩盖问题，whereami.cn
未 ICP 备案加不进白名单，请求根本没到服务器。见 pages/gotcha-mp-domain-check.md。
（同日更正：实际白名单配好即解决，直接根因是白名单未配；request/uploadFile 是两个独立列表。）

## [2026-10-24] gotcha | CORS 来源不匹配：Vercel 主域是 www

打印工作台登录全被 CORS 拦截 → 根因是 Vercel 把 www 设为主域，前端 Origin 为
`https://www.whereami.cn` 而白名单只有裸域。修复：CORS 改为正则放行 `*.whereami.cn` 家族。
同日清理了一次 compose 并发竞态留下的孤儿容器（18e7b3be9f95_app-api-1）。

## [2026-10-24] fix | 打印机「假在线」盲区：心跳携带 CUPS 硬件状态

**症状**：打印机断电后，工作台仍显示「在线」（agent 心跳正常），任务默默排队。
**根因**：心跳只报了 agent 存活，没报 CUPS 打印机硬件状态——`lpstat -p` 的
"Looking for printer." 状态消息没人采集。
**修复**：心跳携带 `printer_state`（unreachable=设备不可达），API 存 `printers.device_state`，
前端三态展示（在线 / 打印机未响应 / 离线）；打印等待期间不可达超 3 分钟 → 取消 CUPS
任务并报失败（防止来电后突然补打积压任务）。
见 [print-pipeline](pages/print-pipeline.md) §两种离线。

## [2026-10-22] mp | 微信小程序打印工作台（M-mp-1~3）

原生 TS；口令登录、相册/拍摄/聊天文件三入口上传（wx.uploadFile 原生进度）、
打印机三态、任务列表轮询 + 事件时间线、转发家庭群卡片。仓库 `cijian-mp`。
上线前置：小程序备案 + whereami.cn 域名 ICP（见 docs/09）。

## [2026-10-22] fix | CI/CD 打通：Tailscale SSH check 模式挂起 runner

deploy 挂起 12 分钟零输出 → 根因是 Tailscale 默认 SSH 策略 check 模式（新设备需浏览器确认，
runner 无法完成）。用户改 accept + 换 ephemeral auth key 后，push 即部署全链路打通
（Tailscale 接入 → SSH → git pull → compose 重建 → healthy，全程 <1 分钟）。
见 [gotcha-tailscale-ssh-check-mode](pages/gotcha-tailscale-ssh-check-mode.md)。

## [2026-10-22] howto | Harness 规则成文：每仓测试/lint/产品判定 + enforce 接线

新增 [engineering-standards](pages/engineering-standards.md)：每仓校验命令、类型与 lint 规则、
产品层判定（等待必有反馈/错误文案人话/纸墨朱砂令牌/契约先行/noindex/防重打优先）。
enforce 接线：api CI 增加 typecheck 关卡、agent CI 升级 ruff+compileall、
SKILL.md 内置「提交前检查清单」。推动因：用户要求规则可校验、可强制执行。

## [2026-10-22] fix | 任务卡「已接受」：agent 漏报 printing 致租约超时

见 [print-pipeline](pages/print-pipeline.md) §实战记录。修复：lp 提交成功即上报 printing（租约 600s），
轮询期间每 4 分钟续租；顺带照片 fit-to-page 单页打印、超时默认放宽到 30 分钟。agent v0.1.2。

## [2026-10-22] seed | llmwiki 初始化

以 Karpathy llmwiki 模式初始化本维基；回填 2026-10-18 ~ 10-22 初始部署期间的 7 条经验。

## [2026-10-21] deploy | cijian-api 首次部署到腾讯云 vm-0-4-ubuntu

Docker 29 + Compose 2.40；API 走 127.0.0.1:8787，公网入口挂 ACLI 共享 Caddy。
`https://43-159-141-66.sslip.io/api/health` 全绿。打印机 p_macmini 注册成功。

## [2026-10-21] e2e | 打印闭环端到端验证通过

登录 → 上传 autumn-walk.svg.png → 建任务 j_ae77f097634bd2d8 → agent 领取 → CUPS 出纸 → done。
事件序列 queued→claimed→claimed→done（含一次租约重派，符合设计）。

## [2026-10-21] gotcha | bash $VAR 紧邻全角括号（bootstrap 与 install.sh 各中一次）

见 [gotcha-bash-fullwidth](pages/gotcha-bash-fullwidth.md)。

## [2026-10-21] gotcha | compose env_file 的 $ 插值吃掉 argon2 hash

见 [gotcha-compose-dollar](pages/gotcha-compose-dollar.md)。

## [2026-10-21] decision | better-sqlite3 → node:sqlite

见 [gotcha-node-sqlite](pages/gotcha-node-sqlite.md) 与 ADR-002 修订。

## [2026-11-05] overview | v1.4 每日打卡 M-C1 上线：投递即打卡引擎（api 侧全量端点+13 测试）

## [2026-11-06] feat | 打卡上生产 + 小程序 M-C4

生产 agent 开启 checkin 能力（env 加 `CIJIAN_HANDLERS=print,checkin` + checkin 配置，launchd 重启）。
过程中修了 4 个真机问题：launchd 无 Homebrew PATH（plist + 代码双兜底）、`iterdir` EINTR 打断整轮
（各阶段独立容错 + 重试）、首次启用会吞历史 Downloads（加水位线 `checkin/state.json`）、
**微信 wx.request 不支持 PATCH**（api 更新端点改为同时接受 POST，小程序字段保存/项目编辑才真机可用）。
小程序新增打卡页 + 项目管理页 + tabBar 双工具入口，api 客户端支持 PATCH。
细节见 [checkin-pipeline](pages/checkin-pipeline.md)。

## [2026-11-06] e2e | 首条真实打卡视频：分类/归档正确，预览上传踩到 3 个坑

175s 二胡视频 → whisper 认出二胡练习 → 建档 → 归档 184MB 原件；预览 6.7MB 上传先后失败两次，
根因：①预览同步上传阻塞扫描 ②Node 默认 requestTimeout=300s 切断慢上传 ③agent claim 遇 SSL 超时崩进程。
均已修（后台线程+指数退避 / requestTimeout 1h / 网络异常只告警），最终 preview=ready。
API 在腾讯云美国圣克拉拉，家宽 RTT ~350ms，单流上传 3~30KB/s —— 在线播放体验的长期瓶颈。

## [2026-11-11] howto | opencode runner 集成实测（M-B0 spike：JSON 契约/agents 目录/延迟/deploy key）

## [2026-11-11] architecture | 看见闪光 AI 平面落地（M-B1~B3：API 任务队列 + agent opencode + wiki 视图 + web/mp UI）

## [2026-11-11] ops | api 迁移到 43.173.111.191（独立 Caddy + Tailscale + 数据/密钥迁移，Actions 与自拉取均切新机）

## [2026-11-15] architecture | 家庭助手架构成文（docs/15）：三层链路、26 个能力工具、六条主流程

同时沉淀 gotcha：隔离 XDG_CONFIG_HOME 后 MCP 配置没搬，能力工具全丢，模型表现为「做不到」。

## [2026-11-15] architecture | 技能自改进 + 记忆分层（遥测/台账/回滚/归档 + 回合后自动回顾）

能力工具 26→30（skill_stats/history/restore/pin），回顾任务 assistant.skill.review（纠正即时 + 每日兜底）。
同时沉淀两条 gotcha：skills 目录递归扫描、免费模型共享额度。

## [2026-11-24] gotcha | 打印机 IP 漂移（.22→.101，旧 IP 被 TP-Link AP 占用）+ CUPS「not responding」误判健康

任务发给了路由器所以永远不打印；iffind/dns-sd 定位新 IP，lpadmin 改队列后补打成功。
printer_state 补 not responding→unreachable；预防：路由器 DHCP 绑定打印机 MAC。

## [2026-11-24] feat | 复习卷题量按题型折算：口算 4 题=1 题，应用题/英语阅读 1 题=1 题；题量随窗口（1周10题配额，2周20封顶）

wrong_items 加 q_type（迁移+回填22条）；TYPE_WEIGHT/select_for_window 按折算配额成对选题；
真实数据：布丁 17 道口算错题 → 1周配额10 → 17原题+17变式=34 道。测试 agent 199 / api 194。

## [2026-11-24] feat | 复习卷题量随时间窗：默认 1 周 10 题（5 原题+5 变式），两周 20 题封顶

parsePaperSheet 解析 days（近N天/两周/本月，默认 7）；能力面与 MCP 工具透传 days；
originals_for_window(days)=round(days/7*5) 下限2上限10。测试 agent 198 / api 194。

## [2026-11-23] feat | 微信意图路由登记表（routes/intents.ts 六条意图）+ chat 错题工具兜底（paper_wrongs/paper_review_sheet）

命令走确定性规则、问题走工具：正则漏掉的错题问题由 chat 调 paper_wrongs 兜底，
不许编；出卷经能力面入队避免嵌套 opencode。测试 agent 196 / api 193。
详见 pages/papers-pipeline.md。

## [2026-11-23] feat | 错题闭环三层落地：答案留存 + wrong_items 聚合 + 复习卷（原题/变式/答案键）+ 拍照判分回写 + D+1/3/7 提醒 + 看见联动

questions.child_answer（不存正确答案，算式本地求值）；wrong_items 跨卷去重（norm_stem，
同卷不重复计数，backfill 回填历史）；paper.sheet：4 原题+4 变式 PDF（Chrome）→ 企微
sendFile 内存直传；卷首 #id8 回传关联→确认后 mastery 流转；sch_paper_review 19:00 巡检广播；
shine.daily 输入附加 papers 摘要。测试 agent 195 / api 192。
详见 pages/papers-pipeline.md。

## [2026-11-23] feat | paper.query 上线：微信一句话查错题（孩子/时间窗确定性解析，本地查库模板化回答）

「布丁这周错了什么」→ parsePaperQuery（孩子+days）→ paper.query → papers/query.py 按卷列
「第N题 算式」+ 标签 top4；只算 ready、按 shot_at 滤窗。详见 pages/papers-pipeline.md。

## [2026-11-23] feat | 口算自动打卡带题数/错题：agent /manual 收 fields（created=false 也 merge），小程序字段区显示，广播文案带摘要

agent /api/agents/checkin/manual 加 fields 参数 + worker 确认时传 problem_count/wrong_count +
checkinBroadcastText 按 fields_schema 渲染「题数 75、错题 3」。已回填路径：重复 POST /manual。
详见 pages/checkin-pipeline.md。

## [2026-11-23] gotcha | 布丁口算识别失败三连：vision 偶发空输出无重试、话术「没认成」不可懂、chat 看图后缀 bug 必挂

_fetch_chat_image 写无扩展名路径却返回 .jpg 路径（File not found，83726c5 起带图对话全挂）；
paper.ingest maxAttempts 1→2；失败话术改人话；test_dev_commits 固定日期腐烂改相对时间。
详见 pages/papers-pipeline.md。

## [2026-11-22] decision | 「提交」= commit + push：修两份 SKILL.md 分叉导致的语义丢失

爸爸要求「提交 == git commit + git push」长期未生效：死文件 llmwiki/SKILL.md 写着旧规则
（commit && push），生效的 .opencode/skill/llmwiki/SKILL.md 在 1e254ad 被改成「推送等推送」。
修复：生效 skill 改为「提交=commit+push+CI/部署/重启收尾」，死文件改指针，HOME 对齐。
详见 pages/devflow-commit-push.md。

## [2026-11-22] feat | 打卡广播：孩子打卡记录新建时企微通知全体家长

broadcastCheckin 服务 + 五入口接线（agent/网页/小程序/微信对话/认领改派），
role=child 不发、同日幂等、streak ≥2 带连续天数；attachMedia 加 created 返回值。
详见 pages/checkin-pipeline.md。

## [2026-11-22] gotcha | 口算预览三连坑：随图说明没进管线、题号是模型自编的、「全对」无视认不出的题

太太说明「3年级」还被追问归属。修复：note 随 paper.ingest 带走（api recentPaperNotes）、
归属加 note 名字/年级两级、口算错题与不确定题均列「第N题 算式」明细 + 题号/算式双路纠错、
有 uncertain 不说「全对」。详见 pages/papers-pipeline.md。

## [2026-11-22] gotcha | 口算题卡被误判成 exam，确认后没打口算卡

11-21 奶茶 75 题口算 preview 成 exam → 回「收」只入库、无打卡。修复：prompt + parse_payload
按标题/纯算式比例兜底纠正为 oral；确认词补「存」；补录 11-21 奶茶打卡。详见 papers-pipeline。

## [2026-11-21] fix | 周六出门首发：补能力声明 + 出门模型切 deepseek

`outing.suggest` 只加了 API TASK_TYPES，漏了 agent `capabilities()`，任务永远 queued；
补声明后 agent 重启即领取。GLM 周额度打满导致首发失败，agent.env 增加
`CIJIAN_OUTING_MODEL=deepseek/deepseek-flash`，43s 出 3 个选项并发给爸妈。

## [2026-11-21] feat | 周六出门偏好固化进家庭 wiki（反馈即写 + 下周六兜底）

反馈落库后入队 `outing.prefs` → 追加 `family/assistant/outing.md`（手工区保留、
历史区幂等/倒序/限 32 行）；下周生成把整页 `preferences` 与最近 6 次 `history`
一起给模型，优先级 天气/安全 > 偏好 > 近期历史 > 通勤。api 172 / agent 143 测试绿。

## [2026-11-21] feat | 周六出门建议 v1：每周六 08:30 推 3 个上海亲子选项

联网搜索（只开 websearch、不挂家庭 MCP）→ 天气定室内外 → 按两个孩子筛选 → 类型多样化；
爸妈回 1/2/3、「都不想」、「反馈：……」记偏好，历史 6 次作为下周输入。
api 171 / agent 139 测试绿。详见 pages/weekend-outing.md 与 docs/18。

## [2026-11-21] feat | 生日提醒：提前 7 天 + 当天，08:00 发给爸妈（幂等）

`shine_children` 补 `birthday`（MM-DD）与出生年（布丁 2015-12-21、奶茶 2017-10-11）；
`birthday_reminders` 幂等表；每天 08:00–22:00 检查，提前 7 天/当天各一条。顺带修
`birthday` 列必须在 migrate 种子之前 ALTER 的顺序坑（补回归测试）。

## [2026-11-21] feat | 每日观察提示升级：十领域加权 70/30 + 每句配「可以聊」

重点（情绪/好奇/责任/品德）70%，财商/数字/表达/社交/生活/审美 30%；62 句池，
每句含「最近留意 + 可以聊」，按天确定性加权抽选、21 天不重复，随 20:45 卡发。

## [2026-11-21] decision | 工具箱移除「看见闪光」卡片，仅留直链

微信每日卡（今日看见）为唯一主入口；/tools/shine/ 保留为档案/补记直链，不再出现在 /tools/ 列表。
docs/12 §0.7 IA 表同步。

## [2026-11-21] feat | 口算「还没做」防谎报：answered_count + 未作答≥80% 不建错题不打卡

vision 输出 answered_count；未作答 ≥80% 视为整页/大部分没做，删临时卷、不建错题、不打卡，
回「还没做/还没做完」。真实视觉实测：空白 12 题与只写 2 题均正确拦截。试卷不受影响。

## [2026-11-21] fix | 自动分流 staging 竞态（扫描器抢先建卷）+ 双向纠错上线

首次真实口算照片暴露 `UNIQUE constraint failed: papers.id`：worker 先建目录后建行，
扫描器 reconcile 认领同一目录。改为先建行再下图，补回归测试。另补「第N题错了」
（wrong_on）与「第N题没错」双向纠错。真实口算卷复测：84 题错 8、布丁归属、
「收」后 ready + 11-21 口算打卡成功。

## [2026-11-21] feat | 错题本自动分流：照片 45s 静默识别（试卷/口算/其他），口算自动打卡

微信照片不再需要「收卷」：photo_batches 到期自动 paper.ingest；vision 分 exam/oral/other，
other 安静；「收/不收」确认/丢弃。口算确认后调 agent checkin manual 自动打「每日口算」卡并
明确回「打卡成功」（当日幂等）。合成口算卷实测：12 题准确找出 3 道错、归属奶茶。
api 152 / agent 130 测试绿。详见 pages/papers-pipeline.md。

## [2026-11-20] feat | 错题本第 3 步：微信「收卷」入口 + 预览/确认回路（api 侧）

微信照片 +「收卷」→ 15 分钟窗口合成一份卷（paper_intake 幂等）→ files 1h 中转 →
paper.ingest → 预览回微信（成功即删中转文件）→「入库/第N题没错/奶茶的」→ paper.confirm。
vision 定为 deepseek/deepseek-flash（多模态实测通过：认出奶茶/3年级/第4单元/6题错2）。
api 140 测试绿、agent 112 测试绿；待部署后走微信 E2E。

## [2026-11-20] feat | 错题本第 2 步本地引擎：vision 识别 + 自动归属 + 预览文案

`papers/ingest.py` + prompt `paper-ingest.md`：多页多图 → 严格 JSON → 归属三级
（姓名→年级唯一→问）→ status=preview + 覆盖写题 + 原图归档 originals；CLI 可单卷联调。
14 项单测，全量 110 项绿。未接微信入口/确认回路（第 3 步）。

## [2026-11-20] feat | 错题本第 1 步上线：本地库 + AirDrop 图片扫描/多页分组

`cijian_agent/papers/{store,watch}.py`，能力名 `papers`（已加入 agent.env handlers 并重启）。
children 种子（布丁 2022/奶茶 2024，9/1 自动进级）、papers.db 迁移、Downloads 图片稳定判定、
180s 多页分组、水位线 + reconcile 幂等；13 项单测，全量 96 项绿。详见 pages/papers-pipeline.md。

## [2026-11-20] decision | 错题本设计定稿（docs/17）：真相源=Mac mini，服务器仅≤7天缓存通道

三决策确认：微信发图可（短途过服务器）、PDF 走企微文件消息直发（即发即删）、外部模型 API 可。
铁律细化：判据=「随时删腾讯云不丢数据」；据此重估 checkin 预览 7 天存量=缓存合规，无需整改。

## [2026-11-20] decision | 隐私铁律确立：腾讯云服务器不存任何家庭私密信息，家庭数据长期归属 Mac mini

起因：错题本方案 v1 把试卷照片永久存服务器，被爸爸否决并立规。已建 pages/privacy-iron-law.md
（含 checkin 预览 7 天存量冲突的整改待办）。

## [2026-11-20] deploy | get 接管 E2E 全链路通过 + steps 熔断调查

get-ui#2：issue→gate handoff→intake→plan(42s)→批准→execute(70s, deepseek-flash 付费档)→verify
(npm run build 绿)→提交→Draft MR !11（Closes #2，pipeline 241 绿）→wiki 桩（护栏正确保住了人工页）。
期间修：execute 漏传 agent 名、免费额度打满（get 项目切 deepseek/deepseek-flash）、
dev/dev-get steps 60→200 + 截断收尾话术（用户微信见「本轮已达最大步数」系模型措辞，非代码）。

## [2026-11-19] howto | get 接管一期实现落地：intake 端点 / ProjectSpec / gitlab 客户端 / handoff gate

cijian-api 126 测试绿（+intake 7 项）、cijian-agent 82 绿（+14 项）、get-dev gate 改交接模式。
剩余阻塞：get-dev .env（token）不在本机、agent.env 缺 CIJIAN_GITLAB_TOKEN、launchd 未装、api 未部署。
新坑：opencode 权限后匹配者胜——窄 allow 必须排在宽 deny 之后（记入 opencode-runner）。

## [2026-11-19] overview | get 产品线接管调研：get-dev 已停摆，cijian dev 通道可接管，一期方案出台

9 仓全在自建 GitLab（SSH 可达）；cijian 侧三缺口：verify 只会 npm、无 push/MR、无 GitLab 客户端。
方案 docs/16-get-takeover-plan.md（gate→intake 桥、repos.json 扩展、双 prompt、wiki 知识装配）。

## [2026-11-16] howto | 编码通道改成「计划先行」+ 小程序开发看板

planning → waiting_plan → execute → waiting_input → done；新增 dev-plan 只读 agent、`.cijian-ask.json` 提问协议、
小程序 pages/dev/{board,detail}（仅 dad）。同时沉淀几条坑：JWT users.id 与企微 UserID 需绑定、同毫秒任务靠 rowid 排序、
AI 任务异常要补 markDevTaskFailed、能力面也要校验 dad 角色。

## [2026-11-20] gotcha+decision | dev「提交」升级为 push-main 直上（committed≠上线排障）

口算/跳绳打卡「没上线」排障：两个 dev 任务都停在本地 assistant 分支（未 push 未部署）。
落地 push-main 模式（合并 main+push+api timer/Vercel/mp CI/agent 自重启）并当天上线 M-C6
手动打卡（每日口算/跳绳 + 微信 checkin_do/undo + completion_rate）。见 pages/devflow-push-main.md。

## [2026-11-20] gotcha | 二胡 airdrop 没算打卡：AirDrop 保留拍摄 mtime/birthtime，checkin 水位线把当天投递当旧文件吞了

18:40 录的视频 20:00 才投（ctime=到达时刻），checkin 按 mtime 判「早于水位线」永久跳过；
papers 的 max(mtime,birthtime) 修法不够（birthtime 也被保留）。已修：arrival=max(三者)，
并回拨 state.json last_seen 救回当天记录（23:30 归档 2026-11-20_二胡练习_IMG_5175.mov）。
见 pages/gotcha-airdrop-mtime-watermark.md。

## [2026-11-22] howto | AI 一次性工作区自动清理上线（命名白名单 + mtime 判龄，home 永保留）

prepare_workspace 只建不删，agent 常驻数周目录一直堆。落地 runner.cleanup_workspaces：
只删 `<agent>-<ms>-<pid>` 且超 7 天（CIJIAN_AI_WORKDIR_KEEP_DAYS 可调）的目录，symlink/
home/不认识的名字不碰；worker 启动 + 任务后（节流 1h）触发。顺带确认 12:37 home 配置缺
skills 是调试残留、13:31 真实对话已重写正常。见 pages/workdir-cleanup.md。

## [2026-11-25] overview | Jev（TypeSafe System One）适用性调研：家里出口 451，只能从 api 服务器调

家里网络访问 `api.typesafe.ai` / `console.typesafe.ai` 均 451「not available in your region」（cf-ray HKG）；
腾讯云 api 服务器（美国）403「Must supply an API key」= 可达（~80ms）。契合点只在「乱文本→有限选项」且都在 api 侧：
出复习卷前的否决闸、错题查询路由（`parsePaperQuery` 构造句 4/8 漏 + 3 句误触）、`parseDailyFeedback`（3/7 漏）；
agent 侧 worker 正则层要用得经 api 中转、暂不做；打卡分类现在是人声二分，Jev 无增益。
生成/看图读题/算术不适合。未实施。见 pages/jev-evaluation.md。

## [2026-11-25] gotcha | 微信入口两个错题本流程 bug + 多处正则误触发（已复现，未修）

Jev 调研的副产物，走真实 `/api/wecom/callback` + 临时库 + 假企微客户端复现：
① 落到 chat 的文本都带 task_id，`recentPaperNotes` 只认空 task_id → 随图说明永远进不了 `paper.ingest`（11-22 的修复只在单测里过）；
② `consumePhotoForChat` 删 intake 行但没删批次，自动分流的兜底登记把同一张图重新入队。
另：`parseDailyFeedback` 把「不开心」判成 bright、「今天复习了没」会出复习卷、「我在改孩子的作业」回看板。
见 pages/wecom-routing-bugs.md。

## [2026-11-25] gotcha | 微信入口 bug 修复：note 独立消费标记、照片不再重复入队、正则收紧

按 11-25 条目逐项修完：① `wecom_messages.note_task_id`（ALTER 在 `migrate()` 第一条）+
`recentPaperNotes`/`bindPaperNotes` 改用它，随图说明终于能进 `paper.ingest`；
② `consumePhotoForChat` 改为 `paper_intake.task_id='chat'` 不删行，批次 tick 不再重复入队；
③ `parseDailyFeedback` 否定式先判；④ `parsePaperSheet` 排除「复习完/复习一下/复习了没」；
⑤ `parsePaperQuery` 去掉单字语气词并补真查询；⑥ agent worker 的 decide/board/canned/correction/search 全部收紧
（「保存」需编码上下文才提交）。新增回调入口级 + 批次 tick 级回归。见 pages/wecom-routing-bugs.md。

## [2026-11-25] overview | 本机可跑的 Jev 替代：Ollaya + laya:multilingual

Jev 本体无开源权重，只能找 Jev 兼容替代。M2/8GB 上：首推 Ollaya（Rust 单二进制，/v1/systemone 与 TypeSafe 同格式）+
`laya:multilingual`（322M/683MB，zh-CN MASSIVE 0.650，CPU 5 问 516ms）；次推 `largha:150m`（144M，Apple GPU via MLX，
但 512 ctx）；`decider/kev` 仅英文，4B+ 不要碰。关键警告：zero-shot typed-decisions 0.352 接近随机、原版过自信
（ECE 0.314），必须用 100~200 条真实微信文本评测 + `ollaya calibrate` 重拟合温度，并保持 1s 超时与 fail-open。
见 pages/local-decision-models.md。

## [2026-11-25] gotcha | 本机实测 Ollaya + laya:multilingual：跑得动，但准确率撑不起路由

新仓 https://github.com/xuxun22/local-decision-bench（private）。M2/8GB 上 Ollaya 0.18 把 laya 跑在 MLX/Metal 上：
3 问 p50 111ms、单问 p50 26ms、phys_footprint 2.3GB、冷加载 6.7s；largha:150m 52ms/1.65GB。
用 65 条去重后的真实入站微信测 8 类意图：laya 50.8%（CI 38.5–63.1），largha 38.5%，手写关键词基线 87.7%（in-sample）。
paper_related noul AUC 0.675（6 正例），write_request noul AUC 0.540 ≈ 随机，最佳阈值 0.003 等于全放行 → 不能做状态性门禁。
中文选项描述比标签名高 20 分；换 choice/true-false 都救不了 noul。结论：运行时可行，准确率/校准不可行；保留正则，
模型只做非状态性 fallback。见 pages/local-decision-models.md。

## [2026-11-27] gotcha | dev 编码通道没接自动切模型：免费额度打满后 plan 成功、execute 两次失败

11-27 12:33/12:43 同一 dev 任务 `dt_2b318707e6348925` 的 execute 两次报
`provider.free-limit`；12:43 微信说「切到 deepseek/deepseek-flash」也没用，因为
payload/MCP 都没有 model 字段。根因：11-20 的额度兜底（3e9eacd）只在 `_chat`，
`_dev_plan`/`_dev_execute` 直接 `runner.run_dev`；cijian 项目没配 model，默认仍是
`opencode/deepseek-v4.1-flash-free`（只有 get 项目切了 deepseek）。免费池被 12:05/12:11
两次 plan 耗尽，execute 撞顶；工作区已留 `cijian-api` 两文件未提交改动，勿 discard。
另：`ai_review_model` 同时当 chat 兜底和后台主模型，11-22 互换后指向 z.ai，而 z.ai 周额度
11-25 20:45 已满，导致每日看见/技能回顾连续失败。见 pages/gotcha-dev-quota-fallback-gap.md。

## [2026-11-27] howto | dev/plan 模型链落地：plan glm-5.4→免费→deepseek，dev 免费→deepseek

按爸爸确认的策略改 `cijian-agent`：`ai_plan_model` 默认 `zai-coding-plan/glm-5.4`，
plan 链再加 `opencode/deepseek-v4.1-flash-free`、`deepseek/deepseek-flash`；dev 链
`opencode/deepseek-v4.1-flash-free` → `deepseek/deepseek-flash`。新增 `model_chain()` +
`_run_with_quota_fallback()`，`_dev_plan`/`_dev_execute` 都走额度兜底；execute 换模型时
追加「先 git status/diff 看残留」提示，返回值带实际 model。`MODEL_QUOTA_RE` 补
`provider.rate-limit` 与中文「使用上限/额度/限额」。每日看见/技能回顾也从 ai_review_model
落 ai_model。顺带修记忆回顾 agent 名 `memory-review`→`assistant-memory-review`
（之前每天 23:30 缺 prompt）。新增 tests/test_dev_models.py；全量 218 测试 + ruff 绿。
见 pages/gotcha-dev-quota-fallback-gap.md。

## [2026-12-09] gotcha | dev「提交」连报失败：agent 提交后自重启掐断结果上报，重派时工作区已清

`dt_3f3946c858690791` 21:29 push-main 两仓都 ok，8s 后 `launchctl kickstart -k` 到点就重启，
当晚网络慢、结果 POST 没发完就被 `sys.exit(0)` 掐了 → API 租约过期重派 → `_dev_commit` 报
「工作区不在了，没法提交」→ 再回「提交」同样失败。代码其实已在 origin/main。
竞态自 11-20 就在（之前 5 次上报 1~5s 赌赢）。修：重启改由 `handle()` 在报果之后排；
工作区没了先查 `origin/main` 上的 `merge: … (dt_xxx)`，有就报成功；重派时 `unshipped()` 找出
没上线的仓接着合（顺带堵住「合并/推送中断后重派被标成 committed」的假成功）。
新增 tests/test_dev_commit_retry.py，全量 262 项 + ruff 绿。
见 pages/gotcha-dev-commit-self-restart-race.md。

## [2026-12-09] 整理 | 全量整理

首次全量整理（脚本核对）：41 页全部登记在 index/HOME，无孤儿页、无失效链接、log 引用均有效；
「已过时」标记维持 2 页（deployment-tencent-vm、gotcha-sslip-tls）。顺手给 devflow-push-main
补「提交失败可能是假失败」指针（见 gotcha-dev-commit-self-restart-race）。

## [2026-12-09] overview | get issue/MR watch 现状核对：issue 每小时整点交接，MR 侧只报工不干活

launchd `com.getdev.agentpoll` 每小时整点跑 `agent.sh poll-gate --wake`（零 token）：group get-aico 里
open + `agent-take` 且不在 state.json 的 issue → handoff 评论「已接手」+ POST intake → 建 dev 任务直接进
plan → 微信发方案 → 等批准。gate.log 自 11-19 起每小时 idle（E2E get-ui#2 → 草稿 MR !11 已跑通）。
MR 侧是缺口：`check` 把人类 MR 评论算 work，但 handoff 只处理新 issue，且 `last_notes` 水位线从不前进；
CI 没人看；`issue_note` 无调用方。核对着手时 model-explainer#1（22:16 新建）尚未到下一个整点。
见 pages/get-takeover.md「2026-12-09 更正」。

## [2026-12-09] decision | get 开发免审批直通 + PR 评论迭代（docs/16 §9 落地）

按爸爸定调改三件事：①get 不需要批准流程——所有产出都是 open PR，review 在 PR 上做
（合并或评论）；②PR 评论也是任务：带完整上下文（PR 描述、Closes 关联 issue、相对 target
的提交/改动、此前评论往来）逐轮迭代直到合并/关闭；③plan 用 glm（zai-coding-plan/glm-5.4）、
execute 用 deepseek（deepseek/deepseek-flash），各走额度兜底链。
api：dev_tasks 新列 mr/auto；intake 带 mrs（回包恒定带 mrs:{created,skipped,busy}）；
autoAdvance（waiting_plan→排队执行、done+verify_ok≠false→入队提交）；result 新字段
verify_ok/reply_only；CIJIAN_DEV_AUTO_PROJECTS 默认 get。agent：checkout_mr_workspace
（在 MR 分支上改）、_mr_context、_ship_mr_iteration（推回+回帖，🤖 前缀）、run_verify
（ok / informational）、repos.json plan_model+verify_informational。gate：水位线只在 api
认 mrs 且无 busy 时推进；check 只看 opened 的 agent MR。测试：api +12（220 全绿）、
agent +29（291 全绿）、gate +6。上线顺序 api → agent 重启 → gate（ack 安全可先行）。
见 pages/get-mr-loop.md。

## [2026-12-09] decision | CI 红了也自动修：我们 PR 的 pipeline failed → 每小时交接 → 修到绿，连修 2 轮停手

按爸爸补的规则：PR 提交后发现 CI 红，当任务自动修。gate `mr_ci_failures` 每小时扫 agent 自己开的
opened MR 的最新 pipeline（failed + 失败 job/trace 提示）；intake `ci_failure` 批次 source_key
`…#ci<pipeline_id>`（pipeline id 幂等）；计划先判断是不是这次改动引起的（是就修、无关就回帖说明）；
连修 CI_AUTO_MAX(2) 轮还红 → gave_up：api 微信告诉爸爸、gate 记 `ci_gave_up` 不再报工。
agent 回帖措辞从「已按评论更新」改成「已更新」（评论/CI 两种轮次通用）。
测试：api 224（dev-auto 16）、agent 291、gate 9 全绿。见 pages/get-mr-loop.md。

## [2026-12-09] howto | 重新处理已交接的 get issue：删 dev_tasks 行 + 清 state.json + 清工作区后手动 wake

model-explainer#1 首次交接发生在免审批直通上线前（auto=0、停在等批准）；爸爸删掉 issue 上旧的
「已接手」评论后要求按新行为重跑。步骤：Tailscale 内网 ssh（100.78.101.104）删 dev_tasks 旧行 →
本机 devwork.cleanup 清工作区/分支 → state.json 删 9/1 → handoff 接单措辞改为自动流程（a99ff41）→
手动 poll-gate --wake → 新任务 auto=1 走 GLM 方案 → deepseek 执行 → 草稿 PR。见 pages/get-mr-loop.md。

## [2026-12-09] decision | get 完全无人值守：验证没过也照开 PR，不再向人讨要任何操作

model-explainer#1 执行完本地验证没过（get 环境缺 ruff 模块），旧策略停在 done 让爸爸回「提交」，
爸爸明确：get 产品线不需要人工干预，所有交互只在 GitLab UI。改：autoAdvance 去掉 verify_ok 门槛
（结果只写进 MR 描述/微信通知）；get 执行 prompt 改成「卡在选择上自己做决定并记理由」，不再写
.cijian-ask.json；repos.json 的 model-explainer 验证改用 ruff 二进制（get env 缺 python ruff 模块）。
测试：api 224、agent 292 全绿。

## [2026-12-09] gotcha | UI 文案 issue 改错仓（model-explainer MR !25）+ wiki 桩扫荡人工未提交文件

「Neural-Tree Web Overview」的字面串只在 model-explainer/frontend（npm 包源码），wiki 又没有
「UI 文案归 get-ui」的所有权规则 → 计划选了 model-explainer；review 指出改错仓。
修：get-dev wiki 补 Ownership 段（4a8c61e）、计划 prompt 规则 5（b9e2e62）。
连带：deposit_issue_stub `git add wiki` 把人工 GXK 笔记扫进 4ae3b63 → 先查干净度、只 stage
桩页/index/log（f5362fe，tests/test_wiki_stub.py 3 项，agent 全量 295 绿）。
见 pages/gotcha-get-ui-copy-ownership.md。

## [2026-12-10] decision | 评论迭代跨仓 + issue 显式承接：改错仓时自动在正确仓开 PR，issue 上永远贴出回答它的 PR

爸爸指出两个缺口：①review 说改错仓后 get-ui 的 PR 没人开——评论迭代工作区原来只有 MR 所在仓；
②issue 上没有显式写哪个 PR 在回答它。改：MR 迭代工作区 = MR 仓（MR 分支）+ 其余全部项目仓
（新分支）；_ship_mr_iteration 对改动的其他仓开新草稿 PR（标题沿用原 MR 标题），原 MR 回退并
在回帖/原 issue（Closes #N 解析）说明承接关系；issue 任务开好草稿 PR 就 issue_note 贴链接。
测试 tests/test_dev_mr_flow.py +4（全量 296 绿）。见 pages/get-mr-loop.md。

## [2026-12-10] howto | 跨仓承接首跑实录：get-ui!12 开出来，顺带修两个回帖小坑

00:52 重跑那条「改错仓」评论：plan 5.6min（GLM，全仓工作区）→ execute 1.8min → 跨仓提交：
get-ui 新增本地 ExplainerView（标题改为 'Overview of Neural-Tree Web'）+ ModelExplanation 换用本地组件
→ get-ui!12 草稿 PR；MR !25 保持 0 diff、回帖建议关闭；model-explainer#1 贴 🤖 承接说明。
小坑：issue 回帖原来不带 🤖 前缀（被当人类评论）、承接说明把链接按字符炸开（'、'.join 误用）
→ 已修（cijian-agent 1ab26c5，issue_note 统一包前缀）。

## [2026-12-10] gotcha | review 的「改错仓」判断本身错了：未拿证据质疑，一路错进架构

原改动（改 model-explainer/frontend 的 npm 包源码）是对的；review 说「UI 在 get-ui」是误判
（用户看到的 h2 正是 get-ui 经 @get-aico/get-explainer-view 渲染）。系统没质疑：回滚正确修复 →
把错误结论写进 wiki 规则 → agent 为迁就它把组件 fork 进 get-ui（!12 作废）、改了架构。
修：get-dev wiki Ownership 段改回渲染链路事实（e0aa631）；prompt 改为「证据优先、冲突时先展示
证据；只为文案绝不 fork 组件」（e1b075d）。见 pages/gotcha-get-ui-copy-ownership.md。

## [2026-12-10] decision | 库改动发布链全自动（docs/16 §10）：bump→merge→自动 tag 发布→get-ui 升依赖 PR→issue 跟踪两 PR

爸爸定调：任何 model-explainer 的 UI/library 改动要 ①bump version ②自动打 tag ③改 get-ui 里
library version 开 PR ④issue 里跟踪两个 PR 状态、提示两个都 merge 才生效。
实现：execute prompt 强制 npm version patch（白名单放行 npm version）；gate 新增 agent_merged_mrs
（merged_seen 基线去重）→ intake merged 批次 → post_merge 零模型收尾任务：worker 在 merge 提交上
打 v<版本> tag（CI 见 tag 自动 publish）、轮询 registry 就绪后在 get-ui npm install 升依赖并开草稿
PR（描述埋 cijian-issue marker）、issue 贴两 PR 状态与「两个都要 merge」提醒，B merge 后经 marker
贴「已生效」。测试：api 220、agent 306、gate 12 全绿。见 pages/get-mr-loop.md。

## [2026-12-10] decision | get 的知识正本搬进 get-dev 仓：cijian wiki 只留实现笔记和指针

爸爸：get-dev 是 get 产品系列的入口，有时会绕过 cijian 直接基于 get-dev 开发——所有关于 get 的
信息尽可能放在 get-dev。对照账（这次测试发现的 11 个问题）：搬之前 get-dev 只有 2 个
（改错仓的正确版、发布链 4 步），且它的 index/log 没登记、AGENTS.md 顶部还写着已退役的
「企微批准」流程（会误导）；cijian wiki 有 6 个；4 个哪都没记（fetch main、registry 元数据
缓存、npm --save 先改文件、post-merge 短路位置）。
落地：get-dev 新建 `concepts/cijian-dev-loop.md` 作正本（流程/循环/发布链/规则/8 个坑/手工操作），
更新 `concepts/agent-gate.md`（work 原因 + state 键）与 AGENTS.md，index/log 登记（88d9105）；
cijian 这边 get-mr-loop / get-takeover 顶部加指针、补 5 条实现坑的代码落点。
规矩写进 `.opencode/skill/llmwiki/SKILL.md` 纪律。顺带修掉 B 轮没贴「已生效」的根因
（cijian-agent bd98acc：post-merge 短路位置 + setup 污染）。
顺手修：get-takeover 在 index.md 里被我之前的编辑误删成孤儿页，已补回。

## [2026-12-11] gotcha | 排查脚本用了真 GitLab 客户端：在 get 的 issue 上多发了一条「已生效」

12-10 09:55 复盘 B 轮回帖时，第一版复现脚本给 worker 挂的是真 `GitLab` 客户端、只打桩了 commit/cleanup，
脚本在 cleanup 处崩掉之前已经真的往 model-explainer#1 贴了一条「已生效 ✅」；四分钟后我又手工补了一条
（当时没回头复核），issue 上出现重复。12-11 发现后删掉误发的那条（note 223），保留信息更全的一条。
预防：复现/排查脚本一律给写接口打桩（`issue_note` / `mr_note` / `create_draft_mr`），或先确认目标方法
不会被调用；补发任何回帖前先重新拉一遍现状。get-dev 正本页不受影响（它记的是机制，不是这次操作）。

## [2026-12-17] overview | Agent 技能化升级设计稿（docs/19）：技能上升为 agent 级能力，待批准

盘点技能现状（散落 6 处、三份 llmwiki、做法写死在 15 个 profile 里）与全部核心能力，逐项标保持/改/拆。
方案：新建私有仓 cijian-skills（shared + projects/cijian + projects/get），交互会话全局挂载、自动通道
由 worker 按 scope 拷贝装配（P9 不变）；计划新增【能力拆分】段落并由 worker 校验；移植 skill-creator
（两个脚本依赖 claude -p 需重写为 opencode 版）；每周回顾从 wiki 增量演进技能，过评测回归闸门才落盘。
核对出的 opencode 事实：dev/plan profile 的 `*` deny 把 skill 也挡了；isolate_config 后全局 skills 不可见；
extract_skill_ids 只认 family- 前缀。见 pages/agent-skills-plan.md。

## [2026-12-17] deploy | Agent 技能化升级 P0+P1：建技能仓 cijian-skills，llmwiki 合三为一，全局挂载

爸爸批准 docs/19（默认决策），落 ADR-010。P0：探针 cijian-skills/scripts/probe_skill_loading.py 在 opencode v2.3.0
上 7 项全过（一次性工作区的 .opencode/skills/ 在隔离配置下可加载；profile 的 * deny 会挡 skill，deny 之后放行才行；
自定义 metadata 不报错；autoinvoke:false 不广告）。P1：新建私有仓 cijian-skills（远端为空，首次推送等「提交」），
shared/llmwiki（正文 + references/cijian.md、get.md）取代三份拷贝，shared/verify-and-ship 承接原 llmwiki §5 清单；
全局 opencode.json 的 skills 数组挂三个 scope（备份 .backup-skills-mount-20261217）；cijian 项目级副本与
~/.config/opencode/skill 旧拷贝已删（旧全局拷贝还停在 11-18 的「推送等推送」版本）。
验证：cijian / get-dev / cijian-api 三个目录加载到同一份技能。get-dev 的副本与 AGENTS.md 随提交一并删改
（它的 gate 每小时会把暂存区的一切提交推送，所以不能先 git rm 放着）。见 pages/agent-skills-plan.md。

## [2026-12-17] decision | Agent 技能化升级 P2：编码通道接入技能仓，计划带【能力拆分】（代码在 worktree，待提交部署）

6 篇技能原样搬出四个 profile（plan-a-change / requirement-decomposition / execute-a-plan；get-ownership /
get-library-release / get-pr-iteration），profile 瘦身成角色 + 工作区事实 + 输出格式并放行 skill。
worker（新 ai/skillmount.py）：shared + 本项目 scope 拷进一次性工作区；required_for 的必读技能直接内联进消息
（比「profile 点名 + 事件流核对」确定，不用重跑）；计划没写【能力拆分】带提示重跑一次，还没有就放行并标注；
解析结果落 dev_tasks.decomposition，小程序详情页分两栏。项目挂哪些 scope 不进 repos.json：项目名即 scope 名。
真模型联调（新脚本 scripts/dev_channel_probe.py，不碰生产）：cijian 计划→执行→typecheck 通过；get 重放 12-10
文案事故，计划定位到 model-explainer/frontend、get-ui「查过不用改」并给证据；get 工作区技能只有 shared + get。
规矩：改生产 agent 代码在 worktree 里做，主检出保持干净。见 pages/agent-skills-plan.md。

## [2026-12-17] decision | get wiki 条目的提交时机统一成「等『提交』」

两份旧 llmwiki 对 get wiki 何时提交写得不一致（cijian 版：cijian 侧任务写完就 git add 推送；get-dev 版：
等「提交」）。爸爸定统一为后者：改动留工作区、汇报 diff、回「提交」再 commit + push，没有例外。
落地在 cijian-skills 的 llmwiki 与 verify-and-ship 的 references/get.md。注意 get-dev 的 gate 每小时会把
暂存区的一切提交推送，所以「提交」之前不要 git add。

## [2026-12-17] decision | Agent 技能化升级 P3+P4：skill-creator/评测执行器落地，每周 wiki→技能演进引擎

P3：vendor anthropics/skills@b9e19e6 到 cijian-skills/shared/skill-creator（Apache-2.0），run_eval /
improve_description / run_loop 改写为 opencode run、删 quick_validate 的 PyYAML 依赖；cijian-agent 新增
ai/skilleval.py（run_case/grade/aggregate/run_eval_set、确定性 checks + skill_loaded 闸门 + grader
profile、≤3 用例×2 配置串行、deepseek/deepseek-flash）与 runner.extract_metrics；get-ownership /
requirement-decomposition 各 2 条 evals + 基线（with 100% vs without 83.33% / 80%）+ 静态 review.html。
P4：cijian-agent 新增 ai/skillevolve.py + worker _skill_evolve（reason=weekly 从 _skill_review 分派）：
两个 wiki 的 log.md 增量 + 游标 <state>/skill-review.json → 按 metadata.sources 路由 → 回顾 profile
只出 JSON → lint/元数据保留/drops_specifics/评测回归闸门（update ≥ old_skill 且旧断言不退；create 严格优于
without_skill 且 skill_loaded 通过）→ 放行写技能仓并提交推送，不过闸门与 pinned/结构类进 proposals/，
create 落隐藏草稿；get-library-release.sources 补 model-explainer.md。API 种下 sch_skill_evolve（周日 22:30，
reason=weekly，不注入 recent_chat）。回放 12-09~12-10 wiki 增量通过：get-ownership 更新 + eval 追加，
删反引号工具名的坏 op 进 proposals，二次运行 no-op，无效 JSON 保游标。测试：agent 382 项（新增 28）、
api 238 项全绿。已提交上线：技能仓 541b625、agent 9b726df、api d620745（rebase 过当天合入的 longevity
改动后 ff-only 合并；worker.py 冲突仅 import 行）；CI 绿、agent 已重启、worktree 已清。
见 pages/agent-skills-plan.md。

## [2026-12-17] feat | 每日健康小贴士：HowToLiveLonger 子模块 + 每日 08:00 全家广播

cijian 仓以 submodule 加入 `external/HowToLiveLonger`；API 新增 `longevity.tip`
（priority 65、maxAttempts 2、serialized）与 `sch_longevity_tip`（daily 08:00），
scheduler 注入上海日期；`services/longevity.ts` 校验结果（2-3 条建议/来源/依据）、拼文案、
查全部 `wecom_users.active = 1`（含孩子），`deliverChat` 广播并按 `alreadySent` 去重。
agent 新增 `ai/longevity.py` + `prompts/longevity-tip.md`：每次先 `pull_upstream`
（detached HEAD 先切 main 再 `git pull --ff-only origin main`，失败抛 RunnerError 重试，
不发旧内容）；按日期从 29 个家庭向白名单 id 稳定轮换；模型失败/JSON 不合规用中文
summary+takeaway/action 兜底。不挂上游 howtolivelonger 技能（前缀/lint/最新拉取语义不合）。
测试：api 237 绿（新增 longevity 5 + scheduler 断言），agent longevity 12 绿（全量 354 绿）。
代码经 worktree `cijian-agent-longevity` / `cijian-api-longevity` 提交并合并 main 上线。
见 [longevity-tips](pages/longevity-tips.md) 与 docs/20。
