---
paths:
  - "**/*.js"
  - "**/*.ts"
  - "**/*.jsx"
  - "**/*.tsx"
  - "**/*.mjs"
  - "**/*.cjs"
  - "**/*.mts"
  - "**/*.cts"
---

# JavaScript/TypeScript Projects

## Package Manager
Use the project's package manager consistently.

```bash
# Check for lock files to determine which to use
# package-lock.json → npm
# yarn.lock → yarn
# pnpm-lock.yaml → pnpm
# bun.lock or bun.lockb → bun

# Never mix package managers in the same project
```

## Module Syntax
- Use ES modules (`import`/`export`), not CommonJS (`require`), except in `.cjs`/`.cts` files, which are CommonJS
- Destructure imports when possible: `import { useState, useEffect } from 'react'`
- Use named exports over default exports for better refactoring support

## TypeScript Preferences
- Prefer `type` over `interface` unless extending or declaration merging is needed
- Use strict mode (`"strict": true` in tsconfig)
- Avoid `any`—use `unknown` and narrow with type guards
- Use `as const` for literal types

## Testing
- Colocate tests with source files or in `__tests__` directories
- Prefer `it('should...')` or `test('...')` naming conventions
