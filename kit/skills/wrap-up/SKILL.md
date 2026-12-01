---
name: wrap-up
description: Save all work and progress notes so the user can safely close the app and continue later in a fresh session. Use when the user is done for the day, wants to stop, or the conversation has gotten long.
disable-model-invocation: true
license: Complete terms in LICENSE
---

# Wrap Up

Make sure a fresh session can continue the work from files alone, then tell the user how to pick up again.

1. **Save the knowledge.** Write anything settled in this conversation to where it belongs: decisions in `docs/SPEC.md`, progress and notes for the next session in the Status section of `docs/TASKS.md`, and lessons a future session would otherwise repeat under Gotchas in `AGENTS.md`. Include anything half-finished and what remains of it.
2. **Save the work.** Commit everything that works. If something is half-done and broken, don't commit it as if it were finished: either finish it, or record it under the task and commit only the parts that work. Push if the project has a GitHub repository.
3. **Tell them.** In three lines or fewer:
   - Everything is saved, and backed up to GitHub if it was pushed.
   - Next time, open the Code tab, choose the folder `Claude Projects\<name>` in their user folder, and type the command that fits, usually `/build-next`.
   - In one line, what that next session will do first.
