# CLAUDE.md

Guidance for Claude Code when working in **bridle**.

## Project Overview

A Claude Code plugin that scaffolds and maintains an agent project harness. The deliverable is markdown (slash commands, project-local agents, project-local rules) plus JSON manifests — no language runtime ships to users. Bridle is the successor to `sellier` (a Python CLI that did the same thing); the templates carry over, the distribution mechanism does not.

**Distribution:** Self-hosted plugin marketplace (separate repo). Users install with `/plugin marketplace add` then `/plugin install bridle@<marketplace>`.

**No test suite.** The product is text files; defects surface at install time. Reviews and self-review are the quality gate.

**Status:** mid-flight on the 2.0 redesign. v1.x ships from `main`; v2 (corpus-layers model) is on the `2.0-redesign` branch. This file uses **v2 vocabulary** even while bridle's own dogfood (`.claude/`) carries v1-shaped rules until Phase 9 of `2.0-PLAN.md`.

## Layout

```
.claude-plugin/plugin.json     # plugin manifest
commands/                      # slash commands (flat; intent in description: field)
agents/                        # plugin-level review agents (none yet)
templates/                     # what /generate-harness writes into a target project
.claude/                       # bridle's own dogfood (v1-shaped until Phase 9)
2.0-PLAN.md                    # v2 working plan
```

## The harness model

See `.claude/rules/harness-model.md` — always loaded. Defines the two surfaces (corpus / runtime), five layers (principles / idioms / domain / state / process), four roles (guides / sensors / flywheels / discipline), activation (ambient / invoked), and the lifecycle commands.

## Bridle's specifics

- Bridle has no automated **Sensors** — the deliverable is text. Verification is manual review.
- Commands are flat files in `commands/`; intent is conveyed in the `description:` field, not the file path.
- Plugin/corpus separation invariant: no artifact basename appears in both `commands/` (plugin) and `templates/.claude/commands/` (consumer).

| Rule file (bridle's dogfood, v1-shaped) | Scope |
|---|---|
| `.claude/rules/harness-model.md` | Always loaded — v2 model |
| `.claude/rules/design-principles.md` | Always loaded |
| `.claude/rules/security.md` | Loaded when editing slash commands or scaffolding logic |
| `.claude/rules/commits.md` | Loaded before commit |
| `.claude/rules/scaffolding.md` | Loaded for commands that write into a user's project |

## Change Approval Flow

1. **Self-review** — spawn `self-review` on the diff
2. **Show diff** — present changes and findings, ask for feedback
3. **Feedback given** — update the relevant rule, reload it, re-apply
4. **Approved** — commit and push (conventional commits, no co-authors, no AI attribution)

## Naming

- Plugin name is `bridle`. Slash commands invoke as `/bridle:<command>`.
- Conventional commit scopes use v2 vocabulary: `guides`, `sensors`, `flywheels`, `discipline`, `corpus`, `templates`, `manifest`, `marketplace`.
