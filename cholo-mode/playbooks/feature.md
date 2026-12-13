# Feature

**Use when** — Implement a requested capability or extend existing behavior through a UI, API, CLI, or MCP tool.

**Example request** — “Let me look up a ticket through a selected profile.”

### Before implementation

1. Identify the caller, input, expected result, and most important failure to prevent. Use the request or an existing issue.
2. Trace the closest existing behavior. Check who owns the data and where it crosses a system boundary.
3. Inspect the branch and existing changes. Identify the likely files and any generated outputs.
4. Choose the smallest end-to-end behavior worth demonstrating. Name the check that could expose a broken implementation.

Keep routine planning brief. For unclear scope, [start with the user's outcome](../principles/design-and-simplicity.md#start-with-the-users-outcome). For unfamiliar data, [use observed needs](../principles/design-and-simplicity.md#choose-foundations-from-observed-needs). Resolve material questions before committing to a design.

For a consequential new boundary, use the [planning sketch](planning.md) before coding. Revisit it if implementation reveals duplicated state or an unexpected caller. Keep ordinary local changes direct.

### During implementation

1. Follow the project's conventions. Reuse existing paths where practical and keep unrelated cleanup separate.
2. Build one complete behavior through the necessary layers. Add a file only when it has a clear role in the requested change.
3. Run the smallest reliable check before building on that behavior. Repeat for remaining agreed outcomes.

**Controlled initiative**

- Include necessary validation, error handling, and safeguards even when the request omits those cases.
- Identify the concrete failure each addition prevents. Use established conventions for routine cases.
- Recommend optional capabilities separately. If a safeguard requires a new product policy, raise the decision before implementing it.

**When to pause**

- If the current approach compounds a structural problem, [pause the affected work](../principles/design-and-simplicity.md#recognize-when-a-feature-exposes-a-design-problem) and recommend the smallest change that resolves it.
- Follow the strategy's approval rules for dependencies and public contracts. Ask before creating a disposable experiment anywhere.
- If a check produces an unexpected file, establish its origin before cleanup. Preserve files of uncertain ownership.

**When reliability matters**

For external inputs, [validate at entry](../principles/architecture-and-reliability.md#validate-data-where-it-enters-a-system). For overlapping connections, [isolate state](../principles/architecture-and-reliability.md#isolate-independent-state-before-coordinating-writes). For retries, [check repeated effects](../principles/architecture-and-reliability.md#make-repeated-operations-safe).

### Before calling it complete

1. Exercise the public entry point. [Observe the promised outcome](../principles/debugging-and-verification.md#observe-the-promised-outcome), the important failure case, and relevant side effects.
2. Reuse existing checks. Keep a new regression test when it protects a distinct, credible risk. Use TDD only on request.
3. Update affected documentation when needed. Compare the diff, untracked files, and relevant generated outputs against the starting state.
4. Review the intended changes. For required independent review, describe the assignment and wait for the user's model and reasoning effort.
5. Report verified behavior, new files and their purpose, and any remaining gaps. Update an active issue under the agreed permissions.

**Stop when** the full request is satisfied, required review is complete, and all changes are accounted for. Report a blocked check or outstanding review as pending. Keep optional enhancements separate.

### Worked example

Suppose a user requests a ticket lookup by profile. Two synthetic profiles contain ticket 42 with different titles.

- **Success.** Request ticket 42 through A. Check that A supplies its title and B receives nothing.
- **Failure.** Disconnect A and repeat. Confirm the caller sees an unavailable result and B still receives nothing.
- **Necessary cases.** Handle a missing ticket ID, an expired session, and a nonexistent ticket using the existing error conventions.
- **Open decision.** If a profile reconnects, should a pending lookup retry? Check the agreed policy before introducing automatic retries.
- **Optional features.** Recommend search, caching, and conversation history separately when useful.
- **Working tree.** Explain any new adapter or test file. Account for unexpected reports and logs before finishing.
- **Review.** A change to client isolation requires independent review even when both checks pass.

[Routing and shared decisions](../SKILL.md) · [Engineering strategy](../STRATEGY.md)
