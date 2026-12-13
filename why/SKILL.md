---
name: why
description: Trace engineering decisions through cited project history.
---

# Why

On explicit request, explain why a particular design, threshold, or change exists. Keep the investigation read-only. In active `$cholo-mode`, follow its [scope rules](../cholo-mode/SKILL.md).

1. Pin the observed behavior, project, and relevant revision. Separate current mechanics from historical intent.
2. Locate the introducing change and follow significant revisions, renames, reverts, and superseding decisions. Inspect relevant ADRs, linked issues, PR discussions, and tests.
3. Prefer contemporaneous statements from decision makers. Check whether the cited reason still applies to today's code. Flag conflicting accounts.
4. Cite the commit, file, or discussion beside each historical claim. Label deductions as inferences. Never invent motivation from code or blame alone.
5. Lead with the best supported answer. Explain the original constraint, rejected alternatives if documented, subsequent changes, and what remains unknown.

Use focused history queries such as `git log --follow -- <file>`, `git log -S "<symbol>" -- <path>` and `git show <revision>`. Restrict lookups to relevant authorized records. Redact client information. If history is missing, explain the current behavior, identify the gap, and stop short of attributing intent.

During mentoring, connect one trade-off to a concrete change that might justify revisiting it. Keep documentation, code, and issues unchanged.

Adapted from [Lauren Tan’s pstack](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/why/SKILL.md) · [MIT license](LICENSE)
