---
description: Read or set the bridle pacing mode (paired, solo, or autopilot)
argument-hint: "[paired|solo|autopilot]"
---

Read or set the pacing mode by editing `harness/process/modes.md`.

With no argument, print the current mode. With `paired`, `solo`, or `autopilot`, update the file and confirm.

## Steps

1. **Resolve the file.** Look for `harness/process/modes.md`.
   - If `harness/` does not exist → suggest `/bridle:bootstrap` and stop.
   - If the file is missing but `harness/process/` exists → scaffold from `${CLAUDE_PLUGIN_ROOT}/templates/harness/process/modes.md` and confirm at the paired default.

2. **Parse `$ARGUMENTS`:**
   - Empty → read the file, find the `**Active mode: <X>**` line, print the current mode.
   - `paired`, `solo`, or `autopilot` → swap the `**Active mode: <X>**` line to the chosen value. Use exact-string replacement; do not rewrite the rest of the file.
   - Anything else → print valid options (`paired`, `solo`, `autopilot`) and stop.

3. **Confirm the change.** Print:
   - Before / after of the changed line.
   - One-sentence reminder of what changes:
     - **paired** — agent asks for feedback at every phase boundary.
     - **solo** — agent iterates without asking; stops and reports if anything is unclear.
     - **autopilot** — agent runs end-to-end without asking; logs assumptions; user reviews at the end.
   - Note that mode is per-project and version-controlled with `harness/process/modes.md`.

## Rules

- Mode lives in the consumer's project, not in the plugin. Do not write outside `harness/process/modes.md`.
- This command edits exactly one line. If the file's structure has been edited by the user, preserve everything else.
- Paired is the default; the file ships with paired set.
- No mode bypasses the scaffolding safety contract, and no mode auto-publishes commits or pushes — those stay user-driven.
- Mode changes do **not** require a reload prompt — the mode line is consulted fresh by `/bridle:orient` at planning entry, not ambient.
