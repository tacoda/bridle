---
description: Start a task — create or fetch the spec with explicit acceptance criteria
argument-hint: "[tracker card ID/URL, or a short task description]"
---

The **spec lifecycle command**. The first command in any task. Produces `docs/specs/YYYY-MM-DD-<topic>.md` with explicit acceptance criteria.

## Steps

### 1. Source the spec

If `$ARGUMENTS` looks like a tracker card identifier (Jira key like `PROJ-123`, Linear URL, GitHub issue URL, Asana task ID):

- Detect the tracker from the format.
- Fetch via the corresponding MCP server (Atlassian / Linear / GitHub / Asana).
- Read title, description, acceptance criteria, labels.

If `$ARGUMENTS` is a short task description (or empty):

- If empty, ask: "What's the task? Provide either a tracker card or a one-sentence description."
- Use the description as the spec's intent.

### 2. Confirm acceptance criteria

If the tracker card includes AC, surface them and ask: "Are these acceptance criteria complete and testable?"

If AC are missing or weak ("works", "is good"), prompt the user to author them. Each must be:

- **Observable** — describable as a yes/no check on output, behavior, or artifact.
- **Independent** — does not depend on the resolution of another criterion.
- **Bounded** — clear what is in scope and what is not.

If the user cannot articulate AC, **stop**. A spec without AC is not a spec — per the IRON LAW in `harness/process/spec.md`.

### 3. Author non-goals and open questions

Ask:

- What is *not* in scope?
- What questions are still open that planning will need to resolve?

These do not block the spec; they document the contour of the work.

### 4. Write the spec

Save to `docs/specs/YYYY-MM-DD-<topic>.md` (kebab-case topic slug):

```markdown
---
created_at: <ISO datetime>
tracker_card: <ID or URL, if any>
status: approved
---

# <Title>

## Intent
<One-sentence statement of what to do and why.>

## Acceptance criteria
1. <criterion>
2. <criterion>

## Non-goals
<What is explicitly out of scope.>

## Open questions
<Questions resolved during spec authoring, with answers — or left explicit for planning.>
```

### 5. Confirm and hand off

Show the user the spec path. State: "Spec approved. Move to planning with `/bridle:orient`."

## Rules

- Refuse to proceed without explicit acceptance criteria.
- Do not invent acceptance criteria the user has not approved.
- If a tracker card is provided but unreachable (MCP not configured, network failure), fall back to asking the user to copy-paste the card's contents.
- Read-only on the tracker. The spec file is the local source of truth; do not edit the tracker card unless the user explicitly asks.

## When this fires

The first command in any task. Precedes `/bridle:orient` (planning entry). If a downstream lifecycle command runs without a spec, it should redirect here.
