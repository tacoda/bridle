# Bridle Product Shape

What bridle is, what it ships, and what it explicitly does not do.

## IRON LAWS

**THE DELIVERABLE IS MARKDOWN AND JSON.** No language runtime ships to users. Bridle is text plus manifests. If a future feature would require Node, Python, or any other runtime in the user's hands, the feature is wrong.

**NO TEST SUITE.** Defects surface at install time. Reviews and self-review are the quality gate. A user who installs bridle and runs `/bridle:bootstrap` is the test runner.

## What bridle ships

- Slash commands in `commands/` — the meta-tools that operate on a corpus.
- Templates in `templates/harness/` — the corpus skeleton plus universal principles and process docs.
- v1 archive in `templates/v1-archive/` — read-only reference set used by `/bridle:migrate` to distinguish stock from customized.
- Plugin manifest in `.claude-plugin/plugin.json`.

## What bridle does not ship

- Code (any language).
- Tests.
- A package manager registry presence (bridle is distributed via a self-hosted plugin marketplace, separate repo).
- The consumer's `harness/` content. That's authored by the consumer or generated at install.

## GOLDEN RULES

- **Aim for templates and command markdown to carry the value.** There is no wrapper code.
- **Aim for self-contained commands.** A command should not require external state to behave correctly.

## Distribution

Bridle is installed via the marketplace:

```
/plugin marketplace add <marketplace-url>
/plugin install bridle@<marketplace>
```

The marketplace manifest points at an exact ref (branch + SHA) for releases. Floating refs in published versions are a bug.

## Versioning

- **Pre-1.0** — SHA-tracked; no `version` field in `plugin.json`.
- **1.0 and after** — `"version": "X.Y.Z"` in `plugin.json`, bumped on every release in a single `chore(release):` commit.
- **v2** introduces breaking changes; users upgrade via `/bridle:migrate`.
