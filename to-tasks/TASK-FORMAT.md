# Task list format

Use this format when the project has no existing task list format. Values below are illustrative.

```markdown
# Tasks: <project or effort>

Spec: [SPEC.md](SPEC.md)

## Status

- Next: T004
- Last done: T003 (`a1b2c3d`)
- Last review: M1 at `9f8e7d6`
- Notes for the next session: the settings form reuses the validation
  helper added in T003; e2e tests need `pnpm build` first.

## Checked, don't redo

- Date handling across time zones was verified in T002; it is correct.

## M2 — Account settings

- [ ] T004 — A user can change their email address
  - Spec: SPEC → Account settings · Depends on: T003
  - Files: `src/settings/`, `src/lib/validation.ts`
  - Change: add the email field and persist changes.
  - Done when: a valid change persists across reload; an invalid address
    shows an inline error; unit and e2e tests cover both.

- [ ] T005 — Notification preferences
  - Blocked: waiting on the user's choice of email provider.
  - ...

- [ ] M2-review — Review M2
  - Range: `9f8e7d6`..HEAD

## M3 — Sharing (outline)

Goal: users can share a read-only link. Spec: SPEC → Sharing.
Rough tasks: link generation, read-only view, revocation.
```

Rules:

- The task list holds open work only. A finished task is committed with its ID in the commit message and removed from the list; the Status section records the last one.
- Task IDs are never reused.
- Add `Problem:` before `Change:` for fixes, where the current wrong behavior needs describing.
- "Checked, don't redo" holds verified facts that would otherwise be re-investigated. Remove entries that stop being relevant.
