---
name: show-me
description: Open the user's website or app in the preview so they can see and click around it. Use when the user wants to see, look at, try, or open their project.
---

# Show Me

1. Start the project's app using its `.claude/launch.json` configuration, and open it in the desktop app's preview. If there is no configuration, work out the right start command from `AGENTS.md` or `package.json` and add one. For a plain HTML site, serve the folder.
2. Make sure it loads without errors. If it doesn't, fix the problem first with [fix-it](../fix-it/SKILL.md).
3. Tell the user it's open, and suggest two or three things to try that were built most recently. Mention how to look at the phone layout if the project targets phones.

If the site is already published, also give them the public link.
