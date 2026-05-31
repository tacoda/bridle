# Plugin / Corpus Separation

The plugin owns the engine that maintains the harness. The consumer owns the harness itself. These surfaces must not overlap.

## IRON LAW

**NO ARTIFACT BASENAME APPEARS IN BOTH PLUGIN ROOT AND CONSUMER TEMPLATE SURFACES.**

If the plugin ships `commands/foo.md` *and* `templates/.claude/commands/foo.md`, both load when the consumer installs the plugin and runs scaffolding. The consumer cannot cleanly override or version-control their copy. This is silent ambiguity — the worst kind.

## What goes where

- **Plugin root** (`commands/`, optional `agents/`) — meta-tools that *operate on* a corpus. `bootstrap`, `audit`, `synthesize`, `verify`, `review`, etc. These are invoked as `/<plugin>:<command>`; the consumer never edits them.
- **`templates/harness/`** — the corpus scaffold. Project-owned content, versioned alongside the consumer's code.
- **`templates/.claude/`** — runtime config the consumer wants. Minimal in v2; bootstrap creates it at install if needed.

## The test

Before shipping any new artifact, ask: *does the consumer need to edit this for their project?*

- **Yes** → `templates/`.
- **No** → plugin root.

If the answer is "both", split the artifact: the always-stable part lives in the plugin, the consumer-customizable part lives in templates.

## Anti-patterns

- A `commands/<name>.md` and `templates/.claude/commands/<name>.md` both shipping.
- Plugin code that reads from the consumer's `harness/` to generate plugin behavior — the plugin should be deterministic regardless of corpus state.
- Templates that reference plugin-internal paths.

**Traces to:** [Separation of Concerns](../../principles/separation-of-concerns.md) and [Information Hiding](../../principles/information-hiding.md).
