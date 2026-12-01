---
name: prototype
description: Build a throwaway prototype to answer a design question, such as visual directions for a new project, alternative designs for an existing page, or a clickable demo of logic or a state model. Use when the user wants to see options before deciding, or to check whether a design or model feels right.
user-invocable: false
license: Complete terms in LICENSE
---

# Prototype

A prototype is throwaway code that answers a question. The question decides its shape.

## Pick the shape

- **"What should this look like?"** → [UI.md](UI.md). For a new project, build standalone mockups of distinct visual directions. For an existing app, build alternative versions of a page inside the app.
- **"Does this logic or state model hold up?"** → [LOGIC.md](LOGIC.md). Build a single HTML file with buttons that push the model through hard cases.

If the question is ambiguous, ask. If the user isn't available, pick the shape that matches the surrounding work and say which one you assumed.

## Rules for every prototype

1. **Answer one stated question.** Write it at the top of the prototype.
2. **Trivial to open.** A file the user opens in a browser, or one command that prints a URL. Give the user the path or URL.
3. **Skip production concerns.** No tests, error handling, or abstractions beyond what makes it run. Keep state in memory; use realistic sample data, not lorem ipsum.
4. **Check it before handing it over.** Open it in a browser (Playwright when available), screenshot each variant, and fix anything broken or ugly.
5. **Clearly a prototype.** Name files and routes so nobody mistakes them for production code, and keep them out of production behavior.
6. **Record the answer.** When the user decides, record what they chose and why in the project docs (for visual direction, in the spec), and delete the prototype code that is no longer needed. When the chosen design is implemented, rewrite it properly rather than promoting prototype code.
