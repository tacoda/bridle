---
description: Health dashboard — corpus freshness, layer balance, flywheel cadence, inbox backlog, internal consistency
---

Produce a single-page health report for the v2 harness. Read-only.

## Steps

### 1. Preflight

- If `harness/` does not exist → suggest `/bridle:bootstrap` and stop.

### 2. Corpus freshness

For each layer (`principles/`, `idioms/`, `domain/`, `state/`, `process/`):

- Total files (excluding READMEs).
- Files updated within 30 / 90 / 365 days.
- Files unchanged for 365+ days.

### 3. Layer balance

| Layer | File count | Fresh (<90d) | Stale (>365d) |
|---|---|---|---|
| principles/ | 5 | 5 | 0 |
| idioms/ | <N> | <X> | <Y> |
| domain/ | <N> | <X> | <Y> |
| state/ | <N> | <X> | <Y> |
| process/ | 6 | 6 | 0 |

Flag imbalances:
- Zero idioms → bootstrap incomplete or no stack detected.
- Zero domain → no business rules captured (acceptable in a fresh install).
- State files unchanged 90+ days → state-region sensor may not be running.

### 4. Flywheel cadence

- **Inbox backlog** — items in `harness/learning/inbox/`. If > 5, the Learning flywheel is stalling.
- **Promoted in last 30 days** — files in `learning/promoted/` with `promoted_at` in the last 30 days.
- **Archived in last 30 days** — files in `archive/` with `archived_at` in the last 30 days.
- **Days since last `/bridle:audit`** — proxy: oldest reconcile date among state files.

### 5. Internal consistency

For each corpus file:
- Does frontmatter parse?
- For idiom files, is a `Traces to:` footer present?
- Do any two files contradict each other on a known axis? Flag for human review — do not auto-resolve.

For state files: check that referenced regions exist on disk.

### 6. Render the dashboard

```
Harness Health — <date>
========================
Corpus:       N total / X fresh (<90d) / Y stale (>365d)
By layer:     principles <a> · idioms <b> · domain <c> · state <d> · process <e>
Flywheel:     inbox <I> / promoted (30d) <P> / archived (30d) <A>
Last audit:   <D> days ago
Consistency:  ✓ all parse / W warnings (list)

Status: 🟢 healthy / 🟡 attention needed / 🔴 stale
```

Status thresholds:
- 🟢 — no warnings, inbox ≤ 5, last audit <60 days, no stale files.
- 🟡 — any warning, OR inbox 6–15, OR last audit 60–180 days, OR 1–3 stale files.
- 🔴 — multiple warnings, OR inbox >15, OR last audit >180 days, OR 4+ stale files.

### 7. Recommend

End with a numbered list of suggested next commands:
1. `/bridle:audit` (if inbox is deep or last audit is old).
2. `/bridle:synthesize` (if inbox has items but audit is not yet needed).
3. `/bridle:show-corpus` (for a layer-by-layer view).

## Rules

- Read-only. No edits.
- Don't run the review agents — that is `/bridle:verify`. This is meta-state about the harness itself.
