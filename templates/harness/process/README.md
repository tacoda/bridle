# Process

Phase definitions and gate conditions for the development workflow. "What happens at each step" of how this project ships work.

## What lives here

Four phases:

- `planning.md` — turning intent into a plan. Entry: a task is named. Gate: an approved plan exists.
- `implementation.md` — writing the change. Entry: plan approved. Gate: tests pass, sensors clean.
- `verification.md` — confirming the change is correct. Entry: implementation gate passed. Gate: commit ready.
- `release.md` — landing and announcing the change. Entry: commit ready. Gate: change deployed and recorded.

Two cross-cutting references:

- `modes.md` — pacing modes (paired / solo / autopilot). Orthogonal to the four phases; modes change *how* phases run, not *what* happens.
- `sensors.md` — sensor contracts (lint, type-check, test, build, drift, coverage, risk-fingerprint, traffic-topology, state-region, commit-message). Each sensor declares its trigger, inputs, exit condition, output, and any state writes.

Each phase doc enumerates:

- **Entry condition** — what must be true to enter this phase.
- **Activities** — the steps that happen here, including which lifecycle commands fire.
- **Sensors** — what runs during the phase (full contracts in `sensors.md`).
- **Gate condition** — what must be true to exit.
- **Artifacts** — what gets written (specs, plans, ADRs, threat models, commits, postmortems) and where.

## Activation

A phase doc is loaded when the agent enters that phase. Not ambient — `/bridle:orient` reads `planning.md` at task start; the agent stays inside the active phase doc until its gate passes.

## Lifecycle commands

Phases reference lifecycle commands the agent invokes:

| Phase | Entry command | Exit command |
|---|---|---|
| Planning | `/bridle:orient` | (review plan with user) |
| Implementation | — | `/bridle:check-drift` |
| Verification | `/bridle:verify` | (sensors gate the commit) |
| Release | — | `/bridle:learn` |

## Authorship

Lead engineer drafts; agent refines through Learning flywheel. Process changes when the team's working style changes.

## Pacing modes

Set by `/bridle:mode <paired|solo|autopilot>`. Modes change the user-facing pace; the phases themselves are unchanged.

## Artifact locations (convention)

| Artifact | Location |
|---|---|
| Spec | `docs/specs/YYYY-MM-DD-<topic>.md` |
| Plan | `docs/plans/YYYY-MM-DD-<topic>.md` |
| RFC | `docs/rfcs/NNNN-<slug>.md` |
| ADR | `docs/adrs/NNNN-<slug>.md` |
| Threat model | `docs/threats/<feature>.md` |
| Postmortem | `docs/postmortems/YYYY-MM-DD-<slug>.md` |

## Changes when

The process matures. New phase added, gate tightened, artifact location changed → `process/` files update.
