# GPMS Backend

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4) ![SQL Server](https://img.shields.io/badge/SQL%20Server-EF%20Core%208-CC2927) ![SignalR](https://img.shields.io/badge/SignalR-real--time-blue) ![Docker](https://img.shields.io/badge/Docker-ready-2496ED)

**Garment Production Management System** — a backend API for a garment
manufacturing management system (ERP), built with ASP.NET Core 8 and Clean Architecture.

> **Summary:** GPMS is a REST API for managing the full workflow of a garment factory,
> from customer orders to production planning, worker assignment, cutting notebooks and delivery.
> Built with ASP.NET Core 8, Clean Architecture, EF Core (SQL Server), JWT authentication,
> SignalR real-time comments, and Docker.

---

## System Design

<p align="center">
  <img src="https://res.cloudinary.com/dnrshhldc/image/upload/v1796794064/gpms-system-design_tsruzs.png" alt="System Design" />
</p>

## Database Schema

![Schema](https://res.cloudinary.com/dnrshhldc/image/upload/v1796794323/db-schema_x7kn0u.png)

---

## Introduction

GPMS is a production workflow management system (ERP) for garment factories. From the moment
a customer order is received until delivery, the entire flow is tracked through a single
API: order management, production planning, task assignment, attendance tracking,
quality control, and delivery.

---

## My Contributions

> This is a team project. My part:

- **Roles:** Project Manager (PM), Business Analyst (BA), Backend Developer
- **Modules:** Production lifecycle, Output-based attendance tracking, Payment, Delivery and sending output to customers
- **Specific work:**
  - **Production lifecycle (`ProductionController`, `ProductionService`):**
    - Create a production from an approved order (auto-approved when created by an Owner), approve / reject with a reason, approve or request changes to the production plan, and reassign the PM.
    - Status flow: Pending → Approved → Plan Pending Review → In Production → Done. The order status is updated in the same transaction.
    - A production can only be completed when all of its parts (`ProductionPart`) are done.
    - Issue logs, progress chart, per-worker productivity score, and output history.
  - **Output-based attendance tracking (work logs):**
    - Workers log output per production part, color and size; only assigned workers can log.
    - The system blocks a total output above the ordered quantity, and blocks new logs once the production is done.
    - The PM approves the actual quantity and locks the work log; the part status updates automatically from the approval result.
  - **Payment:**
    - Mark approved work logs as paid (`IsPayment`) in a single transaction.
    - A work log that has been paid cannot be approved again.
  - **Delivery and sending output to customers:**
    - Create delivery batches per (color, size), limited by the approved output of the last part minus what is already shipped or shipping.
    - The customer confirms received / not received (Yes/No); guest orders are confirmed automatically.
  - **PM / BA:** analyzed the garment-factory business process and defined the status flows above.

---

## Architecture

The project is split into 4 layers following Clean Architecture:

```
GPMS_BE.sln
├── GMPS.API            # Presentation layer
├── GPMS.APPLICATION    # Application layer (interfaces, services, DTOs)
├── GPMS.DOMAIN         # Domain layer (entities, constants)
└── GPMS.INFRASTRUCTURE # Infrastructure layer (EF Core, repos, integrations)
```

**Dependency flow:**

```
API → APPLICATION → DOMAIN
      INFRASTRUCTURE → APPLICATION + DOMAIN
```

- `GPMS.DOMAIN` has no dependency on any other layer. Entities and constants
  are defined here.
- `GPMS.APPLICATION` defines the repository and service interfaces. It contains
  no concrete implementations.
- `GPMS.INFRASTRUCTURE` implements those interfaces using EF Core
  (SQL Server), Cloudinary, MailKit, and the SignalR chat service.
- `GMPS.API` is the single entry point — it registers DI, configures middleware,
  and exposes REST endpoints and SignalR hubs.

**Technical notes:**

- The database follows a **database-first** approach with EF Core — SQL Server models
  are mapped to domain entities via AutoMapper
  (`SqlServerToEntityProfile` in Infrastructure).
- **Unit of Work** groups database operations into a single transaction,
  avoiding partial commits when handling complex orders.
- Two response cache profiles are preconfigured: `NoCache` and `Any-60`
  (60 seconds).
- Logging writes to SQL Server only at `Warning` level and above, and ignores
  framework source contexts (`Microsoft.*`, `EntityFrameworkCore.*`).

---

## Technical Highlights

- **4-layer Clean Architecture:** interfaces are clearly separated from implementations,
  making it easy to test and to swap infrastructure components (Cloudinary, Gmail, OpenRouter).
- **HATEOAS:** responses are wrapped in `RestDTO<T>`, which holds `Data`, pagination info (`PageIndex`, `PageSize`, `RecordCount`) and `Links` (`Href`, `Rel`, `Type`). The main responses return a `self` link plus some related links (for example history, or the leave request list) so clients can discover the next step.
- **Unit of Work:** ensures the operations of an order workflow either all succeed or all fail.
- **Order status history tracking:** every approval / rejection / cancellation is recorded in
  `OHistoryUpdate`, together with the rejection reason.
- **Skill-based assignment:** workers are assigned to production parts (`ProductionPart`) based on
  `WorkerSkill` and `WorkerRole`.
- **JWT for SignalR:** the token is read from the query string in `JwtBearerEvents.OnMessageReceived`
  so that WebSocket connections can authenticate against the hubs.
- **Real-time comments:** comments on orders and production update live through SignalR.
- **Structured logging:** Serilog writes to SQL Server (`LOG_EVENTS`) for error tracing.

---

## Key Features

### Order Management
- Create orders from customers (both guests and registered accounts)
- Approve / reject / cancel orders, with the rejection reason stored
- Track status change history (`OHistoryUpdate`)
- Attach product images via Cloudinary

### Production Planning
- Create production plans linked to orders
- Split plans into `ProductionPart`s (production steps)
- Assign workers to each step by skill (`WorkerSkill`)
- Record work logs and raise issue logs

### Cutting Notebook
- Create and track cutting notebooks, logging each cutting session
- Linked to `ProductionPartOrderSize` to manage quantities per size

### Human Resources
- Role-based access control: Admin, Owner, Manager, Worker
- Leave requests (`LeaveRequest`) with an approve/reject workflow
- Worker roles (`WorkerRole`) used for step assignment

### Delivery
- Plan deliveries and confirm receipts

### Supporting Systems
- **Email**: send notifications via Gmail (MailKit + Google Gmail API)
- **Cloudinary**: upload and store order / template images
- **AI Chatbox**: OpenRouter integration (Gemini 2.5 Flash) as an assistant
- **Logging**: Serilog structured logs stored in SQL Server (`LOG_EVENTS`)
- **Comments**: comments on orders and production, real-time via SignalR
- **Templates**: production template definitions (TemplateDefinition + steps)

---

## Tech Stack

| Component | Details |
|---|---|
| Runtime | .NET 8 / ASP.NET Core 8 |
| ORM | Entity Framework Core 8 (SQL Server) |
| Auth | JWT Bearer (`Microsoft.AspNetCore.Authentication.JwtBearer`) |
| Real-time | ASP.NET Core SignalR |
| Object mapping | AutoMapper 13 |
| Logging | Serilog + Serilog.Sinks.MSSqlServer |
| Image storage | Cloudinary (CloudinaryDotNet) |
| Email | MailKit + Google.Apis.Gmail |
| AI | OpenRouter API (Gemini 2.5 Flash) |
| Doc parsing | DocumentFormat.OpenXml |
| Containerization | Docker (multi-stage build) |
| API docs | Swagger / Swashbuckle |
| Testing | xUnit (unit tests + integration tests) |

---

## API Overview

All endpoints are prefixed with `/api/`; most return `RestDTO<T>` with HATEOAS-style `Links`. Some endpoints require a JWT Bearer
token, and some are restricted to specific roles.

| Controller | Description |
|---|---|
| `AccountController` | Login, registration, change password |
| `UserController` | Staff management |
| `WorkerController` | Worker information and assignment |
| `WorkerRoleController` | Worker role management |
| `CustomerController` | Customer management |
| `OrderController` | Orders: create, approve, cancel, reject |
| `OrderRejectController` | Order rejection reasons |
| `ProductionController` | Production plans |
| `ProductionPartController` | Production steps, assignment, work logs |
| `CuttingNoteBookController` | Cutting notebooks |
| `TemplateController` | Production templates |
| `LeaveRequestController` | Leave requests |
| `CommentController` | Comments on orders / production |
| `ChatController` | AI chatbox (OpenRouter) |
| `EmailController` | Send email notifications |
| `ImageController` | Upload images to Cloudinary |
| `PermissionController` | User permissions |
| `RoleController` | Role management |
| `LogController` | View system logs |

---

## Real-time

Two SignalR hubs are mounted:

- `/hubs/chat` — real-time AI chat
- `/hubs/comments` — live comment updates without reloading

SignalR connections must pass the JWT token via the query string `?access_token=<token>`
(configured in `JwtBearerEvents.OnMessageReceived`).

---

## Docker

The multi-stage build separates the build and runtime stages to keep the image small:

- Build stage uses `dotnet/sdk:8.0`
- Runtime stage uses `dotnet/aspnet:8.0`
- Layer caching is optimized by copying the `.csproj` files and running
  `dotnet restore` before copying the source code.

```bash
docker compose up --build
```

