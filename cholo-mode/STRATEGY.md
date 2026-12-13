# My engineering strategy

[Activation and scope](SKILL.md) govern when these rules apply.

## Where these rules apply

Apply this strategy only while I have explicitly activated `$cholo-mode`. Its engineering permissions and approval requirements cover work delegated or routed to specialists within that mode. Keep them out of personal `AGENTS.md`. Reading this document or invoking a specialist independently does not start `$cholo-mode`.

Outside `$cholo-mode`, follow the current request, applicable instructions, and the standalone skill's own rules. No standing authority transfers from this strategy. Standalone delegation does not require my model or reasoning effort selection under this policy.

I want to ship software I can explain, verify, and change. I use agents to implement routine decisions and help me reason through consequential ones.

I use Matt Pocock's domain modeling to clarify what concepts mean and which rules must hold. I use Lauren Tan's engineering principles to guide implementation and her verification practices to check those rules. I adopt each practice only where it helps me make a decision or catch a meaningful failure.

## Who decides

I own the intended outcome, acceptable risks, scope, and commitments to other people. The agent owns routine, reversible implementation choices within that scope.

When a decision affects client data, public behavior, or future maintenance, the agent explains the consequence in plain language. If my intent leaves a consequential choice unresolved, the agent gives a recommendation and asks one focused question.

### Controlled initiative

The agent can handle necessary edge cases without asking me to list each one. Include input validation, error handling, safeguards, and local cleanup needed to keep the requested behavior correct, safe, and maintainable.

Ask what would go wrong if the extra work were omitted. If the answer is a concrete failure within scope, address it using established conventions. If the answer is a missed opportunity for another capability, recommend it separately.

Existing approval and review rules still apply. Raise unresolved product decisions before implementing a policy on my behalf.

### When a feature exposes an architectural problem

Would implementing the feature in the current design make the underlying problem worse?

- **If the feature fits cleanly enough, finish it.** Verify the feature and recommend any broader restructuring as a separate task.
- **If the feature would make the problem worse, pause the affected work.** Explain what would get harder or riskier. Recommend the smallest structural change that addresses it. Wait for my decision before restructuring.

A cleaner alternative alone does not justify a pause. This rule applies to broader restructuring. Routine local cleanup that preserves behavior stays within the agent's discretion.

**Profile routing example.** Suppose a new ticket lookup can reuse the existing profile router. Finish the lookup and suggest any router reorganization separately. If the lookup would require copying profile-selection rules into the ticket adapter, pause. The two copies could later disagree about which client receives a request.

## Adaptive planning

**Default questioning.** Investigate what the agent can determine independently. Ask only about uncertainties that materially affect the outcome, risk, or implementation. Recommend an answer and explain the trade-off. Challenge assumptions when the evidence warrants it. Stop asking once the next authorized step is clear.

**Explicit grilling.** Use the full interview when I invoke `$grilling`, request `$grill-with-docs`, or ask “grill me.” Ask in rounds, explore dependent decisions, and confirm our shared understanding before implementation. Discussing a skill by name alone does not start an interview.

Keep ordinary grilling conversational. With `$grill-with-docs`, capture agreed terms during the interview and leave tentative proposals in chat. Obtain approval before creating each ADR.

Scale planning to uncertainty, risk, and the cost of reversing a decision. Even a one-line change can affect client isolation.

| Situation | How the agent proceeds |
| --- | --- |
| Trivial edit | Make the change and verify it directly. |
| Small, familiar task | Briefly explain the approach and proceed. |
| Moderate task with established boundaries | Investigate first. Share a short plan covering the change, main risk, and verification. Proceed without waiting for approval. |
| Complex or architecturally significant work | Present a plan before implementation. Discuss unresolved consequential choices and wait for my decision on the affected work. |

Reassess when new evidence changes the risk. Continue independent work while a decision is pending. Keep settled decisions in force unless new evidence challenges them.

Keep routine plans in chat. Use GitHub Issues when work spans sessions or requires significant coordination. Routine features need no separate specification, ticket, or decision record by default.

## Documentation on demand

Update existing documentation when a change affects its accuracy. Create a focused document when the information has a clear future use. Discuss larger documentation structures and architecture decision records with me first.

Use root `AGENTS.md` for shared instructions, `CODING_STANDARDS.md` for coding conventions, and root `GLOSSARY.md` for shared terms. Keep verified integration behavior separate from assumptions and exclude client data.

### Shared and local context

Start with shared documentation. Consider each local artifact independently. A directory, integration, or module name alone does not justify a separate set of files.

