# Agent + ESLint Workflow

Use this workflow to make coding agents produce better React/TypeScript code by turning repeat mistakes into lint rules.

## Goal

Do not rely only on agent instructions.

Use this setup:

```txt
Agent instructions = guidance
ESLint = hard rules
Hooks = automatic feedback loop
CI = final gate
```

## Required Agent Behavior

Before finishing any task, the agent must:

1. Run lint.
2. Run typecheck.
3. Fix all failures.
4. Re-run checks.
5. Never disable ESLint rules unless explicitly approved.

Use this instruction in `CLAUDE.md`, `AGENTS.md`, or your agent rules file:

```md
## Code Quality Rules

Before completing work:

- Run `pnpm lint`
- Run `pnpm typecheck`
- Fix all failures
- Do not use `eslint-disable` unless explicitly approved
- Prefer the smallest safe change
- Do not refactor unrelated code
- Follow existing nearby file patterns
```

## Package Scripts

Add these to `package.json`:

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "typecheck": "tsc --noEmit",
    "verify": "pnpm lint && pnpm typecheck"
  }
}
```

## ESLint Rules To Add

Use ESLint for rules agents should not be allowed to ignore.

Example `eslint.config.js`:

```js
export default [
  {
    files: ["**/*.{ts,tsx,js,jsx}"],
    rules: {
      "@typescript-eslint/no-explicit-any": "error",

      "no-console": [
        "error",
        {
          allow: ["warn", "error"]
        }
      ],

      "no-restricted-imports": [
        "error",
        {
          paths: [
            {
              name: "react",
              message: "Do not import React. Use the automatic JSX runtime."
            }
          ],
          patterns: [
            {
              group: ["../../*"],
              message: "Avoid deep relative imports. Use path aliases instead."
            }
          ]
        }
      ],

      "max-lines": [
        "warn",
        {
          max: 300,
          skipBlankLines: true,
          skipComments: true
        }
      ],

      "max-lines-per-function": [
        "warn",
        {
          max: 80,
          skipBlankLines: true,
          skipComments: true
        }
      ]
    }
  }
]
```

## Optional React Inline Style Rule

If using `eslint-plugin-react`, block inline styles:

```js
{
  "react/forbid-dom-props": [
    "error",
    {
      "forbid": [
        {
          "propName": "style",
          "message": "Do not use inline styles. Use classes, tokens, or CSS modules."
        }
      ]
    }
  ]
}
```

## Claude Code Hook

Add a hook so lint runs automatically after edits.

Create:

```txt
.claude/settings.json
```

Example:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "pnpm lint"
          }
        ]
      }
    ]
  }
}
```

For faster feedback, replace `pnpm lint` with a changed-file lint script later.

## Rule Conversion Guide

When the agent repeats a mistake, do not add more prompt text.

Turn it into a rule.

| Agent mistake | Add this |
|---|---|
| Uses `any` | `@typescript-eslint/no-explicit-any` |
| Uses `console.log` | `no-console` |
| Imports React unnecessarily | `no-restricted-imports` |
| Uses deprecated imports | `no-restricted-imports` |
| Uses deep relative imports | `no-restricted-imports` patterns |
| Makes huge files | `max-lines` |
| Makes huge functions | `max-lines-per-function` |
| Uses forbidden syntax | `no-restricted-syntax` |
| Keeps breaking custom patterns | custom ESLint rule |

## Best Practice

Keep agent instruction files short.

Good:

```md
Run `pnpm verify` before finishing. Fix all failures. Do not disable rules.
```

Bad:

```md
Here are 80 lines of coding preferences the agent may forget.
```

## Final Rule

If a standard matters, enforce it with tooling.

```txt
Prompt once.
Lint forever.
```