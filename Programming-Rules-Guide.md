# Programming Rules Guide

This document defines how code must be structured and written in this application to ensure **scalability, maintainability, and consistency** across the entire codebase.

---

## Purpose

This guide establishes:

- **Layer responsibilities**
- **Allowed and forbidden dependencies**
- **Coding standards and conventions**
- **File structure consistency**
- **Routing rules**
- **Validation rules**
- **Initialization rules**
- **Environment and configuration rules**

Following these rules is **mandatory** to keep the architecture clean, predictable, and easy to maintain.

---

## Core Principles

The application must follow these principles at all times:

1. **Single Responsibility**
   - Every file, component, service, and store must have one clear purpose.

2. **Separation of Concerns**
   - UI belongs in views/components.
   - Business logic belongs in services.
   - State belongs in stores.
   - Validation belongs in schemas.

3. **Single Source of Truth**
   - Business rules must be implemented in only one place.
   - Repeated logic across views/components is forbidden.

4. **Consistency Over Preference**
   - Team consistency is more important than personal style.

5. **Type Safety First**
   - All important data structures and method contracts must be typed.

---

## Application Layers

### Views

#### What they are

- Route-level pages
- Responsible for composing components and orchestrating page behavior
- Must represent one route or one screen-level context

#### Allowed

- Import from:
  - `@components`
  - `@services`
  - `@interfaces`
  - `@dtos`
  - `@app-types`
- Define **non-reusable logic strictly scoped to the view**
- Handle page lifecycle:
  - `onMounted`
  - `onUnmounted`
- Hold screen-level reactive state
- Coordinate user actions with services

#### Not allowed

- Reusable logic
- Domain/business rules
- Direct interaction with stores
- Validation definitions
- Formatting logic that belongs in utils

#### Mandatory rules

- Every view must be a **Single File Component (SFC)**.
- Every view must have a clear screen responsibility.
- Every route must resolve to a view.
- Views must not mutate global state directly.

---

### Components

#### What they are

- Reusable UI units (`components/*`)
- Focused on presentation and interaction
- Usually children of views or other components

#### Allowed

- Typed props and typed emits
- Use:
  - `@utils`
  - `@schemas`
  - `@interfaces`
  - `@app-types`
- Local UI state:
  - modals
  - toggles
  - inputs
  - open/close behavior
- Minimal component-scoped computed helpers

#### Not allowed

- Importing views
- Accessing stores directly unless explicitly designed as a container component
- Implementing reusable business logic
- Triggering domain side effects directly if that logic belongs in services

#### Mandatory rules

- Components must be reusable when placed under `components/*`.
- Props must be typed.
- Emits must be typed.
- Components must be named according to their responsibility.
- Components must not contain unrelated domain logic.

---

### Services

#### What they are

- Business logic layer (`services/*`)
- **Single source of truth for domain logic**

#### Allowed

- Use stores
- Implement:
  - CRUD operations
  - Filtering and transformations
  - Aggregations and statistics
  - Side-effect coordination
  - Cross-entity logic
- Coordinate domain actions between stores/services

#### Not allowed

- UI logic:
  - toasts
  - DOM access
  - modals
  - alerts
- Component or view imports
- Form validation logic
- Template concerns
- Styling logic

#### Mandatory rules

- All reusable domain logic must live in services.
- If a rule is used in multiple views/components, it must be extracted into a service or utility.
- Services must expose clean method contracts.
- Services must not depend on UI components.

#### Additional service rules

- Services should return:
  - `boolean`
  - an entity
  - an array
  - `undefined`
- Services must not silently swallow invalid states.
- Side effects must be explicit and intentional.
- Services that depend on another service must do so only for domain reasons.

---

### Stores

#### What they are

- Global state containers (`Pinia`)

#### Allowed

- State management:
  - CRUD actions
  - getters/setters
  - persistence logic
  - hydration logic
- Import from:
  - `@seeders`
  - `@interfaces`
  - `@dtos`
  - `@app-types`

#### Not allowed

- Business logic
- UI logic
- Route logic
- Service orchestration

#### Mandatory rules

- Stores manage state, not business rules.
- Store actions must remain small and predictable.
- Hydration and persistence logic must stay inside the store layer.
- Stores must never import views or components.

---

### Interfaces

#### What they are

- Domain entity contracts (`interfaces/*`)

#### Rules

- Represent persisted entities (`ComputerInterface`, etc.)
- Must remain **pure data structures**
- No methods or logic allowed
- Must be reusable across layers

#### Mandatory rules

- Interfaces model domain entities, not UI state.
- If the shape belongs to persistence/domain data, it belongs here.

---

### Schemas

#### What they are

- Validation definitions (`schemas/*`)

#### Rules

- All validation logic belongs here
- Must be reusable and consistent
- No side effects
- Must contain user-facing validation messages