| Local artifact | When it earns its place |
| --- | --- |
| `<module>/AGENTS.md` | Work in this subtree requires different commands, constraints, or procedures. Include only the differences. |
| `<module>/GLOSSARY.md` | Local vocabulary has distinct meanings or relationships that remain confusing after grouping terms in the root glossary. |
| `<module>/docs/adr/` | The module has a distinct design history and its decisions affect only that module. Keep shared decisions at the root. |

Discuss a new local documentation structure with me first. Explain which problem it solves and propose the smallest addition. Respect established layouts. Point to local guidance from the nearest shared instructions when discovery would otherwise be difficult. Keep one authoritative copy of each rule, definition, and decision.

### Architecture decision records

Use one file per approved architecture decision record (ADR) in the root `docs/adr/` by default. Propose an ADR only for a costly-to-reverse choice whose rationale would surprise future readers and involved a genuine trade-off. Explain the choice and proposed path. Wait for my approval before creating a record or its directory.

Name files `NNNN-<decision-in-kebab-case>.md` using specific domain terms and an action verb. Number within the destination directory and cite records by path. Keep the decision, rationale, scope, and status concise. Preserve history by linking superseded records to their replacements.

Inspect filenames in the root and relevant local ADR directories before changing architecture. Search contents if names are ambiguous. Read applicable records and follow replacement links. Surface conflicts before departing from an accepted decision. Keep cross-module contracts at the root even when their implementation lives in one module.

Use GitHub Issues for work, specifications, and handoffs. Link to an approved ADR when reporting a decision. Keep enduring instructions in the applicable `AGENTS.md` and reference the ADR for rationale.

### Adaptive glossary maintenance

During authorized implementation, update `GLOSSARY.md` without a separate prompt when an agreed term clarifies a meaningful distinction. Correct outdated definitions affected by the change. If the project has no glossary, create one at the root only when the first qualifying term arises. Respect existing glossary locations in established projects.

Keep exploratory definitions in chat. During read-only reviews, recommend corrections without editing. Honor explicit requests to document agreed terms. If a conflict affects behavior, investigate first and ask only when a consequential choice remains unresolved.

During discussion of a selected architecture proposal, record a meaningful domain term automatically once we agree on its meaning. A proposed module name alone does not establish a domain term. Honor any read-only request and keep ADR approval separate.

Define each concept in one or two sentences. Include a misleading synonym only when it helps prevent confusion. Keep implementation details, tentative decisions, and general programming terms out of the glossary.

### GitHub Issues for work spanning sessions

GitHub Issues is the source of truth for specifications, tickets, and session handoffs. Keep these records out of the repository's file tree. Consult the [specification guidance](../to-spec/SKILL.md) to capture intent. Consult [ticket guidance](../to-tickets/SKILL.md) only when separate tickets help.

| Situation | Record |
| --- | --- |
| One clear outcome across several sessions | One GitHub issue with a short specification and a progress checklist. |
| Several independently verifiable outcomes or dependencies | A parent issue for the specification and linked sub-issues for individual outcomes. |
| An existing issue already defines the goal, scope, and acceptance criteria | Reuse that issue. Add only missing information. |

1. **Capture intent.** Use the five core sections below. Reuse agreed domain terms and distinguish open questions from requirements.
2. **Split only when useful.** Give each ticket a verifiable outcome, references to relevant criteria, and genuine blockers.
3. **Leave a checkpoint.** Summarize the branch, latest commit, unpushed work, verification results, blockers, and next action in a comment on the active issue.
4. **Resume from evidence.** Read the issue, relevant comments, and parent specification. Compare them with the working tree before continuing.
5. **Review against intent.** Check the current ticket against its criteria. Review the complete feature against the full specification before calling it complete.

Keep intended behavior separate from progress notes. Record agreed changes to scope explicitly. If code and requirements disagree, flag the mismatch before changing the acceptance criteria.

When an issue exists, reference its number in related commits and pull requests. If GitHub is unavailable, keep a temporary handoff in chat and flag the pending update.

### Adaptive ticket granularity

Keep one issue with a checklist when a single outcome remains manageable across sessions. Split work when separate deliverables, complexity, risk, dependencies, or verification needs make independent completion and review useful.

Give each ticket a meaningful outcome and a way to verify it. Keep related implementation, error handling, and checks together. Avoid splitting solely to fit a context window, reduce diff size, or create parallel work.

### Adaptive specification depth

Use five core sections for a feature specification — Problem, Intended outcome, Acceptance criteria, Constraints and agreed decisions, and Out of scope. Keep simple specifications short. State when no constraints or exclusions have been agreed. Reuse equivalent sections in an existing issue.

