# Contributing / 参与贡献

## Reporting a problem / 报告问题

The most useful report is a case where the skill produced a wrong report: which experiment, what went wrong (a number, a figure, a missed requirement), and the agent you used. Please remove personal data such as student IDs before sharing files.

最有用的反馈是它写错报告的案例：什么实验、错在哪里（某个数、某张图、漏了哪项要求）、用的是哪个代理。分享文件前请删掉学号等个人信息。

## Changing the skill / 修改技能

- Keep `SKILL.md` short and written for the agent; put details in `references/`.
- Deterministic checks go in `scripts/`, reusable templates in `assets/`.
- Do not commit generated PDFs, LaTeX auxiliary files, `results/`, build output or `__pycache__/`.
- Before opening a pull request, run `python3 -m py_compile scripts/*.py` and `--help` on any script you changed.
- If you change behavior, update both `README.md` and `README.zh-CN.md`, and add a line to `CHANGELOG.md`.

- `SKILL.md`保持简短、写给代理看，细节放`references/`。
- 确定性的检查放`scripts/`，可复用模板放`assets/`。
- 不提交生成的PDF、LaTeX中间文件、`results/`、构建产物和`__pycache__/`。
- 提PR前跑`python3 -m py_compile scripts/*.py`，改过的脚本跑一下`--help`。
- 行为有变化时，中英两版README一起改，并在`CHANGELOG.md`加一行。
