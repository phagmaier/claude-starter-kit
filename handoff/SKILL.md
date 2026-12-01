---
name: handoff
description: Write a pasteable prompt that lets a fresh agent continue the current work, with only the context it can't get from files. Use when the user asks for a handoff, a prompt for a new agent or session, or to continue elsewhere because the conversation is long.
argument-hint: "What should the next agent focus on?"
license: Complete terms in LICENSE
---

# Handoff

Give a fresh agent what it needs to continue the work: the goal, the next step, and the context that exists only in this conversation. Anything already written in files is referenced by path, not repeated.

## 1. Save what should outlast the handoff

If the conversation settled something that belongs in a project document, write it there first: a decision in the spec, a lesson in `AGENTS.md`, progress or next-session notes in the task list. The message then points to it instead of carrying it. Skip this when there are no project docs, or when the work isn't a project.

## 2. Write the message

Include, omitting anything empty:

- **Goal:** what the overall work is for, and the next agent's specific assignment, focused on what the user asked it to focus on.
- **Read first:** paths to the instruction files and docs that hold the context, such as `AGENTS.md`, the spec, and the task list. Name them; don't summarize them.
- **State:** what's done and what isn't, uncommitted changes, branch, and anything running or half-finished.
- **Context from this conversation:** decisions and user preferences not written anywhere, what was tried and failed and why, and open questions.
- **Next step:** the concrete first action.

Write it for a reader with no access to this conversation. Use absolute paths when the next agent may start in a different directory. State the authorization the user has already given, such as permission to commit, so the next agent neither exceeds it nor asks again. Never include credentials or secrets.

End the message by telling the next agent to check the current files and repository state before acting, since things may have changed since the handoff.

## 3. Deliver

Return the message in one copyable code block, as short as it can be while still complete. Save it to a file only if the user asks or it would be impractical to paste; then give the absolute path and a one-line prompt that points to it.
