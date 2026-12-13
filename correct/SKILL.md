---
name: correct
description: Assess recurring mistakes read-only. Recommend evidence-based safeguards and wait for approval before remediation.
---

# Correct

Adapted from [Lauren Tan’s pstack skill](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/correct/SKILL.md).

## Activation and scope

Keep `$correct` standalone and manual-only with `policy.allow_implicit_invocation: false`. An explicit invocation starts a read-only assessment. Ordinary feedback, a failed test, or a review finding leaves the skill inactive.

Assess the named concern or area first. For a general request, start with recent repository history and state the range examined. Only within active `$cholo-mode`, follow the [engineering strategy](../cholo-mode/STRATEGY.md#preventing-recurring-mistakes) for experiments, delegation, and review.

## Assess the evidence

1. Identify the expected behavior and the consequence of violating it.
2. Trace relevant changes, reverts, review comments, instructions, and workarounds. Cite locations and revisions where available. Redact client data.
3. Group independent incidents by the condition that enabled them. Count a commit, its review, and its revert as one incident.
4. Treat two confirmed incidents with a shared cause as evidence of recurrence. Flag a severe isolated incident separately.
5. Check whether the current code still permits the mistake. Identify safeguards already in place and any gaps.
6. Rank confirmed patterns by harm, exposure, frequency, and prevention cost. Label uncertain causes and missing history.

Two unsuccessful attempts to fix one bug may expose a mistaken assumption. They do not establish that contributors independently introduced the bug twice.

## Recommend proportionate prevention

Consider simplifying ownership or removing the misleading path first. Compare that with a type constraint, input validation, an existing automated check, or a focused behavioral test. Recommend the simplest reliable option. Explain the trade-off when a broader change could prevent more failures.

Prefer existing tools. For automated rules, name the supported alternative in the error message. Consider checking only new violations when legacy cleanup would expand scope. Keep judgment calls in concise guidance. Skip routine rule tables and automatic additions to `AGENTS.md`.

Inspect relevant verification skills and recorded results without activating them. Identify a historical failure the proposed safeguard should catch and a valid case it should preserve. For formal evidence, check assumptions, bounds, and correspondence with the current implementation.

## Report before implementation

Lead with the recommendation. For each pattern, give the incidents, enabling condition, consequence, proposed safeguard, trade-off, and verification plan. Distinguish observed results from predictions. If no recurring pattern is supported, say so and stop.

Return the assessment in the conversation. Leave files, tests, issues, commits, and CI unchanged. Wait for the user to select or authorize remediation after seeing the findings.

## After authorization

1. Implement only the agreed measures through the appropriate bug-fix or refactoring workflow.
2. Check the safeguard against a known failure and a valid case when safe. Label substitute evidence when replay is impractical.
3. Report what the checks establish, remaining risks, and any pending independent review.

## Use within other workflows

When an active task reveals recurrence, consult the relevant guidance without launching a historical assessment. Include the evidence and recommendation in the existing report. Preserve the task’s original authority. An authorized local fix may continue. Recommend explicit `$correct` when broader investigation would affect the decision.
