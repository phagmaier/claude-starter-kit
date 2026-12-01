# Architectural decision record format

Follow the project's existing format and location. If none exists and a separate record is useful, use `docs/adr/` and a numbered filename such as `0001-invoice-history.md`. Scan existing numbers before choosing the next one.

```markdown
# Preserve issued invoice history

Issued invoices retain their original amounts. Corrections create adjustment
records because support and finance need to reconstruct what a customer saw.
Editing the original was simpler, but would lose that history.
```

A short paragraph is enough if it explains the choice, context, and reason. Include alternatives, consequences, status, or links only when useful. Record meaningful constraints and non-obvious trade-offs, rather than every routine implementation choice.

When replacing a decision, explain what supersedes it and why. Keep drafts or proposals distinguishable from accepted records.
