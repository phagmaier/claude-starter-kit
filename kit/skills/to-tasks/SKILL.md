---
name: to-tasks
description: Turn a spec into the project task list (docs/TASKS.md) of session-sized, vertically sliced tasks with clear done criteria, grouped into milestones with review checkpoints. Use when the user wants work planned for implementation, or when an outlined milestone needs detailing.
user-invocable: false
license: Complete terms in LICENSE
---

# To Tasks

Turn the spec into a task list that fresh implementation sessions work through one task at a time. The task list's place among the project docs is described in [PROJECT-DOCS.md](../domain-modeling/PROJECT-DOCS.md); its format is in [TASK-FORMAT.md](TASK-FORMAT.md). Follow the project's existing task list format if it has one.

## Read

Read the spec, `AGENTS.md`, any existing task list, and enough code to know what already exists. When refining an existing list, keep its task IDs, user edits, and notes.

## Choose how much to detail

- **Small or well-understood project:** detail every task now so the user can review the whole plan.
- **Large or uncertain project:** detail the first milestone. List later milestones as outlines: goal, spec sections, and rough task titles. An outlined milestone is detailed when work reaches it, using what implementation has taught.

State which you chose and why.

## Cut the tasks

- **Size:** one task fits in one fresh session, including orientation, implementation, verification, review, and commit, with room to spare. If a session would spend more effort reading context than doing the work, merge tasks.
- **Vertical slices:** each task delivers an observable result and leaves the project working. The first task is usually the foundation: scaffold, tooling, test setup, and the commands in `AGENTS.md`.
- **Order:** get a minimal working skeleton first, then the riskiest or most uncertain work, then breadth, then polish.
- **Split** when the title needs "and" to join independent outcomes, when "Done when" needs more than about five checks, or when the work spans unrelated areas. **Merge** when a task has no result that can be observed on its own.
- **Explore first** when a question must be answered before work can be planned. Make it a bounded task whose result is the answer.
- **Self-contained:** name the spec sections and likely files, so a fresh session reads only what it needs.
- **Dependencies:** list only real ones.

## Milestones and reviews

Group related tasks into milestones. End each milestone with a review task: review the commits since the previous review using [review-changes](../review-changes/SKILL.md), looking for problems that per-task reviews miss, such as duplication across tasks, inconsistency, drift from the spec or architecture, and test gaps. The review fixes small findings itself and adds larger ones as tasks.

## Check coverage

Every requirement in the spec must map to a task, an outlined milestone, or an explicit deferral in the spec's scope. Report any gaps.

## Finish

Report the path, the milestones, how much was detailed, and anything that needs the user's decision. Don't start implementing.
