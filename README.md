# Lab Report Craft

English | [中文](README.zh-CN.md)

[![Version](https://img.shields.io/badge/version-v1.1.0--test.1-orange)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/agent-Codex%20%7C%20Claude%20Code%20%7C%20Kimi%20Code-2ea44f)](#install)

An agent skill for Codex, Claude Code and Kimi Code that writes Chinese university physics and engineering lab reports in LaTeX, where every result can be traced back to a script.

It is for students who write lab reports (大学物理, 近代物理, engineering labs) in Chinese with `ctexart`, and who already use an AI coding agent. It is not a template pack: it is a workflow the agent follows, plus scripts that check the agent's work.

## The problem it solves

An AI agent can produce a lab report that looks finished and is still wrong:

- a requirement from the lab handout was skipped;
- a fitted value was copied by hand into the text and no longer matches the data;
- the text, a table and a figure show three different numbers for the same quantity;
- a figure looks fine as a thumbnail, but the legend covers the data or the Chinese font is missing.

Lab Report Craft makes the agent read the handout first, compute every value with a script, insert values into LaTeX as macros instead of typing them, look at each rendered figure, and pass a set of checks before calling the report done. When something essential is unclear, such as a missing unit or an ambiguous requirement, the agent stops and asks instead of guessing.

## What a check looks like

A short report where the period and the length were typed by hand instead of coming from `results/params.tex`:

```text
$ python3 scripts/check_numerical_pipeline.py report.tex --params results/params.tex --strict

📊 数值管线检查报告
   总计发现数值: 3 个
   🔴 高风险 (疑似手动输入): 2 个

🔴 高风险项（建议核实是否应走数值管线）:
   [6:13]     2.0143  |  ...单摆周期测得 $T = 2.0143\ \mathrm{s}$，摆长 $L...
   [6:41]     1.0072  |  ...\mathrm{s}$，摆长 $L = 1.0072\ \mathrm{m}$。...
```

The fix is to generate those values in the analysis script and reference them as `\Tval` and `\Lval`. The script output is in Chinese because the reports are.

## Install

1. Clone it into one shared folder:

   ```bash
   git clone https://github.com/Rtiming/lab-report-craft.git ~/.ai-skills/lab-report-craft
   ```

2. Link it into the agents you use:

   ```bash
   # Codex
   mkdir -p ~/.codex/skills && ln -sfn ~/.ai-skills/lab-report-craft ~/.codex/skills/lab-report-craft
   # Claude Code
   mkdir -p ~/.claude/skills && ln -sfn ~/.ai-skills/lab-report-craft ~/.claude/skills/lab-report-craft
   # Kimi Code
   mkdir -p ~/.kimi/skills && ln -sfn ~/.ai-skills/lab-report-craft ~/.kimi/skills/lab-report-craft
   ```

3. Ask your agent, for example: "Use lab-report-craft to write the report from `handout.pdf` and `data.csv`." Or in Chinese: "用 lab-report-craft 根据讲义和数据写实验报告。"

## What you can ask for

| Mode | Use it when you want to | Checks it runs |
|------|-------------------------|----------------|
| `full-report` | write a complete report from the handout and data | the full workflow, stages 0–8: setup, reading the handout, data review, analysis, figures, collecting material, writing, proofreading, delivery |
| `final-submit` | get a PDF ready to hand in | compilation, strict number check, workflow evidence, full validation |
| `repair-only` | fix one thing: a compile error, a figure, a section | only checks related to the change |
| `figure-only` | make, extract or inspect figures | renders to PNG and looks at the result |
| `audit-only` | review a report you already have | the checks you choose |

Small repairs do not trigger the full submission gate, but the agent says which final checks have not been run.

## What it does not do

- It does not make up data. Missing or unclear data is a reason to stop and ask.
- It targets Chinese reports built with `ctexart` and XeLaTeX. English reports and Word documents are not covered.
- It does not replace your lab handout or your instructor's rules; the handout always wins.

## Scripts

All scripts are plain Python and accept `--help`.

| Script | What it checks or does |
|--------|------------------------|
| `scripts/check_numerical_pipeline.py` | finds numbers in the `.tex` that look typed by hand rather than coming from `params.tex` |
| `scripts/validate_report.py` | runs image, number, compilation and evidence checks together |
| `scripts/audit_workflow_evidence.py` | checks `workflow_evidence.json`: stages done, figures inspected, open issues, review status |
| `scripts/compile_report.py` | runs XeLaTeX as many times as needed for stable references |
| `scripts/pdf_to_png.py` | renders PDF figures or pages to PNG for visual checks |
| `scripts/extract_figures_from_pdf.py` | pulls images or page screenshots out of a PDF, such as a handout |

Typical use outside an agent:

```bash
cp ~/.ai-skills/lab-report-craft/assets/template.tex report.tex
python3 ~/.ai-skills/lab-report-craft/scripts/audit_workflow_evidence.py --init report.tex
python3 ~/.ai-skills/lab-report-craft/scripts/compile_report.py report.tex --verbose
python3 ~/.ai-skills/lab-report-craft/scripts/validate_report.py report.tex
```

## Requirements

- Python 3.10 or newer, with `numpy`, `scipy`, `matplotlib`, `pandas`, `PyMuPDF` and `Pillow`
- XeLaTeX with the `ctex` package (TeX Live or MacTeX)
- Optional: `pdftotext` for reading PDF handouts

## How it is organized

| Path | Contents |
|------|----------|
| `SKILL.md` | what the agent reads first: modes, principles, the workflow in short |
| `references/` | the full workflow (stages 0–8), self-check lists, practical notes on data, plotting and LaTeX, and when to ask the user |
| `assets/template.tex` | a generic `ctexart` report template |
| `scripts/` | the checks listed above |
| `docs/` | notes for people working on this repository |

## Status

`v1.1.0-test.1` is a test release that reworked the skill to run the same way in Codex, Claude Code and Kimi Code. `v1.0` is the earlier stable baseline. See [CHANGELOG.md](CHANGELOG.md).

Bug reports and examples of reports it got wrong are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
