# ClaudeModelPlanner

## Usage

Copy `plan-then-delegate/` into `~/.claude/skills/` (global) or `.claude/skills/` (per project). To apply it to every project, add this to `~/.claude/CLAUDE.md`:

```
## Development workflow
For any non-trivial development task (features, refactors, new projects, large research or analysis), use the plan-then-delegate skill:
Fable plans and reviews, Sonnet or Opus subagents execute, max 2 fix rounds. Skip it for trivial one-line changes.
```
