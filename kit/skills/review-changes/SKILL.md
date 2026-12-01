---
name: review-changes
description: Review code changes (a task's diff, a commit range, a branch, or the working tree) against the spec, the task's done criteria, project standards, and test quality. Use when asked to review changes or code, and when implement or a milestone review task needs a review.
user-invocable: false
license: Complete terms in LICENSE
---

# Review Changes

Judge whether a change does what was intended and whether it is sound. Report concrete findings backed by code, requirements, or reproducible behavior, not speculative style preferences.

## Scope

Work out what is being reviewed and say so:

- **Task review** (from [implement](../implement/SKILL.md)): the task, its "Done when", the relevant spec sections, and the diff. Return findings only; the caller fixes them.
- **Milestone review** (a review task in the task list): the commit range since the last review. Besides the checks below, look for problems that per-task reviews miss: duplication across tasks, inconsistent patterns or naming, drift from the spec or architecture, and gaps in test coverage across the milestone.
- **Ad hoc** (the user asks): the working tree, a branch, a commit, or a range. Report findings, and fix them only if asked.

For working-tree reviews, include staged, unstaged, and untracked files (`git status --short`); an empty `git diff` does not mean there is nothing to review. Read the surrounding code and callers needed to judge the change, since a diff alone hides assumptions. Read `AGENTS.md` and the relevant spec sections for the intended behavior.

## Check

- **Requirements:** every intended behavior is implemented, including edge and failure states. Nothing unrequested slipped in. For tasks, every "Done when" item is actually met.
- **Correctness:** bugs, broken invariants (see `AGENTS.md`), data loss, security, and performance problems where relevant.
- **Code:** follows project conventions. Flag duplication, confusing names, or needless abstraction only when you can name a concrete cost.
- **Tests:** they test the behavior with expected values derived independently of the implementation. They would fail if the behavior broke, don't merely confirm mock setup, and aren't redundant. Note required behavior that has no test.

Run checks when they add evidence, such as a test that should fail or a type check. Passing tests don't prove the requirements were met.

## Report

List findings by severity. Give each its location, the situation that triggers it, the consequence, and a suggested fix when one is useful. Separate defects and requirement gaps from optional improvements. Don't invent findings to fill a list; if there are none, say so, along with anything you couldn't verify.
