---
description: Post-verification review — spawn review agents, check spec adherence, resolve findings before release
argument-hint: "[spec path, defaults to most recent in docs/specs/]"
---

The **review lifecycle command**. Run after `/bridle:verify` passes. Confirms the diff is mechanically correct *and* the right code.

Verification is mechanical; review is semantic. Both gates must pass before release.

## Steps

### 1. Locate the spec

If `$ARGUMENTS` names a spec file path, use that. Otherwise read the most recent file in `docs/specs/` (by `created_at`).

If no spec exists → review needs one to check acceptance criteria against. Suggest `/bridle:spec` and stop.

Note the spec's `tracker_card` field if present — every artifact this phase produces links back to that card.

### 2. Spawn review agents

Spawn every agent matching `.claude/agents/review-*.md` in parallel on the current diff. The default v1 → v2 set is `review-functional` and `review-security`; consumers may add more (`review-performance`, `review-accessibility`, project-specific reviewers).

Each agent returns numbered findings graded:
- **blocker** — must be fixed before release.
- **major** — fix in this PR, or open a follow-up tracker card.
- **minor** — defer or fix; user decides.

If no `review-*.md` agents exist, note "no review agents configured" in the report and proceed to the spec-adherence check.

### 3. Check spec adherence

Walk through the spec's `## Acceptance criteria`. For each:

- Is it met by the diff?
- Is there evidence (a test, an output, a manual verification)?

A criterion not met is a **blocker**, regardless of how clean the sensors are.

### 4. Combine findings

| Severity | Source | Finding | Action |
|---|---|---|---|
| blocker | review-security | <description> | fix or justify |
| blocker | spec adherence | criterion 3 not met | fix |
| major | review-functional | <description> | fix or follow-up |
| minor | review-functional | <description> | defer |

### 5. Resolve

For each finding:
- **blocker** → return to implementation. Re-run `/bridle:verify` after fix (locked: fresh evidence per turn).
- **major** → fix in this PR, or open a follow-up tracker card and link it from the spec.
- **minor** → defer or fix; user decides.

### 6. Report

```
## Review summary

| Severity | Count | Status |
|---|---|---|
| blocker | <n> | <resolved/open> |
| major | <n> | <resolved/deferred> |
| minor | <n> | <resolved/deferred> |

### Acceptance criteria
- [x] criterion 1
- [x] criterion 2
- [ ] criterion 3 (deferred — follow-up <CARD-789>)

### Verdict
<one of: approved / fix blockers / discuss>
```

## Rules

- Re-running `/bridle:verify` is required after any code change during review (locked: fresh evidence per turn).
- Acceptance criteria are non-negotiable. A criterion not met blocks release, regardless of how clean the sensors are.
- Major findings that defer must have a follow-up tracker card linked. Otherwise they become forgotten technical debt.
- If a tracker card was provided in the spec, link follow-up cards as related to it.

## When this fires

Between verification and release. Verification proves mechanical correctness; review proves semantic correctness. Both gates pass → proceed to `/bridle:learn` and commit.
