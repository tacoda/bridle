---
description: Core design principles governing bridle
---

# Design Principles

## Core Philosophy
- **Manage complexity ruthlessly.** Every decision should reduce cognitive load. Optimize for the reader.
- **Make change easy, then make the easy change.** Localize modifications, minimize risk.
- **Pull complexity downward.** Simple interfaces over simple implementations.
- **When in doubt, choose the boring solution.**

## Construction
- Names reveal intent; use v2 harness vocabulary consistently — **corpus**, **layers** (principles / idioms / domain / state / process), **roles** (guides / sensors / flywheels / discipline), **flywheels** (learning / pruning), **modes** (paired / solo / autopilot), **activation** (ambient / invoked). See `.claude/rules/harness-model.md` for canonical definitions.
- Slash commands do one thing each. If a command's instructions span multiple unrelated phases, split it.
- Markdown is the implementation. Treat it as code: small files, clear headings, no dead sections.
- **YAGNI** — don't add fields to manifests "in case we need them later". Add when the need is real.
- **KISS** — the simplest command markdown that gets Claude to do the right thing wins.

## Bridle-specific patterns

- The **value lives in the templates and command markdown**, not in any wrapper code (there is no wrapper code).
- **No placeholders in v2 templates.** `/bridle:bootstrap` infers and derives project-specific values from manifests, README, git, and code — and writes real content directly. Files ship without `{{ PLACEHOLDER }}` tokens. (v1 used `{{ }}` tokens scaffolded by `/generate-harness`; the v1-archive still does.)
- Reference plugin files with `${CLAUDE_PLUGIN_ROOT}` so paths work after the plugin is cached.
- Commands receive arguments via `$ARGUMENTS` (single-string) or `$1`, `$2`, ... (positional). Pick the simpler form.
- Prefer **describing intent** in command markdown over enumerating exact tool calls. Trust Claude to choose tools.

## Plugin vs. corpus separation (no double-load)

The consumer owns the corpus and the runtime config. The plugin owns the engine that maintains them. These surfaces must not overlap.

- **Plugin root** (`commands/`, and `agents/` if any) is for `/bridle:*` meta-tools that *operate on* a corpus — `bootstrap`, `audit`, `synthesize`, `learn`, `verify`, `migrate`, etc.
- **`templates/harness/`** is the v2 corpus scaffold — project-owned content, versioned alongside the consumer's code.
- **`templates/.claude/`** is the consumer's plugin runtime config — `settings.json` and any project-local commands the consumer wants. Minimal in v2.
- **Invariant:** no artifact basename may exist in both `<plugin-root>/commands/` and `templates/.claude/commands/`. If both ship, both load and the consumer cannot cleanly override.
- When in doubt about where something belongs, ask: *does the consumer need to edit this for their project?* Yes → `templates/`. No → plugin root.

## Anti-Patterns
- Premature abstraction in command instructions ("this could be configurable")
- Speculative placeholders that no command references
- Restating the global `CLAUDE.md` philosophy inside every command — link instead
- Long enumerations of edge cases — describe the goal, let the agent reason
- Re-introducing v1 vocabulary (guidance, guardrails, workflows) — use v2 terms (guides, sensors, flywheels, discipline)
