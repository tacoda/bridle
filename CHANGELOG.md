# Changelog

All notable changes to bridle are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] — 2026-05-30

A foundational redesign. The five-pillar model (`Guidance / Guardrails / Workflows / Flywheel / Discipline`) is replaced by a layered corpus organized by **epistemic source**, exercised through **four roles**. Skills are gone; their content is re-encoded as **process phase docs**. The harness becomes a self-maintaining system with two flywheels.

### Breaking changes

- **Layout shift.** The consumer's harness now lives at `harness/` (project-owned, versioned alongside code), not `.claude/rules/`. `.claude/` becomes plugin runtime only (settings + agents).
- **No more `HARNESS.md`.** The standalone philosophy doc is dropped. The model is implemented by the plugin and documented in `harness/README.md` plus each layer's README.
- **Skills are gone.** Their content lives in `harness/process/{spec,planning,implementation,verification,review,release}.md`. v1 skill files are kept in `templates/v1-archive/` for `/bridle:migrate` reference only.
- **Placeholder convention dropped.** No `{{ PLACEHOLDER }}` tokens in v2 templates. `/bridle:bootstrap` infers and writes real content directly from project context (manifest, README, git, code).
- **Command surface refreshed.** 11 v1 commands removed (`add-feature-doc`, `scope-rule`, `new-skill`, `run-skill`, `patch-harness`, `touch-clean`, `stale-rules`, `retro`, `generate-harness`, `check`, `add-rule`). 3 new (`bootstrap`, `audit`, `synthesize`). 1 renamed (`show-rules` → `show-corpus`). 2 new lifecycle (`spec`, `review`).
- **Six phases, not four.** Spec is added upstream of planning; review is added between verification and release. Verification is now narrowly mechanical; review carries semantic load (spec adherence, review agents, PR comments).

### Added

- **Corpus model.** Five layers organized by knowledge type:
  - `principles/` — universal engineering truths (SOLID, coupling/cohesion, separation of concerns, information hiding, security). Each cites canonical literature (Martin, Constantine, Dijkstra, Parnas, Saltzer & Schroeder).
  - `idioms/<stack>/` — stack-specific patterns; each ends with a `Traces to:` footer pointing at a principle.
  - `domain/` — business rules and invariants the agent cannot derive from code. Ships empty.
  - `state/` — empirical map of codebase activation. Coverage, risk fingerprints, traffic topology, active migrations.
  - `process/` — phase definitions (spec / planning / implementation / verification / review / release) plus `modes.md` and `sensors.md`.

- **Two flywheels.** Learning (additive: novel reasoning → `learning/inbox/` → `/bridle:synthesize` → corpus layer) and Pruning (subtractive: `/bridle:audit` finds discrepancies → human gate → `archive/`).

- **Sensors.** 10 sensor contracts in `harness/process/sensors.md`: lint, type-check, test, build, drift, coverage, risk-fingerprint, traffic-topology, state-region, commit-message, tracker-card-fetcher, spec-adherence.

- **Lifecycle commands.** Six commands the agent invokes inside process phases: `/bridle:spec` (spec entry), `/bridle:orient` (planning entry), `/bridle:check-drift` (implementation exit), `/bridle:verify` (verification gate), `/bridle:review` (review gate), `/bridle:learn` (post-commit).

- **Flywheel commands.** `/bridle:bootstrap` (initial v2 install), `/bridle:audit` (dual flywheel — absorbs v1 `/retro` and `/stale-rules`), `/bridle:synthesize` (inbox → corpus).

- **Tracker card threading.** `/bridle:spec` captures a Jira / Linear / GitHub Issues / Asana card reference via MCP. Every downstream artifact (plan, PR, follow-up cards, learning captures) inherits it. No-tracker installs ask the user for input directly.

- **`/bridle:migrate`.** v1 → v2 upgrade command. Backs up `.claude/` to `.claude.v1-backup/` (refuses to clobber existing backup), builds a full mapping table, supports `--dry-run` and `--resume`, follows the scaffolding safety contract throughout. Uses `templates/v1-archive/.claude/rules/` as the reference set to distinguish stock-and-unchanged files (safe to replace with v2 content) from customizations (preserved as side files).

- **Reload handshake.** Flywheel commands that write ambient corpus content end with a reload prompt (`/clear` and re-prompt). `/bridle:learn` is exempt (writes to inbox, not ambient).

- **Bridle dogfoods itself.** Bridle's own `.claude/rules/` is removed; bridle's `harness/` carries the same five layers a consumer's would. The v2-redesign migration is tracked in `harness/state/migrations/active/v2-redesign.md`.

### Changed

