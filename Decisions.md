# Architecture Decision Records (ADRs)

Key architectural decisions for the ELX project. Each decision is recorded as an
ADR with context, decision, and consequences.

## Active Decisions

| ID                                                          | Decision                                               | Justifies                                      |
| ----------------------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------- |
| [ADR-DATABASE](ADR-DATABASE)                             | PostgreSQL + Drizzle ORM                               | REQ-DATA-PERSISTENCE                           |
| [ADR-HOSTING](ADR-HOSTING)                               | One DigitalOcean Droplet + Docker Compose              | REQ-DEPLOYMENT, REQ-BACKUPS, REQ-OBSERVABILITY |
| [ADR-OFFLINE-QUESTION-BANK](ADR-OFFLINE-QUESTION-BANK)   | Offline question bank generation, read-only at runtime | REQ-QUESTION-BANK, REQ-DATA-PERSISTENCE        |
| [ADR-SESSION-STORE-POSTGRES](ADR-SESSION-STORE-POSTGRES) | Session storage: PostgreSQL                            | REQ-SESSION-STATE                              |
| [ADR-SSR-ARCHITECTURE](ADR-SSR-ARCHITECTURE)             | Deno + Hono, SSR/MPA instead of SPA                    | REQ-SSR-STAGE-FLOW, REQ-VERIFICATION-SCORING   |
| [ADR-TEST-TRACEABILITY](ADR-TEST-TRACEABILITY)           | deno test + Playwright + SARA                          | REQ-QUALITY-GATES                              |

## Superseded

| ID                                              | Decision                       | Superseded By              |
| ----------------------------------------------- | ------------------------------ | -------------------------- |
| [ADR-OFT-TRACEABILITY](ADR-OFT-TRACEABILITY) | OpenFastTrace for traceability | ADR-TEST-TRACEABILITY      |
| [ADR-SESSION-STORE](ADR-SESSION-STORE)       | Session storage: Deno KV       | ADR-SESSION-STORE-POSTGRES |

---

Source: [`docs/requirements/decisions/index.md`](https://github.com/Mkots/elx/blob/c8e54832cee8c870eff2786b7c0ea7bf18719745/docs/requirements/decisions/index.md)
