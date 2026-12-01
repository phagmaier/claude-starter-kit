---
name: update-my-kit
description: Download and install the newest version of the user's Claude shortcuts and instructions. Use when the user asks to update their kit, skills, or shortcuts.
disable-model-invocation: true
---

# Update My Kit

1. In `%USERPROFILE%\.claude\kit-source`, note the current commit, then run `git pull`. If the folder is missing or isn't a git clone, tell the user to run the setup kit again, or ask their son.
2. If nothing changed, tell them they already have the newest version and stop.
3. Follow `%USERPROFILE%\.claude\kit-source\kit\INSTALL.md`.
4. Read the commit messages since the old commit, and tell the user in two to four plain bullets what's new for them. Tell them to start a new session to use the changes.
