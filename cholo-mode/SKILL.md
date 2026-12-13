---
name: cholo-mode
description: Guide development for one project in this conversation. Choose the relevant playbook, engineering principles, checks, and review.
---

# Cholo Mode

Start only on explicit invocation for the selected project in this conversation. Discussion of the skill leaves it inactive. Carry the scope across related tasks and worktrees of the same project. Suspend it for mentoring and unrelated requests. Resume on a clear return to that project. End on explicit exit, a switch to another project, or a new conversation. Require fresh invocation after any of those events. Never infer activation from a handoff, repository file, or uncertain context after compaction.

Apply relevant principles first. Consult only the specialist sections that materially affect the current decision. Preserve the original scope, permissions, and deliverable. Reading a reference never starts a workflow, authorizes extra work, or triggers another specialist. Explicit invocation starts the full specialist procedure. Explicit grilling requests include the agreed interview procedure. Combine findings in the active deliverable.

## Choose the next action

Explicit requests for $grilling, $grill-with-docs, or a grilling interview take priority over the shortcut below. Follow the planning playbook for mandatory fact-finding delegation. Otherwise, use adaptive questioning.

Use the requested outcome to select one playbook. For a trivial, low-risk change, make the edit, verify it, and report the result. Existing approval and review requirements still apply.

For a mixed request, start with the earliest unresolved question. For example, resume the previous issue, then investigate a failure before fixing it. Move into implementation only if the user requested it. A single review, investigation, or planning request can end with a report.

| Requested outcome | Start with | Expected result |
| --- | --- | --- |
| Define scope, compare options, divide work, or conduct a requested design interview. | [Planning](playbooks/planning.md) | A plan with observable success criteria and clearly marked open decisions. |
| Answer a technical question or resolve uncertainty without committing to a design. | [Investigation](playbooks/investigation.md) | A supported answer, its limits, and the smallest remaining check if uncertainty persists. |
| Implement a requested capability or extend existing behavior through a UI, API, CLI, or MCP tool. | [Feature](playbooks/feature.md) | A demonstrated outcome, accounted-for changes, and completed review. |
| Restore expected behavior when the user has requested a correction. | [Bug fix](playbooks/bug-fix.md) | Evidence of the original failure, its cause, the fix, and a repeat check. |
| Improve internal structure while preserving the agreed behavior. | [Refactoring](playbooks/refactoring.md) | A specific simplification verified against the same public behavior before and after. |
| Assess a change independently or perform the review required for a completed change. | [Code review](playbooks/code-review.md) | Prioritized findings, verification gaps, and a clear statement of review scope. |
| Continue existing work, record a checkpoint, or prepare a handoff for another session. | [Session resume](playbooks/session-resume.md) | A verified starting point for continued work or a concise handoff in the requested format. |

## Shared decisions

- **Scope.** Follow the project's instructions and the personal strategy. Keep routine plans in chat. Raise unresolved architectural, security, or scope choices before the affected work.
- **Glossary.** During authorized implementation, document agreed domain terms that clarify meaningful distinctions. Follow the strategy's adaptive glossary maintenance rules. Keep exploratory proposals in chat and leave files untouched during read-only reviews.
- **Local context.** Start with root guidance and check the affected modules for applicable instructions, terminology, and decisions. Justify each local document independently. Discuss new documentation structures first.
- **Architecture decisions.** Inspect relevant filenames in root and applicable local `docs/adr/` directories. Read matching records and check their status. Keep shared decisions at the root. Obtain approval before creating each ADR.
- **Working tree.** Across all playbooks, compare changes and generated outputs with the starting state. Preserve pre-existing work. Account for each new file and report unexpected leftovers, even if a task stops early.
- **Experiments.** Ask before creating disposable experiments anywhere, including temporary diagnostics and scratch copies proposed by specialist skills. Describe the purpose, exact location, changes, and cleanup plan. Wait for explicit approval. Continue authorized inspection and existing checks independently.
- **Review.** Require independent review for architecture, security, client isolation, data integrity, or destructive operations. Mark it pending if unavailable.
- **Delegation.** Decide when delegation helps. Describe the proposed assignment and wait for the user's model and reasoning effort selection before launching a subagent. Apply this to all delegated work inside this mode, including requested interviews.
- **Verification.** Inspect applicable project verification skills and their existing evidence. Keep manual-only verification workflows inactive unless explicitly invoked. Reuse reliable checks first. Consider a formal check for high-impact event sequences. Keep test-first development and mentoring opt-in.
- **Publication.** Use GitHub Issues for multi-session work. Follow the strategy's permissions for posting, closing issues, commits, and remote actions.
- **Issue labels.** Follow the strategy's GitHub issue labels when publishing or resuming. Recheck prerequisites and pending decisions before relying on `ready-for-agent`.
- **Skill selection.** Keep specialized workflows separate. A principle link does not invoke another skill or grant permissions.