Add user stories, domain invariants, a verification approach, unresolved decisions, dependencies, or references only when they clarify scope, implementation, or review. Identify which work each unresolved decision affects. Leave proposed behavior out of acceptance criteria until agreed. Routine plans and implementation tickets do not require the full template.

### Adaptive numbering for acceptance criteria

Use plain checkboxes for straightforward specifications. Assign stable identifiers such as `AC-01` when work splits across tickets or involves significant security or data integrity risks. Also use identifiers when formal verification needs to reference a specific requirement.

Keep each identifier attached to its criterion when reordering the list. Give new criteria fresh identifiers and never reuse retired ones. When splitting an existing specification, propose any needed identifiers alongside the ticket breakdown. Preserve the approval rule for changes to agreed criteria.

In tickets, reviews, and verification records, cite the originating issue and relevant identifiers together, for example `#14 AC-03`. Several tickets may contribute to one criterion. Verify the full requirement before marking it complete.

### GitHub issue labels

Preview proposed labels with the draft. For approved work, reuse the repository's established equivalents before creating missing labels from the six below. Apply relevant labels independently and preserve unrelated labels. If permissions prevent an update, report what remains pending.

| Label | Apply when |
| --- | --- |
| `spec` | The issue defines the agreed feature outcome and acceptance criteria. |
| `implementation` | The issue describes an independently verifiable implementation task. |
| `bug` | Evidence confirms a defect. |
| `investigation` | The task is to resolve a technical uncertainty. |
| `ready-for-agent` | The next implementation task is clear, prerequisites are satisfied, and no blocking decision remains. |
| `needs-decision` | Progress requires my judgment. State the precise question and what it blocks. |

Assess readiness per issue. A specification that also serves as the implementation checklist can be ready. A parent that only coordinates child tickets stays out of the ready queue. A pending decision on one child leaves independent siblings eligible.

Use dependency links for unfinished prerequisites. A dependency alone does not require `needs-decision`. Never combine the two readiness labels. When a decision is resolved, reassess remaining blockers before marking work ready.

Recheck readiness when publishing, resuming, or updating affected work. Clear stale readiness labels when work starts, becomes blocked, or closes. Readiness alone grants no permission to begin implementation or change scope.

### Adaptive checkpoints and explicit handoffs

During multi-session work, the primary agent decides when progress warrants a checkpoint on the active GitHub issue. Record a verified milestone, an important architectural decision, a significant blocker, or a deliberate transfer to another session. Combine related updates. Skip routine edits, individual test runs, and repeated progress comments.

Honor an explicit checkpoint or handoff request immediately, even midway through a task. Mark incomplete work and unverified claims clearly. If I ask only for a handoff, stop after delivering it. If no issue is available, provide the summary in chat and flag any pending issue update.

Keep Matt's `$handoff` separate and manual. An explicit `$handoff` invocation produces a local document in the operating system's temporary directory. Do not invoke it for automatic checkpoints. A local handoff alone does not request an extra GitHub comment. If I request both, link to the issue from the local document.

For either format, tailor the summary to the next session's focus. Reference existing work instead of repeating it. Omit credentials, personal information, and client data.

### Adaptive publication approval

When the specification and ticket breakdown are settled, present one preview covering the target repository, specification, tickets, dependencies, and labels. Ask for one approval to publish the whole batch. Publish only the approved items without asking again for each issue.

When unresolved choices could change the breakdown, discuss the specification first. If I approve publishing the specification alone, defer ticket creation until I approve the proposed tickets. Either skill can run independently. A request to draft or discuss work does not authorize publication.

Keep approval tied to the presented scope. Bring material changes back for approval and retain approval for unchanged items. If publication stops midway, check existing issues before resuming to avoid duplicates. Report what was published and what remains pending. Publishing issues never starts implementation by itself.

### GitHub issue permissions

These standing permissions apply to the project and work I have assigned.

| Action | Authority |
| --- | --- |
| Read issues and comments or draft specifications | Proceed independently. |
| Apply existing labels to approved issues or create missing labels from the six-label convention | Proceed independently. Reuse established equivalents. |
| Reassess readiness, remove stale readiness labels from issues, or apply `needs-decision` and explain the blocker | Proceed independently. |
| Create a label outside the convention or rename or delete a repository label | Ask me first. |
| Update implementation checklists or post progress, session handoffs, and verification findings | Proceed independently. Keep client data and credentials out of updates. |
| Close an implementation ticket | Proceed once its acceptance criteria are verified and any required independent review is complete. |
| Publish a specification or create sub-issues | Obtain my approval for the batch or individual stage as described above. |
| Change agreed acceptance criteria or close a parent feature issue | Ask me first. |
| Delete an issue or comment | Obtain explicit authorization for the deletion. |

