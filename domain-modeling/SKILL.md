---
name: domain-modeling
description: Clarify terminology, maintain an agreed glossary, and propose architectural decisions for approval.
---

# Domain modeling

Everyday work may use established vocabulary without starting a modeling session.

## Clarify the model

1. Read applicable project instructions and glossary entries for the affected area. Follow an existing glossary map when present.
2. Compare agreed meanings, requirements, implementation, and verification evidence. Distinguish current behavior from intended behavior.
3. Resolve casual synonyms from context. Ask a focused question when competing meanings change behavior, ownership, or risk.
4. Test the distinction with a concrete scenario. Explore further when requested or when a consequential ambiguity remains.
5. Identify any invariant, a rule that must remain true. Explain what could violate it and how existing checks address it.

Separate external product terminology from internal concepts. Preserve externally defined names where they matter. Label proposed meanings and unverified integration behavior explicitly. Recommend verification when warranted. Leave new verification assets to a separately authorized task.

## Choose where context belongs

Start with shared instructions and vocabulary at the root. Evaluate each document independently, including in nested modules. Respect established layouts and discuss new local documentation structures before creating them.

| Document | Root default | Reason for a local exception |
| --- | --- | --- |
| `AGENTS.md` | Shared working rules | A subtree has different procedures, commands, or constraints. Document only the differences. |
| `GLOSSARY.md` | Agreed terms, grouped by area as needed | A concept has a distinct local meaning that a qualified root entry cannot explain clearly. |
| `docs/adr/` | Individual architecture decisions, including all cross-module contracts | A module has its own design history and the decision affects only that module. |

Use the smallest useful addition. Point to local material from shared instructions when needed. Avoid parallel copies of shared definitions or decisions. If a local rule appears to contradict a shared contract, surface the conflict before proceeding.

**Illustration.** A connector may require a unique test command. That could justify a local `AGENTS.md` alone. A client isolation rule spanning connectors belongs at the root.

## Maintain the glossary

Use [glossary formatting](GLOSSARY-FORMAT.md) when recording agreed terms.

During authorized implementation, document meaningful, agreed distinctions and correct affected definitions. Honor explicit documentation requests. Keep exploratory proposals in chat and recommend edits during read-only reviews.

When discussing a selected architecture proposal, automatically record meaningful domain terms once the user agrees to their definitions. A proposed implementation name alone does not qualify. Respect explicit read-only requests and existing ADR approval rules.

Create a root glossary only when the first qualifying term arises in a project without one. Define each concept in one or two sentences. Include confusing synonyms only when helpful. Keep implementation details, credentials, client data, and tentative decisions out of definitions.

## Discover and preserve architectural decisions

Use the [ADR format](ADR-FORMAT.md) for approved records.

1. Inspect filenames in the root and relevant local `docs/adr/` directories. Use affected concepts and module names to narrow the search.
2. Search contents when filenames leave uncertainty. Read relevant records, check status, and follow links to replacements.
3. Raise conflicts with accepted decisions before proposing a change. Identify what evidence or requirement has changed.
4. Propose a record only when reversal is costly, the rationale is non-obvious, and the choice involved a meaningful trade-off.
5. Explain the scope, rationale, and proposed file path. Obtain approval before creating an ADR or its directory.

Use one file per approved decision. Name it `NNNN-<decision-in-kebab-case>.md`, for example `0001-isolate-credentials-by-profile.md`. Number within each directory and use paths in references. Follow existing repository conventions where established.

Keep the title, status, scope, decision, and rationale concise. Include rejected alternatives or consequences only when they explain a non-obvious constraint. Preserve superseded decisions and link to their replacements.

Track implementation work through GitHub Issues. Link the issue to the decision when applicable. Put durable agent instructions in the applicable `AGENTS.md` and link to the rationale.
