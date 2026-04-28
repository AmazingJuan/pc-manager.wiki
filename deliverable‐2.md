# Deliverable 2

Consolidated document for items 1 and 2 of the second deliverable (diagrams).

---

## 1. Class diagram (domain)

```mermaid
classDiagram
  direction LR
  class User {
    - id : Integer
    - name : String
    - username : String
    - email : String
    - password : String
    - role : String
    - createdAt : Date
    - computers : Computer[]
    +CRUD()
  }
  class Computer {
    - id : Integer
    - name : String
    - location : String
    - status : String
    - purchaseDate : Date
    - warrantyExpirationDate : Date
    - notes : String
    - createdAt : Date
    - userId : Integer
    - user : User | null
    - components : Component[]
    - computerStatusHistories : ComputerStatusHistory[]
    +CRUD()
  }
  class Component {
    - id : Integer
    - name : String
    - status : String
    - type : String
    - manufacturer : String
    - model : String
    - serialNumber : String
    - purchaseDate : Date
    - price : Integer
    - createdAt : Date
    - computerId : Integer
    - computer : Computer | null
    +CRUD()
  }
  class ComputerStatusHistory {
    - id : Integer
    - previousStatus : String
    - newStatus : String
    - changedAt : Date
    - computerId : Integer
    - computer : Computer
    +CRUD()
  }
  User "1" --> "0..*" Computer
  Computer "1" --> "0..*" Component
  Computer "1" --> "0..*" ComputerStatusHistory
```
### 1.1 Changes since Deliverable 1

[Briefly document entity refactors if any.]

### 1.2 Diagram

Insert image or source link.

```
[Placeholder for image]
```

---

## 2. Architecture diagrams

### 2.1 Simplified view: SPA + REST API + clients

Shows how users consume the front-end, how the front-end calls the back-end, and how the back-end reaches persistent data **without** detailing every internal layer (that belongs in the next diagrams).

```
[Placeholder for diagram]
```

**Description:** [text accompanying the figure.]

---

### 2.2 Front-end architecture (SPA)

**Focus:** client (browser), static hosting or CDN if applicable, internal SPA layers (router, views, services, state, components, utilities).

| Layer | Responsibility |
|-------|----------------|
| | |

```
[Placeholder for diagram]
```

---

### 2.3 Back-end architecture (REST API — NestJS)

**Focus:** typical layers: controllers, services, DTOs/validation, persistence (TypeORM), modules, security (JWT).

| Layer | Responsibility |
|-------|----------------|
| | |

```
[Placeholder for diagram]
```

---