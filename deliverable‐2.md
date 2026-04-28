# Deliverable 2

Consolidated document for items 1 and 2 of the second deliverable (diagrams).

---

## 1. Class diagram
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
    - computer : Computer | null
    +CRUD()
  }
  class ComputerStatusHistory {
    - id : Integer
    - previousStatus : String
    - newStatus : String
    - changedAt : Date
    - computer : Computer
    +CRUD()
  }
  User "1" -- "0..*" Computer
  Computer "1" -- "0..*" Component
  Computer "1" -- "0..*" ComputerStatusHistory
```
---

## 2. Architecture diagrams

### 2.1 Simplified view: SPA + REST API + clients

<img width="931" height="421" alt="diagramas_arquitectura-1  Vista general drawio (1)" src="https://github.com/user-attachments/assets/ba79dbaa-fadd-4e85-bc3a-a09d336a056b" />

### 2.2 Front-end

<img width="1371" height="741" alt="Diagrama SPA drawio" src="https://github.com/user-attachments/assets/1a556e06-018e-4e91-b77c-a8b28990eca3" />



---

### 2.3 Back-end architecture (REST API — NestJS)
<img width="1791" height="822" alt="backend drawio" src="https://github.com/user-attachments/assets/76578350-40cf-4875-83b8-b3dcaa51428d" />

