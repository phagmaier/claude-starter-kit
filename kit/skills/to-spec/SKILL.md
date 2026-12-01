---
name: to-spec
description: Turn settled conversation and project decisions into the project spec (docs/SPEC.md) with clear behavior, scope, and verification criteria. Use when the user wants requirements captured for implementation.
user-invocable: false
license: Complete terms in LICENSE
---

# To Spec

Write the spec an agent implements from: what to build and why, precise enough that a fresh session can act on it without the conversation. The spec's place among the project docs is described in [PROJECT-DOCS.md](../domain-modeling/PROJECT-DOCS.md).

## Gather

Read the conversation, project docs, and relevant code. Reuse settled answers; don't restart the interview. If an unresolved choice materially changes the requirements, ask one focused question; otherwise record it under Open questions. Keep desired behavior distinct from current behavior, and accepted decisions distinct from proposals.

## Write

Update `docs/SPEC.md` (or the project's existing spec). Scale the structure to the project:

- **Goal and context:** the problem, who it's for, the outcome.
- **Behavior:** concrete flows, edge and failure states, constraints.
- **Visual direction** (UI projects): the look chosen by the user, usually by picking among prototypes. Summarize what they chose and why in a few lines, and link the chosen prototype in `docs/prototypes/`.
- **Decisions:** accepted choices with reasons. Mark choices the user delegated to the agent.
- **Scope:** what's in, and what's explicitly out or deferred.
- **Verification:** observable acceptance criteria.
- **Open questions:** what's unresolved and whether it blocks implementation.

Describe behavior independently of the current code, so existing bugs don't become requirements. Use examples or small snippets when they remove ambiguity, but don't write a file-by-file coding plan. State each requirement once; link the glossary, ADRs, and prototypes rather than copying them.

## Finish

Report the path, the scope captured, and any blocking open questions. Tasks and progress belong in `docs/TASKS.md` (see [to-tasks](../to-tasks/SKILL.md)), not in the spec.
