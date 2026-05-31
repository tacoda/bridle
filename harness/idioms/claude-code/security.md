# Security — Claude Code Plugin Authoring

Plugin commands that author shell snippets, filesystem writes, or external requests. Universal security principles live in `../../principles/security.md`; this file is the stack-specific instantiation.

## IRON LAWS

**NO STRING INTERPOLATION INTO SHELL.** Commands that suggest shell snippets (`git`, `gh`, etc.) must use argv-style invocations, not concatenated strings. No user input flows into shell command strings without explicit quoting and validation.

**NO FILESYSTEM ESCAPES.** Scaffolding commands write inside the consumer's project directory only. Never follow symlinks that escape it. Never write to absolute paths supplied by user input without validation against an allowlist.

**NO SECRETS IN TEMPLATES OR COMMAND MARKDOWN.** Use environment variables or external secret stores. Hooks and MCP configs that need secrets must reference `${ENV_VAR}`, never inline values.

## GOLDEN RULES

- **Aim for `--force` to be explicit, never implicit.** A command that bypasses safety prompts must require the user to opt in, never default to it.
- **Aim for marketplace integrity.** Manifests pinning a release ref must use the exact commit SHA, not a floating branch.
- **Aim for runtime safety.** A plugin file's content is user-trusted only after the user has reviewed it. Do not import or evaluate content from network sources at command runtime.

## Review checklist

- [ ] Any `git`, `gh`, or shell snippet uses argv arrays, not interpolated strings.
- [ ] Any filesystem write stays under the working directory.
- [ ] No `rm -rf`, `git push --force`, `--no-verify` in command bodies unless the user has explicitly authorized it (and the command surfaces this).
- [ ] No tokens, keys, or credentials in templates.
- [ ] Marketplace manifest references an exact SHA for releases.

**Traces to:** [Security Principles](../../principles/security.md).
