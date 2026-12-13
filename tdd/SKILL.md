---
name: tdd
description: Test-driven development for explicitly requested test-first work. Protect one observable behavior at a time and stop when the relevant risks are covered.
---

Within explicitly active `$cholo-mode`, follow the [experiment policy](../cholo-mode/STRATEGY.md#investigation-and-disposable-experiments). Before creating any disposable probe, diagnostic edit, test, or scratch copy, describe its purpose, location, changes, and cleanup. Wait for approval even outside the repository. Continue authorized existing checks. If approval is unavailable, report the omitted check as unverified.

# Test-driven development

Apply this workflow only when the user invokes `$tdd` or explicitly requests test-first development for the task.
A reference from another skill alone does not count. Otherwise, follow the project's ordinary verification practices.

## Choose what to protect

Follow applicable `AGENTS.md` instructions, `CODING_STANDARDS.md` when present, and existing test conventions. Use relevant glossary terms and recorded decisions when available.

1. Identify the requested outcome and the concrete failure a caller could observe.
2. Inspect nearby tests for coverage of that failure.
3. Choose the simplest stable public interface that exposes the outcome.

Use established interfaces without routine approval. Ask only when unresolved choices would materially change the expected behavior or architecture.

Before adding a permanent test, answer **what credible regression would escape the existing checks?**
Prioritize isolation, data integrity, public contracts, complex rules, and reproducible bugs. Respect explicit coverage requirements.

- Reuse a failing test that already demonstrates the problem.
- Extend a related test when another input exposes a distinct failure under the same rule.
- Add a new test when the behavior deserves separate protection.
- Use existing checks for mechanical changes. Use temporary probes to explore uncertain behavior before committing to a contract.

See [tests.md](tests.md) for borderline cases and [mocking.md](mocking.md) when external dependencies affect the result.

## Work one behavior at a time

1. **Red** — Reuse, extend, or write one focused test. Run it before changing production code. Confirm it fails for the intended reason.
2. **Green** — Make the smallest complete change that satisfies the behavior.
3. **Verify** — Rerun the focused test. It should pass without weakening the assertion.
4. **Refactor** — Simplify nearby code when useful. Rerun affected tests after each change.

If the first run passes, check whether the behavior already works or the test misses the failure.
Fix setup errors before treating a failure as evidence. If execution is blocked, report the gap honestly.

Keep broader redesigns separate. Follow the repository's test placement conventions and keep temporary probes out of the committed suite.

## Finish

Repeat only for an unmet requirement or a distinct, meaningful risk within scope.
Stop adding tests once the requested behavior and identified risks have adequate coverage.
Run the relevant existing checks and any required project checks. Report what passed, what failed, and what remains unverified.