#### Mandatory rules

- Form validation must not be hardcoded in views/components.
- All reusable validation must be extracted into schemas.
- Cross-field validation belongs in schemas when it is validation-related.

---

### DTOs

#### What they are

- Operation-specific types (`dtos/*`)

#### Rules

- `CreateXDTO`: required fields
- `EditXDTO`: partial updates
- Avoid passing full entities when DTO is sufficient
- DTOs define input contracts, not persisted state

#### Mandatory rules

- Services and stores should receive DTOs where appropriate.
- Views/components must not invent ad hoc payload structures if a DTO already exists.

---

### Types

#### What they are

- Shared domain types (`types/*`)

#### Rules

- Used for enums and unions
- Must be reused across layers
- Use domain-specific naming

#### Mandatory rules

- Domain statuses and limited value sets must be represented as typed unions.
- The same domain concept must not be duplicated with multiple different unions.

---

### Utils

#### What they are

- Pure helper functions/classes (`utils/*`)

#### Allowed

- Stateless transformations
- Formatting
- Presentational helpers
- Chart configuration helpers

#### Not allowed

- Store access
- Side effects
- API calls
- Domain orchestration
- Route logic

#### Mandatory rules

- Utilities must be deterministic and reusable.
- If the logic is domain-specific rather than generic, it belongs in services, not utils.

---

## Additional Project Layers

### Router

#### What it is

- Central route definition and navigation guard layer

#### Allowed

- Route definitions
- Route metadata
- Access control logic
- Navigation guards

#### Not allowed

- UI rendering logic
- Business logic unrelated to navigation
- Store mutations

#### Mandatory rules

- Every route must be associated with a view.
- Every route must have a stable `name`.
- Access restrictions must be centralized in router guards.
- Guest/admin/auth rules must not be duplicated in views.

#### Route conventions

- Use descriptive path names.
- Use kebab-case for route names.
- Route permissions must be predictable and centralized.

---

### Bootstrap

#### What it is

- Application wiring and startup setup

#### Allowed

- App initialization
- Plugin registration
- Global configuration
- Service initialization

#### Not allowed

- Domain logic
- UI concerns
- Reusable business rules

#### Mandatory rules

- All singleton service initialization must happen in the bootstrap layer.
- Global plugin configuration belongs here or in `main.ts`.
- Bootstrapping must remain deterministic and minimal.

---

### Layouts

#### What they are

- Structural wrappers for views (`layouts/*`)

#### Allowed

- Shared page chrome
- Shared containers
- View slot composition

#### Not allowed

- Domain logic
- Entity-specific business rules

#### Mandatory rules

- Layouts must focus on composition and structure only.

---

### Seeders

#### What they are

- Initial local data sources

#### Allowed

- Static initial data
- Type-safe mock/bootstrap data

#### Not allowed

- Runtime logic
- Computation
- UI concerns

#### Mandatory rules

- Seeders must export typed data only.
- Seed data must match interfaces exactly.

---

## Dependency Direction (Strict)

The architecture must follow this flow:

```text
Views / Components → Services → Stores
```

Shared layers accessible to all when appropriate:

```text
Interfaces / DTOs / Types / Schemas / Utils
```

Bootstrap/setup flow:

```text
main.ts → ServiceInitializer → Stores + Services
```

Router flow:

```text
router → views + auth-related access checks
```

### Forbidden dependencies

- `stores → services`
- `services → components/views`
- `components → stores` (unless explicitly approved)
- `utils → stores/services/router`
- `schemas → services/stores`
- `interfaces → views/components`
- `seeders → services/components/views`

---

## Import Rules

- Always use aliases:
  - `@components`
  - `@services`
  - `@stores`
  - `@interfaces`
  - `@dtos`
  - `@app-types`
  - `@utils`
  - `@views`
  - `@schemas`
  - `@bootstrap`
- Avoid relative paths like `../../../`.
- Keep naming aligned with exports.
- Use `import type` when importing types only.
- Own imports must be separated from third-party imports.

### Mandatory import conventions

- Internal project imports must use aliases.
- Third-party imports must never be mixed with internal imports.
- Type-only imports must use `import type`.

---

## Component & View File Structure (MANDATORY)

All **Views and Components MUST follow this exact order**:

