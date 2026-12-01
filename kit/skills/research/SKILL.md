---
name: research
description: Investigate a question using reliable sources and give a cited answer, saving substantial findings as a note. Use for requested research, unfamiliar libraries or integrations, technical comparisons, or questions that need current documentation.
user-invocable: false
license: Complete terms in LICENSE
---

# Research

Answer the actual question with traceable evidence and clear uncertainty, at the depth the decision needs. Explaining well-established material is not research.

## Investigate

Work out what needs answering and which constraints matter (versions, platform, project context). Ask only if a missing detail would change the investigation.

Prefer sources that own the claim: official documentation, source code, specifications, papers, first-party data. Read the relevant passages rather than trusting search snippets, and check dates and versions where they matter. Documentation describes intended behavior; when the question is about this project's actual behavior, inspect the code or run a check.

Keep source-backed findings, your own inferences, and open questions distinct. When sources conflict, say so and weigh them. If the information isn't available, say that instead of filling the gap.

## Report

Give the answer or recommendation first, then the evidence and trade-offs, with source links next to the claims they support.

For substantial or reusable findings, save a note in `docs/research/<topic>.md` (or wherever the project keeps such notes): the question, constraints, findings, recommendation, open points, sources, and the date and versions when freshness matters. A quick lookup needs only a cited answer in the conversation.
