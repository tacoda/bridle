---
description: The v2 harness model — vocabulary and contracts the agent operates within
---

# Harness Model

The mental model of the v2 harness. Always loaded.

## Two surfaces

- **Corpus** — `harness/` in the consumer repo. Project-owned, layered knowledge, versioned alongside code.
- **Plugin runtime** — `.claude/` in the consumer repo. Tool-owned, the engine that maintains the corpus.

The consumer edits the corpus. The plugin only ever edits the corpus through commands that follow the scaffolding safety contract (diff, ask, default skip).

## Five corpus layers

Knowledge is organized by **what kind of knowledge it is**, not by what tool reads it. Each layer has different authorship and a different rate of change.

| Layer | Content | Author | Changes when |
|---|---|---|---|
| `principles/` | Universal engineering truths — SOLID, coupling/cohesion, information hiding, separation of concerns. Cites foundational literature. | Literature + discipline | Almost never |
| `idioms/<stack>/` | Stack-specific patterns derived from principles. Each idiom traces back to the principle it instantiates. | Lead engineer + agent | Stack changes |
| `domain/` | Business rules and invariants the agent cannot derive from code. Bounded contexts, workflow constraints, invariants, anti-patterns. | Domain expert + engineer | Business evolves |
| `state/` | Empirical, temporal map of codebase activation — coverage per region, risk fingerprints, traffic topology, active migrations. | Agent + human review | Every code change |
| `process/` | Phase definitions and gate conditions — planning, implementation, verification, release. | Lead engineer + agent | Process matures |

## Four roles

- **Guides** — ambient prose the agent reads before writing. Principles always; idioms lazy by region; domain invariants always; the active process phase doc when entering that phase.
- **Sensors** — automated checks (lint, test, type-check, build) and instruments that read code or state. Run during lifecycle commands. **Verification sensors** gate the commit; **state sensors** propose diffs against the State layer.
- **Flywheels** — maintenance loops. **Learning** (additive): novel reasoning → `learning/inbox/` → `/bridle:synthesize` → corpus layer. **Pruning** (subtractive): `/bridle:audit` finds discrepancies → human gate → archived with reasoning. Both flywheels end with a **reload prompt** — ambient corpus content loads once per session, so writes to layers require `/clear` and re-prompt to take effect. `/bridle:learn` is the exception: it writes to `learning/inbox/`, which is not ambient.
- **Discipline** — the act of auditing code, corpus, and flywheel loops. `/bridle:audit` runs both flywheels; `/bridle:harness-health` audits the corpus itself.

Workflows are not a separate role — skills, agents, and commands are how each phase executes.

## Activation

- **Ambient** — loaded by context. Principles always; Domain invariants always; matching Idiom folder when the agent enters that region; active Process phase when entering that phase.
- **Invoked** — slash command. **Lifecycle commands** called by the agent inside process phases; **heavyweight commands** called by the user.

No event hooks. Claude Code's event system is intentionally not wired — process discipline drives the lifecycle.

## Lifecycle commands

Invoked by the agent inside process phase docs:

| Moment | Command | Phase |
|---|---|---|
| Pre-task | `/bridle:orient` | planning entry |
| Post-edit | `/bridle:check-drift` | implementation exit |
| Pre-commit | `/bridle:verify` | verification gate |
| Post-commit | `/bridle:learn` | release / capture |

## Pacing modes

Set by `/bridle:mode`. Orthogonal to activation.

- **paired** — ask at every phase boundary; the user drives.
- **solo** — work independently; stop on hard problems.
- **autopilot** — maximally autonomous; assumption log at the end.

## Writing conventions

- **IRON LAW** — non-negotiable. Appears under an `## IRON LAW` (or `## IRON LAWS`) heading.
- **GOLDEN RULES** — ideals; deviation requires reasoning, not permission.
- Every idiom file ends with a **Traces to:** footer pointing at the principle it instantiates.
- No template placeholders. `/bridle:bootstrap` infers project-specific values and writes real content directly. Files do not ship with `{{ }}` tokens.

## Two flywheels in detail

**Learning — additive:**
1. Agent encounters a situation not covered by the corpus — makes a judgment call.
2. Reasoning staged in `harness/learning/inbox/`.
3. Human gate by confidence level — high-confidence auto-promotes, lower-confidence requires explicit acceptance.
4. `/bridle:synthesize` promotes inbox items into the right corpus layer.
5. Corpus grows; gaps narrow.

**Pruning — subtractive:**
1. `/bridle:audit` compares corpus claims against the codebase — detects discrepancies.
2. Staleness classified: factually wrong / aspirationally stale / domain-stale / process-stale.
3. Human gate for domain-stale content; structural staleness handled autonomously.
4. Content archived (not deleted) with reasoning recorded.
5. Signal-to-noise improves; audits surface real problems faster.
