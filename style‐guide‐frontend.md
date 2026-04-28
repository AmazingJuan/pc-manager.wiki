# Programming style guide — Front-end (Vue / TypeScript)

This document describes how automated tools enforce consistency in the SPA. Run everything from the **`frontend/`** directory unless noted.

---

## Code formatting (Prettier)

The project uses **Prettier** for a single, predictable layout (quotes, semicolons, line length, Vue SFC formatting).

Rules live in **`.prettierrc.json`** at the root of `frontend/` (for example `printWidth`, `singleQuote`, trailing commas, LF line endings).

Before you commit, format the tree you touched:

```bash
cd frontend
npm run format
```

That runs Prettier on `src/` and keeps code readable and aligned for the whole team.

---

## Linting (Oxlint and ESLint)

Formatting alone does not catch logical issues, unused variables, or many Vue/TS problems. This repo runs **two linters** in sequence via one script:

| Tool | Role |
|------|------|
| **Oxlint** | Fast checks; runs first (`lint:oxlint`). |
| **ESLint** | Vue + TypeScript rules via `eslint.config.ts`; runs second with cache (`lint:eslint`). |

Run both:

```bash
cd frontend
npm run lint
```

That executes `npm-run-all` (`run-s`): `lint:oxlint` then `lint:eslint`, with `--fix` where rules allow auto-fixes.

Configuration: **`eslint.config.ts`** in `frontend/`. Adjust rules there when the team agrees on a change; keep Vue and TypeScript plugins aligned with the versions in `package.json`.

---

## Type checking (related)

Types are not the linter, but CI-style quality belongs in the same habit:

```bash
npm run type-check
```

Uses **vue-tsc** against the project references in `tsconfig`.

---

## Manual conventions

### File and component names

Vue SFCs use **PascalCase** file names where the codebase already does (for example `ComponentsReportView.vue`). Route paths stay **kebab-case** in URLs.

### Imports and aliases

Use path aliases such as `@components`, `@views`, `@services` as defined in Vite/TS config instead of long relative `../../../` chains.

### TypeScript

Avoid `any` unless there is a short, commented reason. Prefer explicit types on exported functions and service methods.

### Styles

Use **Tailwind** utility classes consistently; extract repeated patterns into small components rather than copying long `class` strings.

---

## References

- Repository **README** — prerequisites and scripts overview.
- **`rules-vue.md`** in this wiki — project-specific rules beyond tooling.
