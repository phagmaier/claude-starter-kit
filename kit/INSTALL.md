# Installing the kit

Steps an agent follows to install or update the kit on the user's computer. `<kit>` is `%USERPROFILE%\.claude\kit-source`, a git clone of the kit repository, and `<home>` is `%USERPROFILE%\.claude`.

1. List the skill folders in `<kit>\kit\skills`.
2. Copy each one into `<home>\skills`, replacing a folder of the same name. Leave other folders in `<home>\skills` alone, because the user may have their own skills.
3. If `<home>\kit-installed.txt` exists, it lists the skills the kit installed last time. Delete any folder in `<home>\skills` that is on that list but no longer in the kit.
4. Write the current list of kit skill names to `<home>\kit-installed.txt`, one per line.
5. Copy `<kit>\kit\CLAUDE.md` to `<home>\rules\claude-kit.md`, creating the folder if needed. Don't touch `<home>\CLAUDE.md`. If it exists, read it, and if it contradicts the kit's instructions, tell the user what it says and ask whether to keep it.
6. Check that every skill folder now exists in `<home>\skills` with its `SKILL.md`.

New skills and instructions take effect in sessions started after the install.
