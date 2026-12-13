# Cholo Mode

A personal collection of 26 manual Codex skills for building software, reviewing changes, and learning how the code works.

Start with [`$cholo-mode`](cholo-mode/SKILL.md) for project work. Use [`$mentor`](mentor/SKILL.md) when you want a lesson. Each specialist also works on its own.

## Try it

```text
$cholo-mode Find why the last page of results disappears. Investigate only.

$code-review Review my uncommitted changes. There is no ticket.

$mentor Help me rebuild the pagination logic by hand in a separate practice repo.

$why Find out why this service retries twice. Cite the decision if you can.
```

Cholo Mode uses [seven playbooks](cholo-mode/playbooks) and [24 engineering principles](cholo-mode/principles). It chooses a playbook for the current task and consults relevant guidance as needed. An explanation or a review can be a complete task.

## Ask for a workflow in plain language

Once you start `$cholo-mode`, describe what you want. It follows the [matching specialist procedure](cholo-mode/SKILL.md#specialist-routes) without requiring the skill name.

| Ask in the active project | What happens |
| --- | --- |
| “Review my staged changes.” | Run code review. Leave the code unchanged unless fixes were requested. |
| “Stress-test my thinking.” | Start a structured interview. |
| “Try to break this implementation.” | Run an adversarial assessment. |
| “Turn this into a spec and break it into tickets.” | Draft both and wait for approval before publishing. |
| “What could this change break?” | Trace downstream effects. |
| “How does code review work?” | Explain the process without starting a review. |

Routine implementation checks can borrow guidance without launching another workflow. Outside Cholo Mode, invoke specialists manually.

## Before enabling Cholo Mode

Read the [engineering strategy](cholo-mode/STRATEGY.md) and adapt the permissions to your workflow. They apply to the selected project in the current conversation. Switching projects or starting a new conversation requires another explicit invocation.

- The strategy allows verified local commits and certain GitHub issue updates, including closing verified implementation tickets.
- It asks before pushes, merges to main, pull requests, new specifications, and disposable experiments.
- You choose the model and reasoning effort before delegation in Cholo Mode and standalone code review. Solo reviews skip that question.
- Sensitive changes require independent review. An unavailable reviewer leaves that review pending.

These are instructions for the agent. Your environment controls tool access and permissions.

## Install

Clone to a separate directory first. For example, in PowerShell on Windows with Git installed, run

```powershell
git clone https://github.com/ochlzo/skills.git "$HOME/cholo-skills"
```

Review the files before copying. The following PowerShell example copies the skill directories into your personal Codex skills folder. It stops before copying if any destination already exists.

```powershell
$source = Join-Path $HOME 'cholo-skills'
$target = Join-Path $HOME '.agents/skills'
$skills = Get-ChildItem -LiteralPath $source -Directory | Where-Object {
    Test-Path -LiteralPath (Join-Path $_.FullName 'SKILL.md')
}
foreach ($skill in $skills) {
    if (Test-Path -LiteralPath (Join-Path $target $skill.Name)) {
        throw "Review the existing $($skill.Name) folder before installing."
    }
}
New-Item -ItemType Directory -Path $target -Force | Out-Null
foreach ($skill in $skills) {
    Copy-Item -LiteralPath $skill.FullName -Destination $target -Recurse -ErrorAction Stop
}
```

Keep the folders together so relative references resolve. Start a new Codex conversation and explicitly invoke a skill. The agent can only use tools available in that session.

## Skills by task

| Task | Skills |
| --- | --- |
| Guide a project | [cholo-mode](cholo-mode/SKILL.md) |
| Learn or explain | [mentor](mentor/SKILL.md), [why](why/SKILL.md), [reframe](reframe/SKILL.md), [in-your-own-words](in-your-own-words/SKILL.md) |
| Explore a decision | [grilling](grilling/SKILL.md), [grill-with-docs](grill-with-docs/SKILL.md), [domain-modeling](domain-modeling/SKILL.md) |
| Design modules | [codebase-design](codebase-design/SKILL.md), [improve-codebase-architecture](improve-codebase-architecture/SKILL.md) |
| Plan and hand off | [to-spec](to-spec/SKILL.md), [to-tickets](to-tickets/SKILL.md), [handoff](handoff/SKILL.md) |
| Debug and prevent regressions | [diagnosing-bugs](diagnosing-bugs/SKILL.md), [tdd](tdd/SKILL.md), [correct](correct/SKILL.md) |
| Review changes | [code-review](code-review/SKILL.md), [blast-radius](blast-radius/SKILL.md), [interrogate](interrogate/SKILL.md), [pr](pr/SKILL.md) |
| Check real workflows | [create-verification-skill](create-verification-skill/SKILL.md), [maintain-verification-skill](maintain-verification-skill/SKILL.md) |
| Check models and proofs | [create-formal-verification-skill](create-formal-verification-skill/SKILL.md), [maintain-formal-verification-skill](maintain-formal-verification-skill/SKILL.md), [statechart](statechart/SKILL.md) |
| Improve agent instructions | [reflect](reflect/SKILL.md) |

Most skills are Markdown instructions. Statechart includes TypeScript tooling. Actual model checks require a separate toolchain. See [Statechart prerequisites](statechart/SKILL.md#prepare-a-windows-run).

## Credits

This collection draws on Lauren Tan’s pstack, Matt Pocock’s skills, and HumanLayer’s visual explanation guidance. See [sources, adaptations, and license notices](THIRD_PARTY.md).
