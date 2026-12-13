# Refactoring

**Use when** — Improve internal structure while preserving the agreed behavior.

**Example request** — “Simplify profile registration without changing how callers use it.”

1. Identify the maintenance problem and the public behavior to preserve. Find consumers, including independently deployed ones.
2. Establish a baseline with relevant existing checks or a representative example.
3. Change the smallest coherent part. Keep feature changes outside the refactor unless separately agreed.
4. Repeat the baseline checks after each meaningful change. Investigate unexpected differences before proceeding.
5. Explain what became easier to change. Complete any required independent review.

### Risk-based verification

| Change | Choose evidence that could reveal a regression |
| --- | --- |
| Rename internal values or reorganize imports | Start with existing static checks, type checks, or a build. Check runtime entry points if references are dynamic. |
| Simplify straightforward logic | Run relevant existing checks and inspect the affected behavior. |
| Restructure complex, untested logic | Compare representative inputs and outputs. Add focused permanent characterization tests for meaningful gaps. |
| Change authentication, routing, or client isolation | Verify success, rejection, and unintended side effects. Require independent review for security or architectural changes. |
| Change concurrent behavior | Check relevant event orderings. Consider formal verification when a serious failure is difficult to exercise. |

**Characterization tests.** Add a permanent test independently when it protects important existing behavior that other checks miss. Run it against the original implementation first. It must pass before refactoring. If observed behavior conflicts with the intended contract, flag the discrepancy before encoding it as a requirement.

This baseline check does not activate TDD. Get approval before creating disposable scripts, temporary tests, or scratch copies.

**Replacing tests.** During authorized refactoring, remove redundant tests without a separate prompt after verifying equivalent coverage. Compare the actual inputs, assertions, failure cases, and side effects. Preserve or migrate unique scenarios. Rerun the affected checks and explain any removals. An architecture assessment alone leaves tests untouched.

**Decision points**

- For repeated decisions, [locate their owner](../principles/design-and-simplicity.md#keep-each-decision-in-one-place). When removing complexity, [protect existing behavior](../principles/design-and-simplicity.md#remove-complexity-within-scope).
- For contradictory states, [clarify the domain model](../principles/architecture-and-reliability.md#represent-meaningful-states-explicitly). For easily confused values, [consider distinct types](../principles/architecture-and-reliability.md#use-types-to-prevent-credible-mistakes).
- For indirection, [trace ownership](../principles/architecture-and-reliability.md#make-ownership-easy-to-trace). Keep layers that isolate meaningful external behavior.
- For interface replacement, [check all consumers](../principles/delivery-and-collaboration.md#retire-interfaces-after-consumers-move). For a staged migration, [define the final state](../principles/delivery-and-collaboration.md#keep-a-migration-focused-on-its-destination) and removal conditions.
- For mechanical edits, [weigh automation against upkeep](../principles/delivery-and-collaboration.md#automate-when-reuse-justifies-upkeep).
- When recurring mistakes motivate the refactor, consult the [correct guidance](../../correct/SKILL.md). Verify the agreed safeguard without expanding scope or starting a separate assessment.

**Stop when** the agreed simplification is visible, checks support behavioral equivalence, and mandatory review is complete. Raise any newly required contract change before making it.

**Example** — Moving routing logic can change error behavior even when successful lookups look identical. Repeat both the connected and disconnected cases.

[Routing and shared decisions](../SKILL.md) · [Engineering strategy](../STRATEGY.md)
