---
name: session-splitter
description: Splits a batch of tasks into parallel sub-sessions. Scores each task (complexity index 1 to 5, number of files to change), picks the model and effort it deserves, spots dependencies and shared files, then launches every independent session with a complete brief and merges the results in order. Use when the user hands over several tasks to do "at the same time", "in parallel", "in sub-sessions", or asks to spread the work across the right models. Triggers: "split into sessions", "run these in parallel", "assign the right model to each task", "découpe en sous-sessions", "lance tout en parallèle".
---

# Split a batch of tasks into sub-sessions

Goal: every task runs in its own session, on the model it deserves, and no two sessions step on each other. The main session stays the orchestrator: it scores, launches, relays questions, checks and merges.

## 1. List and frame the tasks

- Restate each task as one verifiable sentence ("done when …"), quoting the user's words where they fix a business rule.
- Group what must land together (same data model, same screen); separate what can live alone.
- A task of a few tool calls (one edit, one question) is done in the main session, not in a sub-session.

## 2. Measure each task

For each task, look at the code (grep, `graphify query` if `graphify-out/` exists) and note:

**Files to change (F)**: count the files really touched (models, migrations, routes, services, pages, components, tests). Estimate wide rather than short.

**Complexity index (C, 1 to 5)**: one point per criterion present, capped at 5, minimum 1.
- data model change or migration on existing data;
- API and front end to change together;
- ambiguous business rule, or one to confirm with the user;
- security, permissions, money, official documents or personal data;
- new infrastructure or integration (push notifications, files, external service, scheduled job);
- several modules touched, or a dependency on another task of the batch.

**Score = C × 2 + F tier** (F ≤ 3: 0; 4 to 10: 2; 11 to 25: 4; over 25: 6).

## 3. Pick the model and the effort

| Score | Level | Model | Effort |
|---|---|---|---|
| 0 to 3 | trivial | in the main session, or the cheapest tier (Haiku) | low |
| 4 to 7 | simple | mid tier (Sonnet) | medium |
| 8 to 11 | medium | mid tier (Sonnet); top tier (Opus) if the business rule is fuzzy or real data is at stake | high |
| 12 and up | complex | top tier (Opus, or the main session's model) | high |

- A sub-session cannot run a model above the main session's: anything higher is ignored.
- A task touching security, destructive migrations or official documents gets at least the top tier, whatever its score.
- Use the model identifiers of the environment (e.g. `claude-opus-…`, `claude-sonnet-…`, `claude-haiku-…`).

## 4. Dependencies and shared files

- List the files several tasks would touch (models, migrations, `api.ts`, `types.ts`, menu, module registry…).
- A task that needs another's result (a field, a service, a table) is not parallel: give the shared piece to one session, and either launch the other afterwards or push the dependent part into a small follow-up step.
- For unavoidable shared files, name one owner per file or announce the merge order; the other sessions make minimal additions only.
- Each session gets its own worktree, cut from the up-to-date base branch. If the base name contains parentheses, create a local alias (`git branch <alias> <commit>`) and never push it.

## 5. Write each session's brief

The brief is the session's only context. It holds:
1. the user's request, quoted where it carries a rule;
2. the files and code area concerned;
3. what is out of scope, and the other sessions' files not to touch;
4. "done when": tests to write or pass, typecheck, build, check in the browser;
5. the business rules to confirm: the session asks the user (or the main session) before inventing;
6. the project's git and pull request rules (CLAUDE.md or equivalent), in full: commit format, branch naming, when to open the PR, PR body, screenshots;
7. the instruction to stop its dev servers and test databases at the end.

## 6. Launch and follow

- Announce the plan to the user as a table: task, F, C, score, model, dependencies.
- Launch all independent sessions in one message. In the Claude desktop app: `start_session` with `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: true`, `model` and `effort` from the table, `source_branch` = the up-to-date base. In the Claude Code CLI: one worktree per task (`git worktree add`), then `claude --model <id> "<brief>"` in each, or the Agent tool with `isolation: "worktree"` when the user wants the results back in this session.
- Relay the sessions' questions to the user (one grouped question when possible) and send the answers back word for word.
- On each PR: check the absence of unwanted attribution, the mergeable state and the files touched, then merge in the announced order; after the last merge, rerun tests, typecheck and build on the base.
- Never launch a session the user did not ask for.
