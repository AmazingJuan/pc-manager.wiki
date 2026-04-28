# Programming rules — Nest.js (back-end)

These rules apply to the **NestJS** API under **`backend/src`**. They complement **`style-guide-backend.md`** (Prettier / ESLint).

---

## Purpose

This guide defines:

- How HTTP requests flow through controllers, services, and persistence.
- Where DTOs, entities, guards, and utilities belong.
- Naming, imports, and TypeScript expectations for this repository.
- Security and configuration boundaries (JWT, environment variables, CORS).

Changes that break these rules need **architect** approval.

---

## Author attribution

Every source file must start with an **author line** as the first content (before imports):

```ts
// Author: Full Name
```

If several people maintain the file, list them on one line (the pattern used in this repo is comma-separated or `&`, e.g. `// Author: Juan Pablo Avendaño & Andru Quiroz`).

Do not omit this line on new files.

---

## Source file layout (mandatory order)

All **`backend/src/**/*.ts`** files follow this **fixed block order**. Keep the separator comments so diffs stay readable.

| Order | Block | Contents |
|-------|--------|----------|
| **1** | **Author** | Single-line `// Author: ...` as above. |
| **2** | **Own imports** | Project aliases (`@auth/*`, `@components/*`, `@users/*`, `@/*`, …). Sort alphabetically **within this block** by import path. |
| **3** | **Third-party imports** | `nestjs`, `typeorm`, `rxjs`, Node built-ins re-exported through packages, etc. Sort alphabetically **within this block**. |
| **4** | **Implementation** | Decorators and class/interface/function body (see below). |

Separator lines between blocks:

```text
// -------------------------------
// Own Imports
// -------------------------------

// -------------------------------
// Third-Party Imports
// -------------------------------
```

If a block has **no** imports, still keep **Author**, then skip straight to implementation (DTOs that only import `class-validator` still split: own path aliases first if any, then third-party).

**Controllers (`*.controller.ts`)**

- After imports: `@Controller(...)`, exported class, **`constructor`**, then HTTP handlers (group `@Get`/`@Post`/… in a sensible order matching REST).

**Services (`*.service.ts`)**

- After imports: `@Injectable()`, class, **`constructor`** with `@InjectRepository` / injected services, then **public** methods (reads before writes when both exist).

**Entities (`*.entity.ts`)**

- After imports: `@Entity()`, class, columns and relations (identifiers first, then fields, then relations).

**DTOs (`*.dto.ts`)**

- After imports: exported class with **`class-validator`** decorators on properties.

**Guards (`*.guard.ts`)**

- After imports: `@Injectable()`, class, **`constructor`**, then `canActivate` and private helpers.

**Modules (`*.module.ts`)**

- After imports: `@Module({ ... })`, exported class (often empty class body).

**`main.ts`**

- Author block, own imports (`AppModule`), third-party (`NestFactory`, pipes), then `bootstrap` function.

Do **not** mix third-party imports into the Own section or vice versa.

---

## Core principles

1. **Thin controllers** — Route handlers validate shape via DTOs, call one service method, return DTOs or HTTP codes. No SQL or complex rules in controllers.

2. **Services own business logic** — Orchestration, validation of cross-entity rules, calls to repositories and other services.

3. **Entities map the database** — TypeORM entities reflect tables and relations; keep them close to the domain folder (`entities/`).

4. **DTOs at the edge** — Every body/query that enters from HTTP uses **`class-validator`** DTO classes and the global **`ValidationPipe`** (`transform: true` in `main.ts`).

5. **Explicit HTTP errors** — Use Nest **`HttpException`** subclasses (`NotFoundException`, `ConflictException`, …) so clients get predictable status codes and messages.

6. **Configuration from environment** — Database, JWT secret, CORS, and port come from **`process.env`** / **`ConfigService`**; never commit real secrets.

---

## Request flow (this project)

```text
HTTP  →  Controller  →  Service  →  TypeORM Repository / other services
          ↑ DTO in          ↑ domain rules    ↑ entities
          ValidationPipe
```

Global prefix: **`/api`** (see `main.ts`). Example: `GET /api/computers`.

---

## Modules

**One feature domain = one Nest module** (`*.module.ts`) co-located with its controllers, services, and entities.

**`AppModule`**

- Imports **`ConfigModule`**, **`TypeOrmModule.forRootAsync`**, and feature modules only.
- Does **not** define controllers or business providers—feature modules do.

**Feature modules** (e.g. `ComponentsModule`)

- **`imports`:** `TypeOrmModule.forFeature([Entity])` for entities used in that module.
- **`controllers`**, **`providers`**, **`exports`:** export services that other modules need (e.g. `ComponentsService` exported for `ComputersModule`).

Register new domains by adding a module to **`AppModule.imports`**.

---

## Controllers

**Role:** Map paths and HTTP verbs to service calls.

**Must**

- Use `@Controller('resource')` so routes nest under `/api/<resource>`.
- Use **`ParseIntPipe`** (and similar) for numeric route params when the ID must be an integer.
- Declare **`Promise<ReturnType>`** on async handlers when it improves readability.
- Return **`201`** for creation where appropriate (`@HttpCode` if not default), **`204`** for successful deletes without body.