```ts
// -------------------------------
// Own Imports
// -------------------------------
import type { ComponentInterface } from '@interfaces/ComponentInterface';
import { ComponentService } from '@services/ComponentService';
import { ChartUtils } from '@utils/ChartUtils';

// -------------------------------
// Third-Party Imports
// -------------------------------
import { computed } from 'vue';
import { Line } from 'vue-chartjs';

// -------------------------------
// Setup / Library Configuration
// -------------------------------
// (e.g. ChartJS.register(...))

// -------------------------------
// Props
// -------------------------------
interface Props {
  components: ComponentInterface[];
}

const props = defineProps<Props>();

// -------------------------------
// Emitters
// -------------------------------

// -------------------------------
// Services
// -------------------------------
const componentService = ComponentService.getInstance();

// -------------------------------
// Non-Reactive Variables
// -------------------------------

// -------------------------------
// Reactive Variables / Computed
// -------------------------------

// -------------------------------
// Functions
// -------------------------------

// -------------------------------
// Watchers / Lifecycle
// -------------------------------
```

### Rules

- Order is **strict and non-negotiable**
- Grouping improves readability and consistency
- Do not mix sections
- Always separate **own imports** from **third-party imports** and alphabetically (A-Z) order the imports locally (means that alphabetically order must be preserved only into the local section).
- If a section is not needed, it may be omitted, but the overall order must remain preserved

---

## Service File Structure (MANDATORY)

All services should follow this general order:

```ts
// -------------------------------
// Own Imports
// -------------------------------

// -------------------------------
// Third-Party Imports
// -------------------------------

// -------------------------------
// Class Definition
// -------------------------------

export class XService {
  // private properties
  // singleton instance

  // constructor

  // getInstance()

  // query methods (getAll, getById, stats, filters)

  // mutation methods (create, update, delete)
}
```

### Rules

- Query methods should appear before mutation methods.
- `getInstance()` must be near the top of the class.
- Services must expose a clear public API.
- Private helper methods should be placed below public methods when necessary.

---

## Store Rules

### State
- Since we use a third-party plugin to manage localStorages you need to write `afterHydration ` function if there's non-primitive data un your store.

### Actions

- Actions should be direct and minimal.
- Actions should not contain domain orchestration logic.
- Action names must clearly describe state changes.

### Persistence

- All persistence-related transforms belong in the store.

---

## Routing Rules

### Mandatory

- Every route must be mapped to a view.
- Every route must have a unique `name`.
- Every protected route must be enforced through router guards.
- Route access rules must not be duplicated in views.

### Naming rules

- Route names should use kebab-case.
- Paths must be predictable and domain-oriented.
- Dashboard child routes must be grouped consistently under `/dashboard`.

### Access rules

- Guest-only routes must be explicitly defined.
- Admin-only routes must be explicitly defined.
- Auth checks must happen before entering protected screens.

---

## Validation Rules

- All reusable validation belongs in `schemas/*`.
- Components/Views must not validate data.
- Validation messages must be human-readable.
- Validation must happen before calling mutation flows (means that you first validate and then you deliver the data to the service).

---

## Environment & Configuration Rules

- Every environment variable must be defined in an `.env` file.
- No hardcoded secrets are allowed in source code.
- Environment variables must be read through `import.meta.env`.
- Environment variables must be documented when introduced.
- Configuration that affects the whole app must be centralized.

---

## Naming Rules

### Files
- **Services:** `XService.ts` (X must be indicative of what the service does)
- **Stores:** `XStore.ts` (X must be indicative of what the store persists).
- **Views:** `XView.vue` (X must be indicative of what the view contains).
- **Section components:** `FeatureSectionComponent.vue`
- **Chart components:** descriptive domain-based chart names
- **DTOs:** `CreateXDTO`, `EditXDTO`
- **Schemas:** `XSchema.ts` (Prefer X names that reflect what form are you going to validate).
- **Utils:** `XUtils.ts`

### Symbols
- Classes: `PascalCase`
- Interfaces: `PascalCase`
- Types: `PascalCase`
- Variables/functions: `camelCase`
- Constants: `camelCase`

---

## TypeScript Rules

- No implicit `any`
- All function/method parameters must be typed
- Exported functions and methods must define return types
- Use:
  - `interface` for object contracts
  - `type` for unions/compositions
- Avoid unsafe casts unless strictly necessary
- Avoid `unknown` to `X` casting without validation
- Narrow types instead of forcing casts

### Mandatory examples

- Every method or function must define parameter types.
- Every exported method/function must define return type.
- Props, emits, and DTO payloads must be typed.

---

## Vue Rules

- Every view must be a **Single File Component (SFC)**.
- Use `<script setup lang="ts">`.
- Keep templates clean and declarative.
- Prefer computed properties or service methods for derived values.
- Use props for input and emits for output.
- Avoid deeply coupled component communication.

---

## Business Logic Rules

- If logic is reused in tree or more places, extract it.
- Domain statistics, filters, and aggregations belong in services.
- Stores should not decide business rules.
- Views/components should not duplicate service logic.

---

## Comments & Documentation Rules

- Add comments only when they explain **why**, not **what**.
- Do not clutter files with obvious comments.
- Public architectural decisions should be documented in guides like this one.
- If a teammate violates these rules, reference this guide.

---
