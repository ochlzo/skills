---
name: improve-codebase-architecture
description: Assess architecture and provide an interactive offline HTML report outside the repository.
---

# Improve codebase architecture

Keep the skill manual-only. An assessment finds and explains structural improvements. Selecting a candidate opens discussion. Wait for an implementation request before changing code or tests.

## Adaptive exploration

The primary agent decides whether to delegate exploration and how many explorers would help. Any assessment, including a whole repository, may proceed directly. Delegate when an independent perspective or parallel investigation would improve the assessment.

Only within active `$cholo-mode`, describe each assignment and wait for the user's model and reasoning effort selection before delegating. This includes fact-finding during grilling. Standalone exploration and grilling have no such selection step. The primary agent checks the evidence, reconciles differences, and produces one report.

Exploration cannot satisfy the independent review required after an architectural change. During an explicit grilling session, the separate fact-finding delegation rule still applies.

Consult the [impact assessment procedure](../blast-radius/SKILL.md) when a proposal could affect other consumers or require migration. Include those consequences in the candidate's report. Distinguish predictions from failures observed in the current system.

If historical constraints affect a recommendation, consult [Why](../why/SKILL.md). Distinguish recorded decisions, later reversals, and inferred motives.

## Visual report

Use the [offline report guide](HTML-REPORT.md) when generating the assessment.

Every explicit assessment produces an interactive HTML report, even for a small scope or a recommendation to keep the design. Discussing this skill or noticing a problem during ordinary development does not trigger report generation.

1. Start with the requested area or pain point. Otherwise, use change history to locate recurring problems and consider high-impact risks.
2. Check applicable instructions, glossary terms, and architecture decisions. Identify concrete examples of avoidable complexity and trace affected callers.
3. Show the affected files and current behavior. Illustrate the proposed change with a before-and-after diagram for each candidate.
4. Explain benefits, costs, migration risks, alternatives, and behavior to preserve. Identify assumptions and evidence gaps.
5. Recommend where to start or explain why the current structure earns its place. Avoid inventing candidates to fill the report.

Use expandable evidence and accessible diagrams with text summaries. Embed styles, scripts, and diagrams for offline viewing. Write the report outside the repository in the operating system's temporary directory. Open the report and provide its absolute path. Exclude secrets and client data.

## From discussion to implementation

**Adaptive questioning.** When the user selects a recommendation, explain the trade-offs and investigate factual gaps independently. Ask only about unresolved choices that materially affect the design, scope, or risk. Recommend an answer and stop once the discussion meets the user's goal.

**Explicit grilling only.** Start the full interview only when the user requests grilling, including through `$grilling` or `$grill-with-docs`. Selecting a candidate or asking to compare designs keeps the discussion adaptive. Apply mandatory fact-finding delegation only during the requested interview.

**Glossary.** During discussion of a selected proposal, record meaningful terms as soon as the user agrees to their definitions. Leave unconfirmed names in conversation. Use the applicable glossary and respect read-only requests. Ask before creating ADRs.

**Tests.** During assessment, identify tests that may become redundant and explain which behavior each protects. During an authorized refactor, run replacement checks and compare their assertions against the original scenarios. Remove redundant tests automatically once the evidence supports replacement. Preserve or migrate unique cases. Rerun affected checks and report removals.

**Example.** A successful token refresh test alone does not cover rejection of expired credentials. Preserve the rejection scenario until an equivalent check exercises it.

## Module design and alternatives

Consult the [codebase design procedure](../codebase-design/SKILL.md) for the deletion test and [Deepening](../codebase-design/DEEPENING.md) for dependency choices. Use the shared [Design It Twice](../codebase-design/DESIGN-IT-TWICE.md) procedure for requested or consequential comparisons. Include each alternative's diagram, illustrative interface, and caller example in the interactive report.
