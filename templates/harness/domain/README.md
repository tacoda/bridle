# Domain

Business rules and invariants the agent cannot derive from code. Bounded contexts, workflow constraints, identity rules, anti-patterns specific to *this* business.

## What lives here

Whatever this business demands. Common files (added by hand, as needed):

- `bounded-contexts.md` — how the system is partitioned semantically.
- `invariants.md` — non-negotiable business rules. Always loaded.
- `workflows.md` — critical user / business paths.
- `anti-patterns.md` — domain-level patterns to avoid.

## Activation

Ambient, **always loaded**. Domain knowledge sets boundaries the agent cannot derive from reading code.

## Authorship

Domain expert pairs with engineer. The agent can refine wording but cannot invent business rules.

## Format

Free-form, but every file should:

- State the rule or context up front.
- Explain *why* it holds — the business reason, the constraint, the failure mode if violated.
- Use the project's `GLOSSARY.md` vocabulary (aliases-to-avoid go in the glossary).

`## IRON LAW` for non-negotiable rules. `## GOLDEN RULES` for ideals.

## Empty by default

This directory ships **empty** in a fresh install. Bridle has no way to know your business rules; they must be authored deliberately.

Add a file when you have a business rule that:

1. The agent cannot derive from code.
2. Would be wrong for the agent to guess.
3. Is durable enough to be worth writing down.

## Changes when

The business evolves. Reorganization, new product line, regulatory change → review `domain/` at the same time as the code.