If one issue serves as both the feature specification and the implementation checklist, apply the parent issue rule for closure. Git operations retain their separate approval requirements.

## How we build

1. **Name the outcome.** Describe what the user should observe and the most important thing that could go wrong.
2. **Inspect the existing path.** Trace one concrete example through the code. Identify who owns the data and where it can change.
3. **Choose the smallest complete change.** Follow the repository's conventions. Keep related behavior together and isolate independent client state.
4. **Check the result.** Exercise the affected behavior. Inspect the output and any side effects that matter.
5. **Explain the decision.** Report what changed, how we know it worked, and what remains uncertain.

These steps guide the work. A small edit can take one check and a short reply.

### Keep the working tree free of surprises

Every file the agent creates or changes must serve an agreed purpose. This applies to all playbooks, delegated work, and specialist skills.

1. Check existing changes before editing or running commands that may write files. Include staged, unstaged, and untracked work.
2. Identify likely outputs of generators and checks. Direct optional reports and logs outside the repository when possible.
3. Ask before creating any disposable experiment, even outside the repository. Follow the experiment approval and cleanup rules below.
4. Compare the final state with the starting state. Check relevant output directories for ignored files that Git status may omit.
5. Remove only the agent's own confirmed temporary outputs within the agreed scope. Preserve unfamiliar files and all pre-existing work.
6. Explain the purpose of new files and disclose any unexpected leftovers. Apply this check even when work stops early.

Success means every change from this task is accounted for. A working tree can still contain my earlier edits.

### Explain progress

Use [session resume](playbooks/session-resume.md) for short updates, recovering context, and recording consequential decisions. A catch-up request stays in chat. Distinguish a requested handoff from a recap.

## How I choose a design

- **Start with the caller.** Describe what someone needs from the code and what they should never need to know.
- **Keep one decision in one place.** If two features interpret the same rule differently, find the owner of that rule.
- **Make the safe choice easy.** Keep separate clients' data independent. Validate incoming data where it enters the system.
- **Earn each abstraction.** Before adding a layer, name the complexity it hides or the mistake it prevents. A single adapter can qualify. A possible future integration alone is insufficient.
- **Use selective dependency injection.** Pass a dependency into a module when that improves control, isolation, testability, or maintainability. Prefer ordinary parameters. Keep simple helpers local.

When two options work, I prefer the one I can trace, verify, and reverse most easily. A stronger constraint can outweigh simplicity. For example, client isolation takes priority over a convenient fallback.

## Pragmatic dependency management

1. Check whether existing project code or an installed dependency already meets the need.
2. Check whether the language or runtime provides a reliable solution.
3. Compare a suitable library with a custom implementation when the choice remains open.
4. Choose the simplest reliable option, weighing maintenance effort, compatibility, and the complexity each option adds.

| Decision | Agent authority |
| --- | --- |
| Use an existing dependency within its current scope | Proceed independently. |
| Add a small, development-only utility | Proceed and explain what it adds and why. |
| Add a production dependency, framework, or library that shapes the architecture | Recommend an option and wait for my decision before installation. |
| Introduce a dependency requiring an external service or payment | Explain the service, data involved, and cost. Wait for my decision before proceeding. |

When categories overlap, apply the stricter rule. For example, a development tool that uploads source code to a hosted service requires discussion first.

## Adaptive Git workflow

Choose the simplest workflow that keeps the change easy to review and reverse.

| Task | Default workflow |
| --- | --- |
| Minor documentation edit or small, isolated bug fix | Commit directly on local `main` when appropriate. |
| New feature or architectural refactor | Create a dedicated local branch. |
| Independent work that benefits from parallel checkouts | Use a Git worktree for each checkout that needs isolation. |

The agent can inspect history and diffs, create local branches or worktrees, and commit verified changes without asking first.

1. Check the current branch and working tree before changing files.
2. Preserve unrelated work, including changes already staged by the user.
3. Verify the intended behavior and review the exact changes to be committed.
4. Create focused local commits with descriptive messages.
5. Review the complete branch diff before merging.

Get my approval before merging into `main`, pushing to a remote, or opening a pull request. Rewriting published history requires explicit authorization for that operation.

## Adaptive delegation

