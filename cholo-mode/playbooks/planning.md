# Planning

**Use when** — Define scope, compare options, divide work, or conduct a requested design interview.

**Example request** — “Plan how we could support profile reconnection.”

**Default · Adaptive questioning**

1. Inspect the request, relevant code, prior decisions, and any existing issue. Resolve factual questions independently.
2. Identify which uncertainties would change the outcome, implementation, or risk. Challenge assumptions when evidence contradicts them.
3. Ask a focused question only when the user needs to decide. Recommend an answer and explain the trade-off.
4. Stop questioning once the next authorized step is clear. Proceed with reversible work and flag unresolved dependencies.

**Explicit request · Grilling**

Use the full interview for explicit requests to grill, including $grilling and $grill-with-docs. Discussing either skill leaves the default in place.

1. Map the decisions and their dependencies within the requested scope.
2. Delegate required environment lookups during either interview. Describe each task and wait for the user's model and reasoning effort selection before launch.
3. Ask independent questions while waiting. Number each question and recommend an answer.
4. Reassess dependencies after each round of answers and lookup results. Defer questions until their prerequisites are settled.
5. Summarize the agreed decisions and any deliberate deferrals. Confirm shared understanding before implementation.

Keep ordinary grilling conversational. With $grill-with-docs, update agreed glossary terms as they emerge. Keep tentative definitions in chat and obtain approval before creating each ADR.

When a proposal could affect stored data, external integrations, or other consumers, consult the [blast-radius guidance](../../blast-radius/SKILL.md). Capture compatibility constraints and unresolved risks in the plan.

**Sketch the interface when a choice is costly to reverse.** Trace one real caller across the affected boundaries. Sketch a minimal signature, state owner, failure result, and caller example before committing to a design. Compare a second shape only when a realistic alternative changes the trade-off. Keep the sketch in chat. Skip ceremony for straightforward edits.

**Plan output**

State the smallest useful outcome, main risk, verification check, exclusions, and any unresolved choices. Use established domain terms. For multi-session work, draft a concise GitHub issue or reuse the existing one.

**Decision points**

- For a novel choice, propose [a focused experiment](../principles/design-and-simplicity.md#investigate-a-choice-that-could-change-the-design) only if the result could change the decision. Wait for approval before creating it.
- For several outcomes, use [independently checkable steps](../principles/delivery-and-collaboration.md#plan-work-in-independently-checkable-steps). List genuine blockers and the evidence each ticket should produce.

**Stop when** the plan is clear and any requested interview is complete. A planning request ends with the plan. Publishing new issues or changing agreed criteria requires approval.

**Example** — For reconnection, inspect existing retry behavior before asking whether a pending request should fail or retry. If the user requests grilling, explore what should happen when the profile identity changes during a retry.

[Routing and shared decisions](../SKILL.md) · [Engineering strategy](../STRATEGY.md)
