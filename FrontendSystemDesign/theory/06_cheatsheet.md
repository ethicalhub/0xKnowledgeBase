# FE System Design — Cheatsheet

---

## What is it?
- Open-ended, 30-60 min, no single right answer
- Heavily influences job level — failing often = rejection
- FE focus: **client architecture, API design, UX** (not distributed systems)
- FE key areas: Performance, UX, Accessibility, i18n | BE key areas: Scalability, Reliability, Consistency

---

## Two Question Types
- **Applications** — design a product (News Feed, Chat, Google Docs, Maps…). Focus on client-side arch + what's unique to that product.
- **UI Components** — design a complex component (Autocomplete, Modal, Datepicker…). Focus on subcomponents, props/API, state, theming, a11y.

---

## RADIO Framework

| Step | What to do | Time |
|---|---|---|
| **R**equirements | Ask clarifying questions. Get functional + non-functional requirements. Define scope. | < 15% |
| **A**rchitecture | Draw component diagram. Define responsibilities. Server / Controller / Store / View. | ~ 20% |
| **D**ata model | List entities, fields, and ownership. Distinguish server data vs client state (persisted vs ephemeral). | ~ 10% |
| **I**nterface (API) | Define APIs between components — HTTP endpoints or JS functions. Name, params, response. | ~ 15% |
| **O**ptimizations | Deep dive into Performance, UX, Networking, a11y, i18n, Security, Multi-device. Focus on what's unique + your strengths. | ~ 40% |

---

## Evaluation Axes
1. **Problem exploration** — understood the problem, asked good questions, defined scope
2. **Architecture** — clean breakdown, clear responsibilities, components work together
3. **Technical proficiency** — depth in FE domains (perf, networking, a11y, i18n, security)
4. **Exploration & tradeoffs** — multiple solutions, pros/cons, context-aware recommendation
5. **Product & UX sense** — loading/error/empty states, mobile, keyboard, perceived perf
6. **Communication** — clear, concise, thinks out loud, receptive to feedback

---

## Common Mistakes to Avoid
- Jumping in without clarifying requirements first
- Unstructured rambling — use RADIO, write it on the board
- Saying there's only one solution — always show tradeoffs
- Thinking silently — think out loud, collaborate with the interviewer
- Rabbit holes — cover the whole system first, then dive deep
- Dropping buzzwords you can't explain (Virtual DOM, Partial Hydration, SSR…)
