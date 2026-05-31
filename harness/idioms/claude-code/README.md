# Claude Code Idioms

Stack-specific patterns for authoring Claude Code plugins. This folder activates when working in `commands/`, `agents/`, or `templates/` of a Claude Code plugin project.

## What lives here

- `command-authoring.md` — how to write a `/<plugin>:<command>` slash command.
- `scaffolding-safety.md` — file-write discipline for commands that touch consumer projects.
- `plugin-corpus-separation.md` — the no-double-load invariant between plugin root and template surfaces.
- `security.md` — shell and filesystem hygiene specific to plugin-shipped commands.

## Activation

Lazy by region. Loads when the agent enters `commands/`, `agents/`, or `templates/` in a Claude Code plugin project.

## Authorship

Plugin authors plus accumulating Learning flywheel cycles. Add a file when a pattern crosses three Claude Code plugins or one painful bug.

## Traces to

The five files in `../../principles/`. Every idiom here ends with a `**Traces to:**` footer pointing at the principle it instantiates.
