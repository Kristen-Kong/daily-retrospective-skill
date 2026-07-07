# daily-retrospective

A Codex skill for generating structured end-of-day work retrospectives from same-day Codex conversations, thread activity, and a small amount of high-value web research.

一个用于生成“每日工作复盘”的 Codex skill。它会基于当天的 Codex 对话、线程活动，以及少量高价值外部资料，产出结构化日报，帮助你复盘业务推进、技术成长和下一步行动。

## Features

- Summarizes what was completed today
- Extracts concrete learnings and knowledge gaps
- Infers business-driven technical requirements from daily work
- Suggests focused next steps for tomorrow
- Adds a few relevant external references when they genuinely help

## 功能特性

- 总结当天完成了什么、推进到了哪里
- 提炼关键收获与待补知识
- 从业务任务反推出对应的技术要求
- 给出第二天最值得继续推进的方向
- 仅在确实有帮助时补充少量外部参考资料

## Use Cases

- Daily work review
- End-of-day learning summary
- Business-to-technology reflection
- Thread-based work log generation
- Personal growth tracking from real project work

## 适用场景

- 每日工作复盘
- 当天学习总结
- 从业务任务反思技术成长
- 基于 Codex 线程生成工作日志
- 长期追踪真实项目中的能力提升

## Included Files

- `daily-retrospective/SKILL.md`
- `daily-retrospective/agents/openai.yaml`
- `daily-retrospective/references/report-template.md`
- `daily-retrospective/references/thread-summarization-rules.md`
- `daily-retrospective/references/web-research-guidelines.md`

## Install

Copy the `daily-retrospective` folder into your Codex skills directory:

```bash
cp -R daily-retrospective "${CODEX_HOME:-$HOME/.codex}/skills/"
```

## 安装方法

把 `daily-retrospective` 目录复制到你的 Codex skills 目录：

```bash
cp -R daily-retrospective "${CODEX_HOME:-$HOME/.codex}/skills/"
```

## Example Prompt

```text
Use $daily-retrospective to create a concise daily review from today's Codex work and a few high-value external references.
```

## 示例提示词

```text
Use $daily-retrospective to create a concise daily review from today's Codex work and a few high-value external references.
```

## Output Structure

The generated retrospective is designed to include:

- `今日完成`
- `关键收获`
- `业务对应的技术要求`
- `待补知识`
- `外部补充`
- `明日建议`

## 输出结构

该 skill 生成的复盘通常包含以下部分：

- `今日完成`
- `关键收获`
- `业务对应的技术要求`
- `待补知识`
- `外部补充`
- `明日建议`

## Notes

- This skill works especially well with a daily Codex automation.
- The report format is optimized for quick review and long-term accumulation.
- The web research section is intentionally limited to avoid noise.

## 说明

- 这个 skill 非常适合配合每日定时自动化一起使用。
- 报告格式偏向“快速浏览 + 长期沉淀”。
- 外部资料部分刻意保持简洁，避免信息噪声。
