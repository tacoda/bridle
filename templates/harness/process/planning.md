# Planning

The phase that turns intent into an approved plan, before code is written.

## Entry condition

A task is named — a feature, bug, refactor, or follow-up. The task has a champion (the user) and a destination (a branch, a worktree, a PR).

## Activities

### 1. Session hygiene

Long sessions drift. Before starting fresh work, check whether the current session is the right home for it.

- **Corrected twice on the same thing** → `/clear` and re-prompt with the lesson built in. A third correction means the context is fighting you.
- **Direction has changed** (different feature, different intent) → `/clear`.
- **Session past ~45 minutes of active work** → `/compact`.
- **Three concurrent worktrees** is a soft ceiling. Beyond that, attention divides faster than parallelism saves time.

If a discovery from this session is worth keeping, write it to a corpus file or `harness/learning/inbox/` *before* clearing.

### 2. Orient

Run `/bridle:orient`. It identifies the touched region, lazy-loads matching idioms, surfaces ambient invariants and open `state/` notes for the region. The agent reads what applies before reading anything else.

### 3. Frame the work

Pick the right entry artifact for the task's shape:

| Task shape | Entry artifact | Saved to |
|---|---|---|
| Rough idea, scope unclear | Spec | `docs/specs/YYYY-MM-DD-<topic>.md` |
| Proposal needing feedback before commitment | RFC | `docs/rfcs/NNNN-<slug>.md` |
| Decision already taken, needs recording | ADR | `docs/adrs/NNNN-<slug>.md` |
| Security-relevant feature | Threat model | `docs/threats/<feature>.md` |
| Bug | Reproduction + failing test plan | inline in plan |
| Refactor | Catalog of small steps with tests-after-each | inline in plan |
| Performance work | Baseline + hypothesis + measurement plan | inline in plan |

### 4. Worktree setup (when parallelizing)

If the task is parallel work, set up a worktree. Run independent tasks in separate `git worktree`s with separate Claude sessions. Do not interleave two features in one session — cross-talk costs more than the worktree setup.

### 5. Onboarding (when applicable)

If a new contributor is starting, walk them through layout, conventions, and a trivial first change. The first PR's job is to prove the loop works, not to deliver value.

### 6. Write the plan

The plan is a numbered list of steps with verifiable success criteria per step. Strong success criteria let the agent loop independently; weak criteria ("make it work") require constant clarification.

Plan saved to `docs/plans/YYYY-MM-DD-<topic>.md`. If the plan has 3+ tasks, the implementation phase will dispatch each via the subagent-per-task pattern.

## Sensors

Planning runs read-only sensors:

- **State-region sensor** — reads `state/CODEBASE_STATE.md` to surface what is known about the touched region (idioms loaded, coverage, active migrations).
- **Drift sensor (preview)** — flags discrepancies between corpus claims and codebase for the region. Findings inform the plan; they do not block it.

No verification sensors run here — there is no code yet.

## Gate condition

An approved plan exists. "Approved" means the user has read it and either accepted it, edited it, or specified changes that have been folded in. Plans the user has not seen are not approved.

In paired mode this gate is explicit. In solo mode the agent stops at this gate only if the plan has non-trivial consequences and no clear winner. In autopilot mode the agent records the planning decision in the assumption log and proceeds.

## Artifacts

| Kind | Location |
|---|---|
| Spec | `docs/specs/YYYY-MM-DD-<topic>.md` |
| RFC | `docs/rfcs/NNNN-<slug>.md` |
| ADR | `docs/adrs/NNNN-<slug>.md` |
| Threat model | `docs/threats/<feature>.md` |
| Plan | `docs/plans/YYYY-MM-DD-<topic>.md` |

## Anti-patterns

- Starting to write code before a plan exists.
- A plan with steps whose success cannot be verified.
- Bringing yesterday's exploration into today's task instead of `/clear`-ing.
- One mega-session that touches five features.
- Producing an ADR for a decision still being debated — use an RFC.
