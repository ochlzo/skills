---
name: create-formal-verification-skill
description: "Create a project-local Codex skill for a specified invariant, model check, bounded verification, or proof. Document assumptions and demonstrate a meaningful failure."
license: MIT
metadata:
  source: "https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/create-formal-verification-skill"
  attribution: "Adapted for Codex from Lauren Tan's pstack 0.15.51"
---

Within explicitly active `$cholo-mode`, follow the [experiment policy](../cholo-mode/STRATEGY.md#investigation-and-disposable-experiments). Before creating any disposable probe, diagnostic edit, test, or scratch copy, describe its purpose, location, changes, and cleanup. Wait for approval even outside the repository. Continue authorized existing checks. If approval is unavailable, report the omitted check as unverified.

# Create a formal verification skill

Select one property that matters to users and is difficult to cover through examples. Prefer the target named by the user. State the promise and the harm if it fails. Identify the authoritative contract and affected code.

## Choose a technique

- For conflicting event orders, consider a small state model and a model checker such as TLC for TLA+.
- For implementation properties, prefer a verifier that checks the actual code where practical.
- For a claim beyond finite bounds, use an appropriate proof method or explicitly narrow the claim.

Reuse installed tools and project conventions. If only sampled or randomized tests are available, label their evidence empirical. A design model without implementation correspondence supports claims about the design alone. Report missing prerequisites and any incomplete formal work.

## Build a reproducible check

1. Trace each transition, assumption, and property to the relevant source or design requirement. Preserve real interruption points and atomic operations.
2. Document initial states, allowed inputs, bounds, excluded behavior, and any fairness assumptions. Confirm that meaningful states are reachable.
3. Run the check and record the exact command, tool version, completion status, and results. Treat timeouts, skipped cases, and unfinished proofs as inconclusive.
4. Demonstrate sensitivity with a controlled violation in an isolated scratch copy. Confirm it fails for the intended property.
5. Rerun the unchanged baseline. Preserve genuine failures and explain any counterexample in the project's own terms.

For a separate model, mirror the faulty transition in the scratch model and check correspondence with the implementation. A model-only failure demonstrates sensitivity of that model. Claim implementation coverage only when supported. For a proof, distinguish an unproved claim from a concrete counterexample.

## Leave a runnable project skill

Use the established verification location or `.agents/skills/verify-<area>-invariant/SKILL.md`. Avoid duplicating existing checks. Use matching lowercase hyphenated `name` and focused `description` in YAML frontmatter. Set nested `policy.allow_implicit_invocation: false` in `agents/openai.yaml` unless automatic selection was requested.

Record the property, source mapping, assumptions, limits, command, interpretation, and how to update the check. Identify the checked revision. For uncommitted changes, record the actual file hashes or relevant diff separately. Keep scratch changes, secrets, and client data out of the project. Leave product code unchanged.

Run the documented procedure as written. Report the exact result, limitations, invocation, and any unverified steps. Mark unrun procedures as drafts. Use `$maintain-formal-verification-skill` to reassess correspondence after changes.
