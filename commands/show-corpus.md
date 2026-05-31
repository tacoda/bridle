---
description: List the corpus by layer with file counts, last-modified dates, and inbox depth
---

List the corpus in this project's harness. Read-only.

## Steps

### 1. Preflight

- If `harness/` does not exist → suggest `/bridle:bootstrap` and stop.

### 2. Walk each layer

For each of `principles/`, `idioms/<stack>/` (per stack), `domain/`, `state/`, `process/`, `learning/`, `archive/`:

- List the `.md` files (excluding the layer's `README.md` for per-layer counts).
- For each file:
  - **Filename**
  - **Description** — first heading or `description:` from frontmatter.
  - **Last modified** — `git log -1 --format=%ar -- <file>` (e.g., `3 weeks ago`).
- For `learning/`, count items per subdirectory (`inbox/`, `promoted/`, `rejected/`).

### 3. Render

```
# Corpus — <today's date>

## principles/ (5 files)

| File | Description | Last modified |
|---|---|---|
| SOLID.md | Five class- and module-level design principles | <date> |
| coupling-cohesion.md | Constantine's forces | <date> |
| ... | ... | ... |

## idioms/ (<N> files across <M> stacks)

### claude-code/ (<N> files)

| File | Description | Last modified |
|---|---|---|
| ... | ... | ... |

## domain/ (<N> files)

(empty) — or —

| File | Description | Last modified |
|---|---|---|
| ... | ... | ... |

## state/ (<N> files; <K> active migrations)

| File | Description | Last reconciled |
|---|---|---|
| CODEBASE_STATE.md | Empirical activation map | <date> |
| ... | ... | ... |

## process/ (6 files — 4 phases + modes + sensors)

| File | Description | Last modified |
|---|---|---|
| planning.md | Planning phase | <date> |
| ... | ... | ... |

## learning/

| Subdir | Count |
|---|---|
| inbox/ | <N> candidates pending `/bridle:synthesize` |
| promoted/ | <N> historical |
| rejected/ | <N> historical |

## archive/ (<N> archived items)

| File | Reason | Archived |
|---|---|---|
| ... | ... | ... |
```

### 4. Summary

After the layer tables:

- Total corpus files
- Stale candidates (files unchanged 365+ days)
- Active migrations
- Inbox depth (count of items in `learning/inbox/`)
- Suggested next action: `/bridle:audit` if stale candidates or inbox depth > 5; `/bridle:harness-health` for a deeper check.

## Rules

- Read-only.
- Skip the `README.md` in each layer when counting per-layer files — it is the layer's docs, not corpus content.
- Truncate filenames over 40 chars in the table.
