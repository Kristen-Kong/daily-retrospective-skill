---
name: daily-retrospective
description: Create structured daily work retrospectives from Codex conversations, thread activity, and a small amount of high-value web research. Use when Codex needs to generate an end-of-day review, daily report, work log, learning summary, or next-step plan based on the user's same-day tasks across one or more Codex threads, with concise external references that help tomorrow's work.
---

# Daily Retrospective

Create a consistent daily review that is grounded in what the user actually worked on, not generic productivity language. Favor accurate synthesis, concrete learning points, and a short list of helpful external references over exhaustive transcripts.

Read these references before drafting the final retrospective:
- `references/report-template.md` for the required output structure
- `references/thread-summarization-rules.md` for how to select and merge thread activity
- `references/web-research-guidelines.md` for how to keep external material relevant and compact

## Workflow

### 1. Build the day timeline

Identify the reporting date, timezone, and expected output path first.

If multiple same-day threads are available:
- include threads that clearly relate to the user's work
- exclude pure housekeeping or obviously unrelated chat
- merge repeated discussions of the same task

Capture only the information needed to answer:
- What did the user work on?
- What changed or progressed?
- What decisions or blockers appeared?
- What remains open?
- What technical capability did the business work implicitly require?

### 2. Group activity into task themes

Convert raw thread activity into 2-6 task themes. Each theme should describe:
- the objective or problem
- the work performed
- the outcome or current state

Prefer task-level summaries over turn-by-turn narration. If the same topic appears in multiple threads, combine it into one theme unless the threads produced materially different outcomes.

### 3. Extract durable insights

For each major task theme, look for:
- decisions that narrowed future work
- methods or heuristics that worked well
- mistakes, false starts, or constraints worth remembering
- knowledge gaps that slowed progress

Promote only the strongest points into the final `关键收获` and `待补知识` sections. Avoid empty aphorisms.

### 4. Judge business-driven technical requirements

For each major task theme, infer the technical demands hidden inside the business work. Convert vague business pressure into concrete technical expectations such as:
- product exploration that requires stronger research synthesis
- automation work that requires scripting, tooling, or integration depth
- delivery pressure that requires better debugging, testing, or reliability habits
- cross-system work that requires API, data flow, or architecture understanding

Write this section from the perspective of learning leverage:
- what the business task was really asking for technically
- what technical capability is currently sufficient
- what technical capability likely needs to improve next

Do not turn this into a generic competency review. Keep it tied to today's actual tasks and near-term growth.

### 5. Add focused external context

Use web research only to improve the user's next step. Search narrowly and prefer:
- official documentation
- primary project sources
- recent high-signal updates that may affect tomorrow's work

Limit this section to a few items. If web results do not materially improve the retrospective, omit the section rather than padding it.

### 6. Write the report

Follow `references/report-template.md` closely. The report must:
- stay grounded in same-day work
- be concise enough to review quickly
- include specific next actions
- include links for any external sources used

If asked to save the report, write it to the requested directory using the date-based filename. If asked to also post a thread summary, produce a 3-6 line abbreviated version that points to the saved report.

## Quality Bar

The retrospective is good when:
- a human can tell what was actually accomplished today
- the learning section contains concrete takeaways
- the knowledge gaps are actionable and specific
- the technical-requirements section translates business work into clear engineering growth signals
- the external references are directly useful for next-day work

The retrospective is weak when it:
- mirrors the conversation order instead of synthesizing
- overstates progress
- lists vague lessons such as "need more research"
- talks about technical growth in abstract terms without tying it to today's business tasks
- includes too many links or broad trend commentary
