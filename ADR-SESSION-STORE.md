# Session Storage: Deno KV

## Metadata

- ID: `ADR-SESSION-STORE`
- Type: `decision`
- Status: `superseded`
- Justifies: [REQ-SESSION-STATE](REQ-SESSION-STATE)

## Context

Test progress, including selected words and partial scores, must be stored
temporarily and associated with a session. Sources:
[`tech-details/tech-stack.md`](Technology-Stack),
[`tech-details/ops-tech-stack.md`](Operations-Stack).

## Decision

Use built-in **Deno KV**, backed by local SQLite in the single deployed
instance. Store the KV file on a persistent path that survives redeployments.

## Consequences

- **+** No additional infrastructure, native runtime support, and a good fit for
  ephemeral session state.
- **-** Sessions cannot scale horizontally. Moving beyond one instance will
  require a separate KV backend, which is deliberately deferred for the MVP.

## Superseded

Superseded by [ADR-SESSION-STORE-POSTGRES](ADR-SESSION-STORE-POSTGRES), which
consolidates test and admin session state in PostgreSQL.

---

Source: [`docs/requirements/decisions/ADR-SESSION-STORE.md`](https://github.com/Mkots/elx/blob/3910fc63017984eaaa46dacfd37629802c5d9977/docs/requirements/decisions/ADR-SESSION-STORE.md)
