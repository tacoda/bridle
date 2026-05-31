---
last_reconciled: 2026-05-30
---

# Codebase State

Empirical map of bridle's codebase.

## Tool commands

Bridle has no automated sensors — the deliverable is text. Verification is manual review (`/bridle:verify` for mechanical sensors that bridle has, `/bridle:review` for semantic review agents).

| Tool | Command |
|---|---|
| lint | (none — markdown linting is informal) |
| type_check | (none) |
| test | (none — no test suite) |
| build | (none — no build step) |
| coverage | (none) |

## Stacks

| Stack | Idiom folder | Region(s) |
|---|---|---|
| claude-code | `harness/idioms/claude-code/` | `commands/`, `agents/`, `templates/` |

## Regions

### `commands/`
- **Idioms:** claude-code
- **Coverage:** n/a (no tests)
- **Last reconciled:** 2026-05-30
- **Active migrations:** v2-redesign

### `templates/`
- **Idioms:** claude-code (for the v2 layout); v1 templates archived at `templates/v1-archive/`
- **Coverage:** n/a
- **Last reconciled:** 2026-05-30
- **Active migrations:** v2-redesign

### `agents/`
- **Idioms:** claude-code (when agents exist; currently empty at plugin root)
- **Coverage:** n/a
- **Last reconciled:** 2026-05-30
- **Active migrations:** none
