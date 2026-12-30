# Starter

A React + TypeScript starter template with a modern, opinionated toolchain.

## Stack

- **React 19** — automatic JSX runtime, React Compiler enabled
- **TypeScript 6** — strict mode
- **Vite 8** — fast dev server and build
- **Tailwind CSS 4** — utility-first styling via Vite plugin
- **Zustand 5** — client state management
- **TanStack Query 5** — server state and data fetching
- **Motion 12** — animations (import from `motion/react`)
- **Valibot 1** — schema validation
- **Oxlint** — fast linter (replaces ESLint)

## Getting Started

```sh
npm install
npm run dev
```

## Scripts

```sh
npm run dev        # start dev server
npm run build      # type-check + build for production
npm run preview    # preview production build
npm run lint       # run oxlint
npm run lint:fix   # run oxlint with auto-fix
npm run typecheck  # run tsc --noEmit
npm run verify     # lint + typecheck
```

## Code Style

- Named arrow function exports: `export const MyComponent = () => {}`
- No `import React` — automatic JSX runtime handles it
- No inline styles — use Tailwind classes
- No `any` types
- Styles live in `src/index.css` via `@import "tailwindcss"`

## Lint Rules

Configured in `.oxlintrc.json`:

- `typescript/no-explicit-any` — no `any` types
- `no-console` — `console.log` is banned; use `console.warn` / `console.error`
- `no-restricted-imports` — blocks `import React from 'react'`
- `react/rules-of-hooks` — enforces hooks rules
- `react/only-export-components` — warns on non-component named exports

To enforce a new standard, add a lint rule rather than expanding prompt instructions.

## Claude Code Setup

This project is configured for use with [Claude Code](https://claude.ai/code).

**`.claude/settings.json`** — hooks that run automatically during Claude sessions:
- Lint runs after every file edit (`PostToolUse` on `Edit` / `Write`)

**`.claude/SKILL.md`** — a project skill Claude loads when editing React/TypeScript files. Enforces the component template, naming conventions, and refactor constraints.

**`CLAUDE.md`** — top-level instructions for Claude: run `npm run verify` before finishing any task, never use `eslint-disable` or `@ts-ignore`.

**`AGENTS.md`** — living handbook for AI agents. Records stack versions, code style rules, architecture notes, and lessons learned. Update it when something notable happens.

Template by [Garrett Siegel](https://garrettsiegel.com/).
