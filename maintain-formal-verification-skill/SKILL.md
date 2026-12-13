---
name: maintain-formal-verification-skill
description: "Recheck a project's formal verification after code changes. Distinguish model drift, intentional contract changes, and actual violations."
license: MIT
metadata:
  source: "https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/maintain-formal-verification-skill"
  attribution: "Adapted for Codex from Lauren Tan's pstack 0.15.51"
---

Within explicitly active `$cholo-mode`, follow the [experiment policy](../cholo-mode/STRATEGY.md#investigation-and-disposable-experiments). Before creating any disposable probe, diagnostic edit, test, or scratch copy, describe its purpose, location, changes, and cleanup. Wait for approval even outside the repository. Continue authorized existing checks. If approval is unavailable, report the omitted check as unverified.

# Maintain a formal verification skill

Find the requested project check by property and covered source. Inspect the local verification skill, model or proof, and supporting scripts. If there is no target, report the gap and suggest `$create-formal-verification-skill`.

## Establish the baseline

1. Read the property, assumptions, bounds, source mapping, tool version, and last verified revision.
2. Run the existing check unchanged. Preserve the output needed to explain the result. A stale model can still pass.
3. Compare the covered code with the recorded baseline, including local edits, renamed functions, and new writers of shared state.
4. Trace each relevant change through its effect on the property, reachable states, interruption points, and assumptions.

If the baseline is missing, identify the last relevant verification change as an estimate and disclose that choice. Compare current code directly when history is unavailable.

## Reconcile and rerun

Keep edits limited to verification assets. Preserve product files and the user's uncommitted changes.

- **Representation changed.** Update stale steps, input ranges, or source links using code evidence. Preserve the intended guarantee.
- **Contract changed.** Require evidence of intent before changing the property. Record the previous and revised promises with that evidence.
- **Counterexample.** Trace each step against current code. Correct impossible transitions in the model. Report realizable violations as product findings with the impact and reproduction.
- **Inconclusive.** Report missing tools, incomplete exploration, unresolved proof obligations, or uncertain correspondence. A failed proof alone does not establish a bug.

Rerun affected checks. For a passing result, confirm the check still rejects a representative violation in an isolated scratch copy. For a separate model, distinguish a model mutation from a production-code check. Restore the baseline result by rerunning the original inputs. Keep bounds visible and explain any changed coverage. Never relax a property or silently narrow a bound to obtain a pass.

## Record the result

Update source mappings, commands, assumptions, and the verified revision only when correspondence is established. Identify uncommitted inputs separately by hash or diff. Leave the last verified revision unchanged for blocked checks. Follow the updated local instructions once end to end.

Report each check as in sync, updated, violated, or blocked. Report both an update and a violation when applicable. Include the checked revision range, evidence of drift, counterexamples, sensitivity check, and remaining limits. Attribute a regression to a commit only when verified. Keep product fixes and publishing separate unless requested.
