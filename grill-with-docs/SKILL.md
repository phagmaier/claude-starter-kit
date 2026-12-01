---
name: grill-with-docs
description: Settle an idea, project, or major change through a detailed interview, saving decisions as they settle, then write the docs agents implement from (spec, task list, agent instructions). Use when the user wants to plan a new project or feature and document it for implementation.
license: Complete terms in LICENSE
---

# Grill with Docs

Turn an idea into the documents later agents build from. The interview settles what the user wants; the documents make it actionable in fresh sessions without the conversation.

## Interview

Run the interview with [grilling](../grilling/SKILL.md). Record settled decisions and terms as they settle with [domain-modeling](../domain-modeling/SKILL.md), using the layout in [PROJECT-DOCS.md](../domain-modeling/PROJECT-DOCS.md). Saving decisions to local docs is part of this workflow and needs no confirmation for each edit.

When the project has a UI and its look isn't settled, offer to build two or three visually distinct prototypes with [prototype](../prototype/SKILL.md) rather than asking the user to describe the design in words. Let the user pick and react, then iterate on the chosen one if asked. Keep the chosen prototype in `docs/prototypes/` for implementing agents and delete the rest.

## Write the docs

When the interview closes, write or update:

1. `docs/SPEC.md` using [to-spec](../to-spec/SKILL.md).
2. `docs/TASKS.md` from the spec using [to-tasks](../to-tasks/SKILL.md).
3. `AGENTS.md` with the project summary, stack and commands, invariants, and how to verify work, as described in PROJECT-DOCS.md. Add `CLAUDE.md` containing `@AGENTS.md` if it doesn't exist. Include only what is known now; implementation sessions fill in commands and gotchas as they appear.

Follow existing project docs and conventions instead when they exist.

## Hand over for review

List the documents written, summarize the scope, and name the open questions. Ask the user to review the spec and tasks. If the user revises the spec, update the tasks to match. Do not start implementing.
