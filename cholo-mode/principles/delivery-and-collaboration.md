# Delivery and collaboration

How should we sequence changes, preserve context, and work within agreed authority?

## Plan work in independently checkable steps

**When to use it** — An implementation spans several changes, tickets, or sessions.

Choose the smallest useful outcome and its check. Follow real dependencies. Complete and verify each step before relying on it. Save a checkpoint on the active GitHub issue for multi-session work. Use existing checks when sufficient. Follow the agreed Git and ticket permissions.

**Example** — Demonstrate one authorized lookup before adding pagination. The lookup can establish the full request path without requiring a separate ticket for each layer.

[Source · principle-sequence-verifiable-units](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-sequence-verifiable-units/SKILL.md)

## Retire interfaces after consumers move

**When to use it** — An existing interface is being replaced.

Identify all consumers, including separately deployed versions. Update internal callers together when a coordinated change is safe. For staggered deployments, document the compatibility period and removal condition. Verify the replacement through supported callers before removing the old path. Discuss breaking public contracts first.

**Example** — An extension and local server may update at different times. A repository search alone cannot establish which versions users still run.

[Source · principle-migrate-callers-then-delete-legacy-apis](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md)

## Keep a migration focused on its destination

**When to use it** — An agreed migration needs temporary compatibility or several stages.

Describe the final behavior, intermediate checks, and rollback path. Keep usable stages wherever practical. Isolate unavoidable intermediate breakage within the agreed scope. Track temporary behavior and its removal condition. Verify the complete user path before declaring the migration finished.

**Example** — During a format migration, old records may still need a reader. Retire it only after verifying the migration and compatibility requirements.

[Source · principle-outcome-oriented-execution](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-outcome-oriented-execution/SKILL.md)

## Automate when reuse justifies upkeep

**When to use it** — A manual change is repetitive, error-prone, or difficult to verify.

Try an existing tool first. Compare the cost of a small helper with the cost of repeating or checking the work manually. When automation pays off, validate it against a known example and check rerun behavior. Get approval before creating a temporary helper, even outside the project. Agree on its location and cleanup first.

**Example** — A temporary comparison script can validate one migration. A recurring release check may deserve a maintained helper.

[Source · principle-build-the-lever](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-build-the-lever/SKILL.md)

## Keep active context relevant

**When to use it** — Large outputs or long investigations make the next decision difficult to follow.

Read targeted sections and keep the evidence needed for the decision. Record unresolved assumptions and where to find supporting material. Use the active GitHub issue for durable handoffs. Exclude secrets and client data. Follow the delegation policy before assigning independent work.

**Example** — For a large API response, retain a sanitized example and the fields relevant to the issue. Leave unrelated records out of the handoff.

[Source · principle-guard-the-context-window](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-guard-the-context-window/SKILL.md)

## Continue within delegated authority

**When to use it** — A decision is pending or a routine choice seems to need approval.

Proceed with reversible choices already within scope. At an approval boundary, pause only the affected work. Give a recommendation and continue independent checks. Before delegation, describe the task and wait for the user’s model and reasoning-effort selection. Existing approvals still apply.

**Example** — While the user chooses an independent reviewer, run local checks. Keep the mandatory review marked pending until a separate reviewer completes it.

[Source · principle-never-block-on-the-human](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-never-block-on-the-human/SKILL.md)

Adapted from Lauren Tan’s pstack 0.15.51, revision `67f6abcbea`. Each entry links to its source. [MIT license](../LICENSE)
