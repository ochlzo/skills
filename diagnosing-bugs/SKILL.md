---
name: diagnosing-bugs
description: Investigate failures using evidence, proportionate reproduction, and targeted regression checks.
---

# Diagnosing bugs

## Manual activation and adaptive escalation

Start the standalone workflow only when the user explicitly invokes `$diagnosing-bugs`. Reporting an error or mentioning the skill during planning leaves it inactive.

Within an explicitly started `$cholo-mode` session, use ordinary investigation or bug-fix steps for straightforward failures. Consult only the relevant diagnostic guidance when evidence conflicts, failures recur intermittently, performance regresses, or repeated corrections fail.

Return to the original task once the uncertainty is resolved. Diagnosis alone ends with findings. A requested fix continues through verification and review. Existing experiment and delegation approvals still apply.

## Evidence-driven diagnosis

Use this procedure to investigate difficult failures. Only within active `$cholo-mode`, apply the [engineering strategy](../cholo-mode/STRATEGY.md#adaptive-debugging) for scope, experiments, verification, and review.

1. Describe the expected outcome and exact reported symptom. Distinguish what the user reported from what you observed.
2. Prefer a safe check that can expose the same failure. Reuse existing tests, sanitized traces, and authorized inspections.
3. Inspect code and form preliminary explanations even before reproduction. Identify what observation could disprove each explanation.
4. Trace the first incorrect decision. Check whether the evidence distinguishes it from other causes requiring different corrections.
5. For diagnosis alone, report findings and uncertainty. For an authorized fix, proceed only when the evidence supports the cause.
6. Recheck the original scenario under comparable conditions when feasible. Otherwise, identify the substitute check and its limits.

Within active `$cholo-mode`, ask before creating any disposable experiment, including temporary logs, scripts, tests, and scratch copies. Explain the location and cleanup plan. Continue independent inspection while awaiting approval. Keep credentials and client data out of evidence and reports.

## Adaptive hypotheses

Use as many plausible explanations as the evidence warrants. A clear error may need just one check. For uncertain failures, rank credible explanations by evidence and identify what would disprove each. Prefer a check whose possible results distinguish the leading explanations. Revise the ranking when evidence changes.

Share competing explanations when they affect the next check, the proposed correction, or a decision the user can help resolve. For difficult cases, briefly summarize the leading explanation, supporting evidence, remaining alternatives, and what earlier checks ruled out. Explain what the next check should establish. Continue authorized checks without waiting for a reply.

After two failed fixes based on the same assumption, state the assumption and test it directly before trying another correction.

**Example update.** The first response includes a continuation token, so the server offered another page. The client might have stopped early or dropped the second response. I'll check the existing trace for a second request to distinguish those cases.

## Adaptive regression testing

For diagnosis alone, report coverage gaps and leave the test suite unchanged. During an authorized fix, use the following rules.

1. Check whether existing tests already catch the reported failure. Reuse them when sufficient.
2. Name the observable regression that existing checks miss. Add or extend a permanent test independently when that risk is distinct and credible.
3. Write it before the fix when it helps reproduce the symptom. Otherwise, add it afterward to protect the corrected behavior.
4. Verify that the assertion checks the promised result. Distinguish an observed failure before correction from a check run only afterward.

A single failing test does not activate the full TDD workflow. Use TDD only on explicit request. Within active `$cholo-mode`, wait for approval before creating a disposable diagnostic test anywhere.

**Example.** If an existing pagination test covers full pages, extend it with a short page that still has a continuation token. Check that the result includes records from the following page. Skip the addition if an existing test already covers that case.

## When replay is unavailable

A reliable trace can establish what happened during an incident even if the original environment is gone. Check that the inspected code matches the affected revision. If evidence cannot distinguish causes, explain the unresolved question and the smallest useful next check.

**Illustration.** A sanitized trace shows a continuation token after a short page. The affected revision stops on short pages before checking the token. Together, those observations support a pagination diagnosis.

After an authorized correction, a synthetic case may demonstrate that the next page is fetched. Report that result separately from whether the original client operation was rerun.


## Optional assisted reproduction

Only when reproduction genuinely needs a human interaction, consider the [Bash template](scripts/hitl-loop.template.sh) on compatible systems. Prefer existing workflows. Check the template for relevant steps and redact output. Obtain approval under active `$cholo-mode` before creating any copy. Keep the original template untouched.
