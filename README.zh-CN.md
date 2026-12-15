# Lab Report Craft

[English](README.md) | 中文

[![Version](https://img.shields.io/badge/version-v1.1.0--test.1-orange)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/agent-Codex%20%7C%20Claude%20Code%20%7C%20Kimi%20Code-2ea44f)](#安装)

让Codex、Claude Code、Kimi Code写大学物理和工程实验报告的AI代理技能：用LaTeX出中文报告，报告里每个结果都能追溯到生成它的脚本。

适合用`ctexart`写中文实验报告（大学物理、近代物理、工程实验），并且已经在用AI编程代理的同学。它不是模板合集，而是一套代理照着执行的工作流，外加一组检查代理有没有做对的脚本。

## 解决什么问题

AI写出来的实验报告，常常看着完整，实际是错的：

- 讲义里的某项要求漏做了；
- 拟合结果被手抄进正文，和数据已经对不上；
- 正文、表格、图里同一个量是三个不同的数；
- 图的缩略图没问题，放大后图例压住了数据，或者中文字体丢了。

Lab Report Craft让代理先读讲义，所有数值都由脚本计算，在LaTeX里用宏引用数值而不是手打，逐张查看渲染出来的图，最后过一组检查才算完成。遇到缺单位、要求有歧义这类关键问题，代理会停下来问你，而不是自己猜。

## 检查长什么样

下面这份短报告里，周期和摆长是手打的，没有来自`results/params.tex`：

```text
$ python3 scripts/check_numerical_pipeline.py report.tex --params results/params.tex --strict

📊 数值管线检查报告
   总计发现数值: 3 个
   🔴 高风险 (疑似手动输入): 2 个

🔴 高风险项（建议核实是否应走数值管线）:
   [6:13]     2.0143  |  ...单摆周期测得 $T = 2.0143\ \mathrm{s}$，摆长 $L...
   [6:41]     1.0072  |  ...\mathrm{s}$，摆长 $L = 1.0072\ \mathrm{m}$。...
```

改法是在分析脚本里生成这两个值，正文里写成`\Tval`、`\Lval`。

## 安装

1. 克隆到一个共用目录：

   ```bash
   git clone https://github.com/Rtiming/lab-report-craft.git ~/.ai-skills/lab-report-craft
   ```

2. 链接到你用的代理：

   ```bash
   # Codex
   mkdir -p ~/.codex/skills && ln -sfn ~/.ai-skills/lab-report-craft ~/.codex/skills/lab-report-craft
   # Claude Code
   mkdir -p ~/.claude/skills && ln -sfn ~/.ai-skills/lab-report-craft ~/.claude/skills/lab-report-craft
   # Kimi Code
   mkdir -p ~/.kimi/skills && ln -sfn ~/.ai-skills/lab-report-craft ~/.kimi/skills/lab-report-craft
   ```

3. 对代理说，例如：“用lab-report-craft根据`讲义.pdf`和`data.csv`写实验报告。”

## 可以让它做什么

| 模式 | 什么时候用 | 跑哪些检查 |
|------|------------|------------|
| `full-report` | 从讲义和数据写一份完整报告 | 阶段0到8全流程：环境准备、读讲义、审数据、处理数据、作图、搜集素材、撰写、校对、交付 |
| `final-submit` | 准备要交的PDF | 编译、严格数值检查、流程证据、综合验证 |
| `repair-only` | 只修一处：编译错误、一张图、一节文字 | 只跑和改动相关的检查 |
| `figure-only` | 生成、提取或检查图 | 转成PNG后直接看图 |
| `audit-only` | 审一份已有的报告 | 按你选的项目检查 |

小修小补不会强制跑提交门禁，但代理会说明还有哪些最终检查没跑。

## 不做什么

- 不编数据。数据缺失或不清楚就停下来问。
- 只针对用`ctexart`和XeLaTeX编译的中文报告，不管英文报告和Word文档。
- 不替代讲义和老师的要求，两者冲突时以讲义为准。

## 脚本

都是普通Python脚本，都支持`--help`。

| 脚本 | 作用 |
|------|------|
| `scripts/check_numerical_pipeline.py` | 找出`.tex`里疑似手打、没有来自`params.tex`的数 |
| `scripts/validate_report.py` | 一次跑完图片、数值、编译和流程证据检查 |
| `scripts/audit_workflow_evidence.py` | 检查`workflow_evidence.json`：各阶段是否完成、图是否看过、遗留问题、评审状态 |
| `scripts/compile_report.py` | 多轮XeLaTeX编译，直到交叉引用稳定 |
| `scripts/pdf_to_png.py` | 把PDF里的图或整页转成PNG，方便看图检查 |
| `scripts/extract_figures_from_pdf.py` | 从PDF（比如讲义）里提取图片或页面截图 |

不通过代理、直接用脚本的典型流程：

```bash
cp ~/.ai-skills/lab-report-craft/assets/template.tex report.tex
python3 ~/.ai-skills/lab-report-craft/scripts/audit_workflow_evidence.py --init report.tex
python3 ~/.ai-skills/lab-report-craft/scripts/compile_report.py report.tex --verbose
python3 ~/.ai-skills/lab-report-craft/scripts/validate_report.py report.tex
```

## 环境要求

- Python 3.10及以上，装好`numpy`、`scipy`、`matplotlib`、`pandas`、`PyMuPDF`、`Pillow`
- 带`ctex`宏包的XeLaTeX（TeX Live或MacTeX）
- 可选：`pdftotext`，用来读PDF讲义

## 目录结构

| 路径 | 内容 |
|------|------|
| `SKILL.md` | 代理最先读的入口：模式、原则、流程摘要 |
| `references/` | 完整流程（阶段0到8）、自查清单、数据处理与作图和LaTeX的实操说明、什么时候该问用户 |
| `assets/template.tex` | 通用`ctexart`报告模板 |
| `scripts/` | 上面列出的检查脚本 |
| `docs/` | 给维护本仓库的人看的说明 |

## 项目状态

`v1.1.0-test.1`是测试版，把技能改成在Codex、Claude Code、Kimi Code里行为一致；`v1.0`是更早的稳定基线。更新记录见[CHANGELOG.md](CHANGELOG.md)。

欢迎提交问题，尤其是它写错的报告案例，见[CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

MIT，见[LICENSE](LICENSE)。
