---
description: Initialize the v2 harness in a fresh project — copy principles, scaffold per-stack idioms, populate state, synthesize CLAUDE.md
argument-hint: "[target directory, defaults to current working directory]"
---

Set up the v2 harness in the project at `$ARGUMENTS` (defaults to the current working directory if empty).

This is the **install command** for a fresh v2 harness. Run it once per project. For upgrading a v1.x install, use `/bridle:migrate`. For maintenance after install, use `/bridle:audit`.

## What this command does

1. **Verifies the install site** is ready for v2.
2. **Copies universal corpus content** — principles, layer READMEs, process docs.
3. **Detects the stack(s)** from project manifests and scaffolds `harness/idioms/<stack>/`.
4. **Initializes state** — writes `harness/state/CODEBASE_STATE.md` with detected tool commands.
5. **Synthesizes `CLAUDE.md`** from project context.
6. **Reports** what was written and prompts a reload.

## Steps

### 1. Verify the install site

- If `harness/` already exists → stop. Suggest `/bridle:audit` for maintenance, or `/bridle:migrate` if this is a v1.x install.
- If the working directory is not a git repository → ask whether to proceed; some inference depends on git history.

### 2. Copy universal corpus content

From `${CLAUDE_PLUGIN_ROOT}/templates/harness/`, copy:

- `harness/README.md`
- `harness/principles/` (5 principle files + README)
- `harness/domain/README.md` (the layer ships empty by design — locked #11)
- `harness/state/README.md`
- `harness/state/migrations/{active,completed}/.gitkeep`
- `harness/process/` (5 process docs + README)
- `harness/learning/` (README + 3 `.gitkeep`s)
- `harness/archive/README.md`

Per the scaffolding safety contract: if any destination file exists (it shouldn't, since step 1 verified), follow skip / overwrite flow.

### 3. Detect the stack(s)

Read whichever exist in the project root:

| File | Stack signal |
|---|---|
| `package.json` | `typescript-react` / `typescript-node` / `javascript-node`, by dependencies |
| `pyproject.toml`, `requirements.txt` | `python-django` / `python-flask` / `python-fastapi` / `python`, by deps |
| `composer.json` | `php-laravel` / `php-symfony`, by `require` |
| `Gemfile` | `ruby-rails` / `ruby-sinatra` |
| `Cargo.toml` | `rust` |
| `go.mod` | `go` |
| `.claude-plugin/plugin.json` | `claude-code` |

Multiple stacks allowed (polyglot repo). **Confirm detected stacks with the user before scaffolding.**

For each confirmed stack:
- Create `harness/idioms/<stack>/`
- Write `harness/idioms/<stack>/README.md` explaining: "This is the <stack> idiom folder. Idioms accumulate via the Learning flywheel (`/bridle:learn` → `/bridle:synthesize`). Initial seeds may be drafted by hand or surfaced by `/bridle:audit`."

Bootstrap does **not** author idioms. They accumulate via the flywheel.

### 4. Initialize state

Write `harness/state/CODEBASE_STATE.md` with detected tool commands and a per-region breakdown:

```markdown
---
last_reconciled: <today's ISO date>
---

# Codebase State

Empirical map of the codebase. Updated by /bridle:verify (per-commit) and /bridle:audit (periodic).

## Tool commands

| Tool | Command |
|---|---|
| lint | <detected> |
| type_check | <detected, or "(none)"> |
| test | <detected> |
| build | <detected> |
| coverage | <detected, or "(none)"> |

## Stacks

| Stack | Idiom folder | Region(s) |
|---|---|---|
| <stack> | `harness/idioms/<stack>/` | <top-level dirs> |

## Regions

For each top-level source directory:

### `<region>/`
- **Idioms:** <stack folder>
- **Coverage:** (unmeasured — run /bridle:audit)
- **Last reconciled:** <today>
- **Active migrations:** none
```

Also write `harness/state/risk-fingerprints.md` and `harness/state/traffic-topology.md` as empty templates with explanatory headers — they populate during `/bridle:audit`.

### 5. Synthesize CLAUDE.md

Derive from project context:

| Field | Source |
|---|---|
| Project name | `package.json#name`, `pyproject.toml#[project].name`, `composer.json#name`, etc. |
| Description | Manifest `description`, or first paragraph of `README.md` |
| Tech stack | The detected stack(s), human-readable |
| Main branch | `git symbolic-ref refs/remotes/origin/HEAD`, else `main` |
| Task tracker | Guess from README mentions of Jira/Linear/GitHub Issues; ask if unclear |
| CI | `.github/workflows/`, `.gitlab-ci.yml`, `.circleci/`, etc. |
| Tool commands | Same sources as step 4 |

Write `CLAUDE.md` at the project root with inferred values filled in — no placeholders (locked #14):

```markdown
# CLAUDE.md

Guidance for Claude Code when working in **<project name>**.

## Project

<description>

**Tech stack:** <tech stack>
**Main branch:** `<main branch>`
**Task tracker:** <task tracker>
**CI:** <CI>

## Harness

The full corpus lives in `harness/`. Start with `harness/README.md` — it defines layers, roles, activation, and lifecycle commands.

| Layer | What it answers |
|---|---|
| `harness/principles/` | Universal engineering truths |
| `harness/idioms/<stack>/` | Stack-specific patterns |
| `harness/domain/` | Business rules (may be empty in a fresh install) |
| `harness/state/` | What is true about the codebase right now |
| `harness/process/` | Phase definitions — planning, implementation, verification, release |

## Commands

\`\`\`
<lint command>
<test command>
<build command>
\`\`\`

## Lifecycle

The agent invokes these inside process phases:

- `/bridle:orient` at the start of a task
- `/bridle:check-drift` after meaningful edits
- `/bridle:verify` before committing
- `/bridle:learn` after committing

Pacing: `/bridle:mode <paired|solo|autopilot>`. Paired by default.
```

If `CLAUDE.md` already exists, follow the special-case in the scaffolding contract: do not merge automatically. Present synthesized content as numbered proposed additions; the user accepts each section individually.

### 6. Report

End with a table:

| Path | Action | Notes |
|---|---|---|
| `harness/principles/SOLID.md` | wrote | universal — copied from plugin |
| `harness/idioms/<stack>/README.md` | wrote | scaffold; idioms accumulate via flywheel |
| `harness/state/CODEBASE_STATE.md` | wrote | initial snapshot |
| `CLAUDE.md` | wrote / proposed | synthesized from project context |

### 7. Reload prompt

Bootstrap writes ambient corpus content. Per locked #15 in `2.0-PLAN.md`:

> **Bootstrap is complete.** Run `/clear` and re-prompt to load the new corpus into ambient context. Then `/bridle:orient` against your first task.

## Rules

- Per the scaffolding safety contract: never silently overwrite. Always diff-then-ask if a destination exists.
- Do not invent project facts. If a value cannot be derived, write `(unknown)` and ask before continuing.
- Read-only on existing code. Only writes inside `harness/` and (optionally) `CLAUDE.md`.
- Idioms are **not** authored by bootstrap. They accumulate via the Learning flywheel.
- Confirm with the user before any writes. Bootstrap is destructive in spirit (it sets up a new harness).
