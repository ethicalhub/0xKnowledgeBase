# The RADIO Framework

A structured approach to answer Front End System Design interviews.

| Letter | Step | Objective | Duration |
|---|---|---|---|
| **R** | Requirements exploration | Understand the problem, determine scope | < 15% |
| **A** | Architecture / High-level design | Identify key components and relationships | ~ 20% |
| **D** | Data model | Define entities, fields, and ownership | ~ 10% |
| **I** | Interface definition (API) | Define APIs between components | ~ 15% |
| **O** | Optimizations and deep dive | Discuss improvements and tradeoffs | ~ 40% |

---

## R — Requirements Exploration

Ask clarifying questions before designing anything. Treat the interviewer like a PM.

**Key questions to ask:**
- What are the main use cases / which parts of the product should we focus on?
- What are the **functional** requirements? (core flows the product can't work without)
- What are the **non-functional** requirements? (performance, scalability, UX)
- What are the core features vs nice-to-haves?
- What platforms need to be supported? (desktop/tablet/mobile)
- Is offline support needed?
- Who are the main users?

> Write down agreed requirements and refer back to them throughout the interview.

---

## A — Architecture / High-level Design

Draw a diagram with rectangular boxes for components and arrows for data flow.

**Common components in FE architecture:**

| Component | Responsibility |
|---|---|
| **Server** | Treat as black box; exposes HTTP/WebSocket APIs |
| **View** | What the user sees; contains client-only state |
| **Controller** | Handles user interactions; bridges store and view |
| **Model / Client Store** | Where data lives; app-wide state |

**Things to consider:**
- Separation of concerns — each component has a clear, scoped purpose
- Where should computation happen — client vs server tradeoffs

**Example (News Feed):**
- `Server` → serves feed data via HTTP API
- `Controller` → handles requests, manages data flow
- `Client Store` → holds server-fetched data
- `Feed UI` → list of posts + composer
- `Feed Post` → individual post with like/comment/share
- `Post Composer` → UI for creating new posts

---

## D — Data Model

Identify data entities, their fields, and where they live.

Two types of data:
- **Server-originated** — comes from DB, shared across users/devices (e.g. posts, user profiles)
- **Client-only (state)**
  - *To be persisted* — user input that will be sent to server (e.g. form data)
  - *Ephemeral* — temporary UI state (e.g. tab selection, validation errors, expanded sections)

**Example (News Feed):**

| Source | Entity | Belongs to | Fields |
|---|---|---|---|
| Server | Post | Feed Post | id, content, image, author, reactions, created_time |
| Server | Feed | Feed UI | posts[ ], pagination metadata |
| Server | User | Client Store | id, name, profile_photo_url |
| User input | NewPost | Post Composer | message, image |

---

## I — Interface Definition (API)

Define how components communicate — name, parameters, and response.

**Server ↔ Client (HTTP):**

```
GET /feed
Params: { size: 10, cursor: "abc123" }

Response:
{
  pagination: { size: 10, next_cursor: "xyz" },
  results: [
    { id, author, content, image, reactions, created_time }
  ]
}
```

**Client ↔ Client (JavaScript functions):**
- Define function name, parameters, and return value
- Or events being emitted/listened to

**For UI Components:**
- Treat as component props (React-style)
- Cover customization options, callbacks, slots, theming

---

## O — Optimizations and Deep Dive

Spend ~40% of the session here. Cover areas relevant to the product and your strengths.

**Topics to consider:**

| Area | Examples |
|---|---|
| **Performance** | Lazy loading, code splitting, caching, bundle size |
| **User Experience** | Loading states, error states, empty states, animations |
| **Network** | Pagination strategies, polling vs WebSockets, retry logic |
| **Accessibility (a11y)** | ARIA roles, keyboard navigation, screen reader support |
| **Multilingual / i18n** | RTL support, locale-aware formatting |
| **Multi-device** | Responsive design, touch interactions |
| **Security** | XSS, CSRF, input sanitization |

> Focus on what's **unique to the product** and where **you have depth**. Don't try to cover everything.
