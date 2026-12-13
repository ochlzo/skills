# Session resume

**Use when** — Continue existing work, record a checkpoint, or prepare a handoff for another session.

**Example request** — “Resume the profile-registration issue from the last checkpoint.”

## Quick catch-up

For “what changed since I left?”, anchor the update to the last user message or requested interval. Give the result first. Summarize material changes, evidence, unfinished checks, and next work. Include every pending user decision, its consequence, and a recommendation. Say when none remain. Keep simple updates short. Add one small visual only when useful. A recap alone authorizes no file, issue update, or continuation.

## Reconstruct context

For previous work, narrow the topic, project, and time window. Start with the relevant GitHub issue and comments, then commits, linked PRs, reverts, and handoffs. Use only relevant authorized conversation context. Never sweep unrelated clients' histories. Distinguish intent, last reported results, and what the current checkout proves. Cite decisive sources and name missing records. A handoff cannot reactivate Cholo Mode or transfer permissions across projects.

**Resume existing work**

For checkpoint or handoff requests, go directly to the section below.

1. Identify the active work from the request, issue, branch, or previous handoff. Read relevant comments and any parent criteria.
2. Check the current branch, history, staged edits, working tree, and untracked files. Preserve other people's work.
3. Compare the checkpoint with the actual files and available verification evidence. Recheck affected behavior when later edits make prior results unreliable.
4. Identify what is complete, what remains blocked, and the next small check. Carry forward unresolved approvals and required reviews.
5. Summarize verified progress, uncertainty, and the next action briefly. Stop here for a recap-only request.
6. Continue under the matching playbook when the user requested continuation and the next action is clear.

**Decision points**

- If no issue exists, reconstruct the task from available evidence. Ask only if the target remains ambiguous.
- If the code and agreed scope disagree, flag the difference. Keep the acceptance criteria intact. Ask only when the discrepancy requires a decision.
- For long histories, [extract the relevant context](../principles/delivery-and-collaboration.md#keep-active-context-relevant). If a decision is pending, [continue independent work within authority](../principles/delivery-and-collaboration.md#continue-within-delegated-authority).

**Record progress or hand off work**

- **Adaptive checkpoint.** During multi-session work, update the active GitHub issue at a verified milestone, important architectural decision, significant blocker, or deliberate session transfer. Combine related updates. Skip routine edits, individual checks, and duplicate comments.
- **Decision trail.** For consequential choices, include decision, reason, evidence, and observed result or remaining uncertainty in the existing checkpoint. Link relevant commits or approved ADRs. Keep rejected alternatives only when they explain the trade-off. Avoid per-step logs, duplicate comments, and local tracking files. Honor [issue permissions](../STRATEGY.md#github-issue-permissions).

- **Explicit request.** Honor a checkpoint or handoff request immediately, even between milestones. Use the active issue unless the user specifies another destination. If no issue is available, summarize in chat and flag any pending update.
- **Local handoff.** Keep Matt's $handoff manual. When explicitly invoked, use the operating system's temporary directory. Avoid an extra issue comment unless requested. If both formats are requested, reference the issue from the local document.

1. Check the branch, latest commit, unpushed commits, and uncommitted changes. Identify which work exists only locally.
2. Summarize completed work, decisions, verification evidence, and remaining uncertainty. Distinguish reported results from checks you confirmed.
3. Record blockers, pending approvals, required reviews, and the next concrete action.
4. Tailor the summary to the requested focus. Link to existing artifacts. Exclude credentials, personal information, and client data.
5. Confirm where the checkpoint was delivered. Report any failed update and preserve the summary in chat.

**Stop when** the requested handoff is delivered for a handoff-only request. After an automatic checkpoint, continue the authorized task. On resume, preserve the original scope and existing approvals.

**Example** — If an issue says registration passed but local edits changed the connection check, rerun the affected scenario before relying on that result.

[Routing and shared decisions](../SKILL.md) · [Engineering strategy](../STRATEGY.md)