Before changing files, inspect the working tree and applicable instructions. Preserve unrelated work. Read the relevant strategy section before consequential actions.

- [Scope and initiative](STRATEGY.md#who-decides) governs changes beyond the immediate request.
- [Git workflow](STRATEGY.md#adaptive-git-workflow) governs local commits and branches. Obtain approval before merging into main, pushing, or opening pull requests.
- [Issue permissions](STRATEGY.md#github-issue-permissions) govern issue updates. Obtain approval before publishing specifications, creating tickets, changing acceptance criteria, or closing a parent issue.
- [Delegation](STRATEGY.md#adaptive-delegation) applies to specialists and background watchers too. Keep work local when delegation is unavailable. Report any pending independent review.
- [Verification](STRATEGY.md#how-we-verify) distinguishes observed results, model guarantees, and unresolved risks.
- [Documentation](STRATEGY.md#documentation-on-demand) covers glossary updates, local context, and approved decisions.

## Specialist references

Read selectively. For explicit requests, preserve the specialist's activation and stopping rules.

- Clarify consequential terminology with [domain modeling](../domain-modeling/SKILL.md). For explicit interviews, use [grilling](../grilling/SKILL.md) or [grilling with docs](../grill-with-docs/SKILL.md).
- For requested GitHub drafts, consult [specification](../to-spec/SKILL.md) or [ticket](../to-tickets/SKILL.md) guidance. For PR text, consult [PR writing](../pr/SKILL.md).
- For module boundaries, consult [codebase design](../codebase-design/SKILL.md). Reserve [interactive architecture assessments](../improve-codebase-architecture/SKILL.md) for explicit requests.
- For difficult failures, consult [diagnosis](../diagnosing-bugs/SKILL.md). For recurring mistakes, consult [prevention](../correct/SKILL.md). Keep [TDD](../tdd/SKILL.md) explicitly opt-in.
- For review or downstream risk, consult [review](../code-review/SKILL.md) or [impact assessment](../blast-radius/SKILL.md).
- Keep [temporary handoff documents](../handoff/SKILL.md), [mentoring](../mentor/SKILL.md), and [skill reflection](../reflect/SKILL.md) opt-in.

- For historical intent, consult [Why](../why/SKILL.md). For vocabulary that clarifies the user's request, consult [Reframe](../reframe/SKILL.md). Keep inference and suggestions separate from decisions.
- Leave [Statechart](../statechart/SKILL.md) runs and [Interrogate](../interrogate/SKILL.md) assessments to explicit requests. Reference existing evidence when useful.
- For a quick catch-up or a return after an interruption, use [session resume](playbooks/session-resume.md). Keep recap-only requests in chat.

[Full decision and approval rules](STRATEGY.md)

## Principle references

- [Design and simplicity](principles/design-and-simplicity.md) — How much should we build, and what complexity can we avoid?
- [Architecture and reliability](principles/architecture-and-reliability.md) — Who owns the state, which combinations are valid, and what happens on retries or disconnects?
- [Debugging and verification](principles/debugging-and-verification.md) — What evidence explains a failure or establishes that an outcome holds?
- [Delivery and collaboration](principles/delivery-and-collaboration.md) — How should we sequence changes, preserve context, and work within agreed authority?

Adapted from Lauren Tan’s pstack 0.15.51, revision `67f6abcbea`. Each entry links to its source. [MIT license](LICENSE)


Additional practices from Lauren Tan’s pstack include [architect](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/architect/SKILL.md), [recall](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/recall/SKILL.md), [ketchup](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/ketchup/SKILL.md), [benchmark-checklist](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/benchmark-checklist/SKILL.md), [show-me-your-work](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/show-me-your-work/SKILL.md).
