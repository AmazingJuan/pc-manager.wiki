# Programming style guide — Back-end (NestJS / TypeScript)

This document describes how automated tools enforce consistency in the **NestJS** API. Run commands from the **`backend/`** directory unless noted.

---

## Code formatting (Prettier)

The project uses **Prettier** for consistent TypeScript layout (quotes, trailing commas, etc.).

Rules live in **`.prettierrc`** at the root of `backend/` (for example `singleQuote`, `trailingComma`).

Format source files before you commit:

```bash
cd backend
npm run format
```

That runs Prettier on `src/**/*.ts`.

**Note:** ESLint is wired with **`eslint-plugin-prettier`** (see **Linting**). Formatting conflicts surface as ESLint errors when Prettier and the editor disagree; keeping `npm run format` in your workflow avoids that drift.

---

## Linting (ESLint)

The back-end uses a **single** linter: **ESLint** with **TypeScript ESLint** (type-aware rules) and Prettier integration.

| Piece | Purpose |
|-------|---------|
| **`eslint.config.mjs`** | Flat config: `typescript-eslint` recommended (type-checked), Node/Jest globals, Prettier recommended. |
| **`npm run lint`** | Runs ESLint on `{src,apps,libs,test}/**/*.ts` with `--fix` where rules allow. |

Run it from `backend/`:

```bash
cd backend
npm run lint
```

Important settings (see `eslint.config.mjs`): parser uses **`tsconfig.json`** for type-aware rules; some `@typescript-eslint` rules are tuned (for example `no-explicit-any` off, unsafe calls/arguments as warnings). Change rules only by team agreement.

---

## Build and type checking (related)

The Nest compiler checks types as part of the build:

```bash
npm run build
```

Use it before releases or when refactoring large areas of `src/`. Unit tests (`npm run test`) complement this for behaviour.

---