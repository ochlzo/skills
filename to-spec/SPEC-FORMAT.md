# Adaptive specification template

Use the intended outcome as the issue title. Keep the five core sections brief. Preserve equivalent headings in existing issues.

## Problem

Describe the affected user or workflow, the current difficulty, and why it matters.

## Intended outcome

Describe what someone can accomplish when the change succeeds. Use agreed project vocabulary.

## Acceptance criteria

- [ ] Describe an observable result for a representative scenario.
- [ ] Include a failure or recovery scenario when it protects an agreed requirement.

Replace these prompts with actual criteria. Keep progress tasks separate from acceptance criteria.

Use plain checkboxes by default. Add stable identifiers when work spans multiple tickets, carries significant security or data integrity risks, or requires precise formal verification references.

Example numbered criterion

- [ ] AC-03 — A disconnected profile cannot initiate a new operation.

Keep identifiers stable when reordering criteria. Assign fresh identifiers to additions and never reuse retired ones. Reference the originating issue and criterion together in related work, for example `#14 AC-03`.

## Constraints and agreed decisions

Record confirmed rules and commitments that limit the solution. Link to relevant decisions instead of copying their history. State when none are agreed.

## Out of scope

Name explicit exclusions that prevent plausible misunderstandings. State when none are agreed.

---

## Optional sections for the author

Include only sections that add useful information. Omit these author instructions from the published issue.

| Section | Include when |
| --- | --- |
| User stories | Different roles or workflows need distinct outcomes. |
| Domain invariants | A rule must hold across several scenarios, including failures. |
| Verification approach | Reviewers need to know which evidence could establish an important or difficult claim. |
| Unresolved decisions | A choice remains open. Identify the affected work and leave it pending. |
| Dependencies | Another deliverable or external prerequisite genuinely gates progress. |
| References | A decision record, related issue, or existing verification procedure resolves uncertainty for future agents. |
