# Choosing permanent tests

A useful test can fail when a caller-visible promise breaks. It should survive a rewrite that preserves that promise.

## Example decisions

| Situation | Appropriate check |
| --- | --- |
| A failing test already reproduces the reported bug | Use it for the red step and rerun it after the fix. |
| An existing pagination test misses a final partial page | Extend its cases if the partial page exposes a distinct failure. |
| A disconnected profile could send a request to another client | Add a focused isolation test if existing checks miss that outcome. |
| A private helper moves or changes name | Run the affected behavior tests and applicable static checks. |
| An external response field appears optional in one sample | Explore with a temporary probe until the expected behavior is known. |

## Design a check that can catch the failure

For profile isolation, arrange two synthetic profiles. Disconnect the requested profile and leave the other available.
Send a request through the real routing interface.
Verify the caller receives the specified unavailable result and the other profile receives no request.

Both observations protect one promise. An error alone could hide a request sent to the wrong client.
Checking which private lookup function ran would miss that risk.

Derive expected values independently from a requirement or worked example.
For a total of 10 and 5, expect 15. Repeating the production calculation in the assertion could reproduce its bug.

## Avoid duplication

Keep each test focused on one observable behavior. Use several assertions when they jointly establish that behavior.
Add coverage at a second layer only when it catches a different failure, such as incorrect transport wiring.
Preserve existing tests during unrelated work. A new integration test alone does not demonstrate that older coverage is redundant.
