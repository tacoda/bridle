# CLAUDE.md

Guidance for Claude Code when working in **bridle**.

## Project Overview

A Claude Code plugin that scaffolds and maintains an agent project harness. The deliverable is markdown (slash commands, project-local agents) plus JSON manifests — no language runtime ships to users. Bridle is the successor to `sellier` (a Python CLI that did the same thing); the templates carry over, the distribution mechanism does not.

**Distribution:** Self-hosted plugin marketplace (separate repo). Users install with `/plugin marketplace add` then `/plugin install bridle@<marketplace>`.

**No test suite.** The product is text files; defects surface at install time. Reviews and self-review are the quality gate.

**Status:** the 2.0 redesign is on the `2.0-redesign` branch. Bridle now runs on its own v2 corpus (this commit). `main` still ships v1.3.0 until 2.0 releases.

## Layout

```
.claude-plugin/plugin.json     # plugin manifest
commands/                      # slash commands (flat; intent in description: field)
agents/                        # plugin-level review agents (none yet)
templates/                     # what /bridle:bootstrap and /bridle:migrate scaffold or upgrade
  harness/                     # the v2 corpus skeleton scaffolded into consumer projects
  v1-archive/                  # v1 reference set used by /bridle:migrate
harness/                       # bridle's own v2 corpus (dogfood)
.claude/                       # runtime config (settings, agents)
2.0-PLAN.md                    # v2 working plan
```

## The harness model

The full corpus lives in `harness/`. Start with `harness/README.md` — it defines the layers, roles, activation, and lifecycle commands.

| Layer | What's here for bridle |
|---|---|
| `harness/principles/` | Universal: SOLID, coupling/cohesion, SoC, info hiding, security |
| `harness/idioms/claude-code/` | Stack-specific: command authoring, scaffolding safety, plugin/corpus separation, security |
| `harness/domain/` | Bridle product shape — what ships, what doesn't |
| `harness/state/` | Bridle's empirical snapshot — regions, active migrations |
| `harness/process/` | Six phases — spec, planning, implementation, verification, review, release — plus modes and sensors |

## Bridle's specifics

- Bridle has no automated **Sensors** — the deliverable is text. Verification is manual; `/bridle:review` carries semantic review.
- Commands are flat files in `commands/`; intent is conveyed in the `description:` field, not the file path.
- Plugin/corpus separation invariant: no artifact basename appears in both `commands/` (plugin) and `templates/.claude/commands/` (consumer). See `harness/idioms/claude-code/plugin-corpus-separation.md`.

## Change Approval Flow

1. **Self-review** — spawn `self-review` on the diff
2. **Show diff** — present changes and findings, ask for feedback
3. **Feedback given** — update the relevant corpus file, reload (`/clear`), re-apply
4. **Approved** — commit and push (conventional commits, no co-authors, no AI attribution)

The flow is reflected in detail by `harness/process/verification.md` and `harness/process/review.md`.

## Naming

- Plugin name is `bridle`. Slash commands invoke as `/bridle:<command>`.
- Conventional commit scopes use v2 vocabulary: `corpus`, `commands`, `flywheel`, `harness`, `templates`, `manifest`, `marketplace`.
