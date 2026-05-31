---
description: Full dual audit — Learning flywheel finds novel patterns, Pruning flywheel finds stale corpus. Discipline in action.
---

Audit the corpus against the codebase, the codebase against the corpus, and the corpus against itself. This is **discipline**: the maintenance practice that keeps the harness honest.

Audit runs both flywheels:

- **Learning** (additive) — find patterns in recent activity that should become corpus content. Absorbs the v1 `/bridle:retro` command.
- **Pruning** (subtractive) — find corpus content that no longer matches reality. Absorbs the v1 `/bridle:stale-rules` command.

Read-only by default. Any writes (archives, inbox candidates, state updates) happen through human gates.

## Steps

### 1. Preflight

- If `harness/` does not exist → suggest `/bridle:bootstrap` and stop.
- If `harness/state/CODEBASE_STATE.md` is missing → suggest `/bridle:bootstrap` to initialize state, or run a stripped-down initialization first.

### 2. Pruning flywheel — corpus vs. codebase

For every file in the corpus (`principles/`, `idioms/<stack>/`, `domain/`, `process/`):

1. Read the file. Identify the prohibited / required patterns it states.
2. Sample-grep the codebase for distinctive phrases or pattern signatures.
3. Classify:
   - **factually wrong** — the rule states something the code contradicts directly.
   - **aspirationally stale** — the rule states an aspiration the codebase has moved away from.
   - **domain stale** — domain-specific rule whose business has changed (requires human gate).
   - **process stale** — describes a workflow no longer followed.
   - **fresh** — applies, evidence found in the codebase.

Skip principles for staleness checks — they are root nodes and rarely stale. Audit principles for *internal consistency* instead (do any two contradict?).

For each non-fresh classification, propose:
- **Update** — refresh the file's wording.
- **Archive** — move to `harness/archive/<layer>/<file>` with an `archived_at` header.
- **Keep with note** — flag in `state/CODEBASE_STATE.md` that this file has weak evidence.

### 3. Learning flywheel — codebase vs. corpus

Walk recent git history (last 50 commits by default) and the current diff. Look for patterns the corpus does not yet cover:

- **Recurring fixes** — multiple `fix:` commits touching similar concerns.
- **Recurring refactors** — repeated transformations of the same shape.
- **Reverts** — clusters of `revert:` commits in one area.
- **Review keywords** — commit bodies mentioning "review", "feedback", "rejected", "rework".

For each cluster, check the corpus: is the lesson encoded? If not, this is a candidate.

For each candidate, draft an inbox entry (read-only — present to the user before writing):

```markdown
---
captured_at: <ISO datetime>
captured_by: /bridle:audit
confidence: <high (3+ commits) | medium (2 commits) | low (1 commit)>
suggested_layer: <principles | idioms | domain | process>
---

# <one-line title>

## Pattern
<what kept happening>

## Evidence
<commits: SHA + subject>

## Suggested rule
<extension of existing rule, or new rule>
```

### 4. Sensors

Run the audit-phase sensors per `harness/process/sensors.md`:

- **drift** — fresh pass over the full codebase, not just the diff.
- **coverage** — refresh per region; propose `state/CODEBASE_STATE.md` updates.
- **risk-fingerprint** — recompute complexity + coupling + coverage; propose `state/risk-fingerprints.md` updates.
- **traffic-topology** — refresh churn + recency; propose `state/traffic-topology.md` updates.

All state updates go through the scaffolding safety contract: propose a diff, user accepts or edits.

### 5. Aggregate and report

```
## Audit report — <today's date>

### Pruning candidates (X)

| File | Classification | Suggested action |
|---|---|---|
| `harness/idioms/<stack>/X.md` | aspirationally stale | archive |
| ... | ... | ... |

### Learning candidates (Y)

| Suggested layer | Title | Confidence |
|---|---|---|
| idioms/<stack> | <pattern> | high |
| ... | ... | ... |

### State updates proposed
<diffs per state file>

### Summary
- Pruning: <X> candidates (<n> high-confidence archives)
- Learning: <Y> candidates (<n> high-confidence promotions)
- Coverage delta vs last audit: <stats>
- Risk hotspots: <top 3 regions>
```

### 6. Human gates

Walk the user through each candidate one at a time:

- **Pruning archive** — show the file content + classification reasoning. User: archive / update / keep.
- **Learning capture** — show the inbox draft. User: write to `learning/inbox/` for later synthesis / reject (record reasoning).

Archive writes: move file to `harness/archive/<layer>/<YYYY-MM-DD>-<original-name>.md` with an `archived_at` frontmatter header inserted. Original file removed from the layer.

Inbox writes: append to `harness/learning/inbox/<YYYY-MM-DD>-<slug>.md`.

State writes: per the scaffolding contract — diff, ask, never overwrite silently.

### 7. Reload prompt

If any archives happened (corpus writes affect ambient context — locked #15):

> Audit is complete. <N> rules archived. Run `/clear` and re-prompt to drop them from ambient context.

If only inbox or state writes happened (no archives):

> Audit is complete. <N> learning candidates captured to `harness/learning/inbox/`. No reload needed — inbox and state are not ambient. Run `/bridle:synthesize` to promote inbox items when ready.

## Rules

- Read-only by default. All writes are explicitly user-gated.
- One candidate at a time during the gate flow. No bulk-archive or bulk-promote.
- An archived file keeps git history via the `archive/` directory — preferred over delete.
- Do not propose archives for corpus files updated in the last 30 days (too soon to be stale).
- Do not propose promotions whose confidence is `low` unless the user opts in. Noise hurts the flywheel more than missing one signal.

## When this fires

Discipline cadence — periodically (monthly is a good starting cadence), or after a significant burst of work. Also useful before a release as a "harness health check".
