---
name: domain-modeling
description: Clarify project terminology and record settled design decisions during planning. Use when resolving ambiguous product concepts, maintaining a glossary or decision records, or documenting interview outcomes for future agents.
user-invocable: false
license: Complete terms in LICENSE
---

# Domain Modeling

Keep the project's meaning and important decisions clear enough for another person or agent to continue the work. Clarify concepts through concrete scenarios and save settled outcomes while the reasoning is fresh.

## Find the existing sources of truth

Read the relevant project instructions, specs, terminology, and decisions. Follow existing document locations and formats. When a project has no established layout, use [PROJECT-DOCS.md](PROJECT-DOCS.md), the shared layout the planning and implementation skills build from. If a `GLOSSARY-MAP.md` exists, use it to find the relevant context; avoid inventing a multi-context structure simply because the repository has several folders.

## Clarify meaning

- Identify overloaded or conflicting terms and propose precise names using the project's language. For example, distinguish a billing account from a person who logs in.
- Test relationships with realistic scenarios, including edge cases that change the design.
- Compare statements with the actual code and existing decisions. Surface differences between current behavior and desired behavior; do not quietly treat either as the other.
- Recommend technical choices with their practical effects. Let the user settle preferences or delegate the choice rather than requiring specialist knowledge to answer.

Use [grilling](../grilling/SKILL.md) when a structured interview is needed. This skill can also capture decisions from an ordinary planning conversation without starting a separate interview.

## Record settled outcomes

Update the relevant existing plan, spec, README, or decision document as decisions settle. Preserve edits made by the user or other agents. State what was decided, why it matters, and any important constraints or alternatives. Record agent-selected choices honestly when the user delegated them.

Keep proposals and unresolved questions visibly separate from accepted decisions. Use links where another document already holds the detail. Update the canonical document when a decision changes; preserve the reason for a meaningful reversal where future readers need it.

If there is no suitable document and the user asked to retain the planning work, create a small Markdown planning note in an established docs location or another sensible project location and report the path. Ask about the destination only if the choice has meaningful consequences. Local documentation is distinct from posting to an external tracker or publishing.

## Add specialized records when useful

- **Glossary:** use it for project terms that are ambiguous, non-obvious, or repeatedly important. Keep definitions concise and separate from implementation details. Adapt [GLOSSARY-FORMAT.md](GLOSSARY-FORMAT.md) when there is no existing format. A small project does not need a glossary just because a term was discussed.
- **Architectural decision record (ADR):** a short explanation of a consequential choice and its rationale. Use one when a future reader would otherwise lose a meaningful trade-off or constraint. Adapt [ADR-FORMAT.md](ADR-FORMAT.md) when no format exists. Ordinary preferences can stay in the plan or spec.

Create files only when there is useful content to record. Existing conventions take precedence over these fallback templates.
