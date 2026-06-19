# PostgreSQL + Drizzle ORM

## Metadata

- ID: `ADR-DATABASE`
- Type: `decision`
- Status: `accepted`
- Justifies: [REQ-DATA-PERSISTENCE](REQ-DATA-PERSISTENCE)

## Context

The word bank, answers, dictionaries, and history need persistent storage with
strongly typed queries. Source:
[`tech-details/tech-stack.md`](Technology-Stack).

## Decision

Use **PostgreSQL** as the DBMS and **Drizzle ORM** with the Deno `postgres`
driver for type-safe SQL queries. Manage the schema and migrations with Drizzle
Kit and apply them as a separate release step.

## Consequences

- **+** Mature relational database, strong typing, and explicit migrations.
- **-** Requires a running database in development, CI, and production, with
  environment parity through Docker Compose or Testcontainers.

---

Source: [`docs/requirements/decisions/ADR-DATABASE.md`](https://github.com/Mkots/elx/blob/4ab0205b327d4d3ef9fc5fee9cece951bf4b57b0/docs/requirements/decisions/ADR-DATABASE.md)
