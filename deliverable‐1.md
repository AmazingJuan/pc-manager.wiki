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

Team visual identity for **Computer Manager**. The product may use a separate public name; the logo represents the project team for this course.

<img width="1070" height="725" alt="Computer Manager team logo" src="https://github.com/user-attachments/assets/b65cf8c4-14c5-4603-91f8-687e66a89934" />

---

## Final verbal model

### Project description

**Computer Manager** is a web system for managing **computers**, **hardware components**, **users**, and **computer status history** in organizations—typically IT support or administrative units.

The **Vue 3** single-page application lets administrators maintain inventory, relate components to machines, assign computers to users, and review **status changes over time**. **Dashboards**, filtered **inventory and reports**, and **Chart.js** visualizations make trends and stock levels easier to understand.

Persistent data is stored in **MySQL** and exposed through a **NestJS** REST API under the **`/api`** prefix so records stay consistent across sessions and browsers.

### Scope

**Included in this version**

- **Front-end:** Vue 3 SPA (TypeScript, Vite, Vue Router, Pinia, Tailwind CSS), Axios client, JWT-aware session handling, route guards for authentication and administrator-only sections.
- **Back-end:** NestJS REST API, DTO validation, **TypeORM** entities, **JWT** authentication.
- **Domain:** computer lifecycle; user administration; hardware components linked to computers; assignment of computers to users; status values and **history of status changes**; filtering and tabular views; dashboards and charts for reporting.

**Not included in this version**

- Native mobile or desktop clients outside the browser SPA.
- Multi-tenant billing, LDAP or enterprise SSO beyond the JWT login implemented for the course.
- Real-time push or WebSocket synchronization between browsers; the application uses request/response HTTP and standard page loads or refetches.
- Integration with external procurement systems, vendor warranty APIs, or barcode or RFID hardware.

The first course milestone described browser-only persistence; this repository implements the **full-stack** stack required for the second milestone (Vue, NestJS, MySQL). User-visible goals are unchanged; persistence is handled by the server instead of the browser alone.

### Actors

| Actor | Responsibilities |
|-------|------------------|
| **Administrator** | Full access to user management, computer management, and component management (`/dashboard/users`, `/dashboard/computers`, `/dashboard/components`). Can assign computers to users, change computer status, and use all dashboards, reports, inventory views, filters, and status history. |
| **Authenticated user (non-admin)** | After login, access to the main dashboard, component report, computer report, and computer status history (`/dashboard`, `/dashboard/components/report`, `/dashboard/computers/report`, `/dashboard/computers/status-history`). Attempts to open administrator routes are redirected to the dashboard. |

### Main functionalities

- Register and edit **computers** (location, status, warranty dates, notes, linked components).
- Register and manage **users** (roles drive authorization).
- Register and manage **components** and associate them with computers.
- Assign **computers** to **users** through the domain model.
- Track **computer status** (`active`, `inactive`, `maintenance`) and record **status change history** for auditing and reporting.
- **Filter** lists by status, user, computer, or search criteria and display results in **tables**.
- **Dashboards and reports** using **Chart.js** and shared chart and layout components.
- **Authentication** with the Nest API (JWT); the front-end reads the API base URL from environment configuration.

### Benefits

- **Traceability:** a single place for machines, parts, assignments, and status over time.
- **Operational clarity:** filters and charts support stock and workload decisions.
- **Maintainability:** clear split between API, services, views, and reusable UI supports parallel work and code review.
- **Decision support:** aggregates and visuals shorten the time to answer typical inventory questions.

---

## Class diagram

The diagram focuses on **domain entities**, not Nest modules or Vue components.

The domain centers on **users**, **computers** (status, dates, notes), **components** (linked to a computer when installed), and **computer status history** entries that register changes for audit and analytics. Cardinalities and attributes follow the authoritative model in the diagram source.

![Computer Manager domain class diagram](https://github.com/user-attachments/assets/fea7b7a8-5f33-402d-b68c-c91cedc9c042)

---

## Architecture diagram

The figure describes the **front-end SPA**: navigation, views, client-side services and state, shared UI, and how the browser calls the REST API. It reflects the Vue 3 application structure and its interaction with **`/api`** on the NestJS server.

![Front-end SPA architecture (Vue 3)](https://github.com/user-attachments/assets/5d27a7e6-b851-459c-ab21-deaae0036633)
