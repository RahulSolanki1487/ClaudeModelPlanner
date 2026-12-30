---
name: plan-then-delegate
description: Use for any project development or multi-step task (coding, research and writing, data analysis). The expensive planner model (Fable) writes a compact plan, gets screen design mockups approved before any UI is built, and reviews results. Cheaper models (Sonnet, Opus) do the actual work. Fixes go back to the cheaper model. Triggers on feature work, refactors, new projects, big research or analysis jobs, or when the user says "save tokens".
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
# Progress
<approvals given, tasks done, files changed, next step>
# Tried and failed
<approach and why it did not work>
```

Rules: each task must be independent enough to hand to an executor with no other context. Tag `opus` only for tasks involving tricky logic, security, architecture-sensitive changes or ambiguous requirements. Everything else is `sonnet`.

### 2. Plan approval (user)
Show the plan to the user (tasks, model tags, done criteria). Wait for approval or edits. If the plan includes UI work, go to step 3, the only other mandatory checkpoint. Otherwise go to step 4. After the last approval, run to the end without further questions.

### 3. Design mockups and approval (required for any UI work)
If any task adds or changes a screen, page, dialog or visible component, no UI code is written until the user has seen mockups and approved them. Skip this step only when nothing visible changes (backend, scripts, research, data work) or the change is a text or colour tweak.

1. Spawn a `sonnet` subagent to create the mockups. Prompt template:

```
Read PLAN.md. Create design mockups only, no application code.
Write self-contained static HTML files to mockups/, one per screen, plus mockups/index.html showing all screens on one page.
Use realistic sample data. Follow the project's existing styles if it has any. Show the empty, loading and error states where they matter, and both desktop and mobile widths for web and mobile apps.
Reply in at most 10 lines: screens drawn, design choices made, open questions.
```

2. **Show the mockups to the user.** A file path in a report is not enough on its own. Publish `mockups/index.html` as a private artifact or preview if the environment can, otherwise open it in the browser, and always give the path. List the screens in one line each.
3. Ask for approval and **stop. Wait for the reply.** Approval of the plan is not approval of the design, and silence is not approval.
4. If the user asks for changes, send them to the mockup subagent, show the updated mockups and ask again. Repeat until approved. The 2-round fix limit does not apply here.
5. Once approved, add a `# Designs` section to `PLAN.md` mapping each UI task to its mockup file.

### 4. Execute (cheaper models)
For each task, spawn a subagent with the Agent tool, setting `model` to the tagged model (`sonnet` or `opus`). Run independent tasks in parallel. Prompt template:

```
Read PLAN.md, including Tried and failed. Do task <N> only. Touch only the listed files unless unavoidable.
If PLAN.md lists a mockup for this task, match its layout, content and states.
When finished, reply with at most 15 lines: files changed, what you did, how you verified it, anything uncertain.
Do not paste file contents or long logs.
```

The executor does its own testing (run tests, linters, build) before reporting.

### 5. Review (planner)
The reviewer reads only: PLAN.md, the executors' short reports, and the diff (`git diff`, or the changed output files). It does not re-read the whole codebase. Apply the review checklist and the per-task done criteria. A UI task also fails if it differs from its approved mockup. Output a verdict per task: PASS or FAIL with specific, actionable feedback.

### 6. Fix loop (cheaper model, max 2 rounds)
For each FAIL, re-invoke the same model tier as the original task (Opus for hard tasks) with this template:

```
Read PLAN.md, including Tried and failed. Task <N> failed review. Feedback:
<specific issues>
Fix only these issues. Reply in at most 10 lines.
```

Then the planner re-reviews only the fixed parts. Stop after 2 fix rounds. If something still fails, escalate: tell the user exactly what is failing and why, rather than looping.

### 7. Finish
Report to the user in a few lines: what was done, what passed review, anything unresolved. Offer to delete `PLAN.md` and `mockups/` or keep them.

## Handoff and resume
`PLAN.md` is also the handoff file, so a fresh session can continue without the old chat.

- The planner updates `# Progress` after each approval, task report and review: what is done, what has changed, what comes next.
- It adds to `# Tried and failed` whenever an approach is rejected or a review fails: what was tried and why it did not work. Mark anything unverified as a guess.
- When the user takes a break, or the same problem survives 2 fix rounds, bring both sections up to date and suggest `/clear`, then "Read PLAN.md and continue."
- **Resuming:** if `PLAN.md` already exists for this goal, read it first and continue from `# Progress`. Do not plan again, repeat a failed approach, or ask again for an approval recorded there. If it is for a different goal, ask before replacing it.

## Token-saving rules

- Planner context stays small: summaries and diffs only, never full file dumps.
- Executors get a spec file, not the whole conversation.
- Mockups are drawn by Sonnet, not the planner.
- One review pass plus at most 2 fix rounds. Never loop until perfect.
- Trivial tasks (a one-line change, a quick question): skip this workflow and just do it.

## Environment notes

- **Claude Code:** use the Agent tool's `model` parameter as above.
- **API / Agent SDK:** planner model `claude-fable-5-2`; executors `claude-sonnet-5-5` or `claude-opus-5-5`; pass `PLAN.md` content as the executor's prompt.
- **claude.ai / Cowork chats:** subagent model choice may not be available. Tell the user which phase needs which model, and ask them to switch the model selector between plan, execute and review phases.

## Task-type tweaks

- **Coding:** done criteria are tests passing, build succeeding, lint clean. Review the diff. With a UI, mockup approval comes before the first line of UI code.
- **Research and writing:** executors gather sources and draft sections. Review checks claims against sources and the requested structure.
- **Data analysis:** executors run the code and save outputs to files. Review checks the method, the numbers against the raw data, and conclusions against results.
