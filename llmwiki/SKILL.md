# llmwiki skill（指针）

**本文件不再维护，也不被任何工具加载。**

实际生效的 skill 在 `~/work/cijian-skills/shared/llmwiki/SKILL.md`（agent 级技能仓，
全局挂载，cijian 与 get 共用一份正文；项目差异在它的 `references/` 里）。规则改动只改那一份。

> 历史原因：初始提交里同时存在本文件和 `.opencode/skill/llmwiki/SKILL.md` 两份拷贝，
> 2026-11-18 只改了当时生效的那份（「提交」语义被写成「提交=commit，推送等『推送』」），
> 本文件还留着「commit && push」的旧规则，导致两边长期矛盾。
> 2026-11-22 爸爸纠正「提交 == git commit + git push」后改为指针，杜绝再分叉。
> 2026-12-17 起 `.opencode/skill/llmwiki` 也迁进了技能仓（ADR-010），本仓不再放任何 skill 正文。
> 详见 `pages/devflow-commit-push.md`。
