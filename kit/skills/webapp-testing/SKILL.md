---
name: webapp-testing
description: Verify web apps and HTML files in a real browser by driving flows, checking outcomes, inspecting screenshots, and reading console errors. Use when checking that UI works or looks right, debugging UI behavior, or capturing screenshots.
user-invocable: false
license: Complete terms in LICENSE.txt
---

# Web App Testing

Confirm in a real browser that the UI does what it should and looks right. Clicking through a flow or saving a screenshot proves nothing by itself; check the outcome.

## Tools

- **Interactive checks and visual review:** In the Claude desktop app, use its preview tools: start the app with a `.claude/launch.json` configuration in the project, open it in the Browser pane, and take screenshots there. Elsewhere, use Playwright MCP or the harness's own browser.
- **Repeatable regression coverage:** the project's own e2e runner and tests. An interactive check is not a saved test; add an e2e test when the flow is worth protecting.
- Never use the user's personal browser profile or their real accounts for testing. If login state needs to persist, use a dedicated test account.

## Run the app

Reuse a server that is already running. Otherwise start it the way `AGENTS.md` or `package.json` says, on a free port, with scratch or test data, never the user's real data. Stop servers you started when done. For a standalone HTML file, open the file itself, as its recipient would.

## Check

- Find controls by accessible role, label, or test ID rather than brittle DOM paths. Wait for the state the next step needs, not fixed delays.
- Assert the result of each important action, including error, empty, and edge states. For example, submitting a form shows the saved value or the validation message.
- Read console errors and failed requests, and separate new ones from pre-existing noise.
- For visual work, screenshot at a desktop width (1440×900) and a half-screen width (720×900), plus mobile if the app targets it. Look at each screenshot against the intended design (the spec's visual direction or the chosen prototype) and fix what looks off before reporting.

## Report

State what was exercised, what passed or failed, and what couldn't be checked. Keep assertions, visual judgments, and assumptions distinct. Don't commit screenshots or logs unless they belong in the deliverable.
