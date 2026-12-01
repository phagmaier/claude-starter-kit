---
name: webapp-testing
description: Verify web apps and HTML files in a real browser by driving flows, checking outcomes, inspecting screenshots, and reading console errors. Use when checking that UI works or looks right, debugging UI behavior, or capturing screenshots.
license: Complete terms in LICENSE.txt
---

# Web App Testing

Confirm in a real browser that the UI does what it should and looks right. Clicking through a flow or saving a screenshot proves nothing by itself; check the outcome.

## Tools

- **Interactive checks and visual review:** Use `agent-browser` when available. Run `agent-browser skills get core` before first use. Use a distinct `--session <name>` for each task and close that session when done. Start with `snapshot -i`, act on a ref, then take a fresh snapshot after navigation or UI changes. If the CLI is unavailable, use Playwright MCP or the harness's own browser.
- **Repeatable regression coverage:** the project's own e2e runner and tests. An interactive check is not a saved test; add an e2e test when the flow is worth protecting.
- **NixOS:** Hermes configures `agent-browser` with Nix-provided Chromium. Do not download a browser with `agent-browser install` or `playwright install`. Use a fresh headless session by default; do not attach to or import the user's personal browser profile. If login state needs to persist, use a dedicated test account and browser profile.

## Run the app

Reuse a server that is already running. Otherwise start it the way `AGENTS.md` or `package.json` says, on a free port, with scratch or test data, never the user's real data. Stop servers you started when done. For a standalone HTML file, open the file itself, as its recipient would.

## Check

- Find controls by accessible role, label, or test ID rather than brittle DOM paths. Wait for the state the next step needs, not fixed delays.
- Assert the result of each important action, including error, empty, and edge states. For example, submitting a form shows the saved value or the validation message.
- Read console errors and failed requests, and separate new ones from pre-existing noise.
- For visual work, screenshot at a desktop width (1440×900) and a half-screen width (720×900), plus mobile if the app targets it. Look at each screenshot against the intended design (the spec's visual direction or the chosen prototype) and fix what looks off before reporting.

## Report

State what was exercised, what passed or failed, and what couldn't be checked. Keep assertions, visual judgments, and assumptions distinct. Don't commit screenshots or logs unless they belong in the deliverable.
