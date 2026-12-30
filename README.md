# ClaudeModelPlanner

A Claude Code skill that cuts token cost on big tasks. An expensive planner model (Fable) writes a short plan and reviews the results. Cheaper models (Sonnet, Opus) do the actual work as subagents.

## How it works

1. **Plan.** The planner writes a compact `PLAN.md` with tasks, a model tag per task, and checkable done criteria.
2. **Approve.** You review the plan.
3. **Design (UI work only).** A Sonnet subagent draws screen mockups as static HTML. No UI code is written until you have seen and approved them.
4. **Execute.** Subagents on Sonnet (default) or Opus (hard tasks) do the work, in parallel where tasks are independent.
5. **Review.** The planner reads only the plan, the short reports and the diff, then marks each task PASS or FAIL.
6. **Fix.** Failed tasks go back to the same cheaper model, with at most 2 fix rounds. Anything still failing is escalated to you.

`PLAN.md` also records progress and what was tried and failed. After a break, or when a session gets stuck, run `/clear` and say "Read PLAN.md and continue."

It works for coding, research and writing, and data analysis. Trivial one-line changes skip the workflow.

## Installation

Copy `plan-then-delegate/` into `~/.claude/skills/` (global) or `.claude/skills/` (per project).

To apply it to every project, add this to `~/.claude/CLAUDE.md`:

```
## Development workflow
For any non-trivial development task (features, refactors, new projects, large research or analysis), use the plan-then-delegate skill:
Fable plans and reviews, Sonnet or Opus subagents execute, max 2 fix rounds. Skip it for trivial one-line changes.
```

## Repository layout

- `plan-then-delegate/SKILL.md`: the skill definition and workflow.

## Environments

- **Claude Code:** uses the Agent tool's `model` parameter.
- **API / Agent SDK:** planner `claude-fable-5-2`; executors `claude-sonnet-5-5` or `claude-opus-5-5`.
- **claude.ai / Cowork:** switch the model selector between the plan, execute and review phases.
