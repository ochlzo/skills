---
name: code-review
description: Review code against intent, correctness, safety, design, maintainability, verification, and repository hygiene, with or without a specification.
---

# Standalone code review

## Establish scope

1. State the requested scope. Resolve an explicit comparison point and confirm the relevant changes exist before delegating.
2. For branch reviews, compare committed changes from the common ancestor. For working-tree reviews, include staged, unstaged, and relevant untracked files.
3. Honor narrower requests such as staged changes only, one commit, or an existing module. Ask only if ambiguity changes the review materially.
4. Read applicable `AGENTS.md` instructions, coding standards, contribution guidelines, and relevant domain terms. Cite specific rules for documented violations.
5. Prioritize the user's requirements and linked issues, including parent criteria where relevant. Without a spec, infer intent cautiously from contracts, callers, and tests. Mark assumptions.

Keep reviews read-only unless the user requested fixes. Only in active [Cholo Mode](../cholo-mode/SKILL.md), apply its additional independence and remediation rules.

## Select reviewers

Apply these steps both standalone and inside Cholo Mode. Use them once per assignment.

1. Decide whether independent review is required or adds value. Keep routine reviews with the primary agent when appropriate. Skip the model question when reviewing alone.
2. Choose the fewest reviewers that cover the risks. Keep independent reviewers separate from implementation. The seven review dimensions guide the review without prescribing a reviewer count.
3. Before launching reviewers, briefly describe each assignment. Ask the user which available model and reasoning effort to use for each. Batch the questions in one message. Allow one explicit choice for all assignments.
4. Reuse choices already supplied for these assignments. Ask only for missing selections. If a choice is unavailable, ask before substituting.
5. Wait for the selections before delegating. Continue independent inspection meanwhile. When delegation is unavailable, report any required independent review as pending.
6. Give reviewers the scope, intent, evidence, and a read-only brief. Reconcile their findings into one prioritized report.

**Example.** “One reviewer would check client isolation. Another would check retry behavior. Which model and reasoning effort should each use? One choice can cover both.”

Standalone review grants no other Cholo Mode permissions.

## Review prompts

| Dimension | What to check |
| --- | --- |
| Intent | Compare behavior against available acceptance criteria. Cite the issue and criterion together when numbered, for example `#14 AC-03`. Identify omissions and scope creep. Without a ticket or spec, proceed and label inferred requirements. |
| Correctness | Trace normal and failure paths. Look for invalid assumptions, logic errors, and mishandled failures. |
| Safety | Check authentication, client isolation, and data integrity where relevant. |
| Architecture | Check module responsibilities, coupling, and unnecessary abstractions. |
| Maintainability | Identify complexity, duplication, or unclear code that could cause concrete mistakes. |
| Verification | Check what tests, observed behavior, and any formal verification actually establish. |
| Repository hygiene | Identify temporary artifacts, unnecessary files, and unrelated changes. |

Consult the [twelve code smells](SMELLS.md) when design or maintenance concerns warrant closer inspection. Explain concrete consequences before recommending a change. Prefer documented conventions over generic preferences. Leave automated formatting to project tools.

Consult [Why](../why/SKILL.md) when historical intent could change a finding. For performance claims, use the [measurement criteria](../cholo-mode/references/benchmark.md) within the current scope. Treat [Interrogate](../interrogate/SKILL.md) as a separate explicit request. Never start it from ordinary review.

## Downstream impact

Consult the [impact assessment procedure](../blast-radius/SKILL.md) when a change could affect consumers outside the diff. Check critical assumptions and include the findings in the existing seven review dimensions. Merge duplicates and distinguish verified effects from unresolved risks. Skip a separate report unless requested.

## Recurring mistakes

When separate incidents suggest a shared cause, consult the [prevention guidance](../correct/SKILL.md). Cite the evidence and recommend a proportionate safeguard in the existing finding. Flag a single serious incident on its own merits. Leave broader historical assessment to explicit `$correct` invocation. Preserve read-only review scope.

## Adaptive verification during review

1. Locate relevant verification skills through repository instructions, `.agents/skills/`, and project-specific locations.
2. Match the change to the covered source and promised behavior. Inspect the skill instructions and existing evidence.
3. Identify what could fail and whether current evidence already addresses that risk.
4. Run the smallest reliable, already authorized check that resolves a meaningful uncertainty. Skip redundant runs.
5. Report the relevant skill, prior evidence, checks executed, inputs covered, and results. Explain material gaps from skipped, blocked, or inconclusive checks.

Invoking `$code-review` leaves manual-only verification skills inactive. Reading a skill does not grant permission to run its workflow. Run individual commands only when independently authorized. If a manual invocation is needed, name the skill and continue other review work.

Within active `$cholo-mode`, ask before any disposable experiment, including a scratch copy used to demonstrate a violation. Preserve the implementation and verification assets during review. Never weaken a property or narrow its bounds to obtain a pass.

**Formal verification.** A common location is `.agents/skills/verify-<area>-invariant/SKILL.md`. Identify the rule that must hold, the assumptions, excluded cases, bounds, and last verified inputs. Compare the model or proof with the changed implementation, including local edits. A passing model only supports implementation claims when the model still represents the affected behavior. Report timeouts and incomplete proofs as inconclusive. Confirm that a counterexample can occur in the implementation before reporting a product defect.

**Empirical verification.** A common location is `.agents/skills/verify-<app>/SKILL.md`. Check the workflow, environment, inputs, and observed outcome. Distinguish simulated results from real application behavior.

**Gaps.** Continue with available evidence when a skill is absent. Flag a meaningful uncovered risk or outdated check. Recommend a separate maintenance or creation task only when warranted. Never silently invoke $maintain-formal-verification-skill, $create-formal-verification-skill, $maintain-verification-skill, or $create-verification-skill. Preserve verification assets during review.

## Consolidate findings

Reconcile reviewer disagreements against evidence. Merge duplicates, keep the relevant categories, and order by severity. Separate confirmed defects from hypotheses and optional suggestions.

Give each finding a location, trigger, consequence, and recommended correction. Include file and line references where available. Use Critical for severe security exposure or data loss, High for a broken important workflow, Medium for meaningful edge cases or maintenance risks, and Low for minor defects. Label optional improvements as suggestions.

When no defects are found, state what was reviewed and what remains unverified. Flag pending independent review.

**Example** — A model might check that a request never switches profile labels. Check whether labels can be reassigned to another client before trusting that property.
