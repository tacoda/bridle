---
description: Verify the current diff — run sensors per harness/process/sensors.md and propose state updates
---

The **verification-gate lifecycle command**. Run before committing.

## IRON LAW

**NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE.**

If you have not run a sensor in this turn, you cannot claim it passes. Past evidence is stale. See `harness/process/verification.md`.

## Steps

### 1. Run mechanical sensors

Per `harness/process/sensors.md`, run the verification-phase sensors. Read each sensor's tool command from `harness/state/CODEBASE_STATE.md`:

| Sensor | Tool command location |
|---|---|
| lint | `CODEBASE_STATE.md` → `commands.lint` |
| type-check | `CODEBASE_STATE.md` → `commands.type_check` |
| test | `CODEBASE_STATE.md` → `commands.test` |
| build | `CODEBASE_STATE.md` → `commands.build` |
| drift | (run drift sensor over the current diff) |
| commit-message | (validate against the proposed commit message, if one is staged) |

Run independent sensors in parallel. Read full output, not summaries. Exit code 0 = pass; otherwise = fail.

### 2. Spawn review agents (when present)

If `.claude/agents/review-functional.md` and `.claude/agents/review-security.md` exist in the consumer's repo, spawn them in parallel on the current diff. These are semantic complements to the mechanical sensors.

If an agent is not present, skip it and note "skipped" in the report.

### 3. Combine findings

Merge sensor failures and agent findings into a single ordered list, grouped by severity:

- **blocker** — IRON LAW violations, sensor exit non-zero.
- **major** — GOLDEN RULE deviations, agent findings marked major.
- **minor** — agent findings marked minor.

Deduplicate findings raised by multiple agents.

### 4. Propose state-layer updates

For each touched region (per the diff), propose updates to `harness/state/CODEBASE_STATE.md`:

- Coverage delta (from the coverage sensor, if it ran).
- Idiom mismatch resolved (if drift was clean where it had previously failed).
- Last-reconciled date for the region updated to today.

If an active migration in `harness/state/migrations/active/` was advanced by the diff, propose the corresponding migration record update.

Present each proposed state update as a diff. **Do not write — ask the user to accept or edit per the scaffolding safety contract.**

### 5. Report

```
## Verification

| Sensor | Status |
|---|---|
| lint | pass/fail |
| type-check | pass/fail/(skipped) |
| test | pass/fail |
| build | pass/fail |
| drift | pass/fail |
| commit-message | pass/fail/(deferred) |
| review-functional | <findings count> / (skipped) |
| review-security | <findings count> / (skipped) |

### Findings
<numbered list, grouped by severity>

### State updates proposed
<diff per file>

### Verdict
<one of: ship / fix blockers first / discuss>
```

## Rules

- Read-only on code. Only `harness/state/*` may receive *proposed* writes — never silently overwrite.
- If `harness/state/CODEBASE_STATE.md` does not exist → run with what is available and recommend `/bridle:bootstrap` to initialize state.
- Stale evidence does not count. Re-run sensors if any edit has happened since their last run.
- Do not synthesize a "fix" — surface findings; the user decides.

## When this fires

Called as the gate of `harness/process/verification.md`. Re-run after any edit. Past verification does not carry forward across edits.
