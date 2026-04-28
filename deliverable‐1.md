# Deliverable 1

This page covers **items 1–4** of the first assignment: team branding, verbal model, domain class diagram, and front-end architecture diagram.

## Table of contents

- [Logo](#logo)
- [Final verbal model](#final-verbal-model)
  - [Project description](#project-description)
  - [Scope](#scope)
  - [Actors](#actors)
  - [Main functionalities](#main-functionalities)
  - [Benefits](#benefits)
- [Class diagram](#class-diagram)
- [Architecture diagram](#architecture-diagram)

---

## Logo

Team visual identity for **Computer Manager** (distinct from the product name if you use a separate team brand for the course).

<img width="1070" height="725" alt="Computer Manager team logo" src="https://github.com/user-attachments/assets/b65cf8c4-14c5-4603-91f8-687e66a89934" />

---

## Final verbal model

### Project description

**Computer Manager** is a web system for managing **computers**, **hardware components**, **users**, and **computer status history** in organizations—typically IT support or administrative units.

The **Vue 3** single-page application lets administrators maintain inventory, relate components to machines, assign computers to users, and review **status changes over time**. **Dashboards**, filtered **inventory and reports**, and **Chart.js** visualizations make trends and stock levels easier to understand.

Persistent data is stored in **MySQL** and exposed through a **NestJS** REST API (`/api`), replacing ad hoc client-only storage so the same records are shared consistently across sessions and clients.

### Scope

**In scope for the current version**

- **Front-end:** Vue 3 SPA (TypeScript, Vite, Vue Router, Pinia, Tailwind CSS), Axios client, role-aware navigation.
- **Back-end:** NestJS REST API, validation with DTOs, **TypeORM** entities, **JWT-based authentication**.
- **Domain:** computer lifecycle; user administration; hardware components linked to computers; assignment of computers to users; status values and **history of status changes**; filtering and tabular views; dashboards and charts for reporting.

**Explicitly out of scope (for now)**

- Native mobile apps or desktop clients other than the browser SPA.
- Multi-tenant SaaS billing, LDAP/SSO, or enterprise IAM beyond the course JWT flow.
- Real-time push / WebSocket synchronization between browsers (periodic or on-demand refresh is enough for this project).
- Automated procurement, warranty vendor APIs, or physical asset tagging (barcode/RFID).

If your course brief still refers only to **LocalStorage**, note for the instructor: the repository was advanced to a **full-stack** design (Vue + Nest + MySQL) as required in **Deliverable 2**; behaviour and UI goals remain the same, with persistence moved to the server.

### Actors

| Actor | Responsibilities |
|-------|------------------|
| **Administrator** | Full CRUD on computers, users, and components where the UI allows it; assign computers to users; change computer status; access dashboards, reports, inventory, filters, and status history; use protected routes intended for admins (see application router). |
| **Standard user** | Sign in when credentials exist; access views permitted by role (e.g. read-only inventory or reports—align with your router `meta` and guards). |

Adjust the second row to match exactly what your deployed routes allow for non-admin users.

### Main functionalities

- Register and edit **computers** (location, status, warranty dates, notes, linked components).
- Register and manage **users** (roles used for authorization).
- Register and manage **components** and associate them with computers.
- Assign **computers** to **users** where the domain supports it.
- Track **computer status** (`active`, `inactive`, `maintenance`) and **append-only style history** of changes.
- **Filter** lists (e.g. by status, user, computer, text search) and show results in **tables**.
- **Dashboards and reports** with **Chart.js** and reusable chart/table building blocks.
- **Authentication** against the Nest API (JWT), with environment-driven API base URL on the client.

### Benefits

- **Traceability:** one place for machines, parts, owners, and status timeline.
- **Operational clarity:** filters and charts highlight stock and risk (e.g. maintenance load).
- **Maintainability:** separation into API, services, views, and shared UI components supports teamwork and reviews.
- **Decision support:** aggregates and visuals reduce time to answer common IT inventory questions.

---

## Class diagram

**Focus:** domain entities (business concepts), not Nest modules or Vue components.

At a high level, the domain includes **users**, **computers** (with status and dates), **components** (attached to a computer where applicable), and **computer status history** entries that record transitions for audit and reporting. Multiplicity and attributes should match your Draw.io / PlantUML source of truth.

![Computer Manager domain class diagram](https://github.com/user-attachments/assets/fea7b7a8-5f33-402d-b68c-c91cedc9c042)
---

## Architecture diagram

**Focus:** **front-end SPA** layers and how the browser talks to the API (Deliverable 1 emphasis). The diagram below should reflect **your** Vue app: routing, views, stores/services, API client, and shared UI—not cloud vendor marketing slides unless that is intentionally your visualization template.

![Front-end SPA architecture (Vue 3)](https://github.com/user-attachments/assets/5d27a7e6-b851-459c-ab21-deaae0036633)
---
