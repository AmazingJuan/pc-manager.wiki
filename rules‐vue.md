# Programming rules — Vue.js (front-end)

These rules keep the SPA **consistent, typed, and easy to review**. They apply to everything under **`frontend/src`**.

---

## Purpose

This guide defines:

- Responsibilities per layer (views, components, services, stores, shared types).
- Allowed dependencies between layers.
- Routing, environment variables, and TypeScript expectations.
- File layout conventions aligned with this repository.

Following them is **mandatory** unless the architect approves an exception.

---

## Core principles

1. **Single responsibility** — Each file has one obvious role (one view per route screen, one service class per domain area where practical).

2. **Separation of concerns** — UI in views/components; HTTP and domain orchestration in **services**; **session tokens and cached user** in **Pinia** (`AuthStore`); shared shapes in **interfaces**, **DTOs**, and **`types/`**.

3. **Single source of truth for behaviour** — If two screens need the same filtering or aggregation rule, implement it once (typically in a **service** or shared **util**).

4. **Consistency over personal preference** — Match existing patterns in this repo (aliases, comment blocks, static service classes).

5. **Type safety** — Contracts for API payloads, props, and route-related data must be typed (`interface`, `type`, DTOs).

---

## How data flows in this project

Domain data lives on the **server**. The SPA loads it through **`api`** (Axios).

```text
Views / Components → Services → api (REST) → NestJS back-end
                          ↘ Pinia (AuthStore: tokens, logged-in user)
```

- **Services** call `api.get/post/patch/delete`, map errors, and expose **static** methods (see `ComputerService`, `AuthService`, etc.).
- **Stores** are not the primary cache for computers/components lists—those are loaded in views via services. **Pinia** here is mainly **authentication state** (`AuthStore`, persisted).

---

## Application layers

### Views (`views/*`)

**Role:** Route-level screens; compose components and call services for load/save.

**Must**

- Be **Vue SFCs** with `<script setup lang="ts">`.
- Map **one route** (or one clear sub-screen) per file (e.g. `ComputersManagementView.vue`).
- Use path aliases (`@services`, `@components`, …)—avoid deep `../../../`.
- Coordinate lifecycle (`onMounted`, etc.) and page-level loading/error state.

**Must not**

- Embed reusable business rules that belong in `services/` or `utils/`.
- Call `api` directly—go through **services** so URLs and error handling stay centralized.

---

### Components (`components/*`)

**Role:** Reusable UI (tables, filters, charts, sections).

**Must**

- Use **typed `defineProps`** and **`defineEmits`** where events are emitted.
- Keep presentation-first; pass data in via props.

**Should not**

- Import **views**.
- Call **`api` directly**—receive data via props or call **services** from minimal orchestration code when the component truly owns the action (prefer lifting data loading to the parent view when unclear).

**Stores**

- Do **not** use `useAuthStore()` in generic presentational components unless the component is explicitly auth-aware (e.g. sidebar). Default: parent view passes flags or user info as props.

---

### Services (`services/*`)

**Role:** Only layer that talks to **`api`** for domain operations (CRUD, filters, aggregations used across views).

**Pattern in this repo:** **`export class XService { static ... }`** — no requirement for `getInstance()` singletons unless a future service needs instance state.

**Must**

- Expose clear **static** methods with **typed parameters and return types**.
- Centralize HTTP paths and Axios error translation.

**May**

- Call **`useAuthStore()`** where the flow updates session (see `AuthService`).

**Must not**

- Import **Vue components** or **views**.
- Contain DOM or toast UI logic (views/components handle presentation).

---

### Stores (`stores/*`)

**Role:** Global client state.

**Current codebase:** **`AuthStore`** — access token, optional user cache, `persist: true`.

**Must**

- Keep actions small (set token, clear session, set user).
- Avoid duplicating domain rules that belong in services.

**Must not**

- Import **views/components**.
- Replace **services** as the place for API calls—stores hold state, not HTTP client logic.

**Persistence (`pinia-plugin-persistedstate`)**

- If persisted state holds **dates** or non-JSON-safe values, normalize in the plugin’s **`afterHydrate`** (or equivalent) so runtime types stay correct.

---

### Interfaces (`interfaces/*`)

Pure **TypeScript** shapes for entities returned by the API (`ComputerInterface`, `UserInterface`, …).

- **No methods**—data contracts only.
- Reuse across services, views, and stores.

---

### DTOs (`dtos/*`)

Request/response operation types: `CreateXDTO`, `EditXDTO`, `LoginDTO`, etc.

- Prefer DTOs for **service method arguments** instead of anonymous object types.
- Do not treat DTOs as full **entity** replacements when the API returns richer `*Interface` types.

---

### Types (`types/*`, `@app-types`)

Shared unions and enums (`ComputerStatus`, component types, …). **Do not** duplicate the same concept under different names.

---

### Utils (`utils/*`)