- **`CLAUDE.md`** is now orienting bits + corpus index (~30-40 lines). Skills table, change-approval flow, TDD workflow all move into the corpus.
- **`/bridle:verify`** runs mechanical sensors only and proposes state-layer updates. Semantic review moved to `/bridle:review`.
- **`/bridle:learn`** writes to `harness/learning/inbox/` only. Promotion via `/bridle:synthesize`.
- **Conventional-commit scopes** use v2 vocabulary: `corpus`, `commands`, `flywheel`, `harness`, `templates`, `manifest`, `marketplace`.

### Upgrading from v1.x

```
/bridle:migrate --dry-run   # see the planned mapping
/bridle:migrate             # execute, with confirmations at each step
```

The migration:

1. Backs up `.claude/` → `.claude.v1-backup/`.
2. Walks every v1 file and proposes a v2 destination.
3. Preserves consumer customizations as `_customizations/` side files.
4. Writes the v2 corpus.
5. Synthesizes a refreshed `CLAUDE.md` (proposes section-by-section if one exists).
6. Leaves `harness/.migrated-from-v1` as a marker.
7. Ends with a reload prompt.

The backup remains until you remove it manually.

### Removed

- `HARNESS.md` (root and template).
- `.claude/rules/` model — replaced by `harness/`.
- 11 v1 commands and the entire skills concept.
- `{{ PLACEHOLDER }}` token convention.
- v1's "five pillars" vocabulary (Guidance / Guardrails / Workflows / Flywheel / Discipline) — replaced by four **roles** (Guides / Sensors / Flywheels / Discipline).

## [1.3.0] — 2026-05-06

### Added

Eight scaffolded skills extending the harness past the build/ship loop into the rest of the developer lifecycle:

- `rfc` — Request for Comments. Proposal + motivation + detailed design + drawbacks + alternatives + prior art + unresolved questions. Saves to `docs/rfcs/NNNN-<slug>.md`. IRON LAW: every RFC names the open questions it expects reviewers to answer.
- `adr` — Architecture Decision Records (Nygard pattern). Context, options, decision, consequences. Saves to `docs/adrs/NNNN-<slug>.md`. IRON LAW: no architectural reversal without a superseding ADR. RFCs route to `adr` on acceptance.
- `threat-model` — STRIDE walkthrough at the spec stage, before implementation. Maps assets, trust boundaries, threats per entry point, mitigations. Saves to `docs/threats/<feature>.md`. IRON LAW: every entry point must have each STRIDE category evaluated.
- `refactor` — Behavior-preserving catalog refactor (Fowler-style). Small steps from a named catalog (extract method, replace conditional with polymorphism, introduce parameter object, etc.); tests run after each step. IRON LAWS: no behavior change in a refactor commit; no refactor without a green baseline.
- `investigate-perf` — Performance investigation. Pick metric → baseline → profile → change one thing → measure delta → verify generality. IRON LAW: no performance claim without before/after numbers in the current turn.
- `respond-to-review` — Walk open PR review comments, propose fix or counter-reply per thread, apply with confirmation, mark resolved with commit-SHA references. IRON LAW: no comment is resolved without either a change or a reply.
- `release` — Cut a release. Verify clean tree, propose semver bump from commits since the last tag, update CHANGELOG, bump version file, commit `chore(release): <version>`, tag, push. IRON LAWS: no version bump without a changelog entry; no release from a dirty or unverified tree.
- `postmortem` — Blameless postmortem with explicit RCA. Timeline (UTC), impact (numbers), RCA via 5-whys / causal chain / fishbone, what went well/poorly/where-we-got-lucky, action items that change the system. Saves to `docs/postmortems/YYYY-MM-DD-<slug>.md`. IRON LAWS: blameless language only; no postmortem without an RCA section.

Four scaffolded rules covering non-functional concerns:

- `observability.md` (loaded for source files) — structured logs, correlation IDs, severity discipline, cardinality discipline, what to and not to log, span tagging. IRON LAW: no PII or secrets in logs, metrics, or traces.
- `migrations.md` (loaded for migration files) — expand → migrate → contract pattern, additive migrations, rehearsal against production-shaped data, locking awareness, review checklist. IRON LAWS: no destructive change in the same release as code that depends on the new shape; no migration without a rehearsal.
- `dependencies.md` (loaded for manifests / lockfiles) — pinning, audit cadence, license alignment, dep-tree discipline, supply-chain hygiene (lockfiles committed, postinstall scripts audited). IRON LAWS: no unpinned dependencies in manifests; no dependency added without justification in the commit.
- `feature-flags.md` (loaded when adding or changing flags) — typed lifecycle (release / experiment / kill-switch / ops / permission), naming, default-off, both-sides-tested. IRON LAW: every flag has a lifecycle end-date or removal ticket at birth.

