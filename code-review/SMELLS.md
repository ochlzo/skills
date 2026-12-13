# Code smells for review

Adapted from the twelve Fowler code smells in Matt's installed `$code-review` skill.

Consult relevant rows when a change creates a concrete design or maintenance concern. Respect documented project conventions. Explain the likely consequence and suggest the smallest useful correction. Keep optional preferences separate from defects.

| Code smell | Question for the reviewer |
| --- | --- |
| Mysterious Name | Could a caller misunderstand a value's meaning, units, or lifetime? |
| Duplicated Code | Do the copies enforce the same rule and need to change together? |
| Feature Envy | Would moving this behavior reduce dependence on another module's internal details? |
| Data Clumps | Do these values travel together because they share a rule that callers could violate? |
| Primitive Obsession | Could a dedicated type prevent a credible mistake, such as swapping identifiers? |
| Repeated Switches | Could a new case leave related decisions inconsistent? |
| Shotgun Surgery | Does one change to a rule require coordinated edits across unrelated modules? |
| Divergent Change | Do unrelated changes repeatedly disturb the same module? |
| Speculative Generality | Does an abstraction complicate today's behavior for an unconfirmed future need? |
| Message Chains | Does a caller depend on an internal structure that changes independently? |
| Middle Man | Does this forwarding layer protect a boundary, enforce a rule, or serve a caller? |
| Refused Bequest | Can callers rely on the inherited behavior this subtype promises? |

**Example.** Two integrations may expose similar organization identifiers. Check whether their validation rules must evolve together before recommending shared code.