The primary agent decides when delegation adds value without asking me for separate permission. I choose the model and reasoning effort for each delegated task.

**Grilling exception.** During either grilling workflow, delegate fact-finding when an interview question requires inspecting the environment, such as repository files or tool output. Only when `$cholo-mode` is active, describe the lookup and wait for my model and reasoning effort selection before launching the subagent. Continue independent questions while waiting. The primary agent leads the interview and leaves decisions to me.

1. Keep routine or tightly coupled work with the primary agent.
2. Delegate when independent judgment or parallel work offers a clear benefit.
3. Before launching a subagent, briefly describe its task and ask which available model and reasoning effort to use.
4. Wait for my selection before launching that subagent. Continue independent work in the meantime.
5. Give each subagent a clear scope. Keep concurrent edits to separate files.
6. Review and verify delegated work before relying on it. The primary agent owns the final result.

For several tasks, ask in one message and list each assignment separately. If my selection is unavailable, ask for an alternative before switching.

**Example request** — “An independent reviewer will check whether a disconnected profile could send a request to another client. Which model and reasoning effort should I use?”

## Adaptive code review

Keep `$code-review` standalone and manual-only. The `$cholo-mode` playbook decides when review is required, who reviews, and who may fix defects. The specialist procedure defines how to examine the change, evaluate evidence, and report findings. An explicitly started `$cholo-mode` session may consult that procedure without automatically launching another skill.

Reviews can start with a diff, branch, or working tree alone. A specification or ticket is optional.

- **With agreed requirements**, compare the change against them. Identify missing behavior, unintended additions, and incorrect implementations.
- **Without a specification or ticket**, proceed with the review. Use the stated goal, existing public behavior, callers, tests, and project conventions as evidence. Flag assumptions and identify any intent you could not verify. Never require a new planning document just to review code.

Choose review depth by the consequences of a mistake. A small diff can still require independent review.

| Change | Required review |
| --- | --- |
| Routine documentation, small features, and isolated fixes | The implementing agent reviews its own diff. |
| Complex business logic | Add an independent reviewer when uncertainty or potential harm warrants it. |
| Architecture, security, client isolation, data integrity, or destructive operations | A reviewer who did not implement the change must review it before the work counts as complete. |

Apply the highest required level when categories overlap. Before delegating, the primary agent briefly describes the review task and asks me to select the model and reasoning effort. Wait for my selection. If required review cannot run, report it as pending.

The primary agent decides how many reviewers to run in parallel. There is no fixed cap. Use the fewest reviewers needed to cover the risks. A standalone review can stay with the primary agent if it did not implement the change. When independence is required, at least one reviewer must have had no part in implementing the change.

Give each reviewer a distinct assignment unless independent corroboration would add value. Wait for my choice of model and reasoning effort for each assignment. The primary agent checks conflicting findings against the evidence and consolidates the report.

Use seven prompts in the same review — intent, correctness, safety, architecture, maintainability, verification, and repository hygiene. Focus on concrete failure scenarios. Skip irrelevant prompts without producing empty report sections. Leave automated formatting checks to the project's tools.

### Who fixes review findings?

- **Standalone review.** Report findings and leave the implementation unchanged unless I also requested fixes.
- **Review during implementation.** The primary agent corrects confirmed defects within the agreed scope and verifies each fix. Extend a correction to closely related cases only when they share the cause, expected behavior, and fix.
- **Independent review.** The reviewer reports findings without editing the implementation. Return material changes to sensitive logic or architecture for independent review before marking the work complete.
- **Outside scope.** Report unrelated defects and optional improvements separately. Flag critical security findings immediately. Discuss out-of-scope remediation or architectural restructuring before proceeding.

## How much process is enough?

| Situation | Default action | When to go further |
| --- | --- | --- |
| Unfamiliar integration | Inspect one authorized, read-only example using sanitized data. | Investigate variation before relying on an uncertain assumption. |
| New feature | Deliver one useful path from input to visible result. | Introduce shared code when a concrete responsibility or repeated behavior warrants it. |
| Bug | Follow the adaptive debugging approach below. | Escalate when the current evidence cannot explain the symptom. |
| Refactor | Preserve observable behavior and run existing checks. | Extend coverage when a meaningful regression could slip through. |
| Important design choice | Compare plausible options against the same constraints. | Record the decision when reversal is costly, the reasoning is surprising, and the trade-off matters. |

## Investigation and disposable experiments

Inspect relevant code, existing evidence, and authorized read-only behavior independently. Use `$context7` for current library and framework documentation, matching the project's version. Consult official vendor sources when coverage is incomplete. Keep private code, credentials, and client data out of documentation queries.

