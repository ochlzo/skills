# Debugging and verification

What evidence explains a failure or establishes that an outcome holds?

## Locate the first incorrect decision

**When to use it** — Observed behavior differs from the intended result.

Start with the symptom and a reliable way to observe it. Follow the input until the actual behavior first diverges from expectations. Determine whether the state is allowed. Handle legitimate failures where they occur and correct invalid state at its source. Verify the original symptom again.

**Example** — If a page of results disappears because the client stops early, inspect the continuation condition before changing the display.

[Source · principle-fix-root-causes](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-fix-root-causes/SKILL.md)

## Test the assumption behind repeated failures

**When to use it** — Two failed fixes depend on the same assumption.

Pause before trying another fix. State the common assumption and predict what would look different if it were false. Run the smallest check that distinguishes the explanations. Use the finding to choose the next step. Remove speculative edits that the evidence rules out.

**Example** — If two retry changes fail, check whether the request ever reached the service. A local validation failure makes retry timing irrelevant.

[Source · principle-attack-the-premise](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-attack-the-premise/SKILL.md)

## Observe the promised outcome

**When to use it** — You are about to claim that a change works.

Choose a check that would detect the relevant failure. Exercise the public path and inspect any important side effects. Reuse existing checks first. Report what ran, what happened, and what remains unverified. Bound formal claims to the checked property and assumptions. Preserve required independent review.

**Example** — An unavailable-profile error could hide a misrouted request. Check the other synthetic profile received nothing and could receive a legitimate request.

[Source · principle-prove-it-works](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-prove-it-works/SKILL.md)

## Keep tests that protect real behavior

**When to use it** — You are deciding whether to add or change a permanent test.

Name a credible regression that existing checks miss. Prefer extending a relevant test when the same rule needs another example. Derive expectations from the agreed behavior. Ask whether the check catches a broken result and survives a harmless rewrite. Use TDD only when explicitly requested.

**Example** — Check which client received the request. Renaming the private routing helper should leave that check green.

[Source · principle-test-behavior-not-implementation](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-test-behavior-not-implementation/SKILL.md)

## Explain what a measurement supports

**When to use it** — A benchmark or evaluation result could influence a decision.

Define the decision and the result that would change it. Keep workloads and environments comparable. Check that each run completed the intended work. Record variation, failures, and relevant limits. If variation obscures the difference, report the comparison as inconclusive.

**Example** — A faster response may contain fewer records. Compare successful retrievals of the same data before attributing the change to transport performance.

[Source · principle-explain-the-number](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-explain-the-number/SKILL.md)

For a performance claim, use the [benchmark checklist](../references/benchmark.md) before recommending a change.

## Prevent recurring mistakes at their source

**When to use it** — The same mistake or correction keeps recurring.

Find the condition that allows the error. Prefer a clearer interface, a type, or an existing automated check when it can enforce the rule. Confirm the change would catch the previous failure. Keep judgment calls in concise guidance. Respect existing dependency and scope decisions.

**Example** — A function that requires a target profile makes accidental omission harder. A brief example can still explain when choosing a profile requires user input.

[Source · principle-encode-lessons-in-structure](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-encode-lessons-in-structure/SKILL.md)

Adapted from Lauren Tan’s pstack 0.15.51, revision `67f6abcbea`. Each entry links to its source. [MIT license](../LICENSE)
