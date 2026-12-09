# dev「提交」连报失败：agent 提交后自重启，掐断了结果上报

- 日期：2026-12-09 · 仓库：cijian-agent（`ai/worker.py` / `ai/devwork.py`）· 类别：gotcha · 状态：已修

## 症状

2026-12-09 21:28 微信回「提交」（dev 任务 `dt_3f3946c858690791`，复习卷排一页 A4），
之后一分钟内每次都回「提交没成功，改动还在，等下我再试。」；再回一次「提交」还是失败。

`~/Library/Logs/cijian-agent.err.log`：

```
21:28:49 AI 任务 at_851ef503ec5d54c8（dev.commit）
21:29:07 已安排 com.cijian.agent 重启（8.0s 后）
21:29:07 push-main dt_3f3946c858690791：{'cijian': 'ok', 'cijian-agent': 'ok'}
21:29:15 收到信号 15，准备退出                 ← 缺「AI 任务 … 完成」那行：结果没报上去
21:30:16 AI 任务 at_851ef503ec5d54c8（dev.commit） ← API 没收到结果，租约过期后重派
21:30:16 ERROR … RunnerError: 工作区不在了，没法提交
21:30:48 / 21:31:20 再回「提交」新建的 at_40f61bdcfc7434d5 → 同样报错 ×2
```

**代码其实第一次就提交成功了**：`cijian` 99dc225、`cijian-agent` 2a32c5e 已在 origin/main，
agent 也已带着新代码重启。只是 API 没收到结果，dev 任务停在 `done`，看板/微信都显示失败。

## 根因

`_ship_push_main()` 原来的顺序：合并 + push → 排一个 8 秒后的 `launchctl kickstart -k`
（agent 仓有改动要自更新）→ 清工作区 → 返回；`handle()` 再把结果 POST 给 API。三件事撞一起：

1. **重启是固定延时，不看结果报没报完。** 上报平时 1~5s（API 在同一个请求里同步发微信）；
   当晚家里到 api.whereami.cn 很慢（20:13~21:48 日志里一堆 handshake / read timed out），8 秒不够。
2. **SIGTERM 处理是 `sys.exit(0)`**（`agent.py` `_stop`），AI 线程是 daemon 线程 → 进程直接退，
   正在发的 POST 被掐。
3. **API 没收到结果 → 心跳停 → 60s 租约过期 → sweeper 重派** → 重跑 `_dev_commit` →
   工作区上一步已经清了 → `工作区不在了，没法提交` → 可重试 → 再失败。再回「提交」是同一个坑。

竞态从 11-20 上 push-main 就在，之前 5 次都赌赢了（上报 1~5s < 8s）。

同族的第二个坑：`dev.commit` 重跑时只看「有没有新提交」。上次合并/推送到一半断了（或有仓没上去）时，
改动早就在分支上，`devwork.commit()` 返回空 → 报「这次没有改动，没什么可提交的」且 `ok=true`
→ dev 任务被标成 `committed`，改动却没上线（[devflow-push-main](devflow-push-main.md) 那类假成功）。

## 解法（cijian-agent）

- **重启挪到报果之后**：`_ship_push_main` 不再自己排重启，把 `restart_launchd` 随结果带回；
  `handle()` 在 `finally` 里（结果已上报、或已报失败）才 `_schedule_launchd_restart`。
  上报失败也照样重启——新代码已在 main，不能让 agent 一直跑旧的。
- **工作区没了先看 git 事实**：`devwork.merged_to_main(repos, dev_id)` 查 `origin/main` 上有没有
  `merge: … (dt_xxx)`。有 = 上次就成功了，直接报成功（文案：「已经提交并推送过了，不用再提交」），
  dev 任务落到 `committed`，不再排重启。
- **重派接着上次做**：`devwork.unshipped(workspace, branch, dev_id)` 找出「分支有提交没合进 main」
  或「合进了 main 没推到 origin/main」的仓，并进这次的提交列表。没改动的仓不会被捎带上线。
- 测试 `tests/test_dev_commit_retry.py`（17 项，含真实 git 仓的合并/推送现场）；全量 262 项 + ruff 绿。

## 预防

- 微信说「提交没成功」先别重试，先查三样：
  `git -C ~/work/<repo> log origin/main --fixed-strings --grep="(dt_…)"`、agent 日志有没有
  `push-main … ok`、有没有 `已安排 … 重启`。有 ok 就是上报丢了，不是没提交。
- 「做完 A 再做 B，而 B 会杀进程」：B 必须排在「结果已经交出去」之后，不能靠固定延时赌网络。
- 会被重派的 worker 必须幂等：先从持久事实（git ref）判断上次做到哪一步，再决定续做还是报成功。
- 残留（未改）：自重启仍会掐断其他槽位在跑的任务（对话重派后只是变慢；`dev.task` 执行中被掐
  靠租约重派 + 「先看 git status/diff」提示续上）。彻底解决要把 `_stop` 改成优雅退出（等在跑任务收尾）。

## 相关

- [devflow-push-main](devflow-push-main.md)：push-main 语义、各仓部署链路、committed ≠ 上线
- [dev-plan-approval](dev-plan-approval.md)：踩坑 4（AI 任务异常不走 applyDevResult）
