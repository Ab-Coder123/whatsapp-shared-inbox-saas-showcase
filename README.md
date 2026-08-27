# WhatsApp Shared Inbox & CRM Integration (SaaS Showcase)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-24%2F7%20Online-00D26A?style=for-the-badge&logo=whatsapp&logoColor=white)]([https://dev-drain-shaerd-inbox.pantheonsite.io/wp-admin/](https://dev-drain-shaerd-inbox.pantheonsite.io/wp-admin/admin.php?page=wpwi-inbox))
[![Architecture](https://img.shields.io/badge/Architecture-Decoupled%20REST%20%2F%20EventBus-4F46E5?style=for-the-badge)](#technical-architecture)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-success?style=for-the-badge)](#core-capabilities)

> **Important Notice:**  
> This repository is a **Technical Showcase & Architectural Overview** for a commercial WordPress SaaS product. To protect intellectual property and proprietary SaaS business logic, backend domain implementations are kept private. You are invited to explore the fully interactive **Live Demo** below and review our technical architecture documentation.

---

## 🌐 Live Interactive Demo (24/7 Access)

Experience the live application instantly—no local installation or configuration required:

- **Demo URL:** [https://dev-drain-inbox.pantheonsite.io/wp-admin/admin.php?page=wpwi-inbox](https://dev-drain-inbox.pantheonsite.io/wp-admin/admin.php?page=wpwi-inbox)
- How to Start : https://darins-inbox-landing.vercel.app/#setup
- **Demo Credentials:**  
  - **Username:** `demo123`  
  - **Password:** `demo123123`

*Feel free to test sending messages, toggling emojis, managing contacts, assigning conversations, and exploring real-time UI state transitions.*

---

## 🚀 Executive Summary

**WhatsApp Shared Inbox** is an enterprise-grade WordPress CRM & multi-agent communication suite built to synchronize WhatsApp Business conversations directly inside WordPress. Designed around strict **Modular Domain-Driven Design (DDD)** and a **Decoupled Frontend/Backend Architecture**, it empowers support and sales teams to collaborate in real time.

### Why Built Decoupled?
Traditional WordPress plugins mix HTML rendering with SQL queries. Our platform decouples the presentation layer from the PHP backend:
1. **Strict REST API Backend:** PHP 8.1+ domain services expose versioned, nonce-secured REST endpoints (`wpwi/v1` and `wa-chatsync/v1`).
2. **State-Driven Frontend:** Vanilla ES6+ JavaScript architecture leveraging a reactive `EventBus` and single-source-of-truth application state—zero spaghetti DOM manipulation.

---

## ✨ Core Capabilities

| Feature Area | Technical Highlight |
| :--- | :--- |
| **Real-Time Shared Inbox** | Decoupled polling engine (`AjaxPollingTransport`) with state-diffing to prevent duplicate DOM repaints. |
| **Rich Media Composer** | Supports text, voice recording (WebM via `MediaRecorder API`), file attachments, and emoji insertion. |
| **Team Collaboration** | Internal agent notes, conversation assignment history, and custom classification tags. |
| **Automated Diagnostics** | Built-in queue diagnostics, health monitoring endpoints, and automatic retry guards. |
| **Enterprise Security** | Every request is guarded by WordPress REST Nonce validation (`X-WP-Nonce`) and strict role-based access control. |

---

## 🏗️ Technical Architecture

```mermaid
graph TD
    subgraph Frontend [Decoupled JS Frontend]
        UI[UI Views & Templates] --> State[Shared Application State]
        State <--> Bus[window.WPWI.Shared.State.EventBus]
        Bus <--> Transport[AjaxPollingTransport / REST Client]
    end

    subgraph Backend [WordPress PHP 8.1+ Modular Backend]
        Transport -->|X-WP-Nonce Secured REST| RestCtrl[Presentation / REST Controllers]
        RestCtrl --> Domain[Domain Entities & Repositories]
        Domain --> DB[(WordPress Custom Database Tables)]
    end
```

---

## 📁 Repository Structure

```
whatsapp-shared-inbox-showcase/
├── README.md               # Executive Overview & Live Demo Access
└── ARCHITECTURE.md         # In-Depth Technical Architecture & Event Synchronization
```

---

## 📬 Contact & Portfolio

Interested in the architectural decisions or looking for an experienced Full-Stack / Backend Engineer capable of architecting complex SaaS products? Reach out via GitHub or LinkedIn!
