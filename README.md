# daily-retrospective

A Codex skill for generating structured end-of-day work retrospectives from same-day Codex conversations, thread activity, and a small amount of high-value web research.

## What It Does

- Summarizes what was completed today
- Extracts concrete learnings and knowledge gaps
- Infers business-driven technical requirements from daily work
- Suggests focused next steps for tomorrow
- Adds a few relevant external references when they genuinely help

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

## Example Prompt

```text
Use $daily-retrospective to create a concise daily review from today's Codex work and a few high-value external references.
```

## Notes

- The skill is designed to work well with a daily Codex automation.
- The report format is optimized for fast review and long-term accumulation.
