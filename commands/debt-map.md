---
description: Heatmap of which regions carry the most corpus debt — drift, low coverage, high risk, churn
---

Build a debt heatmap by region, sourced from State and a fresh drift pass. Read-only.

## Steps

### 1. Preflight

- If `harness/state/CODEBASE_STATE.md` does not exist → run `/bridle:bootstrap` or `/bridle:audit` first.

### 2. Identify regions

Read regions from `harness/state/CODEBASE_STATE.md`. Each region is a top-level source directory with declared idioms and coverage.

### 3. Gather signals per region

For each region:

- **Drift count** — IRON LAW + GOLDEN RULE violations from a fresh drift pass (see `harness/process/sensors.md` → drift).
- **Coverage** — % from `state/CODEBASE_STATE.md`.
- **Risk fingerprint** — from `state/risk-fingerprints.md`.
- **Churn signal** — from `state/traffic-topology.md`.
- **Active migrations affecting the region** — from `state/migrations/active/`.

### 4. Build the matrix

```
| Region | IRON | GOLDEN | Coverage | Risk | Churn (30d) | Migrations | Debt score |
|---|---|---|---|---|---|---|---|
| `src/auth/` | 2 | 5 | 64% | high | 18 commits | 1 | 14 |
| `src/billing/` | 0 | 1 | 89% | low | 3 commits | 0 | 1 |
| ... | | | | | | | |
```

Debt score = IRON × 5 + GOLDEN × 1 + (100 − coverage) × 0.1 + risk_weight + churn / 5.

### 5. Surface top pressure points

The top three regions by debt score. For each, name the dominant signal (IRON-heavy, GOLDEN-heavy, coverage-poor, etc.) and a one-sentence "first move" suggestion.

### 6. Recommend

End with a numbered list of suggested next commands:
1. `/bridle:check-drift` against the top region.
2. `/bridle:audit` if drift is high *and* coverage is low (corpus may be stale).
3. Manual refactor session for high-risk + high-churn regions.

## Rules

- Read-only.
- Cap the matrix at 15 regions; group the rest under "other".
- If a region has zero declared idioms, flag it explicitly — no debt is measurable without rules to check against.
