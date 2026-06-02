<div align="center">

# 🎁 Digital Voucher & Gift Card Platform

**End-to-end e-commerce platform for buying and delivering digital vouchers and gift cards — instantly.**

Built as a freelance project · From system architecture through to production deployment · Delivered in 3 months

[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com)
[![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com)
[![Azure Key Vault](https://img.shields.io/badge/Azure%20Key%20Vault-0078D4?style=flat&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/en-us/products/key-vault)

</div>

---

## 📌 Overview

A client needed a complete digital voucher and gift card marketplace built from scratch — no existing codebase, no team, a defined scope and a tight deadline.

The result: a fully production-ready platform covering everything from a consumer-facing storefront to full admin operations, multi-provider fulfillment, financial wallet management, and enterprise-grade security.

**What the platform delivers:**
- Consumers can browse, purchase, and instantly receive digital gift card codes
- Admins manage the full catalog, providers, inventory, orders, and financials
- The system handles multi-provider fulfillment automatically with full resilience
- Every transaction is secured, audited, and encrypted at rest

---

## 🖼️ Screenshots

### Admin Dashboard
![Admin Dashboard](screenshots/Dashboard.png)

### Consumer Storefront
![Landing Page](screenshots/landing.png)

### Product Page
![Product Page](screenshots/product.png)

### Purchase Confirmation
![Purchase Flow](screenshots/purchase.png)

### Provider Management
![Provider Dashboard](screenshots/Provider-Dashboard.png)

### Gift Card Catalog
![Gift Cards](screenshots/Gift-Cards-Dashboard.png)

### Category Management
![Categories](screenshots/Categorie-Dashboard.png)

---

## 🧱 Architecture

The backend is built on **Clean Architecture** with three clearly separated layers:

```
├── Api              → HTTP layer: controllers, middleware, authentication, request/response
├── Application      → Use cases: MediatR commands/queries, DTOs, validation (FluentValidation)
├── Core             → Business logic: domain entities, interfaces, use cases, domain rules
└── Infrastructure   → Implementation: EF Core, providers, encryption, external services
```

**Layer responsibilities:**

| Layer | Responsibility |
|-------|----------------|
| **Api** | HTTP routing, middleware, authentication — no business logic |
| **Application** | Orchestrates use cases via MediatR — commands, queries, handlers, DTOs |
| **Domain** | Pure business logic — entities, value objects, aggregates — no external dependencies |
| **Infrastructure** | Implements interfaces defined in Domain/Application — EF Core, Redis, email, file storage |

**Principles applied throughout:**
- All dependencies point inward — Infrastructure depends on Application/Domain, never the reverse
- Application layer orchestrates use cases via MediatR — keeping Domain completely decoupled from infrastructure
- Domain logic is completely isolated from infrastructure concerns

**Domain-Driven Design** governs the Domain layer:
- Aggregates own and enforce their invariants
- Domain entities encapsulate business rules at the model level
- No anemic domain models — behavior lives with the data

**CQRS with MediatR** drives the Application layer:
- Commands for write operations (CreateOrderCommand, FulfillVoucherCommand)
- Queries for read operations (GetWalletBalanceQuery, GetOrderStatusQuery)
- Pipeline behaviors for cross-cutting concerns (validation, logging, transaction handling)

---

## ⚙️ Fulfillment Engine

The most complex component of the platform. Handles order routing and fulfillment across multiple external voucher providers with full resilience built in.

**Order flow:**
1. Order is placed → engine selects the optimal provider based on availability and ranking
2. Fulfillment is executed with layered resilience:

| Mechanism | Behavior |
|---|---|
| **Retry logic** | Configurable retry attempts with back-off per provider |
| **Circuit breaker** | After 3 consecutive failures, provider suspended for 30s automatically |
| **Concurrency throttling** | Max simultaneous requests per provider enforced via SemaphoreSlim |
| **Idempotency** | Every fulfillment attempt recorded — duplicate fulfillment impossible by design |
| **Auto-recovery** | Suspended providers recover automatically — zero manual intervention |

**Idempotency implementation detail:**
- Hybrid approach: Redis (primary, 24h TTL) + PostgreSQL (fallback if Redis unavailable)
- Idempotency key written before execution begins
- On retry, cached response returned without reprocessing
- Response body stored, not just a flag — ensures correct response on partial failures

The engine is entirely custom-built — no third-party resilience libraries.

---

## 🔐 Security

Security is layered at every level of the system.

### Voucher Code Encryption
- Codes encrypted at rest using **AES-GCM** (authenticated encryption with tamper detection)
- A cryptographically random **12-byte nonce** generated per record — every stored code is unique even with identical plaintext
- Authentication tag validates integrity on every read

### Authentication — 3 Layers
| Layer | Purpose |
|---|---|
| **OTP** | Account verification on registration and sensitive actions |
| **JWT bearer tokens** | Stateless session auth with refresh token rotation |
| **API key auth** | Programmatic and partner access |

### Authorization
- **RBAC** — role-based access control across admin and consumer surfaces
- Granular permissions enforced at the API layer

### Audit Logging
- Every write operation captured in a full audit trail
- Tracks: action type, entity, entity ID, timestamp, and acting user
- Implemented as an **EF Core interceptor** — transparent to the rest of the codebase

### Secrets Management
- All sensitive configuration managed via **Azure Key Vault**
- Zero secrets in the codebase or environment variables

### Public ID Obfuscation
- Internal database IDs are never exposed in the public API
- A prefixed consumer item ID system maps public-facing identifiers to internal ones transparently — preventing enumeration and information leakage

---

## 💰 Wallet System

Users maintain wallet balances used for purchases across the platform.

- **Multi-currency support** — balances stored per currency, no implicit conversions
- **Explicit transactions** — every debit and credit is a named, traceable operation
- **Top-up flow** — users can add funds to their wallet at any time
- **Precision by design** — no silent rounding, no currency conversion surprises at checkout

---

## 📊 Admin Dashboard

A complete operational interface for managing every aspect of the platform:

**Catalog**
- Gift card management — denominations, pricing, availability, country/currency targeting
- Category management — multi-country, icon support, active/inactive control
- Provider management — margin configuration, category mapping, real-time sync status

**Orders & Inventory**
- Full order lifecycle — status tracking, refund processing, order details
- Prepaid inventory — bulk import via CSV, inventory aging reports
- Provider performance monitoring — orders today, success rates, last sync

**Financial Reports**
- Sales ledger
- Margin analysis
- Inventory aging
- Provider performance

**Account Management**
- RBAC-based user and role management
- Full audit log viewer

---

## 🛍️ Consumer Storefront

Built with **React + TypeScript (Vite)**:

- Landing page with featured categories and popular gift cards
- Category browsing and full-text search
- Product detail pages with region/currency selection and denomination picker
- Checkout flow with wallet balance payment
- Instant digital code delivery — masked display with reveal and copy functionality
- Order receipt with download option
- Light / dark mode toggle
- Instant Delivery · Secure Checkout · 24/7 Support indicators throughout

---

## 🐳 Infrastructure & Deployment

| Concern | Solution |
|---|---|
| Containerization | Docker — backend and frontend fully containerized |
| Secrets | Azure Key Vault — environment-agnostic secrets management |
| Database | PostgreSQL via EF Core with code-first migrations |
| API documentation | Swagger / OpenAPI |
| Version control | Git |
| Project management | Jira |

---

## 🔧 Full Tech Stack

| Layer | Technology |
|---|---|
| Backend framework | ASP.NET Core 8 |
| Language | C# |
| Architecture pattern | Clean Architecture + Domain-Driven Design + CQRS |
| Mediator | MediatR |
| ORM | Entity Framework Core |
| Database | PostgreSQL |
| Caching | Redis |
| Frontend framework | React + TypeScript (Vite) |
| Authentication | JWT + OTP + API Key |
| Encryption | AES-GCM |
| Containerization | Docker |
| Secrets management | Azure Key Vault |
| Reporting | DevExpress |
| API style | RESTful APIs |
| API docs | Swagger |

---

## 📁 Repository Note

> This repository contains **documentation and screenshots only**.  
> The full codebase is proprietary and confidential per the client agreement.  
> Available for review upon request in a private setting.

---

<div align="center">

## 👤 Noor Abu Al-Enab

Fullstack .NET Developer · Clean Architecture · ASP.NET Core · React · Open to Remote

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/noor-abu-al-enab/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/noor-abu-al-enab)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:noor.abu.alenab@gmail.com)

</div>
