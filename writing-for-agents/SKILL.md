---
name: writing-for-agents
description: Write or revise skills, AGENTS.md/CLAUDE.md instruction files, and other documents agents read, keeping them scoped, concise, and maintainable. Use when creating or editing a skill or agent instruction file.
license: Complete terms in LICENSE
---

# Writing for Agents

Write instructions that change what the agent does, in as few words as will reliably do it. Everything an agent loads costs attention, so each line has to earn its place.

## Put each rule in the right place

| Scope | Where | Loaded |
| --- | --- | --- |
| Personal preferences for every project | Global instructions (`instructions/coding.md` in the skills repo) | Every session, so keep it to a few one-line rules |
| One project's facts, commands, and gotchas | That project's `AGENTS.md` (with `CLAUDE.md` containing `@AGENTS.md`) | Every session in that project |
| A reusable method for one kind of task | A skill | Only when the task matches |

State each fact once and link to it from elsewhere. Don't copy facts that are cheap to read from the source, such as config values or package scripts, since copies go stale.

## Skills

- **Frontmatter:** `name` matches the directory. `description` says what the skill does and when to use it, with the phrases a user would actually say. The agent sees only the description when deciding whether to load the skill.
- **Invocation:** decide whether the agent may load the skill on its own (the default) or only when the user invokes it by name. Use explicit-only for skills that make sense only as a deliberate user action. In this repository, explicit-only means `disable-model-invocation: true` in `SKILL.md` and `policy: allow_implicit_invocation: false` in `agents/openai.yaml`, and the two must agree.
- **Body:** purpose first, then the workflow, then what "done" looks like. Put long conditional detail, examples, and templates in linked files in the skill's directory, and say when to read them.
- **Dependencies:** link other skills by relative path (`../other/SKILL.md`). Every link must resolve.

## Style

- Plain, direct language. Steps when order matters.
- Concrete beats abstract: one realistic example clarifies more than a paragraph of qualifiers.
- Give completion criteria that can be checked: a result observed, a file written, a decision recorded.
- Don't restate what the harness or global instructions already cover, such as general caution, permission to commit, or "don't publish without asking". Repeated caveats bury the instructions that matter.
- Let the agent make routine choices; tell it which decisions belong to the user.

## Maintain

Add rules in response to observed failures, not hypothetical ones. When revising, remove what is stale, duplicated, or ignored; pruning is often the best edit. Check that frontmatter is valid and links resolve after changes.
