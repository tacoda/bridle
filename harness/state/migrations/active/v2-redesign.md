---
opened_at: 2026-05-29
expected_completion: when 2.0-PLAN.md phases 9 and 10 are checked off
owner: branch `2.0-redesign`
---

# v2 Redesign

Migrating bridle's own templates and dogfood from v1 (five-pillar model with `.claude/rules/`) to v2 (corpus-layers model — principles / idioms / domain / state / process).

## End state

- All `templates/` content is v2-shaped.
- Bridle's own `.claude/rules/` is replaced by `harness/` (this phase: 9).
- `/bridle:migrate` exists and is smoke-tested against v1.3.0 (Phase 8 ✅).
- Marketplace publishes a `bridle@2` channel (Phase 10).

## Progress

See `2.0-PLAN.md` at the repo root.

## Regions affected

`templates/`, `.claude/`, `commands/`, `CLAUDE.md`, `harness/` (new).
