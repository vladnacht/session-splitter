# session-splitter

A Claude Code skill that turns a batch of tasks into parallel sub-sessions, each on the model it deserves.

For every task it counts the files to change, scores the complexity (data model, API + front, fuzzy rule, security, new integration, cross-module), derives a score and maps it to a model and an effort level. It then finds the dependencies and the shared files, writes a self-contained brief per session, launches the independent ones in one go and merges the pull requests in the announced order.

## Install

```
mkdir -p ~/.claude/skills && git clone <this repository> ~/.claude/skills/session-splitter
```

Then, in any project: "split these into sessions: …" or `/session-splitter`.

## Requirements

Claude Code. Parallel sessions use the Claude desktop app's `start_session`; in the CLI the skill falls back to one git worktree per task.
