# Table of Contents

- [Team Info](#team-info)
  - [Team Name](#team-name)
  - [Logo](#logo)
- [Final Verbal Model](#final-verbal-model)
  - [Project Description](#project-description)
  - [Scope](#scope)
  - [Actors](#actors)
  - [Main Functionalities](#main-functionalities)
  - [Benefits](#benefits)
- [Class Diagram](#class-diagram)
- [Architecture Diagram](#architecture-diagram)

---

# Logo

<img width="1070" height="725" alt="logo" src="https://github.com/user-attachments/assets/b65cf8c4-14c5-4603-91f8-687e66a89934" />


# Final Verbal Model

## Project Description

`Computer Manager` is a Single Page Application designed to manage computers, components, users, and status history within an organization, especially in IT support or administrative environments.

The system allows administrators to register and update computers, assign them to users, manage hardware components, and monitor status changes over time.  
It also includes dashboards, inventory views, reports, and visual charts to support decision-making through clear data visualization.

## Scope

The application focuses on:

- Front-end development using Vue as a SPA
- Computer lifecycle management
- User and component administration
- Assignment of computers to users
- Status tracking and status-change history
- Inventory monitoring with filters and tables
- Reports and dashboards with visual charts
- Local data persistence and client-side state management

The project does not include:

- A real backend server or remote database
- Complex server-side business rules
- Advanced authentication/security mechanisms
- Real-time synchronization between multiple clients

## Actors

- **Admin**
  - Can create, edit, and delete computers
  - Can create, edit, and delete users
  - Can manage hardware components
  - Can assign computers to users
  - Can change computer status
  - Can consult dashboards, reports, inventory, and status history

- **User**
  - Can view component reports or computer inventory

## Main Functionalities

- Computer registration and editing
- User registration and management
- Component registration and inventory management
- Assignment of components to computers
- Assignment of computers to users
- Computer status control (`active`, `inactive`, `maintenance`)
- Status change history tracking
- Inventory filtering by status, user, and search terms
- Reports with charts and filtered tables
- Dashboard with summarized metrics and visual analytics

## Benefits

- Improves organization and traceability of computers and components
- Centralizes information about users, hardware, and device status
- Makes maintenance and status changes easier to monitor
- Provides visual support for analysis through dashboards and reports
- Encourages modular architecture, component reuse, and maintainable code
- Helps IT teams make quicker and better-informed decisions

# Class Diagram
![computermanger drawio](https://github.com/user-attachments/assets/fea7b7a8-5f33-402d-b68c-c91cedc9c042)

# Architecture Diagram
![Marco horizontal de GCP](https://github.com/user-attachments/assets/5d27a7e6-b851-459c-ab21-deaae0036633)