**Must not**

- Inject repositories directly if a **service** already encapsulates that entity—keep controllers on services.
- Perform multi-step business rules—delegate to services.

**Guards**

- Apply **`@UseGuards(AuthGuard)`** on routes that require a valid JWT (see `auth/auth.controller.ts` `profile`).
- Apply **`AdminRoleGuard`** together with **`AuthGuard`** on routes that must be admin-only when you protect server endpoints (guard exists under `users/guards/`; wire it where the API must match front-end admin routes).

---

## Services

**Role:** Application logic, transactions between entities, calls to **`Repository`** via `@InjectRepository` or other services.

**Must**

- Keep methods **focused**; split large flows into private helpers.
- Return **entities** or **plain objects**; let controllers map to response DTOs when you expose a stable API shape (`UserResponseDto.fromEntity`, etc.).
- Throw **`NotFoundException`** when a lookup by id fails and that is an error case.

**Must not**

- Depend on Express **`Request`/`Response`** objects except where unavoidable—prefer passing typed arguments.

**Cross-module calls**

- Import another module’s **exported** service through **`Module.imports`** / **`exports`**, not ad hoc instantiation.

---

## Entities (TypeORM)

**Location:** `*/entities/*.entity.ts`

**Must**

- Define columns and relations that match the **domain** and migration strategy.
- Use explicit relation options (`nullable`, `onDelete`) where the business requires them.

**Caution**

- **`synchronize: true`** is enabled in `AppModule` for development convenience. **Do not rely on it for production**—plan migrations or a controlled schema process for real deployments.

---

## DTOs

**Locations:** `dtos/` or `dto/` per feature (`auth/dtos`, `users/dtos`, `computers/dto`, …).

**Must**

- Use **`class-validator`** decorators for input rules; use **`class-transformer`** (`@Type`) for nested types and dates where needed.
- Name **`CreateXDto`**, **`UpdateXDto`** consistently; updates often use **`PartialType`** from `@nestjs/mapped-types` where applicable.

**Must not**

- Use entity classes directly as HTTP input types—DTOs decouple API shape from persistence.

---

## Guards

**`AuthGuard`** — Validates **`Authorization: Bearer`** JWT, attaches **`JwtPayload`** to the request.

**`AdminRoleGuard`** — Loads the user by id from the token and checks **`admin`** role (`USER_ROLES`). Use after authentication when an endpoint must be admin-only.

Keep guard logic **stateless** aside from injected services (`JwtService`, `UsersService`).

---

## Utilities

**Location:** `utils/*.ts` (e.g. `warranty-dates.util.ts`)

**Role:** Pure or deterministic helpers shared by services (date checks, formatting).

**Must not**

- Inject repositories or hold request-scoped state—if it needs DB, it belongs in a **service**.

---

## Constants and types

**`constants.ts`** — Shared literals (`USER_ROLES`, `COMPONENT_STATUSES`, …).

**`types/*.type.ts`** — Narrow string unions derived from constants for TypeScript safety.

Avoid duplicating the same literal in many files—**import from constants**.

---

## Error handling

- Prefer **`BadRequestException`**, **`UnauthorizedException`**, **`ForbiddenException`**, **`NotFoundException`**, **`ConflictException`** with clear messages.
- Do not leak raw SQL or stack traces to clients in production responses.

---

## Authentication (`AuthModule`)

- **`AuthService`** handles login/register, password hashing, JWT signing.
- JWT secret and expiry must come from **environment** / **`JwtModule`** configuration—verify `auth.module.ts` when rotating secrets.

---

## Imports and path aliases

Use **`tsconfig` paths** instead of deep relatives:

| Alias | Points to |
|-------|-----------|
| `@/*` | `src/*` |
| `@auth/*` | `src/auth/*` |
| `@users/*` | `src/users/*` |
| `@components/*` | `src/components/*` |
| `@computers/*` | `src/computers/*` |
| `@computers-history/*` | `src/computers-history/*` |
| `@utils/*` | `src/utils/*` |

---

## File roles by suffix

| Pattern | Role |
|---------|------|
| `*.controller.ts` | HTTP layer |
| `*.service.ts` | Business logic |
| `*.module.ts` | Nest module wiring |
| `entities/*.entity.ts` | TypeORM models |
| `dtos/*.dto.ts` or `dto/*.dto.ts` | Request/response contracts (folder name per feature) |

---

## Environment variables

- **`DB_*`**, **`JWT`** secrets, **`CORS_ORIGIN`**, **`PORT`** — defined in **`.env`**; mirror keys in **`.env.example`** without real passwords.
- Read DB settings through **`ConfigService`** in `AppModule` / TypeORM factory.

---

## Naming

| Kind | Convention |
|------|-------------|
| Classes | `PascalCase` (`ComponentsService`) |
| DTOs | `CreateComponentDto`, `UpdateUserDto` |
| Entities | `component.entity.ts` exporting `Component` |
| Files | kebab-case or Nest defaults matching generated style in repo |

Methods: **`camelCase`**; constants: **`UPPER_SNAKE`** or exported `const` objects per existing `constants.ts`.

---