---
name: grilling
description: Conduct a detailed interview to clarify an idea, design, or plan and stress-test assumptions before implementation. Use when the user wants to be grilled or work through requirements and trade-offs.
user-invocable: false
license: Complete terms in LICENSE
---

# Grilling

Build a precise shared understanding of what the user wants before implementation. Be persistent about consequential gaps and contradictions, while keeping the conversation manageable. The user should leave with decisions another agent can act on, rather than a transcript full of unresolved assumptions.

## Ground the conversation

Read the request, relevant project instructions, existing decisions, and enough of the current code or documents to understand the starting point. Reuse answers already given. Research discoverable facts yourself using available tools; the user supplies goals and preferences, not facts you can look up. Delegation is optional and depends on the environment and authorization.

Identify the intended result, audience, current behavior, constraints, and scope. Track decisions and the questions they unlock as a decision tree. Keep this tracking concise; the user does not need a formal tree diagram for every exchange.

## Interview in rounds

Ask a few related questions at a time, usually two to four. Ask only questions whose prerequisites are settled. Save dependent questions for the next round rather than asking the user to guess at several incompatible futures.

For each question:

- Use plain language and a concrete example when it helps.
- Explain the practical choice and why it matters.
- Offer your recommendation with a short reason and meaningful alternatives where useful.
- Make it clear which recommendation an answer such as "yes" would accept.

Wait for the answers before resolving those choices. Adjust the next round to what the user says. Challenge contradictions, costly assumptions, and missing behavior respectfully; explain consequences rather than demanding technical preferences from someone unfamiliar with the implementation.

When the user says "you decide," make a reasoned choice within the delegated scope, state the choice, and move on. Record it as an agent-selected decision rather than implying the user chose it. Reopen settled choices only when new information materially changes them.

## Follow the details through

Explore the relevant branches until the design is actionable. Depending on the task, cover the main flow, failure and empty states, permissions, data and state changes, integrations, edge cases, design constraints, and how success will be verified. These are prompts for investigation, not a mandatory questionnaire for every task.

Use realistic scenarios to expose ambiguity. For example: "If a customer cancels after an invoice is sent, should the invoice remain payable?" Check how the current system behaves and distinguish that from the desired design.

Keep consequential unanswered questions visible. Separate confirmed decisions, delegated choices, assumptions awaiting validation, and deliberately deferred work. Precision means addressing the details that affect the result, not inventing certainty about every possible future requirement.

## Close the interview

Before closing, sweep for what hasn't been discussed: likely failure modes, things the user may not have considered, and assumptions that would be expensive to get wrong later. Raise only the ones that matter now. Details that will be clearer during implementation can be deliberately deferred rather than over-specified.

The interview is ready to close when every relevant branch is answered, explicitly delegated, or deliberately deferred, and nothing unresolved silently determines the design. Important unknowns need a clear next step; identify blockers before calling the plan ready for implementation.

Summarize the agreed result, scope, important behavior, constraints, choices and reasons, verification criteria, and remaining unknowns. Link decisions already saved instead of duplicating whole documents. Give the user a chance to correct the summary; a correction reopens the affected questions.

An interview request alone does not request implementation. Follow any implementation instruction already given once its prerequisites are satisfied, without adding another generic permission gate. Otherwise finish with the agreed design and next step. Keep any specific unresolved decision pending rather than treating silence as agreement.

For sessions that should save decisions as they settle, combine this method with [domain-modeling](../domain-modeling/SKILL.md), normally through [grill-with-docs](../grill-with-docs/SKILL.md). The interview method itself does not require a tracker or a fixed document layout.
