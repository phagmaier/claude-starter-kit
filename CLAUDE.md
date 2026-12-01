# Claude starter kit

A setup kit for a non-developer who builds websites and web apps with the Claude desktop app's Code tab on Windows.

## If you're helping the user get set up

This folder is the kit itself, not a project. When the user opens it and wants to get started, set up, or check their setup, use the `set-me-up` skill. Talk to them in plain, non-technical language, and do every step yourself.

## If you're maintaining the kit

- `kit/skills/` holds the skills that get installed to the user's `~/.claude/skills`. The user-facing ones are `start-my-idea`, `build-next`, `show-me`, `fix-it`, `publish`, `explain`, `wrap-up`, and `update-my-kit`. The others are building blocks: they have `user-invocable: false`, and the user-facing skills link to them by relative path, so all skills must stay sibling folders.
- `kit/CLAUDE.md` holds the user's global instructions, installed as `~/.claude/rules/claude-kit.md`. Keep the shortcut list there in sync with the user-facing skills.
- `kit/INSTALL.md` holds the install steps, shared by `set-me-up` and `update-my-kit`.
- `.claude/skills/set-me-up/` is a project skill, so it only loads when this folder is open.
- The user gets updates by running `/update-my-kit`, which pulls this repository. Changes reach them once they're pushed to `main`, so write commit messages they can read.
- Write instructions for the user in plain words, and only describe desktop app UI that's in the docs at https://code.claude.com/docs/en/desktop.
