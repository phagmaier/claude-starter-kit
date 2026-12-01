---
name: fix-it
description: Find and fix something in the user's website or app that looks wrong, works wrong, or shows an error. Use when the user says something is broken, not working, looks off, or shows an error.
---

# Fix It

The user is not a developer and describes problems by what they see. Don't make them diagnose it.

1. **Understand it.** If it isn't clear what they saw, ask one short question, such as which page and what they clicked. A screenshot dropped into the chat helps.
2. **See it yourself.** Reproduce the problem in the preview before changing anything. If you can't reproduce it, say what you tried and ask what they did differently.
3. **Find the cause.** Investigate until you know why it happens. Don't patch the symptom. When a cause is a guess, test it.
4. **Fix it and check.** Fix the cause, confirm in the preview that the original problem is gone, and check that nearby features still work. For behavior bugs, add a test that would have caught it, using [tdd](../tdd/SKILL.md).
5. **Save it.** Commit with a message that describes the problem and the fix, and push if the project has a GitHub repository. If the fix contradicts the spec, or reveals a missing requirement, update `docs/SPEC.md`.
6. **Tell them.** In one or two plain sentences, say what was wrong and what you changed. Show them the fixed result in the preview.

If the fix needs their decision, such as two reasonable behaviors, or a paid service being down, explain the choice simply and recommend one.
