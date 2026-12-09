# gotcha：review 的「改错仓」判断本身错了——没有拿代码证据质疑，一路错进架构

> 日期：2026-12-10 · 仓库：cijian-agent(prompt) / get-dev(wiki) · 类别：gotcha · 状态：已修

## 事件链

1. `model-explainer#1` 改标题，agent 改 `model-explainer/frontend/src/lib/ExplainerView.jsx:373`
   （npm 包 `@get-aico/get-explainer-view` 的源码），开 MR !25——**这个改动本身是对的**。
2. review 评论「这是个错误的修复，UI 不在 model-explainer，在 get-ui」。**这条 review 是误判**：
   用户看到的那个 `<h2>` 正是 get-ui 通过 npm 包渲染的，包源码在 model-explainer/frontend。
3. 系统（和我）没拿代码证据挑战它：回滚了正确的修复 → 把「UI 文案归 get-ui」写进 get-dev wiki
   当成规则 → agent 为迁就错误前提，把包组件 fork 进 get-ui（get-ui!12）、改了 import 架构。
4. 用户第二天指出：原先的改动才是对的，get-explainer-view 就该来自 model-explainer library。

## 根因

- **证据与指令冲突时，选了顺从而不是把证据摆出来。** 事发前我已经查到：字面串唯一出处是
  model-explainer/frontend、get-ui 经 npm 包消费——这些证据支持「原改动是对的」。
- **把未经验证的 review 结论写进了 KNOWLEDGE。** wiki Ownership 段、计划 prompt 规则 5 都是
  从一句 review 评论推导出来的规则，没有先核对渲染链路。
- **为迁就判断而改变架构。** 指令说「UI 在 get-ui」，agent 就把库组件复制进 get-ui——用改架构
  来满足一条可改正的判断，把错越做越大。

## 解法（均已上线）

- get-dev wiki Ownership 段改写为渲染链路事实（`e0aa631`）：ExplainerView 的串归
  model-explainer/frontend（发布新版本 + get-ui 升依赖才到线上）；get-ui 自有组件是另一条路径；
  **归属以精确 grep + 追 import 的代码证据为准，issue/review 都可能错**；禁止为文案 fork 组件。
- 计划/执行 prompt（`e1b075d`）：文案类需求先追渲染链路；与 issue/review 冲突时以证据为准、
  把证据写进计划/回帖；只为文案不改架构、不 fork 包组件。

## 预防

- 人的 review 和 issue 描述都是**假设**，代码是 ground truth；冲突时先展示证据再动手。
- 单条事件不足以升级成知识库规则：写 wiki 前先验证断言本身（渲染链路能验证）。
- 「改架构来迁就一条判断」是红灯：出现这个念头时，停下来核对前提。
