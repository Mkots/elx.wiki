# Technical Details

Architecture, infrastructure, and tooling documentation for the ELX project.

## Documents

| Document                              | Description                                                              |
| ------------------------------------- | ------------------------------------------------------------------------ |
| [Technology Stack](Technology-Stack)     | Core architecture: Deno + Hono SSR/MPA, Deno KV, PostgreSQL, Drizzle ORM |
| [Operations Stack](Operations-Stack) | Deployment, CI/CD, hosting, Docker Compose, observability                |
| [Test Stack](Test-Stack)      | Testing pyramid: deno test, Playwright E2E, SARA traceability            |
| [Enrichment Pipeline](Vocabulary-Enrichment-Pipeline-Enrichers)   | Offline pipeline: data cleaning, semantic & phonetic distractors, gaps   |
| [Analytics Contract](Analytics-Event-Contract)    | GTM consent mode and `dataLayer` event contract                          |
| [AI Agent Tooling](AI-Agent-Tooling)  | AGENTS.md conventions, skills, Read-deny rules, docs freshness guard     |

## Architecture Summary

- **Runtime:** Deno with TypeScript
- **Framework:** Hono (SSR/MPA, not SPA)
- **Frontend:** Server-side JSX + HTML forms, minimal client JS
- **Sessions:** Deno KV (local SQLite backend)
- **Database:** PostgreSQL + Drizzle ORM
- **Hosting:** Single DigitalOcean Droplet + Docker Compose
- **CI/CD:** GitHub Actions → GHCR → SSH deploy

## Key Principles

1. **Server-side rendering** — no client-side scoring or logic tampering
2. **Offline question bank** — all data generated before runtime, only SELECT at
   runtime
3. **MVP scale** — one node, minimal infrastructure, defer complexity until
   needed

---

Source: [`docs/tech-details/index.md`](https://github.com/Mkots/elx/blob/733e7c95c8539f3b8df23c78c4dfae0385c6a0a2/docs/tech-details/index.md)
