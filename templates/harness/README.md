# Harness — Corpus

The project's body of engineering knowledge, organized into five layers. Each layer answers a different kind of question about how to write code in this project.

## Two surfaces

- **Corpus** — `harness/` (this directory). Project-owned. Versioned with the code.
- **Plugin runtime** — `.claude/`. Tool-owned.

## The five layers

| Layer | What it answers | Activation | Authorship |
|---|---|---|---|
| [`principles/`](principles/README.md) | What does good engineering look like, regardless of stack? | Ambient (always) | Literature + discipline |
| [`idioms/`](idioms/README.md) | How does *this* stack express those principles? | Ambient (lazy by region) | Lead engineer + agent |
| [`domain/`](domain/README.md) | What business rules constrain this codebase? | Ambient (always) | Domain expert + engineer |
| [`state/`](state/README.md) | What is true about the codebase right now? | Ambient (always) | Agent + human |
| [`process/`](process/README.md) | What happens at each phase of the workflow? | Loaded when entering a phase | Lead engineer + agent |

Plus two supporting directories:

- [`learning/`](learning/README.md) — staging area for the Learning flywheel.
- [`archive/`](archive/README.md) — pruned content, preserved with reasoning.

## Roles

The corpus is exercised through four roles:

- **Guides** — ambient prose loaded into context.
- **Sensors** — automated checks and instruments that read code / state.
- **Flywheels** — Learning (additive) and Pruning (subtractive).
- **Discipline** — the act of auditing code, corpus, and flywheel loops.

Workflows are folded in — skills, agents, and commands are how each phase executes, not a separate role.

## Activation

- **Ambient** — loaded by context. No invocation needed.
- **Invoked** — slash command (`/bridle:...`). Either agent-invoked inside a process phase, or user-invoked for heavyweight operations.

No event hooks. Process discipline drives the lifecycle.

## Lifecycle commands

Invoked by the agent inside process phases:

| Moment | Command | Phase |
|---|---|---|
| Pre-task | `/bridle:orient` | planning entry |
| Post-edit | `/bridle:check-drift` | implementation exit |
| Pre-commit | `/bridle:verify` | verification gate |
| Post-commit | `/bridle:learn` | release / capture |

## Heavyweight commands

Invoked by the user:

- `/bridle:bootstrap` — initial audit of a fresh install. Detects stack, scaffolds `idioms/<stack>/`, initializes `state/`.
- `/bridle:audit` — full dual audit (Learning + Pruning flywheels).
- `/bridle:synthesize` — promote inbox items into the right corpus layer.
- `/bridle:migrate` — upgrade a v1.x install.
- `/bridle:mode` — set pacing mode.

## Pacing modes

`/bridle:mode <paired|solo|autopilot>`. Paired by default.

- **paired** — ask at every phase boundary; the user drives.
- **solo** — work independently; stop on hard problems.
- **autopilot** — maximally autonomous; assumption log at the end.

## Writing conventions

Carried across every layer:

- **IRON LAW** — non-negotiable. `## IRON LAW` heading.
- **GOLDEN RULES** — ideals; deviation requires reasoning. `## GOLDEN RULES` heading.
- Idiom files end with a **Traces to:** footer pointing at the principle they instantiate.
- No template placeholders. Values are inferred and derived by `/bridle:bootstrap` from project context (manifests, README, git, code). Files ship with real content from the moment they're written.

## Two flywheels

**Learning — additive:**
1. Agent encounters a gap → writes a candidate to `learning/inbox/`.
2. Human gates by confidence.
3. `/bridle:synthesize` promotes into the right corpus layer.

**Pruning — subtractive:**
1. `/bridle:audit` detects discrepancies between corpus claims and codebase reality.
2. Staleness classified: factually wrong / aspirationally stale / domain-stale / process-stale.
3. Content moves to `archive/` with reasoning recorded.

## Reload after corpus writes

Ambient corpus content is loaded **once per session**. When `/bridle:synthesize` promotes an inbox item into a layer, or `/bridle:audit` archives a stale file, the active session still has the old content — the new rules are not in context yet.

Every flywheel-writing command ends with a **reload prompt**:

1. Save anything in the current session that the corpus change should not blow away.
2. `/clear` (or `/compact` if you want to keep relevant context).
3. Re-prompt. The next turn's ambient load reads the updated corpus.

`/bridle:learn` does **not** require a reload — it writes to `learning/inbox/`, which is not ambient.
