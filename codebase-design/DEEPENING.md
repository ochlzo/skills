# Deepening a module

Start with the responsibility that callers repeatedly have to coordinate. Move it behind a cohesive interface only when doing so simplifies callers or protects a real rule.

| Dependency | Design question | Evidence to seek |
| --- | --- | --- |
| In-process calculation or state | Which behavior changes together? Keep unrelated rules separate. | Exercise representative inputs, outputs, and state changes. |
| Storage with a local substitute | Which storage guarantees matter to callers? | Identify differences between the substitute and deployed storage. |
| Remote system the project controls | Who owns the contract, failures, and retry decisions? | Check both sides when compatibility is at risk. |
| Third-party system | Which vendor formats, errors, or constraints should stay local? | Distinguish simulated responses from authorized observations of the actual integration. |

## Decide whether an adapter helps

Judge the adapter by the responsibility it carries. There is no minimum number of implementations.

1. Identify a current source of complexity, such as vendor-specific errors or a client isolation rule.
2. Show what each caller would need to know or repeat without the adapter.
3. Choose the smallest design that contains that complexity. Skip a layer that only forwards calls for hypothetical future flexibility.

**Example.** A single CRM adapter can translate vendor errors into outcomes the application understands. A separate interface for interchangeable CRM providers needs its own justification. A possible second provider alone is insufficient.

## Selective dependency injection

Dependency injection means a caller supplies something the module uses, such as an authenticated client. Choose it when external control improves isolation, testability, or maintenance. Explain the specific benefit.

| Dependency | Decision and reason |
| --- | --- |
| Authenticated client or credential store | Supply the instance associated with the selected profile so its ownership is clear. |
| HTTP transport | Supply it when a test needs to reproduce a timeout or another meaningful failure. |
| Clock | Pass a time value for a single calculation. Supply a clock when a workflow needs controlled time across several steps. |
| Pure calculation, formatter, or simple transformation | Call it directly when its inputs already determine the result. |

Start with ordinary function or constructor parameters. Introduce a factory, container, or framework only when it solves a concrete setup or lifetime problem. Existing approval rules for new packages still apply.

Return computed values where practical. Make external effects and retry behavior clear.

## Protect meaningful behavior

Prefer tests that use the same interface as callers. Check results, errors, and consequential effects. Retain focused internal checks when they protect a distinct failure that broader tests miss.

During authorized refactoring, compare old and replacement scenarios before removing redundant tests. Preserve unique cases and rerun affected checks. Follow the refactoring playbook for baseline checks and independent review.
