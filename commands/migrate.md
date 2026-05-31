---
description: Upgrade a v1.x install to v2.0 — back up, map, rewrite, initialize state, report. Safe by default.
argument-hint: "[--dry-run | --resume | --from-version <ver>]"
---

Migrate a bridle v1.x install to v2.0 in place. Never destructive without consent: backs up before touching anything, refuses to clobber, supports dry-run.

## What this command does

Maps every v1 artifact to its v2 destination, writes the v2 corpus, rewrites or absorbs file contents, initializes state, and leaves a marker. Customizations are preserved as side files. Stock v1 content is replaced wholesale with the (better) v2 content the plugin ships.

For a fresh install, use `/bridle:bootstrap` instead.

## Arguments

| Flag | Meaning |
|---|---|
| (none) | Run the full migration interactively. |
| `--dry-run` | Build the mapping table and show what *would* happen. No writes. |
| `--resume` | Continue from a partial state. Skips backup; rebuilds the plan; only acts on items not already migrated. |
| `--from-version <ver>` | Override version detection (rarely needed). |

## Steps

### 1. Detect v1

- Look for `.claude/rules/`, `.claude/skills/`, `.claude/agents/`. If none → tell the user this does not look like a v1 install; suggest `/bridle:bootstrap`.
- Look for `harness/` already present. If present + no `--resume` → stop and warn: looks like v2 already, or a partial migration. Ask the user to clarify.
- Determine the v1 version: look for `.claude/rules/bridle-mode.md`, check for known v1.x rule files. Default to "v1.x" if exact version is unclear.

### 2. Backup

- `cp -R .claude .claude.v1-backup/`. If `.claude.v1-backup/` already exists → stop. The user removes the existing backup when comfortable; never silently overwrite a backup.
- On `--resume`, skip this step.

### 3. Build the mapping table

Walk every file in `.claude/` and classify it.

#### Stock v1 rules

For each file under `.claude/rules/`, diff against `${CLAUDE_PLUGIN_ROOT}/templates/v1-archive/.claude/rules/<file>.md`:

| Source | Destination | Rewrite |
|---|---|---|
| `rules/design-principles.md` | `harness/principles/{SOLID,coupling-cohesion,separation-of-concerns,information-hiding}.md` | replaced with v2 principle files (citation-rich) |
| `rules/security.md` | `harness/principles/security.md` | replaced with Saltzer-Schroeder principles |
| `rules/tests.md` | absorbed into `harness/process/implementation.md` | absorbed; v2 doc ships from plugin |
| `rules/tdd-anti-patterns.md` | absorbed into `harness/process/implementation.md` | absorbed |
| `rules/verification-before-completion.md` | absorbed into `harness/process/verification.md` | absorbed; IRON LAW preserved |
| `rules/commits.md` | absorbed into `harness/process/release.md` | absorbed; IRON LAWs preserved |
| `rules/session-hygiene.md` | absorbed into `harness/process/planning.md` | absorbed |
| `rules/bridle-mode.md` | `harness/process/modes.md` | absorbed |
| `rules/migrations.md` | `harness/idioms/<stack>/migrations.md` | needs stack detection + `Traces to:` footer |
| `rules/dependencies.md` | `harness/idioms/<stack>/dependencies.md` | same |
| `rules/feature-flags.md` | `harness/idioms/<stack>/feature-flags.md` | same |
| `rules/observability.md` | `harness/idioms/<stack>/observability.md` | same |
| `rules/mcp.md` | `harness/idioms/claude-code/mcp.md` | stack is "claude-code" |

If a stock rule has been **customized** (diff against v1-archive is non-empty), the customization is preserved as a side file `harness/<destination-dir>/_customizations/<original-filename>.md` with a header noting "extracted from v1 customization on <date>". The agent surfaces these for human review during the report.

#### Non-stock rules

Files in `.claude/rules/` not in the v1-archive set are **consumer-authored**. They go to `harness/idioms/<stack>/_unclassified/<filename>.md`. The report flags them: "these were added by your team; sort them into the right layer manually."

#### Skills

Stock v1 skills are absorbed into the process docs:

| v1 skill | Absorbed into |
|---|---|
| brainstorm, rfc, adr, threat-model, onboard, worktree | `harness/process/planning.md` |
| implement-change, subagent-tasks, fix-bug, refactor, investigate-perf | `harness/process/implementation.md` |
| finish-branch | `harness/process/verification.md` |
| respond-to-review | `harness/process/review.md` (review phase, not verification) |
| release, postmortem | `harness/process/release.md` |

The v2 process docs already absorb these — the plugin ships them. The v1 SKILL.md files are not moved; they are noted in the backup only.

**Custom skills** (not in the v1-archive stock set) become a "Project-specific activities" section appended to the relevant process phase doc. The agent infers the phase from the skill's content or asks.

#### Agents

`.claude/agents/*.md` is kept in place. Agents survive in v2 (review-functional, review-security are still referenced by `/bridle:verify`). No move.

#### Commands

`.claude/commands/*.md` (consumer-local project commands) is kept in place. Consumer's `pre-commit.md` is noted with a warning: `/bridle:verify` covers it in v2 — the user may want to remove or rewrite.

#### Features

