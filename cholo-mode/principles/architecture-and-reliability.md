# Architecture and reliability

Who owns the state, which combinations are valid, and what happens on retries or disconnects?

## Represent meaningful states explicitly

**When to use it** — The same concept has conflicting names or several flags must stay synchronized.

Use Matt’s domain-modeling approach to clarify the terms and the rules connecting them. Then choose a representation that prevents a known invalid combination. Refer to the project glossary when available. Keep exploratory terms provisional. Use a state machine only when the transitions warrant one.

**Example** — A browser profile can exist while disconnected. Distinguish its identity from the lifetime of its current connection.

[Source · principle-model-the-domain](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-model-the-domain/SKILL.md)

## Validate data where it enters a system

**When to use it** — Data crosses a process, network, storage, or user-input boundary.

Validate the data needed by the operation and translate errors at the point of entry. Pass the validated values inward. Recheck permissions and facts that may have changed at the point of use. Keep transport details out of business rules.

**Example** — A request may contain a valid profile identifier even after its connection closes. Confirm the intended connection still owns the request before dispatch.

[Source · principle-boundary-discipline](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-boundary-discipline/SKILL.md)

## Use types to prevent credible mistakes

**When to use it** — A language or schema can catch a meaningful error before execution.

Use the project’s existing type conventions. Distinguish values that look alike when swapping them could cause harm. Derive types from an authoritative contract when available. Validate external input at runtime. Avoid creating parallel schemas or choosing new tooling for this principle alone.

**Example** — A profile identifier and an organization identifier may both be strings. Give them distinct types if they can easily be interchanged.

[Source · principle-type-system-discipline](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-type-system-discipline/SKILL.md)

## Isolate independent state before coordinating writes

**When to use it** — Concurrent actors can read or change the same state.

Name the owner of each value and how long it stays valid. Separate independent state by owner. Where writers must coordinate, enforce the shared rule with a single writer or an atomic operation. Check what happens when events arrive out of order.

**Example** — An old connection can close after its replacement registers. Remove the registration only if it still belongs to the closing connection.

[Source · principle-separate-before-serializing-shared-state](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md)

## Make repeated operations safe

**When to use it** — An operation can run twice or resume after a partial failure.

Define what counts as the same operation. Specify the intended final state and which effects may occur only once. Check the current state before retrying. If an external write may already have succeeded, reconcile its outcome before repeating it.

**Example** — A repeated registration for the same connection should leave one active entry. A new connection for the same profile may require a deliberate replacement.

[Source · principle-make-operations-idempotent](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-make-operations-idempotent/SKILL.md)

## Make ownership easy to trace

**When to use it** — A reader must follow many files or remember hidden state to understand a behavior.

Trace where the value originates and who can change it. Keep related logic together. Remove pass-through layers only when they carry no meaningful responsibility. An adapter can isolate an external contract or enforce a critical rule even with one caller and one implementation.

**Example** — One adapter can own the vendor response format. Callers can then work with familiar project terms without knowing the vendor’s field names.

[Source · principle-minimize-reader-load](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-minimize-reader-load/SKILL.md)

Adapted from Lauren Tan’s pstack 0.15.51, revision `67f6abcbea`. Each entry links to its source. [MIT license](../LICENSE)
