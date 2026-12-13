---
name: to-spec
description: Draft a GitHub specification from agreed intent. Preview before publication.
---

# To Spec

Keep `$to-spec` manual-only. Turn the existing discussion into a GitHub issue draft using [the adaptive specification template](SPEC-FORMAT.md).

## Prepare the draft

1. Identify the intended outcome and any existing issue. Check applicable project instructions, terminology, and architectural decisions.
2. Read relevant comments and inspect the current implementation where necessary. Flag discrepancies between observed behavior and agreed intent.
3. Synthesize settled decisions without repeating the planning interview. Ask only about consequential choices that prevent a usable draft.
4. Fill the five core sections. Scale supporting detail to complexity, uncertainty, and risk.
5. Check that another agent can identify what success looks like, what remains undecided, and what lies outside scope.

Keep distinct outcomes independently verifiable. A single issue can cover one outcome across sessions. Follow the [ticket sizing guidance](../cholo-mode/STRATEGY.md#adaptive-ticket-granularity) before recommending sub-issues. Apply the template's adaptive numbering rules and preserve existing identifiers when revising a specification.

When compatibility could change scope, consult the [impact assessment procedure](../blast-radius/SKILL.md). Capture confirmed constraints in the specification. Keep unresolved downstream risks separate from agreed acceptance criteria.

## Publication

Preview labels using the [shared label policy](../cholo-mode/STRATEGY.md#github-issue-labels). Use `spec` for the feature. Consider `ready-for-agent` only when the issue itself contains actionable, unblocked implementation work. Apply `needs-decision` only for a blocking user choice. Identify the affected work.

Show the draft in chat and identify the target issue or repository. Obtain approval before publishing a specification or changing agreed acceptance criteria. Reuse existing issues and preserve unrelated content. Omit credentials and client data.

Follow [adaptive publication approval](../cholo-mode/STRATEGY.md#adaptive-publication-approval). When both drafts are settled, preview the specification, tickets, dependencies, and labels together. One approval can cover that batch. If only the specification is approved, leave ticket creation pending.

Only within active `$cholo-mode`, use its [issue permissions](../cholo-mode/STRATEGY.md#github-issue-permissions) to manage labels independently. Reuse repository equivalents first. Standalone use follows the current request and repository permissions.

If GitHub is unavailable, keep the draft in chat and flag publication as pending. Do not create local tracker files. Drafting a specification alone authorizes no implementation or sub-issue creation.
