# Investigation

**Use when** — Answer a technical question or resolve uncertainty without committing to a design.

**Example request** — “Find out whether a disconnected profile can still receive a request.”

1. State the question and the observable difference between plausible explanations.
2. Inspect relevant code, existing documentation, and prior results. Resolve facts independently where possible.
3. Use `$context7` for library or framework behavior. Match the installed version and consult official sources for gaps.
4. Run authorized read-only checks or existing tests. Keep sensitive data out of documentation queries and reports.
5. Separate confirmed observations, source-based conclusions, and open hypotheses. Name the environment and limits of the evidence.

For reported failures, prefer a safe reproduction. Inspection and preliminary hypotheses can precede reproduction. Rank plausible explanations by evidence as needed. Share alternatives when they affect a check or decision. Distinguish an established cause from a verified correction.

During explicit $cholo-mode sessions, consult relevant guidance from the [diagnosing-bugs procedure](../../diagnosing-bugs/SKILL.md) for intermittent failures, conflicting evidence, or performance regressions. Keep the standalone skill inactive. Diagnosis alone ends with findings.

For historical questions, follow [the decision trail](../../why/SKILL.md) and separate motive from present behavior. Use [measurement checks](../references/benchmark.md) before drawing performance conclusions.

**If existing evidence is insufficient**

Ask before creating a disposable experiment anywhere. Explain the question, proposed files or edits, location, and cleanup plan. Wait for explicit approval. Prefer an isolated location outside the repository. Afterward, verify cleanup and disclose anything retained.

**Decision points**

- When a result depends on a benchmark, check [what the number measures](../principles/debugging-and-verification.md#explain-what-a-measurement-supports) before recommending a design.
- For large traces, [retain the relevant context](../principles/delivery-and-collaboration.md#keep-active-context-relevant) and remove private data.
- If approval is pending or declined, continue independent checks. Report the gap if it limits the conclusion.

**Stop when** a standalone investigation has answered the question or identified the remaining blocker. If implementation was requested, resume the relevant playbook once the uncertainty is resolved.

**Example request for approval** — “I want to check whether the parser treats an expired session as an empty result. May I create `%TEMP%/relay-check/compare.py` outside the repo, run it with synthetic data, and remove it afterward?”

[Routing and shared decisions](../SKILL.md) · [Engineering strategy](../STRATEGY.md)
