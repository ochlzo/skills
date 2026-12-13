---
name: maintain-verification-skill
description: "Audit a project's empirical verification skill against source and live behavior. Correct stale recipes and report product regressions."
license: MIT
metadata:
  source: "https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/maintain-verification-skill"
  attribution: "Adapted for Codex from Lauren Tan's pstack 0.15.51"
---

# Maintain a verification skill

Locate the requested project skill by its launch and exercise instructions. Check `.agents/skills/` and project-specific locations. Accept a single inline workflow or a linked feature map. If none exists, report that and suggest `$create-verification-skill`. Resolve genuinely ambiguous targets before editing.

## Compare instructions with the application

1. Identify the requested scope. A full audit covers every documented workflow. Name the subset for a targeted audit.
2. Inspect relevant source changes, public entry points, fixture requirements, and existing checks. Compare any feature index with its files.
3. Identify missing or moved paths and changed prerequisites. Use source references and the intended behavior to distinguish documentation drift from suspected regressions.
4. Exercise each in-scope workflow through its actual interface. Track attempted entry points, outcomes, and unmet prerequisites separately.

Use one owner per running instance. Prefer isolated, disposable state and synthetic data. Stay read-only with live client data. Confirm the instance and account before each new session. After a failure, check readiness and restore known state before continuing. Release only resources created for the run, even after failures. Preserve sanitized evidence outside tracked files. Exclude secrets and client data.

## Decide what to change

- **Stale instructions.** Correct a route, command, prerequisite, or index after confirming the intended behavior.
- **Broken verification helper.** Repair the helper inside the skill and rerun its documented command.
- **Product regression.** Keep the expected outcome intact. Report the shortest reproduction with the observed and expected results.
- **Unreachable or unclear.** Identify the attempted path and missing prerequisite. Continue unaffected checks. A skipped path remains unverified.

Keep edits inside the selected verification skill. Use the project's existing format and preserve invocation settings. Recheck each correction through the real workflow. If the problem persists, report the unresolved gap. Avoid weakening assertions to fit observed failures.

Report coverage, proven changes, suspected regressions, and remaining gaps separately. Call the audit clean only when every scoped workflow passed both source and runtime checks without corrections. Distinguish verified corrections from blocked checks. Leave publication and product changes to a separate request.
