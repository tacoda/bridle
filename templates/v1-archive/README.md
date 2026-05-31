# v1 Archive

These templates are **reference-only**. They are kept so `/bridle:migrate` can map v1.x installs onto the v2 layout. They are not scaffolded into new projects.

## What to use instead

- **Setting up a fresh project** → `/bridle:generate-harness` (rewritten in Phase 4 of `2.0-PLAN.md`).
- **Upgrading an existing v1.x install** → `/bridle:migrate` (Phase 8).

## Rules

- Do not edit these files. The archive is a snapshot of v1.3.0.
- Do not link to them from current documentation.
- Treat this directory the way you would treat `archive/` inside a consumer's `harness/` — preserved with reasoning, not active.

## Layout

```
v1-archive/
├── README.md          (this file)
├── CLAUDE.md          (v1 consumer CLAUDE.md template)
├── HARNESS.md         (v1 five-pillars design doc — dropped in v2)
├── GLOSSARY.md        (v1 domain-vocabulary template)
└── .claude/           (v1 consumer harness)
    ├── settings.json
    ├── rules/         (13 rule files)
    ├── agents/        (6 review agents)
    ├── skills/        (15 multi-phase skills)
    ├── commands/      (1 — pre-commit)
    └── features/      (template + README for on-demand domain context)
```

## Why these survive

`/bridle:migrate` reads from `v1-archive/` to determine where to slot a consumer's v1.x files into the v2 corpus. The mapping rules live in `commands/migrate.md`; the source of truth for *what v1 looked like* lives here.
