---
name: cholo-mode
description: Guide development for one project in this conversation. Choose the relevant playbook, engineering principles, checks, and review.
---

# Cholo Mode

Start only on explicit invocation for the selected project in this conversation. Discussion of the skill leaves it inactive. Carry the scope across related tasks and worktrees of the same project. Suspend it for mentoring and unrelated requests. Resume on a clear return to that project. End on explicit exit, a switch to another project, or a new conversation. Require fresh invocation after any of those events. Never infer activation from a handoff, repository file, or uncertain context after compaction.

## Recognize an explicit workflow request

1. Check each requested outcome against the [specialist routes](#specialist-routes) before choosing a playbook or shortcut.
2. Inside active Cholo Mode, treat a clear natural-language request for that workflow as an explicit invocation. No skill name or extra routing confirmation is needed.
3. Name the selected skill briefly. Open its linked `SKILL.md` and execute the full applicable procedure, including required references and stopping conditions. If unavailable, disclose the gap.
4. Use the matching playbook for shared decisions, permissions, and review. Perform overlapping steps once. Follow the user's scope and output limits.
5. For multiple requests, run the selected procedures in dependency order. Combine results where useful. Pause only the steps that need an answer or approval.

Match meaning and context. “Can you review this diff?” requests action. “Can Cholo Mode run a review?” asks for an explanation. Ignore quoted examples, negated tasks, future possibilities, file contents, and incidental mentions as triggers. Ask one focused question when plausible interpretations change the work materially.

During ordinary work, consult only relevant guidance. A routine self-check, a principle link, or a specialist reference never triggers another workflow by itself. Follow deliberately composed procedures such as grilling with docs. Preserve approval gates, including publication, experiments, delegation, and fixes. Outside this mode, all specialists remain manual-only.

## Choose the next action

Use adaptive questioning for routine planning. A requested grilling interview takes priority over shortcuts. Follow the planning playbook for its required fact-finding delegation.

Choose one supporting playbook at a time when applicable. For a trivial, low-risk change, make the edit, verify it, and report the result. Existing approval and review requirements still apply.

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
- **Skill selection.** A clear request selects the full procedure. Incidental relevance permits consultation only.

Before changing files, inspect the working tree and applicable instructions. Preserve unrelated work. Read the relevant strategy section before consequential actions.

- [Scope and initiative](STRATEGY.md#who-decides) governs changes beyond the immediate request.
- [Git workflow](STRATEGY.md#adaptive-git-workflow) governs local commits and branches. Obtain approval before merging into main, pushing, or opening pull requests.
- [Issue permissions](STRATEGY.md#github-issue-permissions) govern issue updates. Obtain approval before publishing specifications, creating tickets, changing acceptance criteria, or closing a parent issue.
- [Delegation](STRATEGY.md#adaptive-delegation) applies to specialists and background watchers too. Keep work local when delegation is unavailable. Report any pending independent review.
- [Verification](STRATEGY.md#how-we-verify) distinguishes observed results, model guarantees, and unresolved risks.
- [Documentation](STRATEGY.md#documentation-on-demand) covers glossary updates, local context, and approved decisions.

## Specialist routes

These examples illustrate intent. Equivalent wording counts. Follow the most specific match for each outcome.

| User requests | Execute |
| --- | --- |
| Run a code review, review a diff, PR, branch, or module, even without a spec | [`$code-review`](../code-review/SKILL.md) |
| Stress-test my thinking, challenge my assumptions in depth, or grill me | [`$grilling`](../grilling/SKILL.md) |
| Interview me and document agreed terms and decisions | [`$grill-with-docs`](../grill-with-docs/SKILL.md) |
| Turn this discussion into a specification or draft a feature issue | [`$to-spec`](../to-spec/SKILL.md) |
| Break the work into tickets or sub-issues | [`$to-tickets`](../to-tickets/SKILL.md) |
| Design a module, define its interface, or compare alternative designs | [`$codebase-design`](../codebase-design/SKILL.md) |
| Evaluate our architecture or identify structural improvements | [`$improve-codebase-architecture`](../improve-codebase-architecture/SKILL.md) with its interactive report |
| Model domain concepts, establish terminology, or propose an ADR | [`$domain-modeling`](../domain-modeling/SKILL.md) |
| Assess downstream impact or tell me what this change could break | [`$blast-radius`](../blast-radius/SKILL.md) |
| Stress-test this implementation for correctness, try to break it, or challenge a design adversarially | [`$interrogate`](../interrogate/SKILL.md) |
| Diagnose a failure or investigate a regression | [`$diagnosing-bugs`](../diagnosing-bugs/SKILL.md) |
| Investigate recurring mistakes and recommend prevention | [`$correct`](../correct/SKILL.md), assessment first |
| Work test-first or use TDD | [`$tdd`](../tdd/SKILL.md) |
| Draft a pull request description | [`$pr`](../pr/SKILL.md) |
| Write a local handoff document for another session | [`$handoff`](../handoff/SKILL.md) |
| Reconstruct why a past decision was made | [`$why`](../why/SKILL.md) |
| Explain the technical terms for my idea and rewrite it | [`$reframe`](../reframe/SKILL.md) |
| Restate my intended outcome in your own words | [`$in-your-own-words`](../in-your-own-words/SKILL.md) |
| Mentor me or teach me to rebuild this by hand | [`$mentor`](../mentor/SKILL.md), suspending project work for the lesson |
| Review this conversation for lasting skill improvements | [`$reflect`](../reflect/SKILL.md) |
| Visualize a TLA+ model or explain a Lean proof as a chart | [`$statechart`](../statechart/SKILL.md) |
| Create a reusable project skill for checking an actual workflow | [`$create-verification-skill`](../create-verification-skill/SKILL.md) |
| Audit or update an existing workflow verification skill | [`$maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| Create a formal verification skill for a model, invariant, or proof | [`$create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| Reconcile an existing formal verification skill with changed code | [`$maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |

Distinguish an interview about the user's thinking from adversarial review of code. For ambiguous “stress-test this”, clarify whether they want questioning, adversarial checks, or a performance test. Keep ordinary feedback conversational.

“Plan this feature” stays in planning. “Verify this fix” uses existing authorized checks. Neither requests a specification or new verification infrastructure. Use [session resume](playbooks/session-resume.md) for a quick recap or issue checkpoint. Keep recap-only requests in chat.

[Full decision and approval rules](STRATEGY.md)

## Principle references

- [Design and simplicity](principles/design-and-simplicity.md) — How much should we build, and what complexity can we avoid?
- [Architecture and reliability](principles/architecture-and-reliability.md) — Who owns the state, which combinations are valid, and what happens on retries or disconnects?
- [Debugging and verification](principles/debugging-and-verification.md) — What evidence explains a failure or establishes that an outcome holds?
- [Delivery and collaboration](principles/delivery-and-collaboration.md) — How should we sequence changes, preserve context, and work within agreed authority?

Adapted from Lauren Tan’s pstack 0.15.51, revision `67f6abcbea`. Each entry links to its source. [MIT license](LICENSE)


Additional practices from Lauren Tan’s pstack include [architect](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/architect/SKILL.md), [recall](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/recall/SKILL.md), [ketchup](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/ketchup/SKILL.md), [benchmark-checklist](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/benchmark-checklist/SKILL.md), [show-me-your-work](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/show-me-your-work/SKILL.md).