`.claude/features/*.md` → `harness/domain/<filename>.md`. Each consumer-authored feature doc becomes a domain entry (locked decision #11 said domain ships empty, but consumer-authored content moves in here as the consumer's existing domain content).

**Skipped:** `features/_template.md` and `features/README.md` are v1 system files (the feature-doc template and its README), not consumer content. They are not migrated — the v2 corpus has no feature-doc system. Backup retains them.

#### Settings

`.claude/settings.json` — read it. If it contains hook config, warn: v2 does not wire hooks (locked decision #3). Migrate the file mostly intact; flag any hook entries for the user to review.

#### Top-level files

| File | Action |
|---|---|
| `CLAUDE.md` | Special case — present a *proposed refresh* using bootstrap's CLAUDE.md synthesizer; the user accepts or keeps existing |
| `HARNESS.md` | Delete (concept dropped in v2). Backup retains it. |
| `GLOSSARY.md` | Keep at root. Add a pointer from `harness/domain/README.md`. |

### 4. Show the plan

Render the full mapping as a numbered table. Group by action type:
- **Replace** (v2 ships better content)
- **Absorb** (v1 content folds into a v2 doc the plugin ships)
- **Move** (consumer-authored content moved into v2 layout)
- **Keep** (no change)
- **Delete** (concept dropped; backup retains)
- **Warn** (manual review needed)

After the table, ask:
- `proceed` — execute the migration.
- `dry-run` — print "no writes performed" and stop.
- `cancel` — abort.

### 5. Execute

Per the plan. Follow the scaffolding safety contract throughout — if a destination already exists (mid-migration retry without `--resume`), ask `skip` / `overwrite`, default `skip`.

For absorbed content (where v2 ships a phase doc that already contains the v1 rule's content), no rewrite is needed at the destination — the v2 file is canonical. The v1 source is just noted in the report as "absorbed; see v2 doc".

For moved content (idioms, domain, customizations), copy the file into the v2 layout and run any needed transforms:

- Idiom files: append a `**Traces to:**` footer if missing. Ask the user which principle if unclear.
- Customization side files: insert a header noting the date and source path.

### 6. Initialize state

Run a stripped-down version of `/bridle:bootstrap` step 4:

- Write `harness/state/CODEBASE_STATE.md` with detected tool commands and per-region snapshots.
- Write empty templates for `risk-fingerprints.md` and `traffic-topology.md`.

If state was already initialized by a prior partial run (`--resume`), skip if files exist.

### 7. Marker

Write `harness/.migrated-from-v1`:

```
Migrated from bridle v1.x on <ISO date>
Source backup: .claude.v1-backup/
Detected source version: <version or "unknown">
Migration command version: <bridle current version>
```

### 8. Report

End with a single table — every source file accounted for:

| Path | Action | Notes |
|---|---|---|
| `.claude/rules/design-principles.md` | replaced → `harness/principles/{SOLID,...}.md` | rewritten with citations |
| `.claude/rules/security.md` | replaced → `harness/principles/security.md` (+ customization side file) | |
| `.claude/skills/implement-change/SKILL.md` | absorbed → `harness/process/implementation.md` | content rewritten as v2 ships |
| `.claude/agents/self-review.md` | kept | agents survive |
| `.claude/features/auth.md` | moved → `harness/domain/auth.md` | |
| `HARNESS.md` | deleted | concept dropped; see `.claude.v1-backup/` |
| `CLAUDE.md` | refresh proposed | accept sections individually |
| ... | ... | ... |

### 9. Reload prompt

Migration writes ambient corpus content. Per locked decision #15:

> **Migration is complete.** Backup: `.claude.v1-backup/` (remove when comfortable).
>
> Run `/clear` and re-prompt to load the v2 corpus into ambient context. Then `/bridle:orient` against your next task.
>
> Run `/bridle:audit` once you have lived in v2 for a few days — the audit will surface anything the migration could not classify automatically (likely under `harness/idioms/<stack>/_unclassified/`).

## Safety rules

- Never delete `.claude.v1-backup/`. The user removes it when comfortable.
- Never overwrite without asking — the scaffolding contract applies to every destination.
- Customizations are preserved, never silently dropped.
- `--dry-run` is read-only. No writes under any circumstance.
- `--resume` skips the backup step; it expects an existing `.claude.v1-backup/`. If missing, refuse and ask the user to run without `--resume` (which will create the backup).

## Edge cases

- **Consumer customized a stock rule.** Customization preserved as `harness/<dest>/_customizations/<rule>.md`. Flagged in the report.
- **Consumer added rules not in v1 stock.** Moved to `harness/idioms/<stack>/_unclassified/`. Flagged.
- **Consumer added skills not in v1 stock.** Appended to the relevant `process/<phase>.md` as "Project-specific activities". Flagged.
- **`.claude/features/` exists.** Moved to `harness/domain/`. The plugin's domain README ships empty by default (locked #11) — the consumer's existing content overrides that emptiness.
- **`GLOSSARY.md` exists.** Kept at root. `harness/domain/README.md` updated to reference it.
- **CI / pre-commit hooks reference old paths.** Cannot rewrite them automatically (they live outside `.claude/`). Emit warnings with the paths that need manual update.
- **`.claude/settings.json` has hook config.** Warn: v2 has no hooks. The migrate command keeps the file intact but flags the hook entries.

## Pre-ship smoke test

Before each release of bridle: run `/bridle:migrate --dry-run` against a known v1.3.0 install (the `sellier` archive or a v1.3.0 dogfood snapshot). Inspect the proposed plan. The plan must include every v1.3.0 stock file with a defined action; nothing should fall through to "(unknown)".
