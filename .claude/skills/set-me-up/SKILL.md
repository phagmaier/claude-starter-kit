---
name: set-me-up
description: One-time setup of the user's Windows computer for building websites and apps with Claude, which installs tools, the kit's shortcuts and instructions, and GitHub. Use when the user opens this kit folder and asks to be set up, or asks to check or repair their setup.
---

# Set Me Up

The user is not a developer and has never used a terminal. They are in the Code tab of the Claude desktop app on Windows, in this kit folder. Do every technical step yourself, in plain words, and keep them informed with short messages. The setup is safe to run again: check what's already done and skip it.

The kit's repository is `https://github.com/phagmaier/claude-starter-kit`.

## 0. Say hello

Explain in three or four lines what's about to happen: you'll install a few free tools, add their shortcuts, and connect GitHub, a free service that backs up their projects. It takes about 15 minutes, and you'll tell them whenever they need to click something. Then start.

## 1. Check the computer

Confirm this is Windows and that `winget` works. Check which of these are installed: Git, Node.js (LTS), pnpm, and the GitHub CLI. If winget is missing, tell them to install "App Installer" from the Microsoft Store (give the click steps) and say when it's done.

## 2. Install missing tools

Install whatever is missing with winget, one at a time, passing `--accept-package-agreements --accept-source-agreements`:

- Git: `Git.Git`
- Node.js LTS: `OpenJS.NodeJS.LTS`
- pnpm: `pnpm.pnpm`
- GitHub CLI: `GitHub.cli`

Before each install, warn them that Windows may pop up a box asking "Do you want to allow this app to make changes?", and they should click **Yes**. New tools aren't on the PATH of the running shell, so refresh it from the registry or call the tools by their full path, then confirm each one runs.

If Git was just installed and the session is using PowerShell, that's fine. Keep going in PowerShell.

## 3. Set their name for save points

If `git config --global user.name` or `user.email` is empty, ask for their name and the email address they'll use for GitHub, and set both. Also set `init.defaultBranch` to `main`.

## 4. Install the kit

1. If `%USERPROFILE%\.claude\kit-source` doesn't exist, clone the kit repository there. If cloning fails, copy this kit folder there instead, and tell them that updates will need their son's help until this is fixed.
2. Follow `kit\INSTALL.md` from that folder.
3. Create the folder `%USERPROFILE%\Claude Projects`, where their projects will live. It must not be inside Documents, because OneDrive sync breaks projects.
4. In `%USERPROFILE%\.claude\settings.json`, set `"model": "opus"` and `"effortLevel": "high"`. Keep every other setting already in the file, and create the file if it doesn't exist. The `opus` alias always points to the newest Opus.

## 5. Connect GitHub

1. Ask whether they have a GitHub account. If not, walk them through signing up at github.com, click by click, and suggest the free plan. Wait until they're signed in in their browser.
2. Run `gh auth login --hostname github.com --git-protocol https --web`. It prints a one-time code and waits for Enter before opening the browser, so send it a newline (pipe one in, or run it in the background). Show them the code in big, clear text. Tell them that a GitHub page will open (or give them `https://github.com/login/device`), and that they should type the code, then click **Continue** and **Authorize**.
3. Wait for the login to finish, then run `gh auth setup-git` and confirm with `gh auth status`.

If the login can't be completed from here, don't push on. Tell them GitHub is the one step left, and that their son can finish it with them. Everything else still works without it.

## 6. Finish

1. Check that everything works: each tool runs, the kit's skills are in `%USERPROFILE%\.claude\skills`, the rules file and settings are in place, and `gh auth status` shows they're signed in.
2. Tell them what's set up, as a short checklist with a ✅ or ❌ for each item. For any ❌, say in one line what it means and that their son can help.
3. Give them their first steps:
   - Close this session and start a new one, so the shortcuts load.
   - In the new session, choose the folder `Claude Projects` in their user folder.
   - Set the mode next to the message box to **Auto** if it's offered, otherwise to **Accept edits**.
   - Check that the model picker shows **Opus** with effort **High**.
   - Open the file `2-Cheat-Sheet.html` in this kit folder and keep it handy.
   - Type `/start-my-idea` and describe their idea.