**Stateless** helpers: formatting, chart helpers (`ChartUtils`), badges.

- **No `api` calls**, no store imports.
- If logic is heavily domain-specific and reused, prefer **`services`** instead.

---

### Validation

There is **no dedicated `schemas/` folder** in this repository yet. **Rules:**

- **Reusable** form validation (same rules on several screens) should eventually live in **`schemas/`** or shared **composables**, not copy-pasted in views.
- Until extracted, keep validation readable and **do not** scatter magic strings—use constants or types from `@app-types`.

---

### Router (`router/index.ts`)

**Must**

- Register **every path** with a **`name`** and a **view** `component`.
- Enforce **`requiresAuth`**, **`guestOnly`**, and **`admin`** via **`beforeEach`**—do not reimplement the same checks inside every view.

**Must not**

- Perform unrelated business logic—only navigation and access control.

---

### Bootstrap (`bootstrap/*`, `main.ts`)

Wire plugins, Pinia, router, and **ServiceInitializer** (`void` references to ensure service modules load if needed).

- **No domain rules** here—only app setup.

---

### Layouts (`layouts/*`)

Shell UI (sidebar, outlet for `RouterView`). **No domain CRUD logic.**

---

## Dependency rules (strict)

**Allowed**

- `views` / `components` → `services`, `interfaces`, `dtos`, `utils`, `@app-types`, `@api` only where the project already does (prefer services over direct `api` from views).
- `services` → `api`, `interfaces`, `dtos`, `@app-types`; **`useAuthStore`** only where session must be updated.
- `stores` → `interfaces` (types for state).

**Forbidden**

- `stores` → `services` (avoid cycles; services already update stores when needed).
- `services` → `components` / `views`.
- `utils` → `stores` / `services` / `router`.
- `interfaces` importing Vue or router.

**Direct `api` use:** reserved for **`api/client`**, **interceptors**, and **services**. Views should call **services**.

---

## Imports

- Use aliases: `@api`, `@components`, `@services`, `@stores`, `@interfaces`, `@dtos`, `@views`, `@utils`, `@bootstrap`, `@app-types`, `@router`.
- Separate blocks: **Own imports** first, then **third-party** (match existing files).
- Use **`import type`** for type-only imports.
- Within each block, keep a **stable order** (alphabetical by module path helps diffs).

---

## View and component script order

Follow the section order used across the codebase (authors’ block comment headers):

1. Own imports  
2. Third-party imports  
3. Chart / plugin setup if needed  
4. Props / `defineProps`  
5. Emits / `defineEmits`  
6. Services (rare at top level—usually call inside functions)  
7. Reactive state / `computed`  
8. Functions  
9. Watchers / lifecycle  

Omit empty sections; **do not** reorder groups.

---

## Service class order (convention)

For `export class XService`:

- Static methods grouped: **reads** (`getAll`, `getById`, filters) before **writes** (`create`, `update`, `delete`) when both exist.
- Private helpers below public API if needed.

---

## Routing rules

- Every **route** has a **`name`** and a **view** component.
- **`meta.admin`** routes: non-admin users are redirected to **`dashboard`** (see `router/index.ts`).
- **`guestOnly`** routes redirect authenticated users away from login/register.

---

## Environment variables

- Client secrets **never** in source; only **`VITE_*`** variables are exposed to the bundle.
- Document new variables in **`frontend/.env.example`**.
- Read via **`import.meta.env.VITE_*`** (see `api/client.ts` for `VITE_API_URL`).

---

## Naming

| Kind | Convention |
|------|------------|
| Views | `XView.vue` |
| Section components | `FeatureSectionComponent.vue` or domain name + `Component.vue` |
| Services | `XService.ts` |
| Stores | `XStore.ts` |
| DTOs | `CreateEntityDTO.ts`, `EditEntityDTO.ts` |
| Utils | `XUtils.ts` |

Symbols: **PascalCase** for classes, interfaces, components; **camelCase** for functions, variables, and store actions.

---

## TypeScript

- Prefer **explicit** parameter and return types on **public** service methods and exported functions.
- Avoid **`any`**; use `unknown` and narrow when handling errors.
- **`script setup`**: type `defineProps` / `defineEmits` with interfaces or typed unions.

---

## Vue

- SFCs only for views and components.
- Prefer **computed** for derived UI state; push shared derivation to services when reused.
- Keep parent/child communication via **props down, events up**.

---

## Business logic

- Reused in **three or more** places → extract to **service** or **util** (choose by whether it needs `api`).
- Dashboard/report **aggregations** that depend on loaded entities belong in **services** or view-local `computed` fed by service-loaded data—**not** duplicated across unrelated components.

---

## Comments

- **Author line** at top of file where the team already uses it.
- Comments explain **why**, not **what** the next line obviously does.

---

## When a rule is broken

Fix the code or obtain **architect** approval. For course submissions, cite this document in reviews.
