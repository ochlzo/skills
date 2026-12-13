# Code review

**Use when** — Assess a change independently or perform the review required for a completed change.

**Example request** — “Review my uncommitted changes. There is no ticket.”

**When to use the specialist**

For a requested code review, run the full [review procedure](../../code-review/SKILL.md), including plain-language requests. For checks incidental to implementation, consult the relevant sections only. Keep one review report.

When a change could affect consumers beyond the diff, consult the [blast-radius guidance](../../blast-radius/SKILL.md). Integrate its findings into the existing review. Keep the standalone skill inactive unless explicitly invoked.

When separate incidents suggest a shared cause, consult the [correct guidance](../../correct/SKILL.md). Include supporting evidence and a proportionate safeguard in the existing finding. Keep the reviewer read-only. Leave historical assessment to explicit invocation.

For a consequential assumption, identify what observation would disprove it. Use [measurement checks](../references/benchmark.md) for speed claims. Leave the full [adversarial review](../../interrogate/SKILL.md) to explicit requests. Existing [statechart evidence](../../statechart/SKILL.md) supports only the inputs and properties it actually checked.

**Who reviews**

The primary agent can handle routine reviews. Add an independent reviewer for complex business logic when uncertainty or potential harm warrants it.

Require independent review for architecture, security, client isolation, data integrity, or destructive operations. The reviewer must have had no part in implementing the change. If required review cannot run, mark it pending.

The primary agent decides how many reviewers to run in parallel. There is no fixed cap. Use the fewest reviewers needed. Divide assignments by risk and avoid duplicate work unless independent corroboration adds value. The seven prompts do not determine reviewer count.

Use the shared [reviewer selection steps](../../code-review/SKILL.md#select-reviewers) before delegation. Ask once per assignment, even when both procedures apply. Reconcile conflicting findings against the evidence.

**Review handoff**

Provide the change scope, known requirements, and applicable repository verification skills. Ask reviewers to identify which empirical workflows and formal properties cover the affected code. Use adaptive verification. Run existing, authorized checks when they resolve a meaningful uncertainty. Keep manual-only skills inactive unless explicitly invoked. Ask before disposable experiments. Distinguish prior results from current checks and explain any material gaps. For runtime evidence, [check the observable result](../principles/debugging-and-verification.md#observe-the-promised-outcome). Flag stale evidence and leave skill creation or maintenance to a separate task.

**Who may fix findings**

- **Standalone review.** Report findings only unless the user also requested fixes.
- **During implementation.** Have the primary agent fix confirmed in-scope defects and verify the corrections. Include closely related cases only when the cause, expected behavior, and fix all match.
- **Independent review.** Keep the reviewer read-only. Return material revisions to sensitive logic or architecture for independent review.
- **Outside scope.** Report unrelated defects separately. Flag critical security findings immediately. Discuss out-of-scope fixes or architectural restructuring before proceeding.

**Stop when** the report makes scope, evidence, and remaining uncertainty clear. If no defects were found, state what was examined and what went untested. Keep required independent review visible until complete.

[Routing and shared decisions](../SKILL.md) · [Engineering strategy](../STRATEGY.md)
