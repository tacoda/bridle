# Idioms

Stack-specific patterns that express the principles in this stack's vocabulary. Each idiom file traces back to the principle it instantiates.

## Layout

One folder per stack:

```
idioms/
├── README.md
├── <stack-1>/
│   ├── <pattern>.md
│   └── anti-patterns.md
└── <stack-2>/
    └── ...
```

Stacks are added by `/bridle:bootstrap` (detects the project's stack and scaffolds the matching folder) or by hand. Common stack names: `php-laravel`, `typescript-react`, `python-django`, `ruby-rails`, `go`, `rust`, `claude-code` (for plugins like bridle itself).

## Activation

Ambient, **lazy by region**. When the agent enters a code region matching a stack, the corresponding `idioms/<stack>/` folder activates. The agent does not load every idiom for every edit.

## Authorship

Lead engineer drafts; agent refines through Learning flywheel cycles. Idioms accumulate over the project's lifetime.

## Format

Each idiom file:

```markdown
# <Idiom Name>

One-paragraph statement of the pattern in this stack.

## IRON LAW

Non-negotiable for this stack. (Optional — only when there is a true must.)

## GOLDEN RULES

Ideals. Deviation requires reasoning.

## How to apply

Concrete steps, code shape, anti-patterns to avoid.

## Review checklist

Bullet list a reviewer can run through.

**Traces to:** [Principle Name](../../principles/<file>.md)
```

Idiom files ship with real content. Stack-specific facts are inferred by `/bridle:bootstrap` from the project's manifest, build files, and code — not parked behind placeholders.

## Changes when

The stack does. Adding a new framework, upgrading a major version, adopting a new pattern → an idiom file changes or appears.

## Anti-patterns for this layer

- An idiom that does not cite a principle.
- A "principle" pretending to be an idiom because the team likes a particular way of doing things.
- An idiom that names a specific function or file from the codebase — that is state, not knowledge.
