# AGENTS.md — Project Team Handbook

This is the living knowledge base for all AI agents working in this repo. Update it when notable mistakes, preferences, or structural decisions occur so future agents stay current.

## Stack

| Tool | Version | Notes |
|---|---|---|
| React | 19 | Automatic JSX runtime — no `import React` |
| TypeScript | 6 | Strict mode |
| Vite | 8 | With React Compiler (Babel plugin) |
| Tailwind CSS | 4 | Vite plugin — `@import "tailwindcss"` in CSS |
| Motion.dev | 12 | Import from `motion/react` |
| Valibot | 1 | Schema validation |
| Zustand | 5 | State management |
| TanStack Query | 5 | Server state / data fetching |
| Oxlint | latest | Linter (replaces ESLint) |

## Code Style

See `.claude/SKILL.md` for the full React/TypeScript component standards. Key points:

- No `import React` — automatic JSX runtime
- No inline styles — use Tailwind classes
- No `any` types
- Named arrow function exports: `export const MyComponent = () => {}`
- Files > 200–300 lines: ask before splitting
- Comments: ALL CAPS, only for non-obvious logic

## Linting & Type Checking

```sh
npm run lint        # oxlint
npm run lint:fix    # oxlint --fix
npm run typecheck   # tsc --noEmit
npm run verify      # lint + typecheck
```

Oxlint runs automatically via a PostToolUse hook after every file edit.

## Oxlint Rules

Configured in `.oxlintrc.json`:

- `typescript/no-explicit-any` — error
- `no-console` — error (allow `warn`, `error`)
- `no-restricted-imports` — blocks `import React from 'react'`
- `react/rules-of-hooks` — error
- `react/only-export-components` — warn

To enforce a new standard, add a lint rule rather than expanding prompt text.

## Architecture Notes

- Entry: `src/main.tsx` → `src/App.tsx`
- Styles: `src/index.css` — Tailwind v4 via `@import "tailwindcss"`
- Vite config adds both `@tailwindcss/vite` and the React Compiler Babel plugin

## Notable Decisions & Lessons

_Add entries here when mistakes, surprises, or preferences occur._

- **2026-06-29**: Project initialized with Tailwind v4 (Vite plugin), Motion 12, Valibot 1, Zustand 5, TanStack Query 5.
