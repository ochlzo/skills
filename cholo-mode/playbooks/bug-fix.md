# Bug fix

**Use when** — Restore expected behavior when the user has requested a correction.

**Example request** — “Fix the missing final page of results.”

1. Record the sanitized symptom and distinguish reports from direct observations. Identify the expected outcome and how to recognize the failure.
2. Choose the shortest investigation that can establish the cause. Prefer safe reproduction. Existing evidence may establish the cause when replay is impossible.
3. Determine the affected scope using the rules below. Correct the confirmed fault. Remove temporary diagnostics and your own changes that depended on disproven assumptions.
4. Repeat the original scenario under comparable conditions when feasible. Run targeted checks and explain any limits of substitute evidence.
5. Inspect the diff and complete the required review. Distinguish the confirmed cause from any remaining hypotheses.

Within an explicit $cholo-mode session, consult the [diagnosing-bugs guidance](../../diagnosing-bugs/SKILL.md) when routine checks or repeated corrections fail. Keep the standalone skill inactive. Resume the authorized fix once the evidence supports it. Existing experiment and delegation rules still apply.

### Adaptive root-cause correction

| Finding | Action |
| --- | --- |
| One shared utility causes the defect | Fix it once. Verify the affected consumers and report any that remain untested. |
| Closely related implementations share the defect | Confirm the same cause, expected behavior, and correction for each. Fix and verify each confirmed case within scope. |
| Similar code has uncertain behavior | Check its contract separately. Report uncertainty and leave unconfirmed cases unchanged. |
| The fix requires architectural restructuring | Pause the affected work. Explain the trade-off and recommend the smallest structural change. |
| An unrelated defect appears | Report it separately. Keep it out of the patch. |
| A critical security defect appears elsewhere | Flag it immediately and discuss remediation before expanding the work. |

When the symptom is a performance regression, [check the baseline and measurement](../references/benchmark.md) before attributing the cause.

**Decision points**

- For a clear error, [trace the first incorrect decision](../principles/debugging-and-verification.md#locate-the-first-incorrect-decision) and repeat the failed operation.
- When explanations compete, check what distinguishes them. Explain the alternatives when they would change the correction. After two failed fixes based on the same assumption, [test the premise](../principles/debugging-and-verification.md#test-the-assumption-behind-repeated-failures) before another fix.
- For intermittent failures, inspect existing event traces. Get approval before adding temporary diagnostics or creating a reproduction. Consider formal verification for high-impact orderings.
- Reuse existing checks when sufficient. For a distinct, credible uncovered risk, [choose a behavior test](../principles/debugging-and-verification.md#keep-tests-that-protect-real-behavior). Add or extend it independently before or after the fix. Keep TDD opt-in. Obtain approval before creating disposable tests anywhere.
- For separate incidents with a shared cause, [consider a structural safeguard](../principles/debugging-and-verification.md#prevent-recurring-mistakes-at-their-source). Consult the [correct guidance](../../correct/SKILL.md) within scope. Repeated attempts to fix one bug count as one incident. Leave broader assessment to explicit invocation.

**Stop when** the evidence supports the correction and required review is complete. If the original scenario remains unverified, state that explicitly. Report blocked verification separately and avoid claiming full resolution.

**Example** — Two adapters might both stop after a short page. One service may still supply a continuation token while the other defines a short page as the end. Check each contract before changing either adapter.

[Routing and shared decisions](../SKILL.md) · [Engineering strategy](../STRATEGY.md)
