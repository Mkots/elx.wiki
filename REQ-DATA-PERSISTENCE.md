# Persistent Data Storage (PostgreSQL + Drizzle)

## Metadata

- ID: `REQ-DATA-PERSISTENCE`
- Type: `requirement`
- Status: `accepted`
- Specification: The system SHALL store the question bank and test history in PostgreSQL via Drizzle ORM, apply the schema through migrations as a separate release step, and at runtime perform only SELECT queries.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-DEPLOYMENT](REQ-DEPLOYMENT)

Sources: [`tech-details/tech-stack.md`](Technology-Stack),
[`tech-details/ops-tech-stack.md`](Operations-Stack).
Justification: [ADR-DATABASE](ADR-DATABASE) and
[ADR-OFFLINE-QUESTION-BANK](ADR-OFFLINE-QUESTION-BANK).

## Requirements

1. **Database schema:** use Drizzle to model words with reality and difficulty,
   correct answers, distractors, synonym and antonym dictionaries, definitions,
   context sentences, and test history.
2. **Runtime reads:** the user request path performs only `SELECT` queries.
   Seeders in [REQ-QUESTION-BANK](REQ-QUESTION-BANK) and test history
   recording perform writes.
3. **Migrations:** run Drizzle Kit `generate` and `migrate` as a separate
   release step, not during application startup.

## Acceptance Criteria

- The schema is versioned and applied through migrations.
- The database port is not exposed publicly; only the application can access it
  over the internal Compose network.

---

Source: [`docs/requirements/requirements/REQ-DATA-PERSISTENCE.md`](https://github.com/Mkots/elx/blob/889e980415893329b2f8f7591e4e2530fab92778/docs/requirements/requirements/REQ-DATA-PERSISTENCE.md)