One new review agent:

- `review-performance` — static performance review of the diff. Flags N+1 queries, hot-path allocations, blocking I/O on async paths, unbounded work, cache misuse, eager-loading mismatches, premature scalar-in-vector contexts, repeated parsing/serialization, lock-scope issues. Recommends `investigate-perf` for high-confidence findings.

### Changed

- `templates/CLAUDE.md` — rules table includes the four new rules with their scopes; skills table gains an **Invocation** column distinguishing standalone skills from those auto-called by other workflows; on-demand context lists the new `docs/rfcs/`, `docs/adrs/`, `docs/threats/`, and `docs/postmortems/` artifact directories.
- `README.md` — Quick start lists the 15 scaffolded skills; Daily workflow gains an "Other workflows" subsection covering RFCs, ADRs, threat models, refactors, perf investigation, releases, and postmortems; scaffolded-skills table adds an **Invocation** column; new "Scaffolded rules" and "Scaffolded agents" tables document the full template tree.
- `/bridle:generate-harness` template-tree listing updated to include the new skills, rules, and `review-performance` agent. Placeholder inventory expanded with `OBSERVABILITY_NOTES`, `MIGRATION_NOTES`, `DEPENDENCY_NOTES`, and `FEATURE_FLAG_NOTES`.

## [1.2.1] — 2026-05-06

### Fixed
- `/bridle:patch-harness` now substitutes `{{ PLACEHOLDER }}` tokens in **new** files added by an upgrade. Previously, new files were written verbatim, leaving raw tokens in the consumer's harness. Phase 2 marks placeholder-bearing new files in its proposal list, reuses any value already bound elsewhere in the consumer's harness as the default, falls back to project evidence for unbound tokens, and substitutes once before write. Existing consumer files are still never re-substituted.

## [1.2.0] — 2026-05-06

### Added
- **IRON LAW / GOLDEN RULES rule conventions.** Two rhetorical markers used across rules and skills. **IRON LAW** is non-negotiable — violating the letter is violating the spirit. **GOLDEN RULES** are ideals to aim for; deviation requires reasoning. Documented in `templates/CLAUDE.md` and the README.
- `templates/.claude/rules/verification-before-completion.md` (always loaded) — IRON LAW: no completion claims without fresh verification evidence in the current turn. Defines a five-step gate (identify → run → read → verify → claim) and a claim-to-evidence mapping table.
- `templates/.claude/rules/tdd-anti-patterns.md` (path-scoped to test paths) — catalog of nine TDD anti-patterns with diagnoses and fixes (writing the test after the code, mocking internal collaborators, snapshot tests as specs, over-mocked tests that pass when production is broken, etc.).
- `brainstorm` skill — Socratic spec extraction. Asks clarifying questions one at a time, proposes 2–3 approaches with trade-offs, presents the spec in sections for incremental approval, and writes an approved spec to `docs/specs/YYYY-MM-DD-<topic>.md`. IRON LAW: no implementation skill, code, scaffold, or branch until the user has approved a written spec.
- `subagent-tasks` skill — execute a multi-task plan by dispatching a fresh subagent per task with two-stage review (spec compliance, then code quality). For plans with 3+ mostly-independent tasks. IRON LAWS: fresh subagent per task, no inherited context, two reviews before the next task starts, verify the diff yourself.
- `worktree` skill — set up an isolated workspace for parallel work. Detects existing isolation, creates a worktree with consent, runs setup, confirms a green baseline before reporting ready. IRON LAW: no worktree creation without explicit consent. Soft ceiling at three concurrent worktrees.
- `finish-branch` skill — verify tests pass, then present merge / PR / keep / discard options and execute the user's choice. Worktree-aware cleanup. IRON LAW: no merge or PR without green verification in the current turn.
- `/bridle:patch-harness` — bring forward template additions after a bridle plugin upgrade. Adds new files, diffs placeholder-free files, advisory-only on placeholder-bearing files (never re-runs placeholder substitution), additive JSON-merge for `settings.json`. The upgrade-time counterpart to `/bridle:generate-harness`.
- Durable spec and plan artifacts. `brainstorm` writes specs to `docs/specs/YYYY-MM-DD-<topic>.md`; `implement-change` writes plans to `docs/plans/YYYY-MM-DD-<topic>.md` with checkbox-style tasks. The next session can pick up where this one left off.

