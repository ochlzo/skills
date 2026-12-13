---
name: statechart
description: Visualize bounded TLA+ checks or Lean 4 proof evidence.
---

# Statechart

Use on explicit request to explain a model, a counterexample, or a proof. Keep project files and verification assets unchanged. Consult the [verification strategy](../cholo-mode/STRATEGY.md#how-we-verify) inside active `$cholo-mode`.

## Choose the evidence

- For an explanation, prefer existing reports and Mermaid files. Identify the source revision, property, assumptions, and untested cases.
- For a conceptual diagram, label it illustrative. It establishes no verification result.
- For an actual check, locate the relevant project verification procedure and confirm the requested input. Keep manual-only workflows inactive.
- If the requested property has no model, explain what is missing. Offer a separately scoped modeling task. Never create a model silently.

## Prepare a Windows run

1. Use Node 22.18 through 22.x or 23.6 and later. Check the toolchain before executing. The bundled scripts skip upstream automatic mise installs.
2. For TLA+, use local TLC and Java 11 or later. Prefer `TLA2TOOLS` pointing to the local JAR and `JAVA` pointing to Java. The runner also checks existing mise tools.
3. For Lean, use Lean 4.34.1 and Lake. Check `LEAN_SYSROOT` or local binaries and the package pin. Avoid invoking missing toolchains through auto-downloading shims.
4. When dependencies are missing, report the gap. Request approval before installation. Never substitute an unchecked diagram for a result.
5. Treat input code, build hooks, and optional view modules as executable. Use trusted local sources. Omit optional views unless reviewed.
6. Select a fresh, absolute output directory outside the checkout. Preserve existing outputs. Identify which requested files will remain.
7. Ask before disposable work, including copies of Lake packages. Describe the purpose, paths, changes, and cleanup. Lake setup can write package files. Use only approved isolated copies for such runs.

## Run one selected check

Use the relevant PowerShell command with resolved paths. `$script` points to this skill's `scripts/statechart.ts`. Set `$out` to the external destination. Use the fully qualified theorem name for Lean.

```powershell
node --disable-warning=ExperimentalWarning "$script" "$spec" --config "$config" --out "$out"
node --disable-warning=ExperimentalWarning "$script" "$leanFile" "$theorem" --out "$out"
```

Use [interpretation guidance](references/interpretation.md) for model bounds, labels, hidden transitions, proof dependencies, or trust assumptions. Check the exit status and `report.md` together. Exit 0 indicates a clean result for the checked inputs. Exit 1 identifies a violated rule or proof audit finding. Treat tool failures, interruptions, and skipped properties as inconclusive.

## Explain the outcome

1. State what was checked and the limits in plain language. Separate direct results from prior evidence.
2. For TLA+, show `chart.mmd` when present. Walk through the shortest relevant failure path. Above 500 states the chart may show only failures or be absent.
3. For Lean, start with `lemmas.mmd`. Use `proof.mmd` for details when present. Flag gaps, unproven assumptions, or native computation separately.
4. Present readable Mermaid or a concise text trace. Explain what was omitted. Never send private models to remote renderers.
5. Check any model counterexample against current implementation evidence before claiming a product defect. Report missing correspondence. Avoid live side effects.
6. Give the output paths and reproduction command with sensitive values removed. Preserve original checks and results.

The bundled runtime is adapted for native Windows Node use. It requires an explicit output path. The upstream tool installers, test fixtures, and optional image renderer are excluded.

Adapted from [Lauren Tan’s pstack](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/statechart/SKILL.md) · [MIT license](LICENSE)
