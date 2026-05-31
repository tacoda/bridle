# Bridle

Agent project harness manager for Claude Code. A plugin that scaffolds and maintains the system that lets an AI coding agent produce correct, high-quality code consistently.

Read the blog series on [The Agent Harness](https://dev.to/tacoda/building-a-harness-how-we-standardized-agentic-coding-in-a-real-codebase-4oab) for the background and motivation.

## Upgrading from 1.x?

```
/bridle:migrate --dry-run   # see the planned mapping
/bridle:migrate             # execute, with confirmations at each step
```

Backs up `.claude/` → `.claude.v1-backup/`, builds the full mapping, preserves your customizations as side files, writes the v2 corpus, synthesizes a refreshed CLAUDE.md, and leaves a marker. The backup remains until you remove it manually. See [CHANGELOG.md](CHANGELOG.md) for the full v2.0 notes.

## The harness model

A **harness** is the system that lets an AI coding agent produce correct, high-quality code consistently — output equivalent to what a disciplined multi-role engineering team would produce, from a single agent.

In v2 the harness is a **layered corpus** of knowledge, exercised through four **roles**.

### Five corpus layers

| Layer | What it answers | Activation |
|---|---|---|
| `harness/principles/` | What does good engineering look like, regardless of stack? | Ambient (always) |
| `harness/idioms/<stack>/` | How does *this* stack express those principles? | Ambient (lazy by region) |
| `harness/domain/` | What business rules constrain this codebase? | Ambient (always) |
| `harness/state/` | What is true about the codebase right now? | Ambient (always) |
| `harness/process/` | What happens at each phase of the workflow? | Loaded entering a phase |

The corpus lives in `harness/` at the project root — **project-owned**, versioned alongside your code. `.claude/` is **plugin runtime only** (settings + agents).

### Four roles

- **Guides** — ambient prose loaded into the agent's context.
- **Sensors** — automated checks (lint, test, build) and instruments that read code / state.
- **Flywheels** — Learning (novel reasoning → corpus) and Pruning (stale corpus → archive).
- **Discipline** — the act of auditing code, corpus, and the flywheel loops themselves.

### Six process phases

`spec` → `planning` → `implementation` → `verification` → `review` → `release`. The agent invokes one lifecycle command at each phase boundary; process discipline drives the lifecycle, not event hooks.

## Install

Recommended: install bridle at the **project level** so every contributor opens the repo with the same harness tooling.

1. Add the marketplace (once per machine):

   ```
   /plugin marketplace add tacoda/tacoda-marketplace
   ```

2. Pin bridle in your project's `.claude/settings.json` and commit it:

   ```json
   {
     "enabledPlugins": {
       "bridle@tacoda-marketplace": true
     }
   }
   ```

Claude Code installs bridle the next time the project opens.

To install for yourself only (no commit), run `/plugin install bridle@tacoda-marketplace` instead.

## Quick start (fresh project)

Open a project in Claude Code:

```
/bridle:bootstrap
```

Bootstrap:

1. Detects your stack(s) from manifests (`package.json`, `pyproject.toml`, `composer.json`, etc.).
2. Copies the universal principles + layer READMEs + process docs into `harness/`.
3. Scaffolds `harness/idioms/<stack>/` per detected stack.
4. Initializes `harness/state/CODEBASE_STATE.md` with detected tool commands.
5. Synthesizes `CLAUDE.md` from project context — no placeholders, real values inferred from your README / git / manifests.
6. Reports what changed and prompts a reload.

After bootstrap you have:

- `CLAUDE.md` — project orientation + corpus index.
- `harness/principles/` — universal engineering truths (SOLID, coupling/cohesion, separation of concerns, information hiding, security). Cited.
- `harness/idioms/<stack>/` — stack-specific idioms (start with a README; idioms accumulate via the Learning flywheel).
- `harness/domain/` — business rules. Ships empty; you add files as the team identifies invariants.
- `harness/state/` — empirical map. `CODEBASE_STATE.md`, `risk-fingerprints.md`, `traffic-topology.md`, and `migrations/active/` for in-flight work.
- `harness/process/` — six phase docs + `modes.md` + `sensors.md`.
- `harness/learning/` — inbox / promoted / rejected for the Learning flywheel.
- `harness/archive/` — pruned content kept with reasoning.

## Daily workflow

The agent invokes lifecycle commands at phase boundaries. With a tracker card identifier, every step carries it forward:

1. **Spec** — `/bridle:spec <PROJ-123>` (or `/bridle:spec <short description>`). Fetches the card via MCP (Jira / Linear / GitHub Issues / Asana) or asks you for acceptance criteria. Refuses to proceed without explicit, testable AC. Writes `docs/specs/YYYY-MM-DD-<topic>.md`.
2. **Orient** — `/bridle:orient`. Identifies the region, lazy-loads the matching idiom folder, surfaces principles + domain invariants + state.
3. **Implement** — TDD per `harness/process/implementation.md`. Sensors run continuously.
4. **Check drift** — `/bridle:check-drift` after meaningful edits. IRON LAW violations surface for the verification gate.
5. **Verify** — `/bridle:verify`. Runs mechanical sensors (lint / type-check / test / build / drift / commit-message). Proposes state-layer updates per the scaffolding safety contract.
6. **Review** — `/bridle:review`. Spawns every `.claude/agents/review-*.md` in parallel, checks spec acceptance criteria against the diff, surfaces blocker / major / minor findings.
7. **Release** — commit per `harness/process/release.md`, then `/bridle:learn` to capture any novel reasoning to `harness/learning/inbox/`.

If no tracker card is provided, each phase asks you for the relevant input directly.

## Modes

How the agent paces work. Orthogonal to phases — modes change *how* phases run, not *what* happens.

| Mode | Asks during work? | Stops on ambiguity? |
|---|---|---|
| `paired` (default) | yes — every phase boundary | n/a (always asks) |
| `solo` | no | yes — stop and report |
| `autopilot` | no | no — best-effort, log assumptions, review at end |

```
/bridle:mode               # print current mode
/bridle:mode paired        # default
/bridle:mode solo          # iterate; stop only on hard problems
/bridle:mode autopilot     # run end-to-end; surface an assumption log
```

Set in `harness/process/modes.md`. **No mode** bypasses the scaffolding safety contract or auto-publishes commits.

## The flywheels

Two maintenance loops that keep the corpus alive without manual upkeep.

**Learning** (additive):

1. Agent encounters a gap → `/bridle:learn` writes a candidate to `harness/learning/inbox/`.
2. Human reviews via `/bridle:synthesize`.
3. Promotion writes to the right layer (with a `Traces to:` footer if it's an idiom).
4. Reload prompt — ambient corpus reloads on next session.

**Pruning** (subtractive):

1. `/bridle:audit` compares corpus claims against the codebase.
2. Discrepancies classify as factually wrong / aspirationally stale / domain-stale / process-stale.
3. Human-gated archive moves the file to `harness/archive/<layer>/` with `archived_at` reasoning.
4. Reload prompt.

`/bridle:learn` is exempt from the reload prompt — inbox is not ambient.

## You own your corpus

The files bridle scaffolds live in your repo, not inside the plugin.

- **Version-controlled.** `harness/` and `CLAUDE.md` ship with your code. Diff it, branch it, review it like any other source.
- **Works without bridle.** Uninstall the plugin and the corpus keeps working — Claude Code reads `harness/` natively if your `CLAUDE.md` references it. Bridle is the tool that maintains the corpus, not a runtime dependency.
- **No hidden copies.** Bridle's commands operate on the files in your repo, not on duplicates cached inside the plugin.
- **Editable by hand.** Open the markdown, change a rule, commit. The flywheel commands pick up your edits on the next run.

## Commands

All commands invoke as `/bridle:<command>`.

### Lifecycle (invoked inside process phases)

| Command | Phase | What it does |
|---|---|---|
| `/spec` | spec | Start a task — create a spec or fetch from a tracker card with explicit AC |
| `/orient` | planning | Identify region, lazy-load idioms, surface state and invariants |
| `/check-drift` | implementation | Quick drift pass after meaningful edits |
| `/verify` | verification | Run mechanical sensors + propose state-layer updates |
| `/review` | review | Spawn review agents, check spec adherence, resolve findings |
| `/learn` | release | Capture novel reasoning to `harness/learning/inbox/` |

### Flywheel and discipline (user-invoked)

| Command | What it does |
|---|---|
| `/bootstrap` | Install the v2 harness in a fresh project |
| `/migrate` | Upgrade a v1.x install to v2.0 |
| `/audit` | Dual audit — Learning (find novel patterns) + Pruning (find stale corpus) |
| `/synthesize` | Promote `learning/inbox/` items into the corpus |
| `/show-corpus` | List the corpus by layer with counts and dates |
| `/debt-map` | Heatmap of where corpus debt concentrates |
| `/harness-health` | Single-page health dashboard |
| `/mode` | Read or set the pacing mode |

### Utilities

| Command | What it does |
|---|---|
| `/ci-status` | Latest CI runs for the current branch |
| `/fan-out` | Fan out one agent in parallel over N independent items |
| `/smell` | Spot refactoring opportunities in the current diff |
| `/spawn-reviewers` | Fan out every review agent on the current diff |
| `/new-agent` | Scaffold a new project-local agent |
| `/new-command` | Scaffold a new project-local slash command |

## Writing conventions

Carried across every layer of the corpus.

### IRON LAWS

Non-negotiable rules. Appear under an `## IRON LAW` (or `## IRON LAWS`) heading. Violating the letter is violating the spirit.

Examples in the shipped corpus:

- **LSP** (in `principles/SOLID.md`) — a subtype that breaks its base's contract is wrong, regardless of compiler.
- **FAIL CLOSED** (in `principles/security.md`) — when in doubt, deny.
- **NO SECRETS IN SOURCE** (`principles/security.md`).
- **NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE** (`process/verification.md`).
- **NO CO-AUTHORS. NO AI ATTRIBUTION.** (`process/release.md`).
- **NO PROCEEDING WITHOUT EXPLICIT ACCEPTANCE CRITERIA** (`process/spec.md`).

### GOLDEN RULES

Ideals; deviation requires reasoning, not permission. Appear under a `## GOLDEN RULES` heading.

### Traces-to footer

Every idiom file ends with a `**Traces to:** [Principle](../../principles/<file>.md)` line. An idiom that doesn't cite a principle is misclassified.

## Safety

- **Scaffolding safety contract.** Commands that write into the consumer's project never silently overwrite. The full skip / overwrite / diff dance, with `CLAUDE.md` and `settings.json` as special cases. See `harness/idioms/claude-code/scaffolding-safety.md`.
- **State writes follow the same contract.** Sensors that propose state updates produce a draft; the user accepts or edits.
- **`.claude.v1-backup/` is never deleted by bridle.** You remove it when comfortable.

## License

MIT. See [LICENSE](LICENSE).
