---
description: After meaningful edits, check the current diff against loaded principles, idioms, and domain invariants
---

Quick drift check during implementation. Compares the current diff against ambient corpus rules. Emits findings, does not block.

This is the **implementation-exit lifecycle command**. It is a sensor invocation, not a gate. `/bridle:verify` is the gate.

Folds in the boy-scout behavior of v1's `/touch-clean`: review the files in the diff, not the whole codebase.

## Steps

### 1. Detect the diff

```
git diff --name-only origin/$(git symbolic-ref refs/remotes/origin/HEAD | sed 's@^refs/remotes/origin/@@')...HEAD
```

Plus `git diff --name-only` for unstaged changes. The union is the touched set. Filter to files that still exist (skip deletions).

### 2. Run the drift sensor

For each touched file:

- Identify the matching `harness/idioms/<stack>/` folder.
- Check every loaded IRON LAW (principle, idiom, domain) against the file.
- Check every loaded GOLDEN RULE against the file.

### 3. Aggregate findings

Group by file:

```
### `path/to/file.ext`
- **IRON LAW violation**: <rule>, <reason>
- **GOLDEN RULE deviation**: <rule>, <reason>
- **smell**: <description>
```

### 4. Report

| Severity | Count |
|---|---|
| IRON LAW | <n> |
| GOLDEN RULE | <n> |
| smell | <n> |

If any IRON LAW violations are present, surface them prominently — they will block `/bridle:verify`. GOLDEN RULE deviations are warnings; the user decides whether to address them now or in a follow-up.

## Rules

- Read-only. `/bridle:check-drift` proposes nothing, edits nothing.
- Findings are signal, not commands. The user (or the next phase) decides what to act on.
- IRON LAW violations are blocking at the verification gate. The implementation phase exit gate (per `harness/process/implementation.md`) is "no IRON LAW violations".
- Stay scoped to the touched files. Do not propose findings on files not in the diff — that is gold-plating, not the boy-scout rule.
- If `harness/` does not exist → tell the user; nothing to check against.

## When this fires

Called at the exit of `harness/process/implementation.md`, after a meaningful chunk of work. Not after every single Edit — the agent decides what counts as "meaningful". A common rhythm: after each green in the TDD loop, after a refactor step, before transitioning to verification.
