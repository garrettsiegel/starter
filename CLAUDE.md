# CLAUDE.md

See [AGENTS.md](./AGENTS.md) for full project context, stack details, and conventions.

## Code Quality

Before finishing any task:

- Run `npm run lint` — fix all failures
- Run `npm run typecheck` — fix all failures
- Or run `npm run verify` to do both
- Never use `eslint-disable` or `@ts-ignore` unless explicitly approved

## Key Rules (enforced by oxlint)

- No `any` types
- No `import React from 'react'`
- No `console.log` (use `console.warn` / `console.error`)

## When Something Notable Happens

Update `AGENTS.md` with errors, preferences, or structural decisions so future agents stay informed.
