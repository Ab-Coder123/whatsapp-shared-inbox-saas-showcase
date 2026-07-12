# Technical Architecture & System Engineering Specification

This document provides a deeply technical, highly detailed architectural specification of the **WhatsApp Shared Inbox & CRM Enterprise SaaS Solution**. It outlines our Domain-Driven Design (DDD) methodology, layered decoupling strategy, real-time synchronization pipelines, security invariants, and data models.

---

## Table of Contents
1. [Executive Architectural Summary](#1-executive-architectural-summary)
2. [Domain-Driven Design (DDD) Layered Backend](#2-domain-driven-design-ddd-layered-backend)
   - [Domain Layer (Pure Business Logic)](#21-domain-layer-pure-business-logic)
   - [Application Layer (Use Cases & DTOs)](#22-application-layer-use-cases--dtos)
   - [Infrastructure Layer (Persistence & WordPress Adapters)](#23-infrastructure-layer-persistence--wordpress-adapters)
   - [Presentation Layer (REST Controllers)](#24-presentation-layer-rest-controllers)
3. [Decoupled Frontend & Reactive EventBus Architecture](#3-decoupled-frontend--reactive-eventbus-architecture)
   - [Single Source of Truth State Architecture](#31-single-source-of-truth-state-architecture)
   - [Real-Time Polling & Diff-Based Rendering Pipeline](#32-real-time-polling--diff-based-rendering-pipeline)
4. [Database Schema & Relational Data Architecture](#4-database-schema--relational-data-architecture)
5. [Security, Nonce Invariants & Capability Guards](#5-security-nonce-invariants--capability-guards)
6. [Resilience, Automated Diagnostics & Error Recovery](#6-resilience-automated-diagnostics--error-recovery)

---

## 1. Executive Architectural Summary

Traditional WordPress plugin development suffers from tight coupling: database queries (`$wpdb`), HTML template generation, and external API requests are often interleaved within single procedural files. 

Our **WhatsApp Shared Inbox** architecture strictly decouples the application into two independent subsystems:
- **Backend Subsystem:** A strictly typed PHP 8.1+ modular domain architecture operating purely as a REST API server.
- **Frontend Subsystem:** A modern, state-driven Vanilla ES6+ Single Page Application (SPA) embedded inside the WordPress admin dashboard, communicating exclusively via structured JSON payloads over REST and Real-Time EventBus channels.

```mermaid
graph TB
    subgraph SPA [Frontend SPA Layer]
        UI[Component Views & Template Renderers]
        State[Global Application State Store]
        Bus[Reactive EventBus]
        Transport[AjaxPollingTransport / REST Client]
    end

    subgraph WP [WordPress PHP 8.1+ Decoupled Backend]
        Guard[WpwiRestPermissionGuard & Nonce Check]
        Controllers[Presentation: AbstractWpwiRestController]
        UseCases[Application: Workflow Use Case Interactors]
        Domain[Domain: Entities, Aggregates & Interfaces]
        Repo[Infrastructure: MySQL / $wpdb Repositories]
    end

    UI --> State
    State <--> Bus
    Bus <--> Transport
    Transport -->|X-WP-Nonce Secured REST| Guard
    Guard --> Controllers
    Controllers --> UseCases
    UseCases --> Domain
    UseCases --> Repo
    Repo -.->|Implements| Domain
```

---

## 2. Domain-Driven Design (DDD) Layered Backend

The PHP codebase adheres strictly to strict typing (`declare(strict_types=1);`) and Dependency Inversion Principles (DIP). Each modular feature (`Inbox`, `Messages`, `Contacts`, `Notes`, `Tags`, `Realtime`, `Diagnostics`) is structured into four concentric layers:

```
includes/Features/<BoundedContext>/
├── Domain/           # Zero external dependencies (Pure PHP)
├── Application/      # Orchestrators and Use Cases
├── Infrastructure/   # Database, File System & External API Adapters
└── Presentation/     # HTTP / REST API Controllers
```

### 2.1 Domain Layer (Pure Business Logic)
The **Domain Layer** contains enterprise invariants and business rules. Crucially, it has **zero dependencies on WordPress core functions (`$wpdb`, `get_option`, etc.)**.
- **Entities & Aggregates:** Rich domain objects such as `Conversation`, `Message`, `Contact`, and `InternalNote` that enforce state integrity (e.g., verifying 24-hour WhatsApp business window rules before allowing outbound template bypasses).
- **Value Objects:** Immutable wrappers such as `WhatsAppPhoneIdentifier` and `MessageStatus` ensuring data validity upon construction.
- **Repository Interfaces:** Contract interfaces (e.g., `ConversationRepositoryInterface`) defining storage operations without knowing the underlying persistence engine.

### 2.2 Application Layer (Use Cases & DTOs)
The **Application Layer** orchestrates domain entities to fulfill explicit user actions:
- **Use Case Interactors:** Single-responsibility service classes such as `AssignConversationUseCase` or `SendOutboundMessageUseCase`.
- **Data Transfer Objects (DTOs):** Strongly typed input/output objects preventing untyped array pollution between HTTP controllers and domain services.

### 2.3 Infrastructure Layer (Persistence & WordPress Adapters)
The **Infrastructure Layer** implements domain contracts using concrete WordPress technologies:
- **MySQL Repositories:** Implementations using `$wpdb->prepare()` to execute parameterized queries against custom optimized database tables.
- **External Connectors:** Meta / WhatsApp Cloud API REST clients handling OAuth access tokens, webhook signature verification (`X-Hub-Signature-256`), and rate-limit handling.

### 2.4 Presentation Layer (REST Controllers)
Controllers extend `AbstractWpwiRestController` and register versioned REST endpoints under `wpwi/v1` and `wa-chatsync/v1`. Their sole responsibility is:
1. Validating request capabilities and security nonces.
2. Hydrating Application DTOs from HTTP request bodies.
3. Invoking the appropriate Use Case Interactor.
4. Returning standardized HTTP JSON responses (`{ "success": true, "data": [...] }`).

---

## 3. Decoupled Frontend & Reactive EventBus Architecture

To guarantee a fluid, instantaneous user experience comparable to Slack or native desktop apps, the frontend avoids direct DOM manipulation patterns.

### 3.1 Single Source of Truth State Architecture
All incoming conversation threads, message histories, and active filter states are stored in a centralized state manager (`window.WPWI.Shared.State`). 
- Views never read directly from the DOM to determine application state.
- Component renderers subscribe to state mutations and update only specific DOM nodes that have changed.

### 3.2 Real-Time Polling & Diff-Based Rendering Pipeline
Real-time synchronization operates via a non-blocking background transport (`AjaxPollingTransport`) querying absolute endpoints in the dedicated `wa-chatsync/v1` namespace:

```mermaid
sequenceDiagram
    autonumber
    participant Poller as AjaxPollingTransport (Interval: 3000ms)
    participant Bus as window.WPWI.Shared.State.EventBus
    participant State as Application State Store
    participant UI as Inbox List / Thread View

    Poller->>Backend (/wa-chatsync/v1/realtime/conversations): GET delta since last_updated
    Backend-->>Poller: JSON Array [Modified Conversations]
    Poller->>Bus: publish('realtime:conversations-list', payload)
    Bus->>State: reconcileConversations(payload)
    State-->>UI: emit('state:changed') -> Render changed row items only
```

---

## 4. Database Schema & Relational Data Architecture

To avoid the performance penalties of `wp_postmeta` EAV tables on high-volume messaging streams, the plugin provisions custom relational MySQL tables indexed specifically for fast thread lookups and pagination:

```mermaid
erDiagram
    WPWI_CONVERSATIONS ||--o{ WPWI_MESSAGES : contains
    WPWI_CONVERSATIONS ||--o{ WPWI_NOTES : has
    WPWI_CONVERSATIONS ||--o{ WPWI_CONVERSATION_TAGS : tagged_with
    WPWI_TAGS ||--o{ WPWI_CONVERSATION_TAGS : assigns

    WPWI_CONVERSATIONS {
        bigint id PK
        string wa_id UK
        string contact_name
        string status
        bigint assigned_user_id
        datetime last_message_at
    }

    WPWI_MESSAGES {
        bigint id PK
        bigint conversation_id FK
        string wa_message_id UK
        string direction
        text content
        string media_url
        string status
        datetime created_at
    }
```

- **Optimized Indexes:** Composite indexes on `(status, assigned_user_id, last_message_at)` allow sub-10ms queries for filtered agent inboxes even with 100,000+ archived messages.

---

## 5. Security, Nonce Invariants & Capability Guards

Security is enforced at multiple layers across every transaction:

| Security Layer | Enforcement Mechanism |
| :--- | :--- |
| **REST Nonce Verification** | Every frontend API request automatically attaches `X-WP-Nonce: window.WPWI_ADMIN.restNonce`. Controllers reject missing or expired nonces with HTTP `403 Forbidden`. |
| **Role & Capability Guards** | `WpwiRestPermissionGuard` checks WordPress user capabilities (`manage_options` for admin settings, or active agent permissions for inbox messaging) prior to executing use cases. |
| **SQL Injection Prevention** | Zero raw SQL concatenation. All database interactions utilize `$wpdb->prepare()` with strict type format specifiers (`%d`, `%s`, `%f`). |
| **XSS & Output Escaping** | All UI components run untrusted text through custom HTML sanitizers (`escapeHtml`) before injecting text content. |

---

## 6. Resilience, Automated Diagnostics & Error Recovery

Enterprise reliability features are baked into both runtime layers:
1. **Global Error Event Broadcasting:** Whenever an API call or network transport encounters an HTTP fault (`401`, `403`, `404`, `500`), the API client dispatches a global `wpwi:api-error` event. UI controllers listen to this event and trigger non-intrusive toast notifications (`[data-wpwi-toast]`), explicitly removing `hidden` attributes for immediate feedback.
2. **Diagnostics Command Center:** Built-in endpoints (`/wpwi/v1/diagnostics/queue` and `/health`) allow system administrators to inspect background job queues, webhook delivery logs, and WhatsApp API connectivity status in real time.
