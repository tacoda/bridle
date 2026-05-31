---
description: Scaffold the bridle harness into the current project (v2 rewrite pending)
argument-hint: "[target directory, defaults to current working directory]"
---

# /bridle:generate-harness — offline pending v2 rewrite

This command is **temporarily offline** while bridle's 2.0 redesign is in progress.

- The v1 template tree has moved to `templates/v1-archive/` (reference only).
- The v2 scaffolder is being built in Phase 4 of `2.0-PLAN.md`.
- **Do not scaffold from the archive** — the layout, vocabulary, and command surface are all changing.

## When invoked

Report this status to the user and stop. Do not read template files. Do not write any files. Do not infer placeholder values.

Surface these next steps to the user:

- **Setting up a fresh project?** Either wait for `2.0-redesign` to merge, or check out the `1.3.0` release of bridle and use that.
- **Upgrading a v1.x install?** `/bridle:migrate` (Phase 8) will be the supported path. Until then, no automatic upgrade exists.

That is the entire behavior of this command until the Phase 4 rewrite lands.
