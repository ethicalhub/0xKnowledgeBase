# Types of Front End System Design Questions

Two main kinds: **(1) Applications** and **(2) UI Components**

---

## 1. Applications

- Focus on **client-side architecture**, not distributed systems
- Design high-level architecture → identify components → define APIs between them → dive into unique/interesting areas
- Common architectures: MVC, MVVM, Flux/Redux (React)

| Application | Examples | Key Focus Areas |
|---|---|---|
| News Feed | Facebook, Twitter | Feed pagination, post composer |
| Messaging | Slack, Discord | Real-time chat, message syncing |
| E-commerce | Amazon, eBay | Product listing, cart, checkout |
| Video Streaming | YouTube, Netflix | Video player, streaming |
| Collaborative Apps | Google Docs, Notion | Real-time collab, conflict resolution |
| Drawing | Figma, Excalidraw | Rendering, client state model |
| Maps | Google Maps | Map rendering, displaying locations |
| Ridesharing | Uber, Lyft | Trip booking, driver location |

---

## 2. UI Components

- Focus on **complex components**: autocomplete, dropdown, modal, datepicker, etc.
- Approach: subcomponents → external API/props → internal state → optimizations (perf, a11y, UX, security)
- May write small code snippets to describe hierarchy, state shape, or non-trivial logic
- Must cover **theming/customization** — how developers can style/configure the component

**Examples:**
- Autocomplete, Dropdown, Modal, Image Carousel
- Rich Text Editor, Data Table, Datepicker, Multiselect

---

> Use the **RADIO framework** to structure answers for both question types
