# Design and simplicity

How much should we build, and what complexity can we avoid?

## Start with the user’s outcome

**When to use it** — A feature offers several possible workflows or interfaces.

Describe one action the user wants to complete. Identify the result they must recognize and the failure they need to recover from. Prefer the smallest workflow that makes both clear. Keep internal convenience secondary to safety and usability.

**Example** — A disconnected profile error should identify the requested profile and explain how to reconnect. A raw connection identifier gives the user little to act on.

[Source · principle-experience-first](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-experience-first/SKILL.md)

## Choose foundations from observed needs

**When to use it** — A new feature requires a data structure or a decision about ownership.

Trace one representative operation. Identify the values it needs, their lifetime, and who may change them. Build only the foundation that operation depends on. Leave unknown fields and speculative integrations open.

**Example** — If only one integration has returned real data, avoid inventing a universal record format for six products.

[Source · principle-foundational-thinking](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-foundational-thinking/SKILL.md)

## Investigate a choice that could change the design

**When to use it** — Two plausible approaches differ on an important, unresolved question.

Compare the approaches using the same constraints. Identify the observation that would change the recommendation. Use existing evidence first. If an experiment can settle the uncertainty, propose it and wait for explicit approval before creating it. Bring consequential decisions back to the user.

**Example** — If reconnect behavior decides a transport choice, ask to simulate one disconnect in an isolated setup. A pair of polished prototypes adds little to that decision.

[Source · principle-exhaust-the-design-space](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-exhaust-the-design-space/SKILL.md)

## Recognize when a feature exposes a design problem

**When to use it** — An existing design makes the new requirement awkward.

Sketch how the design would look if this requirement had existed from the start. Compare that sketch with the smallest change that works today. Finish the feature when it fits cleanly enough. If implementation would compound a structural problem, pause affected work and recommend a focused change.

**Example** — Copying profile selection into a second adapter could produce contradictory routing decisions. Raise that risk before restructuring either adapter.

[Source · principle-redesign-from-first-principles](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-redesign-from-first-principles/SKILL.md)

## Keep each decision in one place

**When to use it** — A change seems to need extra wrappers, flags, or repeated conditions.

Find the code that owns the decision. Let callers use the result through a small interface. Keep simple local operations local. Judge the change by how easily a future reader can follow it and alter the rule safely.

**Example** — Compute whether a session can accept work at its owner. Pass the outcome to the display layer instead of duplicating the rule.

[Source · principle-laziness-protocol](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-laziness-protocol/SKILL.md)

## Remove complexity within scope

**When to use it** — A new branch, option, or dependency appears necessary.

Check whether an existing path already satisfies the need. Simplify redundant logic when its behavior is understood and the change stays local. Preserve safeguards and externally used behavior. Separate broader cleanup from the requested change.

**Example** — If the parser already handles an empty page, exercise that case before adding a second empty-page check.

[Source · principle-subtract-before-you-add](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-subtract-before-you-add/SKILL.md)

Adapted from Lauren Tan’s pstack 0.15.51, revision `67f6abcbea`. Each entry links to its source. [MIT license](../LICENSE)
