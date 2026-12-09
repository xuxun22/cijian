# gotcha：UI 文案类 issue 建错仓——按「字面串源码」选仓库选错了

> 日期：2026-12-09 · 仓库：get-dev(wiki) / cijian-agent(prompt) · 类别：gotcha · 状态：已修

## 症状

`model-explainer#1`「把标题 *Neural Tree Web Overview* 改成 *Overview of Neural-Tree Web*」，
agent 改的是 `model-explainer/frontend/src/lib/ExplainerView.jsx:373`，开了草稿 MR !25。
review 指出：**这是个错误的修复，model-explainer 的 UI 不在该项目下，而在 get-ui**。

## 根因

1. 这串标题**唯一的字面源文件确实在 model-explainer**（`frontend/` 是 npm 包
   `@get-aico/get-explainer-view` 的源码，发布后由 get-ui 消费打包）；get-ui 自己的 src
   里只有相似文案（`key: 'Neural Tree Web'`），没有这个连字符字面串。
2. get-dev wiki 只记了「谁发布、谁消费」（system-architecture、get-ui.md 的 npm 段），
   **没有「用户可见文案归 get-ui」的所有权规则**，也没写「改 frontend 不发布+升依赖就到不了线上」。
3. 计划按「字面串源码归属」选了 model-explainer，把「要发新包 + get-ui 升依赖」写进风险注记，
   而不是判定 issue 建错了项目。
4. 计划 prompt 没有「文案类需求先定归属；issue 建错项目要在计划里指出」的规则。

## 解法（均已上线）

- **get-dev wiki 补 Ownership 段**（`4a8c61e`）：model-explainer.md（frontend 只是 npm 包源码；
  UI 文案归 get-ui；改 frontend 到不了线上）、get-ui.md（UI 文案变更落这里；两套渲染并存
  ——自有组件 + npm 包——grep 两处再定）、system-architecture 影响表补 UI copy 行。
- **计划 prompt 规则 5**（`b9e2e62`）：需求涉及用户可见文案先按 KNOWLEDGE Ownership 定归属；
  issue 建错项目要在计划里指出，不将错就错。
- 附带修的 bug：`deposit_issue_stub` 曾 `git add wiki` 整目录提交，把人工未提交的 GXK 笔记
  扫进 agent 的提交（4ae3b63）→ 改为先查干净度、只 stage 桩条目涉及的三个文件（`f5362fe`）。

## 预防

- 给 get 建 issue 时先想清楚它该落在哪个仓；agent 的计划里「应改 X」的结论要当回事。
- review 里出现「改错仓」时，评论迭代会带着完整上下文重新判断——wiki 的 Ownership 段是它
  判归属的第一依据，两边（get-ui / model-explainer）都要写清楚。

## 相关

- [get-mr-loop](get-mr-loop.md)：PR 评论迭代流程
- [get-takeover](get-takeover.md)：KNOWLEDGE 装配与 wiki 维护
