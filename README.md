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
