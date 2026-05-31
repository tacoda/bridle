---
description: Promote learning-inbox items into the right corpus layer, human-gated per item
argument-hint: "[inbox file path, defaults to walking all]"
---

Walk `harness/learning/inbox/`, promote (or reject) each candidate into the right corpus layer.

This is **step 4 of the Learning flywheel**:

> agent → `learning/inbox/<file>` → `/bridle:synthesize` → corpus layer

Each promotion writes to ambient corpus content. Per locked decision #15, this command **ends with a reload prompt** on any promotion.

## Steps

### 1. Preflight

- If `harness/` does not exist → suggest `/bridle:bootstrap`.
- If `harness/learning/inbox/` is empty → tell the user; nothing to synthesize. Suggest `/bridle:audit` if they want to surface candidates first.

### 2. List candidates

If `$ARGUMENTS` names a specific inbox file, work on that one. Otherwise list all inbox files sorted by `captured_at` (oldest first).

Surface the frontmatter (`captured_at`, `confidence`, `suggested_layer`) and the title per item.

### 3. Walk each candidate

For each inbox file, present:

```
## Inbox item: <file>

**Captured:** <captured_at>
**Confidence:** <high | medium | low>
**Suggested layer:** <principles | idioms | domain | process>

<file body>

### Options
- **promote** — write to the suggested layer
- **promote to <other-layer>** — re-classify and write
- **edit-then-promote** — refine the candidate before promotion
- **reject** — record reasoning, move to `rejected/`
- **defer** — leave in inbox, skip for now
```

### 4. Promotion

For each candidate the user promotes:

1. Choose the target file in the suggested layer:
   - `principles/<existing-or-new>.md`
   - `idioms/<stack>/<existing-or-new>.md`
   - `domain/<existing-or-new>.md`
   - `process/<phase>.md`
2. If the target file exists → propose the insertion as a diff. User accepts or edits.
3. If the target file does not exist → propose creating it with the new content.
4. Write the promotion per the scaffolding safety contract.
5. Move the inbox file to `harness/learning/promoted/<original-name>.md` with a `promoted_at` header added.

For idiom promotions, ensure the new content ends with a `**Traces to:**` footer pointing at the principle it instantiates. If the user did not specify a trace, ask.

### 5. Rejection

For each candidate the user rejects:

1. Ask for one-sentence reasoning.
2. Move the inbox file to `harness/learning/rejected/<original-name>.md` with `rejected_at` and `reason:` headers added.

### 6. Report

End with a summary table:

| Inbox file | Action | Target | Reason |
|---|---|---|---|
| `2026-05-30-expand-contract.md` | promoted | `idioms/php-laravel/migrations.md` | — |
| `2026-05-29-too-many-services.md` | rejected | — | "specific to one feature, not a pattern" |
| `2026-05-28-orient-cadence.md` | deferred | — | "needs more evidence" |

### 7. Reload prompt

If any promotions happened (corpus writes — locked #15):

> Synthesize is complete. <N> items promoted to the corpus. Run `/clear` and re-prompt to load the updated corpus into ambient context.

If only rejections / deferrals happened:

> Synthesize is complete. No promotions. No reload needed.

## Rules

- One candidate at a time. No bulk promotion.
- Promotions follow the scaffolding safety contract — diff, ask, never silently overwrite.
- Idiom promotions must declare a `Traces to:` principle. Ask if the user did not specify.
- Rejections capture reasoning — a rejected candidate without a reason is incomplete.
- Inbox items never delete — they go to `promoted/` or `rejected/`. Both are part of the audit trail.

## When this fires

Run after `/bridle:learn` (during regular work) has accumulated candidates, or after `/bridle:audit` (discipline) has captured Learning-flywheel candidates. A common cadence: weekly review of the inbox.
