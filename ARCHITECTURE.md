# Technical Architecture & Engineering Decisions

This document outlines the architectural blueprints, design patterns, and decoupling principles applied across the **WhatsApp Shared Inbox** enterprise SaaS solution.

---

## 1. Domain-Driven Design (DDD) Layers

Our PHP 8.1+ modular architecture strictly separates responsibilities into four distinct layers:

```
includes/Features/<FeatureName>/
├── Domain/           # Pure business logic, Entities, Value Objects, & Repository Interfaces
├── Application/      # Use Cases, DTOs, and Workflow Services
├── Infrastructure/   # Database queries ($wpdb), WordPress hooks, and external API connectors
└── Presentation/     # REST Controllers & JSON response formatters
```

### Key Rules:
- **No Direct DB Queries in Controllers:** Controllers invoke Application Use Cases, which depend on Domain interfaces implemented by Infrastructure repositories.
- **Strict Typing:** Strict PHP 8.1 types (`declare(strict_types=1);`) are enforced across all domain entities and DTOs.

---

## 2. Frontend State & EventBus Synchronization

To eliminate tight coupling between asynchronous REST polling and DOM rendering, the frontend uses an event-driven architecture via `window.WPWI.Shared.State.EventBus`.

```mermaid
sequenceDiagram
    autonumber
    participant Poller as AjaxPollingTransport
    participant Bus as EventBus
    participant State as ApplicationState
    participant UI as InboxView / Toast UI

    Poller->>Bus: publish('realtime:conversations-list', payload)
    Bus->>State: reduceState(conversations)
    State-->>UI: Trigger targeted row render (Diff only)
    Poller->>Bus: publish('api:error', err)
    Bus-->>UI: showToast(errorMsg, 'error')
```

---

## 3. Security & Nonce Verification Matrix

Every REST communication adheres to WordPress Enterprise Security standards:
- **API Transport:** All requests automatically inject `X-WP-Nonce: WPWI_ADMIN.restNonce`.
- **Backend Guard:** `WpwiRestPermissionGuard` validates capabilities (`manage_options` / assigned agent roles) before executing use cases.
- **Payload Sanitization:** All inbound inputs pass through WordPress sanitization helpers (`sanitize_text_field`, `absint`) before reaching domain entities.