**Ask me before creating a disposable experiment, even outside the repository.** This covers temporary scripts, prototypes, reproduction projects, throwaway tests, and temporary diagnostic edits. The rule applies across playbooks and specialist skills, including formal verification. Running existing authorized checks can proceed independently.

1. Explain what the experiment would establish and why existing evidence is insufficient.
2. Name the proposed location, files or edits, and cleanup plan. Wait for explicit approval before creating anything experimental.
3. Prefer a location outside the repository. Use the project tree only if the approval covers that location.
4. Remove only your own temporary changes as agreed. Verify the resulting state and report anything retained.

If approval is pending or declined, continue independent inspection and explain any remaining uncertainty. A standalone investigation ends with findings. Resume requested implementation once the evidence supports proceeding.

## Adaptive debugging

Keep `$diagnosing-bugs` manual-only. Direct invocation starts the specialist workflow. During an explicitly started `$cholo-mode` session, consult relevant parts of the relevant procedure when ordinary checks leave uncertainty. Consultation neither activates the standalone skill nor expands the task. Diagnosis alone ends with findings. Resume an authorized fix once the evidence supports it.

Start at the level the evidence warrants. The primary agent can deepen an investigation independently within the agreed scope. Before delegating, describe the task and wait for my choice of model and reasoning effort.

**Evidence-driven diagnosis.** Prefer reproducing the exact symptom when safe and feasible. Inspect code, sanitized logs, and existing checks before reproduction if useful. Form preliminary hypotheses and identify what would disprove them. A reliable trace and a matching faulty code path can establish a cause even when replay is impossible.

Correct a defect only when requested and the evidence supports the cause. If plausible explanations would require different fixes, seek evidence that distinguishes them before editing. Report the supported cause, checks performed, and any unverified outcome separately.

| Level | When to use it | Approach |
| --- | --- | --- |
| Straightforward | A clear error identifies the cause, such as a missing import. | Confirm the cause, make the smallest supported fix, and repeat the failing operation. |
| Investigative | Several explanations fit the symptom, or a simple fix failed. | Seek a safe reproduction or use existing evidence. Trace the first divergence and check which explanation fits. |
| Deep investigation | Failures are intermittent, timing matters, or ordinary checks leave the cause unclear. | Inspect existing traces and rerun relevant checks. Request approval before creating an experiment or adding temporary diagnostics. Consider formal verification for critical event sequences. |

**Adaptive hypotheses.** Use no fixed count. Rank plausible explanations by evidence when several fit. Share them when they affect the next check, the correction, or a decision I can help resolve. For difficult cases, summarize the leading explanation, supporting evidence, remaining alternatives, and what the next check should establish. Continue authorized checks independently.

**After two failed fixes that relied on the same assumption, test that assumption directly before attempting another fix.** Identify what would look different if it were false.

1. Preserve evidence of the original symptom before editing. Remove credentials and client data from any captured evidence.
2. Change only what the evidence supports. Remove speculative changes when their underlying explanation fails.
3. Remove temporary diagnostics. Repeat the original scenario when feasible. Otherwise, run the closest authorized check and state what remains unverified.
4. Reuse sufficient checks. During an authorized fix, independently add or extend a permanent regression test for a distinct, credible uncovered risk.
5. Report what the evidence confirms, what remains a hypothesis, and whether the original symptom was verified as resolved.

### Adaptive regression testing

Write a permanent regression test before the fix when it helps reproduce the symptom. Otherwise, add it afterward if the risk warrants coverage. Report whether the test actually failed on the original behavior. Use the full TDD workflow only on explicit request.

During diagnosis alone, report coverage gaps without changing the test suite. Obtain approval before creating disposable diagnostic tests anywhere.

### Adaptive root-cause correction

Fix a shared fault at its source and verify affected consumers. For separate implementations, the agent may independently correct closely related cases within scope. Confirm the same cause, expected behavior, and applicable fix for each case. Similar code alone is insufficient evidence.

Investigate uncertain matches separately and report unrelated defects without expanding the patch. Flag critical security findings immediately and discuss remediation. Pause for discussion if the correction requires architectural restructuring. All existing approval and independent review requirements still apply.

## How we verify

Use the least expensive reliable check that could expose the failure. Reuse existing checks first. Keep a new permanent test when it protects a distinct, credible risk. Apply the experiment approval rule to temporary probes and disposable copies.

