---
name: create-verification-skill
description: "Create a repository-local Codex skill that runs a real user workflow, records observable results, and explains any gaps."
license: MIT
metadata:
  source: "https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/create-verification-skill"
  attribution: "Adapted for Codex from Lauren Tan's pstack 0.15.51"
---

# Create a verification skill

Create a reusable way to exercise the application. Use this workflow for a requested project skill. For a one-off check, run the existing workflow and report the result without scaffolding.

## Find the smallest useful workflow

1. Read the project's instructions, existing checks, public entry points, and local startup commands.
2. Identify the requested user outcome, prerequisites, and the observable result that would disprove success.
3. Select an existing driver for the real interface. Examples include a CLI, browser, public API, or MCP client.
4. Check for existing verification skills in the project. Reuse the established location and avoid duplicate coverage.

Use a disposable environment with synthetic data by default. Confirm the instance, account, build, and permissions before driving it. Keep shared profiles isolated. Use read-only paths with real client data. A missing prerequisite leaves the affected path unverified. Continue independent checks.

## Write the project skill

For a new skill use `.agents/skills/verify-<app>/SKILL.md` under the repository root. Use lowercase hyphenated names and YAML frontmatter with matching `name` and a focused `description`. Set `policy.allow_implicit_invocation: false` as a nested YAML field in its `agents/openai.yaml` unless the user requests automatic selection.

Describe the following in the project's actual shell and tools.

- **Launch and readiness.** Give exact start and stop commands or UI actions. Check the expected build, environment, and usable state before the first action and after unexpected results.
- **Exercise.** Give reproducible steps through the public surface. Prefer stable selectors and commands. Reuse existing scripts. Add a helper only when it makes a necessary check repeatable.
- **Evidence.** Record the action, expected result, observed result, and meaningful side effects. Verify persistence by reading back through a supported interface. Distinguish real, simulated, and untested paths.
- **Cleanup.** Release only resources started by the run, including on failure. Keep minimal sanitized evidence in project-approved scratch storage or the report. Exclude credentials, session data, client records, and identifying screenshots.

Start with one requested workflow. Keep a short recipe inline. For several independent flows, index them under `features/README.md` and link their individual recipes. Use the [illustrative feature map](references/feature-map-example/README.md) for structure only. Its example commands belong to a fictional app. Document prerequisites, entry points, actions, expected observations, and pitfalls for each included flow.

## Prove the instructions work

Follow the written recipe end to end on at least one authorized path. Verify that cleanup preserves required evidence. Check every helper you add. Correct the recipe and retry when the procedure fails. Preserve genuine product failures and report them separately.

Report the skill path, how to invoke it, checks run, results, and gaps. Label unexecuted instructions as a draft. Keep application fixes, new test suites, and publishing outside this task unless requested. Use `$maintain-verification-skill` for later audits.
