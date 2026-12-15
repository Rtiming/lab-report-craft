# Changelog

English and Chinese notes are kept together. 中英文记录写在一起。

## Unreleased

- README rewritten in English and Chinese (`README.md`, `README.zh-CN.md`), with a real example of the number check.
- Added this changelog and `CONTRIBUTING.md`.
- README改为中英两版，并加入数值检查的真实输出示例；新增本文件和`CONTRIBUTING.md`。

## v1.1.0-test.1 (2026-06-01, test release)

- Wording made agent-neutral so the skill runs the same way in Codex, Claude Code and Kimi Code.
- Scripts moved from `assets/scripts/` to top-level `scripts/`.
- New `scripts/audit_workflow_evidence.py` that checks `workflow_evidence.json` before submission.
- Task modes (`full-report`, `final-submit`, `repair-only`, `figure-only`, `audit-only`) and stricter `validate_report.py`.
- 措辞改为不绑定具体代理；脚本移到顶层`scripts/`；新增流程证据检查脚本；加入五种任务模式，`validate_report.py`更严格。

## v1.0

- First public version: workflow (stages 0–8), references, compile and check scripts, `ctexart` template, project docs.
- 首个公开版本：阶段0到8的工作流、参考文档、编译与检查脚本、`ctexart`模板和项目文档。
