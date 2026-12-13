---
name: blast-radius
description: Assess downstream effects of a proposed or implemented change and explain residual uncertainty.
---

# Blast radius

Keep `$blast-radius` standalone and manual-only. Explicit invocation requests a focused impact assessment. Other workflows may consult this procedure when downstream effects could change a decision. Return findings to the calling workflow in that case.

## Establish the change

For proposed work, state the intended behavior and compare it with the current contract. Label predictions as predictions. For implemented work, identify the relevant diff, revision, or local edits. Use a pull request or issue when available. Either assessment can proceed without one.

Keep the assessment read-only unless the user separately authorizes changes. Follow applicable instructions and the current request. Only within active `$cholo-mode`, apply the [engineering strategy](../cholo-mode/STRATEGY.md#downstream-impact-assessment), including its experiment and delegation rules.

## Trace the consequences

1. Identify the smallest set of assumptions that materially affect the outcome. State what evidence would contradict each assumption.
2. Trace affected consumers beyond direct callers. Check persisted data, external contracts, caches, permissions, event ordering, and deployment versions where relevant.
3. Follow each credible failure from trigger to consequence. Inspect pinned dependency versions and local patches when their behavior matters.
4. Check related verification procedures and existing evidence. Run the smallest authorized check that could expose the failure.
5. Stop when the evidence supports a recommendation or a specific unresolved question determines the next step.

An empty repository search leaves external consumers unverified. A passing test covers the scenario it exercised. For formal evidence, check the property, assumptions, bounds, and correspondence with current code.

Prefer existing checks. If a new experiment would settle an important question, describe it and follow applicable approval rules. Continue independent inspection where possible. An assessment can end with an explicit evidence gap.

Delegate only when an independent perspective or a separate area of expertise would materially improve the assessment. Within active `$cholo-mode`, describe each assignment and wait for the user's model and reasoning effort selection. Required independent review of implemented changes remains separate.

## Report the result

Lead with the decision the evidence supports. Identify the affected contract, consumers, and critical assumptions. Separate the following findings when present.

| Finding | What to include |
| --- | --- |
| Confirmed impact | Trigger, affected consumer, consequence, and source location or observed evidence. |
| Cleared concern | The exact failure ruled out, the check used, and its limits. |
| Unverified risk | The outstanding assumption, potential impact, and smallest useful next check. |

Prioritize by consequence and evidence. Avoid unsupported probability estimates. Redact private data. When contributing to code review, merge duplicate findings and preserve the evidence behind each conclusion.

**Example.** A proposed profile rename could invalidate saved lookups. Trace whether existing callers store names or stable identifiers. A passing local migration test leaves external automations unverified until their inputs are checked.
