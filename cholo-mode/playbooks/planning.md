# Planning

**Use when** — Define scope, compare options, divide work, or conduct a requested design interview.

**Example request** — “Plan how we could support profile reconnection.”

**Default · Adaptive questioning**

1. Inspect the request, relevant code, prior decisions, and any existing issue. Resolve factual questions independently.
2. Identify which uncertainties would change the outcome, implementation, or risk. Challenge assumptions when evidence contradicts them.
3. Ask a focused question only when the user needs to decide. Recommend an answer and explain the trade-off.
4. Stop questioning once the next authorized step is clear. Proceed with reversible work and flag unresolved dependencies.

**Explicit request · Grilling**

Use [grilling](../../grilling/SKILL.md) for an explicit interview or a request to stress-test the user's thinking. Use [grilling with docs](../../grill-with-docs/SKILL.md) when the interview includes documenting decisions. Follow the selected interview once. Delegate required environment lookups under the [model selection rules](../STRATEGY.md#adaptive-delegation). Keep ordinary feedback adaptive.

Confirm shared understanding before implementation. Keep tentative terms in chat and obtain approval before creating each ADR.

**Requested specification or tickets**

Run [To Spec](../../to-spec/SKILL.md) to turn agreed intent into a specification. Run [To Tickets](../../to-tickets/SKILL.md) to break work into requested tickets. When both are requested, prepare the specification first and preview one batch. Wait for publication approval. An ordinary planning request can end with the plan.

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