### Changed
- `fix-bug` skill — adds an IRON LAW (no fixes without root cause) and GOLDEN RULES. Phase 2 now requires multi-component diagnostic instrumentation at each component boundary before guessing which layer is wrong. Phase 3 traces the bad value back to its source so the fix lands at the source, not the symptom. Phase 8 suggests `finish-branch`.
- `implement-change` skill — adds IRON LAWS (no production code without a failing test first; no completion claims without fresh verification) and GOLDEN RULES. Phase 0 reads an approved spec from `docs/specs/` or invokes `brainstorm` to produce one. Phase 1 writes the implementation plan to `docs/plans/` and offers to hand off to `subagent-tasks` for plans with 3+ independent tasks. Phase 6 suggests `finish-branch`.
- `templates/.claude/rules/commits.md` — adds IRON LAWS (no co-authors / no AI attribution; no commits with failing pre-commit checks) and GOLDEN RULES (one logical change per commit; structural changes separated from behavioral; messages explain *why*).
- `templates/.claude/rules/tests.md` — cross-links to `tdd-anti-patterns.md`.
- `templates/CLAUDE.md` — rules table includes the two new rules; new "Skills" table lists all seven scaffolded skills; "On-demand context" section adds `docs/specs/` and `docs/plans/`; new section documents the IRON LAW / GOLDEN RULES convention.
- README — daily-workflow loop expands with `brainstorm`, `subagent-tasks`, `worktree`, and `finish-branch` entry points; scaffolded-skills table updated; commands table includes `/patch-harness`; new section explains the IRON LAW and GOLDEN RULES vocabulary.
- `/bridle:generate-harness` template-tree listing updated to include the new rules and skills.

## [1.1.0] — 2026-05-04

### Added
- `HARNESS.md` — canonical definition of the five harness pillars (guidance, guardrails, workflows, flywheel, discipline), with a Mermaid diagram and a section per pillar. Auto-loaded into context via `@HARNESS.md` import in `CLAUDE.md`. Scaffolded into consumer projects.
- `onboard` skill — walks a new engineer through orient, environment verification, picking a starter task, and shipping a first PR via `/implement-change`.
- `/bridle:fan-out` — dispatch one agent in parallel over N independent items (the dual of `/bridle:spawn-reviewers`). Includes guardrails for sequential work like TDD loops.
- **Execution modes** — three modes change how the agent paces work along a spectrum of agent autonomy: `paired` (default; pair programming, ask at every phase), `solo` (iterate independently; stop on ambiguity), `autopilot` (run end-to-end; log assumptions; review at the end). Set with `/bridle:mode`. Lives as a rule at `.claude/rules/bridle-mode.md`, version-controlled with the consumer's project. No mode bypasses the scaffolding safety contract or auto-publishes commits.
- Plugin vs. template separation invariant — codified in `.claude/rules/design-principles.md` and enforced by the `self-review` agent. Forbids the same artifact basename from appearing in both the plugin root and `templates/.claude/`.
- "Concepts", "Daily workflow", "Mode", and expanded "Quick start" sections in the README to act as a project walkthrough.
- "You own your harness" articulation in the README — the harness lives in the consumer's repo and runs without bridle as a runtime dependency.
- "Scaffolded skills" table in the README — lists `implement-change`, `fix-bug`, and `onboard` with descriptions.
- `keywords` in `plugin.json` for marketplace discoverability.

### Changed
- Placeholder syntax migrated from `[NAME]` to `{{ NAME }}` (mustache style). Visually distinct from markdown links; reduces false-positive risk in detection. The `/generate-harness` regex tolerates optional spacing.
- Install instructions now recommend **project-level install** (marketplace add once, pin in `.claude/settings.json`, commit) so every contributor opens the repo with the same harness tooling. User-level install kept as an alternative.
- Harness vocabulary unified on **pillars** (previously drifted between "components" and "pillars" across files).
- `harness-health` renamed its "Component coverage" section to "Workflow coverage" to align with pillar terminology.

### Fixed
- `/bridle:generate-harness` template-tree listing was missing `fix-bug`; now lists all three skills (`implement-change`, `fix-bug`, `onboard`).

## [1.0.0] — 2026-05-02

Initial release.

### Added
- Plugin manifest (`.claude-plugin/plugin.json`) and self-hosted marketplace distribution.
- 21 `/bridle:*` slash commands organized across the five harness pillars.
- Template tree in `templates/` (`CLAUDE.md`, `.claude/rules/`, `.claude/agents/`, `.claude/commands/`, `.claude/skills/`) scaffolded by `/bridle:generate-harness`.
- `implement-change` and `fix-bug` skills.
- Five review agents: `review-functional`, `review-security`, `refactor-changes`, `ci-diagnose`, `self-review`.
- Four base rules: `design-principles`, `tests`, `security`, `commits`.
- Scaffolding safety contract (never silently overwrite; `CLAUDE.md` propose-additions; `settings.json` additive merge).
