# Scaffolding Safety

Slash commands that write into the user's working directory must never silently overwrite work the user already has.

## IRON LAW

**NO SILENT OVERWRITES.**

For every destination file a command would write:

1. **Destination does not exist** → write the file.
2. **Destination exists and content is byte-identical to the template** → skip silently (no-op).
3. **Destination exists and content differs** → show the diff, then ask the user one of: `skip` / `overwrite`. Default is `skip`.

A command that ignores this contract is a bug, not a design choice.

## Special-case files

### CLAUDE.md

CLAUDE.md often holds substantial hand-written content. Stricter rule:

- **No `CLAUDE.md` exists** → write the full content.
- **`CLAUDE.md` exists** → do **not** merge automatically. Present proposed additions as a numbered list; the user accepts items individually.

### settings.json

JSON. Merge keys additively:

- Keys present only in the template → add.
- Keys present in both, identical values → leave alone.
- Keys present in both, different values → ask. Default is to keep the user's value.

Never replace the whole file.

### State files

State writes follow the same diff-and-confirm flow. The user accepts or edits any proposed update; the agent never silently writes to `harness/state/`.

## End-of-run report

Every scaffolding command finishes with a one-table summary:

| Path | Action |
|---|---|
| `path/to/file` | wrote / skipped (identical) / skipped (user kept their version) / overwrote / proposed |

The user reads the table and knows exactly what changed.

## Why this matters

A scaffolding tool that destroys user work is worse than no tool at all. A new contributor running a scaffolding command on a project they don't fully understand must be safe by default.

**Traces to:** [Security Principles](../../principles/security.md) — fail-safe defaults, least privilege.
