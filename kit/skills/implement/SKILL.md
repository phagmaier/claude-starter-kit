---
name: implement
description: Implement the next task (or a named task or milestone) from the project's task list, then verify, review, commit, and update the docs for the next session. Use when the user asks to implement, continue, or work on planned tasks.
user-invocable: false
license: Complete terms in LICENSE
---

# Implement

Work through planned tasks so that each session leaves the project committed, working, and documented well enough that a fresh session can pick up the next task with no other handoff. The project docs are described in [PROJECT-DOCS.md](../domain-modeling/PROJECT-DOCS.md).

## Scope

By default, do the Next task in `docs/TASKS.md`, then stop. If the user names a task, do that one. If they name a milestone or say to keep going, continue through tasks until that scope is done, a decision only the user can make blocks all remaining work, or context is running low.

If the project has no task list, implement the request directly and use the same verify, review, and commit steps.

## 1. Orient

Read `AGENTS.md`, then the Status section of `docs/TASKS.md`, then the task, then only the spec sections and files the task names. Check the working tree for uncommitted changes before starting, and leave unrelated changes alone.

If the task is in an outlined milestone, first detail that milestone using [to-tasks](../to-tasks/SKILL.md), then continue.

## 2. Implement

Make the smallest change that meets the task's "Done when". Use [tdd](../tdd/SKILL.md) for logic and behavior, [frontend-design](../frontend-design/SKILL.md) for visual work, and look up library APIs in current documentation rather than writing them from memory.

The spec is authoritative for behavior. If code and spec disagree, fix the code, or ask the user when the spec seems wrong, then update the spec to match the decision.

If the task turns out too big for one session, split it in the task list, finish the first part, and commit it.

## 3. Verify

Run the checks `AGENTS.md` lists, including looking at the UI for visual changes. Verify every "Done when" item. Investigate failures rather than weakening tests or requirements to get a pass. Report failures that existed before your change instead of hiding them.

## 4. Review

The task is not done until the review's findings are fixed or recorded as tasks.

- **Meaningful change, and subagents are available:** have a subagent review the diff using [review-changes](../review-changes/SKILL.md). Give it the task, its "Done when", the relevant spec sections, and the diff. Don't give it your reasoning, so its view stays independent. Fix the concrete findings and rerun the affected checks.
- **Trivial change, or no subagents:** reread the diff against "Done when" and check that the tests actually test the behavior.

Larger concerns that are outside the task become new tasks, not scope creep.

## 5. Commit

Commit the task's changes, and only those, as one commit:

```
T004: Users can change their email address

What changed and anything a future reader of git log needs.
Checks: pnpm check, pnpm test (212 passed), e2e settings flow.
```

Never commit secrets, local data, or build output. If the branch tracks a remote, push after committing. Never force-push or rewrite published history.

## 6. Update the docs

- Remove the finished task from `docs/TASKS.md`. Set Next and Last done (with the commit hash), and replace the notes for the next session with anything it needs that the docs don't already say.
- If an agent made a mistake the next agent would likely repeat, add one line under Gotchas in `AGENTS.md`. If commands or verification steps changed, update `AGENTS.md`.
- If behavior changed, update the spec, and the README where it describes that behavior.
- If what you learned changes later tasks, revise them. If it changes agreed scope, ask the user.

Commit doc updates with the task, or as an immediate follow-up commit.

## Review tasks

A milestone review task reviews the recorded commit range (from Last review to HEAD) using [review-changes](../review-changes/SKILL.md), in a subagent when available. Look for duplication across tasks, inconsistency, drift from the spec or architecture, and test gaps. Fix small findings, add larger ones as tasks, then set Last review to the current commit.

## Stopping early

If blocked on a decision only the user can make, mark the task `Blocked:` with the question and move to the next unblocked task within scope. If context is running low mid-task, stop cleanly: commit only if the project still works, and write what is done and what remains under the task.

## Report

Report what was done, the checks and review results, the commit, and the Next task. A fresh session can continue by implementing it.
