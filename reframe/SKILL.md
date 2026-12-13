---
name: reframe
description: Translate an idea into precise engineering language.
---

# Reframe

On explicit request, help the user express an idea in terms an engineer can act on. Work in conversation. Honor the requested depth and format.

1. Start with the user's words and relevant project examples. Preserve the goal, constraints, and open questions.
2. If different problems fit, give the distinguishing observation for each. Ask only when the answer changes the recommendation.
3. Teach the few terms that change an engineering choice. Explain each plainly, connect it to a concrete example, and show what to ask next.
4. Distinguish established domain terms from candidate terminology. Check the relevant glossary and preserve vendor names.
5. When useful, borrow a concept from a neighboring field and explain where the analogy fails. Verify cited definitions or examples at their source.
6. Rewrite the request in the user's voice. Label optional design choices and surface any consequential unanswered question.

For example, “don't mix client data” may mean tenant isolation. Selecting a profile identifies a target. Authorization determines whether the caller may use it. A useful question is what happens when the selected profile becomes unavailable.

Use synthetic examples in external searches. Keep terminology suggestions separate from approved requirements. Leave repository files, glossaries, and decisions unchanged. For hands-on teaching, wait for the user to choose [mentoring](../mentor/SKILL.md).

Adapted from [Lauren Tan’s pstack](https://github.com/cursor/plugins/blob/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/reframe/SKILL.md) · [MIT license](LICENSE)
