---
name: codebase-design
description: Evaluate interfaces, module boundaries, dependency ownership, and alternative designs.
---

# Codebase design

Use this skill to design a new module or reconsider how callers use an existing one. A design request ends with a recommendation unless the user also requests implementation.

## Design around a caller

1. Identify one real operation, its caller, and a meaningful failure. Check applicable instructions, glossary entries, and accepted decisions.
2. Describe what the caller must know. Include inputs, permissions, ordering, configuration, errors, and observable effects.
3. Locate the owner of each rule and each piece of mutable state. Trace what would change if the rule changed.
4. Sketch the smallest coherent interface. Keep consequential choices explicit, especially identity, authorization, and irreversible effects.
5. Apply the deletion test below. Recommend the simplest design that preserves the required behavior.
6. Show a caller example and explain how to verify success and failure. Identify any unresolved business decision.

## Evaluate depth

A **deep module** gives callers useful behavior while requiring little knowledge of its internals. Judge depth by what callers must understand. Method count and lines of code are unreliable measures.

- **Leverage** describes how much a caller can accomplish through the interface.
- **Locality** describes how much of a change stays with the code responsible for the behavior.
- A **seam** is a place where behavior can vary. An **adapter** connects a specific implementation to the expected interface.

Use project terminology and familiar words such as API or service when they communicate the idea accurately. Explain unfamiliar terms when they affect the decision.

**Deletion test.** Imagine removing a layer. If the work disappears, consider simplifying it. If callers inherit duplicated checks, translation, or hidden state, the layer may earn its place. Inspect callers and safeguards before recommending removal.

**Illustration.** An authorized request could accept an explicit profile and handle credential refresh internally. Dropping the profile argument in favor of global state would obscure which client receives the request.

## Consult only what the decision needs

- [Deepening](DEEPENING.md) covers selective dependency injection, testing, and how to justify an adapter with one implementation.
- [Design It Twice](DESIGN-IT-TWICE.md) covers competing designs and comparison criteria.
- Only within active `$cholo-mode`, apply the [engineering strategy](../cholo-mode/STRATEGY.md) and use its refactoring playbook for authorized restructuring.

For a design-only request, leave code, tests, and project documentation unchanged unless separately authorized.
