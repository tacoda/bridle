# Verification

The phase where claims are paired with evidence before commit.

## Entry condition

The implementation phase gate has passed. There is a working change in the working tree. The agent or user has signaled "ready to commit".

## IRON LAW

**NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE.**

If you have not run the verification command in this turn, you cannot claim it passes. "Should pass" / "I think it works" / "the linter looked happy earlier" are not evidence. Skip any step → you are guessing, not verifying.

The verification phase exists to make this IRON LAW operable.

## Activities

### 1. Run /bridle:verify

`/bridle:verify` runs every verification sensor (see Sensors). It also reads the diff and proposes updates to `state/` for any code regions the diff touched.

The agent invokes this command, then reads its full output — not the summary. Stale evidence is not evidence.

### 2. Self-review on the diff

A second pass. The agent reviews its own diff for:

- Adherence to the approved plan.
- Adherence to the loaded principles, idioms, domain invariants.
- Surface-level smells the sensors missed (dead code, misleading names, missing edge cases).
- IRON LAW violations.

Self-review is a separate activity from running sensors. Sensors verify mechanically; self-review verifies semantically.

### 3. Confirm or fix

- **Sensors pass + review clean** → proceed to the gate.
- **Sensors fail** → return to the implementation phase. Do not "fix forward" inside verification.
- **Review surfaces issues** → return to implementation. Verification is not the place to write new code.

### 4. State updates

Where `/bridle:verify` proposed state-layer diffs, the user reviews and accepts or edits per the scaffolding safety contract. State updates land in this phase, not after the commit.

### 5. Respond to review (when a PR exists)

When PR comments arrive, walk through them. For each comment:

- Propose a fix.
- Apply with confirmation.
- Mark the thread resolved when the fix lands.

Re-run `/bridle:verify` after each comment-driven change. Past verification does not carry forward across edits.

## Sensors

Verification sensors gate the commit:

| Sensor | What it proves |
|---|---|
| Lint | Surface-level style and pattern violations are clean. |
| Type-check | Signatures and contracts are consistent. |
| Test runner | All tests pass; 0 failures. |
| Build | The change compiles / packages. |
| Drift | No loaded rule is violated by the diff. |
| State proposal | Sensors that update state produced their diff for human review. |
| Commit-message | The proposed commit message is conventional and free of AI attribution. |

Full contracts (triggers, inputs, exit conditions, outputs, state writes) live in [sensors.md](sensors.md).

A sensor that *runs* and *exits successfully* is evidence. A sensor that was run before any edit since is **stale evidence** and does not count.

## Claim → required evidence

| Claim | Required evidence |
|---|---|
| Tests pass | Test runner exits 0, 0 failures, fresh this turn |
| Linter clean | Lint exits 0, 0 errors, fresh this turn |
| Build succeeds | Build exits 0, fresh this turn |
| Bug fixed | The original-symptom test passes (and previously failed) |
| Regression test works | RED → GREEN cycle observed in this turn |
| Subagent completed | `git diff` shows the changes — not the agent's self-report |
| Requirements met | Line-by-line walk through the spec or plan |

## Gate condition

To exit verification:

1. Every applicable sensor exited successfully **in this turn**.
2. Self-review surfaced no issues, or issues were addressed and sensors re-run.
3. State-layer diffs proposed by `/bridle:verify` were accepted or edited.

Only then: proceed to release.

## Artifacts

| Kind | Location |
|---|---|
| State updates | `harness/state/CODEBASE_STATE.md`, `harness/state/migrations/active/...` |
| PR review responses | Comments on the PR |

## Anti-patterns

- **Stale evidence.** A test run from before the last edit does not count.
- **Partial evidence.** Linter clean does not imply tests pass.
- **Inferred evidence.** "The change looks small, so the build is fine" is a guess.
- **Self-reported subagent success.** Check the diff yourself.
- **Verifying with the same tool the agent wrote.** If the agent generated the test *and* claimed it passes without running it, both halves are unverified.
