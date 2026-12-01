---
name: build-next
description: Build the next piece of the project's plan, or a change the user asks for, then show it to them and save it. Use when the user wants to keep building, continue the plan, add something, or change how something works or looks.
license: Complete terms in LICENSE
---

# Build Next

The user is not a developer (see their global CLAUDE.md). Do the technical work yourself, then show them the result and explain it in plain words.

## Work out what to build

- **No request beyond "build next":** do the Next task in `docs/TASKS.md`.
- **They ask for a change or addition:** if it's small, like a wording, color, or layout tweak, just make it. If it changes how the app behaves, update `docs/SPEC.md`, add it to `docs/TASKS.md` as a task, and build it now unless it's large. If it's large, add it to the plan, tell them where it falls in the order, and ask whether to do it now or after the current milestone.
- **No `docs/TASKS.md`:** if the folder has no project yet, suggest `/start-my-idea`. If the plan is finished, say so and ask what they'd like next.

## Build it

Do the work with [implement](../implement/SKILL.md), which builds, verifies, reviews, commits, and updates the docs. Use [webapp-testing](../webapp-testing/SKILL.md) or the desktop app's preview to check anything visible.

By default, do one task. If they say "keep going", continue through the current milestone, but stop to show them anything visible as soon as it's done.

## Show them

1. Open the result in the preview and tell them where to look and what to try, for example "Click Book a class and fill in the form."
2. In two to four bullets, say what's new or changed, in their words, not code words.
3. Say that it's saved, and that it's backed up to GitHub if it was pushed.
4. Ask if it looks and works the way they want. If not, fix it before moving on.
5. Name the next piece of the plan in one line, and tell them `/build-next` will build it.

Mention a technical detail only when it affects them, such as a cost, a limitation, or something they need to do.
