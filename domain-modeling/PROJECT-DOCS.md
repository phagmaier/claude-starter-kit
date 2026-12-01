# Project docs layout

The standard set of documents agents build from. Each document has one job, so status and decisions are never duplicated and nothing goes stale in two places. If a project already uses different names or locations, keep them and map them onto these jobs.

| Doc | Job | Updated when |
| --- | --- | --- |
| `AGENTS.md` | What the project is, stack and commands, invariants that must never break, project-specific verification steps (how to run, test, and look at the app), and gotchas. No status or active-work notes. `CLAUDE.md` contains `@AGENTS.md` so every harness reads the same file. | Rarely: commands, conventions, or invariants change, or an agent made a mistake the next agent would repeat (add one line under Gotchas). |
| `docs/SPEC.md` | What to build and why: behavior, decisions with reasons, scope and exclusions, open questions. Authoritative for behavior. | Behavior or a decision changes. |
| `docs/TASKS.md` | Open work only. A status section at the top (Next task, Last done with commit hash, notes for the next agent), "checked, don't redo" notes, then the open tasks. Authoritative for progress. | Every implementation session. |
| `docs/GLOSSARY.md` | Domain terms that are ambiguous or easy to confuse. | Only when such terms exist. |
| `docs/prototypes/` | The prototype the user chose (usually visual), referenced from the spec's Visual direction. | When the user picks or revises a design. |
| `docs/adr/NNNN-*.md` | Why a consequential, hard-to-reverse choice was made. | Only for choices a future reader would otherwise question. |

Rules:

- One fact lives in one place; other docs link to it.
- Finished tasks are removed from `TASKS.md`. Each is committed with its task ID in the commit message, so `git log --grep <ID>` is the archive.
- When every task in `TASKS.md` is done, retire the file (git keeps it). New work gets a new task list.
- Don't create a document without content to put in it.
