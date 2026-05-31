# Command Authoring

How to write a `/<plugin>:<command>` slash command. Trust Claude's tool selection; describe intent rather than enumerating tool calls.

## GOLDEN RULES

- **Aim for intent over enumeration.** Describe what the command should accomplish; let the agent choose its tools. A 200-line script of `Run X. Then Y. Then Z.` is brittle. A clear goal with a few non-obvious constraints is robust.
- **Aim for one thing per command.** If a command's instructions span multiple unrelated phases, split it.
- **Aim for KISS.** The simplest markdown that gets the agent to do the right thing wins.

## Authoring patterns

### Frontmatter

Every command starts with frontmatter:

```yaml
---
description: <one-line description shown in the slash-command picker>
argument-hint: "[optional argument shape]"
---
```

`description` is required; the picker uses it. `argument-hint` is optional; it documents what `$ARGUMENTS` expects.

### Arguments

Commands receive arguments via `$ARGUMENTS` (single-string) or `$1`, `$2`, ... (positional). Pick the simpler form per command.

### Plugin-relative paths

Reference plugin-shipped files with `${CLAUDE_PLUGIN_ROOT}`. Hard-coded paths break after the plugin is cached.

### Body structure

A typical command body:

1. **What this command does** — one-paragraph summary.
2. **Steps** — numbered; each step is one verb.
3. **Rules** — invariants the agent must honor (read-only, never overwrite, etc.).
4. **When this fires** — what phase or lifecycle moment.

### Reporting

End with a single-table summary when the command writes anything:

| Path | Action |
|---|---|

Predictable reporting is what makes commands auditable.

## Review checklist

- [ ] Frontmatter present and parseable.
- [ ] Description ≤ 100 characters.
- [ ] Each step is one verb.
- [ ] If it writes, the end-of-run report is a single table.
- [ ] No `${CLAUDE_PLUGIN_ROOT}` substitutes hardcoded.

## Anti-patterns

- Enumerating exact tool calls when intent would do.
- Restating global CLAUDE.md philosophy inside every command — link instead.
- Long enumerations of edge cases — describe the goal, let the agent reason.
- Speculative arguments the command never actually uses.

**Traces to:** [Single Responsibility (SOLID)](../../principles/SOLID.md) and [Information Hiding](../../principles/information-hiding.md) — each command hides its own implementation behind a clear contract.
