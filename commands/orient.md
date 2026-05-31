---
description: Orient to the current task — identify region, lazy-load matching idioms, surface state and invariants
argument-hint: "[task description, defaults to inferring from the conversation]"
---

Orient the agent at the start of a task. The **planning-entry lifecycle command**.

This command does four things:

1. Identify the **region** the task touches.
2. Lazy-load the matching `harness/idioms/<stack>/` folder, if not already loaded.
3. Surface ambient invariants — principles, domain rules, modes — that apply.
4. Run the **state-region** sensor: read `harness/state/CODEBASE_STATE.md` and `harness/state/migrations/active/` for what is known about the region.

## Steps

### 0. Confirm a spec exists

Find the most recent file under `docs/specs/`. If none exists → redirect to `/bridle:spec`; do not proceed.

Read the spec's `tracker_card` field (if any). Carry it forward — every artifact produced from this orientation onward references it.

### 1. Identify the region

If `$ARGUMENTS` describes the task, use that. Otherwise use the spec's title / intent to infer. The region is a set of file paths or a logical area — "the auth middleware", "the order checkout flow", "the migrations directory".

For each candidate path, find the matching `harness/idioms/<stack>/` folder by reading the stack registry in `harness/state/CODEBASE_STATE.md`. If multiple stacks apply (a polyglot repo), load all relevant idiom folders.

### 2. Lazy-load idioms

Read every `.md` file under the matching `harness/idioms/<stack>/` folder(s). Surface a one-line summary per idiom and call out any IRON LAWs that apply to the region.

### 3. Surface invariants

From `harness/principles/`, list any principle whose IRON LAW could apply to this task.

From `harness/domain/`, list any invariant relevant to the region. (If `domain/` is empty, say so.)

State the active pacing mode (paired/solo/autopilot) from `harness/process/modes.md` so the agent paces correctly.

### 4. State-region sensor

Read `harness/state/CODEBASE_STATE.md` for the region:
- Which idioms are recorded as loaded.
- Coverage stats, if any.
- Last reconcile date.

Read `harness/state/migrations/active/` for any migration affecting this region.

### 5. Report

Surface all of this as a single "task orientation" report:

```
## Task orientation

**Region:** <paths>
**Idioms loaded:** <stack folders + key IRON LAWs>
**Principles in play:** <relevant principles>
**Domain invariants:** <relevant invariants, or "none">
**State for region:** coverage <pct>, last reconciled <date>, idiom mismatches <count>
**Active migrations:** <list, or "none">
**Mode:** <paired|solo|autopilot>
```

## Rules

- Read-only. `/bridle:orient` never writes.
- If `harness/` does not exist → tell the user to run `/bridle:generate-harness` (when available) or `/bridle:migrate`.
- If the region cannot be inferred and `$ARGUMENTS` is empty → ask: "What region or task should I orient to?"
- Do not load every file in the corpus — only what applies. The whole point is to *narrow* context, not flood it.

## When this fires

Called at the entry of `harness/process/planning.md`. Run once per task. If the task pivots to a different region mid-flight, re-run it.
