# Isolating external dependencies

Exercise the real code responsible for the outcome. Substitute an external dependency when live access would be unsafe, slow, or unreliable.

| Dependency | Practical choice |
| --- | --- |
| Remote API | Supply a synthetic response or a minimal sanitized fixture through the existing HTTP test tools. |
| Browser or device | Simulate the external interface while exercising real routing and parsing logic. |
| Time or randomness | Control only the value that changes the outcome under test. |
| Database or filesystem | Prefer an isolated test database or temporary directory when persistence behavior matters. |

Keep credentials, session headers, and private client data out of fixtures, logs, and snapshots.
Use synthetic data by default. Use live services only within the authorization and environment provided for the task.

## Choose where to substitute

Use the project's existing test utilities first. A generic HTTP stub can be enough for a response-handling test.
Introduce a new interface only when it clarifies a real responsibility or enables necessary isolation.

For a pagination test, supply two external responses and exercise the real logic that combines them.
Check the returned records for missing or duplicated entries. Mocking the pagination logic itself would bypass the behavior under test.

Verify external effects when they form part of the contract, such as preventing a duplicate submission.
Leave private call order and helper counts free to change.

A simulated response verifies how the application handles that response. It cannot confirm what a live provider currently returns.
