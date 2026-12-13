# Reading and labeling formal results

Use only the relevant section. Model or view creation requires separate scope. Keep original rules and failures visible.

## TLA+ workflow

### Write the spec

- Write each rule the operator agrees to as an `INVARIANT`. A rule can check a screen, a result, a stored value, or a message. Add any variable a rule needs, and never weaken a rule to make it hold.
- Write `Next` as a disjunction of actions, such as `YouPressPlay \/ YouPressStop`. Otherwise TLC names every step `Next`.
- A state with no step out breaks `NoDeadlock`, even when it is a valid end state. If an `INVARIANT` or `PROPERTY` already uses `NoDeadlock`, the rule name is `CHECK_DEADLOCK`. Add a no-op end-state action to `Next`, such as `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`, and label it in `step()`.

### Pick the TLA+ chart

Put the operator's state labels, arrow labels, phases, colors, and title in a `--view FILE` module. Its `state(vars)` export picks the chart shape:

- A string draws a flat chart: `export const state = (v) => (v.paid ? "Paid" : "Paying");`
- An array draws parent states: `export const state = (v) => v.main.split(".");`
- An object draws one parallel region per key: `export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

Label states with what the operator sees or cares about, such as "Paying" or "Lease held, write pending", without variable names. In `vars`, a TLA+ sequence is an object keyed from 1, so `v.pc[1]` is `pc[1]`. A set is an array.

Export `step(action, from, to)` to label arrows from the TLC action name and the before and after `vars`. Write what the operator sees happen, such as "you press play" or "the connect fails", without code or TLA+ action names. Give two actions the same label when they produce the same chart transition so they share one arrow.

When a step requires a condition, append it in brackets in the operator's words, such as `you press play [while the file loads]`. In a regions chart, omit brackets for other regions. The command adds other-region conditions automatically, such as `[when Offline]`, and custom brackets overwrite them. When an unlabeled value decides the target state, name the outcome in the label, such as "the roster read fails".

The view can also export three optional properties:

- `group(vars)` returns a phase name. A chart state gets no color when its model states belong to different groups.
- `colors` maps each group name to `blue`, `orange`, `purple`, `yellow`, `teal`, `tan`, or `pink`.
- `title` sets the chart heading.

Make `state()`, `group()`, and `step()` depend only on their arguments. The command calls `state()` and `group()` at most once per model state, calls `step()` at most once per step, and reuses those answers for both the chart and `report.md`.

The chart omits steps that stay inside one state label. Split a label when the operator must see such a step.

Aim for 20 arrows or fewer. First coarsen `state()` labels. Merge values that behave alike, and drop details the operator does not need, such as an in-flight call whose return changes nothing. Keep every bug-path state and every mark. Never turn a `breaks` state into `mayBreak` or merge states that break different rules. If the chart is still too busy, return `null` from `step()` for unneeded steps, such as a universal reset or a duplicate arrow. When you hide steps, follow four rules:

- Keep every chart state reachable by arrows from a start state.
- Keep at least one outgoing arrow from every chart state that can step in the model.
- Hide all steps behind an arrow, or none of them, so you do not narrow its condition.
- List the hidden steps in the hand-off.

### Read the TLA+ report

- A state gets `breaks` when every model state behind it breaks a rule, and `mayBreak` when only some do. The Legend lists broken rules per mark and merges multiple rules onto one mark, so state in the hand-off which state breaks which rule. In a regions chart, a state gets a mark when every combination of region states that includes it can break a rule. When a combination can break a rule and none of its states has a mark, every state in that combination gets a mark.
- TLC explores past broken states, so the chart includes post-bug states and an unbounded model can run forever. Keep constants small or add a `CONSTRAINT`.
- With `VIEW` or `SYMMETRY`, TLC collapses equivalent states into one representative. An arrow can point to that representative instead of the state the step reached, and `report.md` notes when it does.
- TLC checks rules on states past a `CONSTRAINT` or `ACTION_CONSTRAINT`, but does not explore them or check them for deadlock. The chart draws a past-bound state only when a shortest bug path ends there, and `report.md` gives that path. TLC also checks rules after steps excluded by `ACTION_CONSTRAINT`, even when another path reaches the next state. The chart draws an excluded step only when a shortest bug path ends with it.
- The command runs TLC with one worker on the config as written. When a rule breaks, it drops that rule and reruns TLC until no rule breaks. Reruns after the first break stop at 100,000 distinct states. If a rerun hits that cap or stops on an error, `report.md` lists skipped rules under "Rules not checked" and the chart leaves them unmarked. Those rules may hold or break. Preserve the original failures and bounds. Seek approval before a separate diagnostic run with a modified configuration. Because the cap module changes TLC's variable order, a `PROPERTY` rerun can return a different counterexample.
- `tlc.out` holds TLC's output on the config as written. When the chart omits a broken rule's bug path, `tlc-RULE.out` holds the output of the run that found it. When Java runs with `-XX:+UseParallelGC` and TLC repeats its first warning, `tlc.out` records that warning once because TLC omits the duplicate from `-tool` output.

## Lean 4 workflow

One run elaborates `FILE.lean` once and writes up to four files into `--out`:

- `lemmas.mmd` draws the theorem dependency `flowchart TD`, capped at 60 nodes. Each lemma leads with its docstring summary, clipped on word or clause boundaries, above its short name, and the legend notes `Arrows mean uses`. Solid edges cross compiler auxiliaries only. Dotted `via def` edges cross user definitions, opaques, or inductives. Thick edges trace shortest unproven paths.
- `proof.mmd` draws the proof tree `flowchart TD` when the theorem has tactic steps, capped at 40 blocks. Boxes omit type and binder preambles and strip repeated parent prefixes like `mp.` from nested splits. They translate the standard Lean case tags `mp`, `mpr`, `inl`, `inr`, `zero`, `succ`, `nil`, `cons`, `true`, and `false` into plain English. Without `--tactics`, boxes omit raw tactic scripts and show claims, new local assumptions, invoked lemmas, and outcomes: `Proven`, `Unproven gap (sorry)`, `Failing step`, `Open goal`, or `Depends on unproven gap`.
- `report.md` lists the audit verdict, shortest unproven paths, full axiom list, untruncated hypotheses, goals, and tactic scripts per block, lemma statements, and Lean diagnostics scoped to the target theorem.
- `facts.json` stores `format: 1` JSON from `scripts/lean/Extract.lean`.

### Write a Lean 4 view

Put plain-English titles, claim summaries, group names, and branch descriptions in a `--view FILE` module:

- `title` is a string or `{ lemmas?: string, proof?: string }`.
- `lemma(info)` returns a plain-English string, `{ label, group?, hide? }`, `null` to hide a clean supporting lemma, or `undefined`.
- `group(info)` returns a plain-English subgraph title to replace raw module names, `null`, or `undefined`.
- `branch(info)` returns a plain-English string or `{ label, detail? }` for a proof-tree node. `info` carries stable `id` values like `"root"` and `"root.0"`, plus `goal`, `newHyps`, `tactics`, `lemmas`, `status`, `caseTag`, `rawCaseTag`, `depth`, `isRoot`, `isLeaf`, and `times`. When `times > 1` folds branches with different goals, `info.goal` is `""` and `info.newHyps` is empty.
- `caseLabel(tag, info)` returns a plain-English edge label for a split branch, or `undefined`.

The compiler enforces three soundness rules:

- A view can never hide the target theorem, any node with `sorry` or a failing step, any custom axiom, any native computation node, or any lemma that depends on an unproven gap or axiom. If a view tries to hide one, the command exits 2.
- A view can never change trust classes or turn an unproven branch green. Status classes, red or amber shapes, thick edges, and trust badges always come from Lean facts.
- When a view hides a clean supporting lemma, the compiler bridges transitive dependency edges across it, preserves all axioms so `checkAxioms` still agrees with `Lean.collectAxioms`, and records the hidden count in the chart legend and `report.md`.

### Exit codes and trust boundary

- Exit `0` means a closed proof that uses at most `propext`, `Classical.choice`, and `Quot.sound`.
- Exit `1` means an audit finding: `sorry`, a failing step in the target theorem, an open goal, unchecked native code such as `native_decide` or `Lean.ofReduceBool`, or a custom axiom.
- Exit `2` means invalid arguments, a bad `--view` export or soundness violation, an unsupported Lean pin, a `module`-header file, a missing or ambiguous theorem, or a `checkAxioms` or `checkTree` invariant failure.
- Exit `130` or `143` means `SIGINT` or `SIGTERM` stopped the run, killed the worker process group, and wrote nothing.

Tactic extraction elaborates package code, so Lean charts explain proofs and do not replace a standalone build or axiom verification gate.
