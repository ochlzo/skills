---
name: interrogate
description: Challenge a design or change with reproducible evidence.
---

# Interrogate

Start a focused adversarial review only on explicit request. Return findings without editing the implementation. Respect the active [development rules](../cholo-mode/SKILL.md) only within `$cholo-mode`. Ordinary reviews may borrow a question without launching this procedure.

## Frame the challenge

1. Identify the target design, revision, diff, or working tree. Preserve uncommitted work. Use the requested scope and available intent.
2. State what must hold and who would be affected. Mark assumptions when there is no issue or spec.
3. Identify the few failures with the greatest consequences. For each, name a concrete trigger, predicted failure, and observation that could disprove it.

Consider ordering, retries, stale state, interrupted operations, data integrity, and lost compatibility. Use synthetic cases and approved environments. For a proposal, distinguish implementation evidence from predictions about a future design.

## Check each claim

1. Choose an independent reviewer only where risk or applicable instructions warrant one. The primary agent determines the count.
2. Within active `$cholo-mode`, describe assignments and wait for model and reasoning effort selections before delegation. Preserve [required independent review](../cholo-mode/STRATEGY.md#adaptive-code-review).
3. Give each reviewer the same intent and a distinct failure question. Keep reviewers read-only. If independent review cannot run, mark it pending.
4. Prefer existing authorized checks. Ask before creating any disposable probe, prototype, scratch copy, or worktree. Explain the location, side effects, and cleanup.
5. Check reports against the actual inputs and code. Independently reproduce consequential claims where safe and authorized. Never repeat external writes merely to prove a finding.
6. Reconcile disagreements against evidence. Merge duplicate causes. Record why a plausible concern was ruled out.

## Report once

Lead with the most consequential demonstrated failure. For each confirmed failure, give its location, trigger, expected and observed results, evidence, impact, and suggested correction. Label prior observations separately from fresh reproductions.

List credible unverified risks separately with their smallest discriminating check. Label counterexamples from a model until implementation correspondence is established. Report blocked checks and pending independent review. If none were demonstrated, say so without declaring the design safe.

Use the [review criteria](../code-review/SKILL.md) selectively. Keep fixes, issue publication, and further specialist workflows separate.

Adapted from [Lauren Tan’s pstack](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/interrogate/SKILL.md) · [MIT license](LICENSE)
