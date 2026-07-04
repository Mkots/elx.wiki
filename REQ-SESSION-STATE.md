# Session State (PostgreSQL)

## Metadata

- ID: `REQ-SESSION-STATE`
- Type: `requirement`
- Status: `accepted`
- Specification: The system SHALL bind each test run to a sessionId cookie and SHALL store intermediate progress and final scores in PostgreSQL so session state survives redeploys and remains queryable with the rest of the test data.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-DEPLOYMENT](REQ-DEPLOYMENT)

Sources: [`tech-details/tech-stack.md`](Technology-Stack),
[`tech-details/ops-tech-stack.md`](Operations-Stack).
Justification: [ADR-SESSION-STORE](ADR-SESSION-STORE). Current
decision:
[ADR-SESSION-STORE-POSTGRES](ADR-SESSION-STORE-POSTGRES).

## Requirements

1. **Session identification:** store `sessionId` in a cookie and use it to
   restore state between requests.
2. **Progress storage:** store selected words, per-item answers, partial state,
   final scores, and truthfulness under the `sessionId` in PostgreSQL.
3. **Persistence:** public test sessions and admin sessions SHALL survive
   redeployments through PostgreSQL persistence; see
   [REQ-DEPLOYMENT](REQ-DEPLOYMENT).

## Acceptance Criteria

- A redeployment does not reset active sessions.
- Admin sessions expire according to their database `expires_at` timestamp.

---

Source: [`docs/requirements/requirements/REQ-SESSION-STATE.md`](https://github.com/Mkots/elx/blob/3910fc63017984eaaa46dacfd37629802c5d9977/docs/requirements/requirements/REQ-SESSION-STATE.md)
