---
name: to-tickets
description: Break approved scope into verifiable GitHub issues when useful. Preview dependencies and labels before publication.
---

# To Tickets

Keep `$to-tickets` manual-only. Only within active `$cholo-mode`, use its [engineering strategy](../cholo-mode/STRATEGY.md) for publication, checkpoints, and closure.

## Draft the breakdown

1. Read the source issue, relevant comments, and existing tickets. Check applicable terminology and architecture decisions.
2. Apply [adaptive ticket granularity](../cholo-mode/STRATEGY.md#adaptive-ticket-granularity). Recommend one issue with a checklist when it covers the work.
3. Give each ticket one verifiable outcome. Cite relevant criteria by issue and identifier when available, such as `#14 AC-03`.
4. State what demonstrates completion. Include genuine blockers and explain why each must finish first.
5. Present the proposed titles, outcomes, acceptance criteria, blockers, and labels together. Flag unresolved decisions and any uncovered parent criteria.

## Decide where to split

Prefer a narrow, complete behavior that someone can demonstrate or verify. Keep its implementation, error handling, and checks together across layers. Split when distinct outcomes, complexity, risk, dependencies, or verification needs justify separate review. Explain what each split gains.

For each proposed ticket, ask what becomes possible or provable when it closes. Merge steps that only make sense together. Context limits and parallelism can inform planning but never justify a split alone.

**Example.** Keep profile registration, rejection of invalid input, and their checks together. Separate revocation if it has its own acceptance criteria and can be verified independently.

## Classify each ticket

Use the [shared label policy](../cholo-mode/STRATEGY.md#github-issue-labels). Choose `implementation`, `bug`, or `investigation` according to the work. Evaluate each ticket independently.

- Apply `ready-for-agent` only to clear, unblocked implementation work with no pending user decision.
- Apply `needs-decision` when the user must settle a blocking choice. Include the question and its consequence.
- If another ticket is the only blocker, record that dependency and omit both readiness labels.

## Publication and progress

Follow [adaptive publication approval](../cholo-mode/STRATEGY.md#adaptive-publication-approval). Obtain approval before creating sub-issues. A combined approval covers the tickets in the approved preview. If only the specification is approved, wait for approval of the breakdown. For an existing specification, present just the proposed tickets, dependencies, and labels.

Recheck existing issues to avoid duplicates. Publish or reuse the approved parent first. Link approved tickets to their parent and record dependencies. If GitHub is unavailable, leave the proposed breakdown in chat. Preserve agreed acceptance criteria and keep the parent open.

Only within active `$cholo-mode`, use its [issue permissions](../cholo-mode/STRATEGY.md#github-issue-permissions) to manage labels independently. Reuse repository equivalents first. Standalone use follows the current request and repository permissions.

Reassess dependent tickets after a prerequisite or decision changes. Remove stale readiness labels within the applicable authority. Check remaining blockers before marking work ready. Publishing or labeling a ticket does not start implementation.