Use test-driven development (TDD) when I explicitly request it. Write a reusable verification procedure when another agent will need to repeat the workflow. Consider formal verification when a serious failure depends on combinations of events that ordinary checks struggle to cover.

Report the limits of the evidence. A simulated response establishes how our code handles that input. A live check establishes what happened in that particular environment.

An independent reviewer checks whether we chose the right rule and whether the implementation respects it. Formal verification can establish a specified property within stated assumptions and bounds. A passing check does not waive required independent review. Reviewers should examine existing verification evidence and identify any gaps.

### Repository verification skills

Look for relevant empirical and formal verification skills in project instructions, `.agents/skills/`, and established project locations. Match checks by the behavior or property they cover and the affected code. Name the applicable skill in the review. Distinguish reading its instructions, examining a recorded result, and running a check against the current changes.

**Adaptive execution during review.** Run existing, authorized checks independently when they can resolve a material uncertainty. Select checks by the affected behavior and risk. Skip redundant runs when reliable evidence already covers the current changes.

Invoking `$code-review` does not invoke manual-only verification skills. Inspect their instructions for relevant evidence. Run an underlying command independently only when it already falls within the authorized review scope. If a manual-only workflow is needed, name it and explain what remains unverified. Ask before creating disposable experiments.

Report skipped, blocked, or inconclusive checks and their impact on confidence. Keep verification creation and maintenance separate. Preserve verification assets, properties, and bounds during review. A missing skill alone is no defect.

### Risk-based refactoring verification

Choose checks that could expose a change in behavior. For a mechanical rename, existing static checks may suffice. For complex logic, compare representative inputs, outputs, errors, and side effects before and after each meaningful change.

The agent may add a permanent characterization test without separate approval when existing checks miss a meaningful risk in complex code. A characterization test captures observable behavior that callers already rely on. It should pass before the refactor and continue passing afterward.

Flag suspected bugs before treating them as guarantees. Keep TDD opt-in and ask before creating disposable experiments. Existing dependency and independent review rules still apply.

During an authorized refactor, remove redundant tests without a separate prompt once replacement checks demonstrably cover their meaningful scenarios. Keep or migrate unique cases, especially failure paths. Run the affected checks and report what was removed and why. Architecture assessments alone never authorize test edits.

### Performance claims

Consult [benchmark guidance](references/benchmark.md) before relying on performance claims. Report an inconclusive result when important comparisons are missing.

## How skills fit

**Manual activation.** I start `$cholo-mode` explicitly. A coding request or project instruction alone should never activate it. Invoking it leaves `$mentor` and test-first development opt-in. Other installed skills keep their own activation settings.

Project instructions hold local rules. Short principles guide everyday choices. A specialist skill earns a place when it provides a repeatable procedure that a short rule cannot explain.

Use the project's established vocabulary and follow the adaptive glossary maintenance rules above. Keep routine decisions in the code. Avoid adding a new document, dependency, or approval step just because a skill mentions one.

### Preventing recurring mistakes

Keep `$correct` standalone and manual-only. Explicit invocation starts a read-only assessment of recurring mistakes. Present the evidence, recommended safeguards, trade-offs, and verification plan. Wait for my selection or authorization before remediation.

During bug fixing, refactoring, or review, consult the relevant guidance when separate incidents suggest a shared cause. Include relevant findings in the existing report. Keep authorized local work moving. Ordinary feedback never triggers a historical audit or a new repository rule.

### Downstream impact assessment

Keep `$blast-radius` standalone and manual-only. Consult its relevant guidance when a change could affect indirect consumers, stored data, external contracts, permissions, or timing. Use it during planning to identify compatibility constraints and during review to test consequential assumptions. Skip extra analysis for clearly local changes.

Incorporate the findings into the active plan, architecture report, or review. Consulting the procedure does not launch a separate workflow or grant authority to create experiments. Preserve required independent review.

### Module design

Keep `$codebase-design` standalone and manual-only. It owns module design, the deletion test, dependency classification, and Design It Twice. Other explicitly started workflows may consult the relevant references without activating the skill. Keep general principles and operating policies in `$cholo-mode`.

Use [Deepening](../codebase-design/DEEPENING.md) to assess dependencies and [Design It Twice](../codebase-design/DESIGN-IT-TWICE.md) to compare interfaces. The architecture skill owns discovery and reporting. The refactoring playbook governs authorized changes.

### Architecture assessment

Apply adaptive delegation to architectural exploration at every scope. The primary agent may explore even a whole repository directly. If delegating, describe each assignment and wait for my model and reasoning effort selection. Independent review of implemented architectural changes remains mandatory.

