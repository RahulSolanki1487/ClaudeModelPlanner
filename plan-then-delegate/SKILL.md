---
name: plan-then-delegate
description: Use for any project development or multi-step task (coding, research and writing, data analysis). The expensive planner model (Fable) writes a compact plan and reviews results. Cheaper models (Sonnet, Opus) do the actual work. Fixes go back to the cheaper model. Triggers on feature work, refactors, new projects, big research or analysis jobs, or when the user says "save tokens".
---

# Plan, then delegate

Goal: spend expensive tokens only on thinking (planning, review). Spend cheap tokens on doing (reading files, writing code, running searches, drafting).

## Roles

- **Planner/Reviewer** = the main session, ideally Claude Fable. It never does bulk work itself.
- **Executor** = a subagent on a cheaper model. Default Sonnet. Use Opus for steps tagged hard.
- **Fixer** = the same executor model, re-invoked with review feedback.

## Workflow

### 1. Plan (planner)
Do only the exploration needed to plan (skim structure, key files, the user's goal). Do not read everything. Write a compact spec to `PLAN.md` in the working directory:

```
# Goal
<one or two sentences>
# Constraints
<stack, style, things not to touch>
# Tasks
1. <task> | model: sonnet|opus | files: <paths> | done when: <checkable criterion>
2. ...
# Review checklist
<3-7 concrete checks the reviewer will apply>
```

Rules: each task must be independent enough to hand to an executor with no other context. Tag `opus` only for tasks involving tricky logic, security, architecture-sensitive changes or ambiguous requirements. Everything else is `sonnet`.

### 2. Approval checkpoint (user)
Show the plan to the user (tasks, model tags, done criteria). Wait for approval or edits. This is the only mandatory checkpoint. After approval, run to the end without further questions.

### 3. Execute (cheaper models)
For each task, spawn a subagent with the Agent tool, setting `model` to the tagged model (`sonnet` or `opus`). Run independent tasks in parallel. Prompt template:

```
Read PLAN.md. Do task <N> only. Touch only the listed files unless unavoidable.
When finished, reply with at most 15 lines: files changed, what you did, how you verified it, anything uncertain.
Do not paste file contents or long logs.
```

The executor does its own testing (run tests, linters, build) before reporting.

### 4. Review (planner)
The reviewer reads only: PLAN.md, the executors' short reports, and the diff (`git diff`, or the changed output files). It does not re-read the whole codebase. Apply the review checklist and the per-task done criteria. Output a verdict per task: PASS or FAIL with specific, actionable feedback.

### 5. Fix loop (cheaper model, max 2 rounds)
For each FAIL, re-invoke the same model tier as the original task (Opus for hard tasks) with this template:

```
Read PLAN.md. Task <N> failed review. Feedback:
<specific issues>
Fix only these issues. Reply in at most 10 lines.
```

Then the planner re-reviews only the fixed parts. Stop after 2 fix rounds. If something still fails, escalate: tell the user exactly what is failing and why, rather than looping.

### 6. Finish
Report to the user in a few lines: what was done, what passed review, anything unresolved. Offer to delete `PLAN.md` or keep it.

## Token-saving rules

- Planner context stays small: summaries and diffs only, never full file dumps.
- Executors get a spec file, not the whole conversation.
- One review pass plus at most 2 fix rounds. Never loop until perfect.
- Trivial tasks (a one-line change, a quick question): skip this workflow and just do it.

## Environment notes

- **Claude Code:** use the Agent tool's `model` parameter as above.
- **API / Agent SDK:** planner model `claude-fable-5-2`; executors `claude-sonnet-5-5` or `claude-opus-5-5`; pass `PLAN.md` content as the executor's prompt.
- **claude.ai / Cowork chats:** subagent model choice may not be available. Tell the user which phase needs which model, and ask them to switch the model selector between plan, execute and review phases.

## Task-type tweaks

- **Coding:** done criteria are tests passing, build succeeding, lint clean. Review the diff.
- **Research and writing:** executors gather sources and draft sections. Review checks claims against sources and the requested structure.
- **Data analysis:** executors run the code and save outputs to files. Review checks the method, the numbers against the raw data, and conclusions against results.
