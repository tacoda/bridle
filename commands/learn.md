---
description: Capture novel reasoning to harness/learning/inbox/ for later synthesis into the corpus
argument-hint: "[brief description of the lesson]"
---

Stage a learning candidate to the inbox. The **post-commit lifecycle command** and the entry point to the Learning flywheel.

`/bridle:learn` does **not** write to the corpus directly. It writes to `harness/learning/inbox/` only. Promotion happens later, via `/bridle:synthesize`.

## Steps

### 1. Restate the lesson

In one sentence, capture what was learned. If `$ARGUMENTS` is empty, ask: "What's the lesson?"

### 2. Classify

| Question | Answer determines |
|---|---|
| Is this universal, or stack-specific? | Suggested layer: `principles` vs `idioms` |
| Is this about business rules? | Suggested layer: `domain` |
| Is this about how we work? | Suggested layer: `process` |
| How confident? | `high` / `medium` / `low` |

### 3. Write the inbox candidate

Create `harness/learning/inbox/<YYYY-MM-DD>-<slug>.md`:

```markdown
---
captured_at: <ISO datetime>
captured_by: /bridle:learn
confidence: <high | medium | low>
suggested_layer: <principles | idioms | domain | process>
---

# <One-line title>

## What happened
<The situation. What the agent encountered that was not covered.>

## The judgment call
<What the agent decided, and why.>

## Suggested rule
<The pattern, if any, that should become a corpus entry.>
```

Slug is a kebab-case short form of the title (e.g., `expand-contract-for-not-null-columns`).

### 4. Confirm

Show the user the inbox file path and a one-line preview. **Do not write to any corpus layer.** Tell the user: "Captured to inbox. Run `/bridle:synthesize` to promote when ready."

## Rules

- One lesson per `/bridle:learn` invocation.
- Lessons describe *patterns*, not specific code defects. A specific bug → fix the code; only the *pattern* of bug becomes a learning.
- Inbox writes do **not** require a reload prompt — the inbox is not ambient. The reload happens at `/bridle:synthesize`, which writes to a corpus layer (per locked decision #15 in `2.0-PLAN.md`).

## When this fires

Called at the post-commit step of `harness/process/release.md`. If during the work the agent made a judgment call not covered by the corpus, run `/bridle:learn` to capture it.

If nothing novel surfaced, do not invent a lesson. An empty `/bridle:learn` invocation is allowed — the right response is "nothing to capture this commit."

## The Learning flywheel

Inbox → human gate → `/bridle:synthesize` → corpus layer. `/bridle:learn` is step 1. The flywheel does not turn until `/bridle:synthesize` runs.