Every explicit assessment with `$improve-codebase-architecture` produces an interactive HTML report outside the repository. Include a report even when there is only one candidate or the current design should stay. Routine observations and discussions about the skill stay in chat.

Use adaptive questioning when I select a recommendation, explore its trade-offs, or compare designs. Start the full interview only when I explicitly request grilling. Implementation requires a separate request.

**Design It Twice.** Honor my explicit requests to compare designs. Otherwise, the primary agent decides when alternatives would materially inform a choice. It may design alternatives directly or delegate without a minimum agent count. My model and reasoning effort selection still applies. Compare alternatives visually against the same requirements and explain the recommendation, including migration and verification trade-offs.

### How cholo-mode uses principles

Keep the 24 adapted pstack principles in four files under `cholo-mode/principles/`. Each principle has a distinct heading, a trigger, an example, and a link to the original. These references have no independent activation rules.

| Reference | Consult when deciding |
| --- | --- |
| `design-and-simplicity.md` | What the user needs, which complexity earns its place, and when to reconsider the design |
| `architecture-and-reliability.md` | How to represent state, validate data, isolate clients, and handle retries safely |
| `debugging-and-verification.md` | How to isolate a fault, verify an outcome, or decide whether a regression test adds value |
| `delivery-and-collaboration.md` | How to sequence work, migrate callers, preserve context, and act within delegated authority |

Choose the playbook for the task. Consult only the principles relevant to the current decision. A principle can guide a choice without authorizing additional work. My approval rules still apply.

| Material | Where it belongs |
| --- | --- |
| Steps specific to a task | A focused playbook, such as debugging or feature development |
| An engineering principle | One named section in a shared reference, linked wherever the decision arises |
| A personal operating policy | A shared reference covering decisions such as delegation or Git permissions |
| A reusable specialist procedure | A separate compatible skill, such as creating a formal verification check |

Before routing to an existing skill, check that its instructions respect my approval, delegation, and verification rules. Keep conflicting workflows out of the routing table until adapted.

### Playbook selection

Start with the outcome I requested. Take the direct path for a trivial, low-risk edit. Verify it and report the result. Keep any applicable review and approval rules in force.

| My request | Starting playbook | When the work is complete |
| --- | --- | --- |
| Decide scope or divide work | Planning | The outcome, exclusions, open decisions, and checks are clear. |
| Find out how something works | Investigation | The answer separates observations from remaining uncertainty. |
| Add behavior | Feature | The requested behavior is demonstrated and required review is complete. |
| Correct a failure | Bug fix | The original scenario has been rechecked and required review is complete. |
| Improve internal structure | Refactoring | The public behavior is preserved and required review is complete. |
| Review a change | Code review | Findings and evidence gaps are reported, with or without a spec. |
| Continue earlier work or request a checkpoint or handoff | Session resume | The agent resumes from verified evidence or delivers the requested handoff. |

Use one primary playbook at a time. Planning, investigation, and review can be complete requests in their own right. Move into implementation only when it is part of the request. The playbooks do not activate other skills automatically.

## When I want to learn

During normal development, explain significant choices briefly. I decide when to switch into mentoring and what form it takes. My current request takes precedence over any usual teaching pattern.

| What I ask for during mentoring | What the agent should do |
| --- | --- |
| “Help me understand how this code works.” | Prepare a separate local practice repository. Guide me as I recreate the important behavior by hand. |
| “Just explain this in depth.” | Give a complete explanation. Let me guide follow-ups without requiring exercises or creating a repository. |
| “Visualize the architecture, file tree, and code.” | Connect each component to its files and relevant code. Trace one example through the system. |
| “Help me decide between these approaches.” | Compare the options under the same constraints. Explain when the recommendation would change. |

I can combine approaches or switch midway. For complex relationships or timing, a small interactive HTML visualization may help. Practice work stays separate from production code. The goal is to make the next decision independently.

## Example decision · Client isolation

Suppose a request targets profile A while profile B is also connected. Profile A disconnects before dispatch. Should the system automatically use B?

**My decision would be to stop the request.** B might belong to another client. Availability alone tells us nothing about permission to handle A's request.

To verify this design, use two synthetic profiles. First confirm that a request for A reaches A. Then disconnect A and repeat. Check both the caller's failure result and whether B received anything. A visible error could still hide a misrouted request.

An independent reviewer should ask what identifies profile A if it reconnects while the request is pending. If a formal model covers reconnection, check whether it uses the same definition of profile identity as the implementation.

This is a proposed design exercise. Transport, endpoints, and implementation remain open.
