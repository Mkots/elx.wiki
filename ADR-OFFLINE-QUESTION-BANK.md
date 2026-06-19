# Offline Question Bank Generation

## Metadata

- ID: `ADR-OFFLINE-QUESTION-BANK`
- Type: `decision`
- Status: `accepted`
- Justifies: [REQ-QUESTION-BANK](REQ-QUESTION-BANK), [REQ-DATA-PERSISTENCE](REQ-DATA-PERSISTENCE)

## Context

Questions, distractors, and definitions can come from external APIs such as
Datamuse and dictionary services. Calling them at runtime adds latency,
flakiness, and dependence on third-party availability. Source:
[`tech-details/tech-stack.md`](Technology-Stack).

## Decision

Generate and validate the entire bank **in advance with offline seeder scripts**
and store it in PostgreSQL. The user request path only performs `SELECT`
queries.

## Consequences

- **+** Deterministic tests, low latency, independence from third-party
  services, and one-time distractor quality validation.
- **-** Updating the bank is a separate offline process run as a one-off release
  job.

---

Source: [`docs/requirements/decisions/ADR-OFFLINE-QUESTION-BANK.md`](https://github.com/Mkots/elx/blob/4ab0205b327d4d3ef9fc5fee9cece951bf4b57b0/docs/requirements/decisions/ADR-OFFLINE-QUESTION-BANK.md)
