# Session State (Deno KV)

## Metadata

- ID: `REQ-SESSION-STATE`
- Type: `requirement`
- Status: `accepted`
- Specification: The system SHALL bind each test run to a sessionId cookie and SHALL store intermediate progress (selected words, partial scores) in Deno KV, whose backing file MUST live on a persistent path that survives redeploys.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-DEPLOYMENT](REQ-DEPLOYMENT)

Sources: [`tech-details/tech-stack.md`](Technology-Stack),
[`tech-details/ops-tech-stack.md`](Operations-Stack).
Justification: [ADR-SESSION-STORE](ADR-SESSION-STORE).

## Requirements

1. **Session identification:** store `sessionId` in a cookie and use it to
   restore state between requests.
2. **Progress storage:** store selected words and partial scores in Deno KV
   under the `sessionId`.
3. **Persistence:** in the single-instance deployment with Deno KV's SQLite
   backend, place the KV file on a persistent bind mount or volume outside the
   container so it survives redeployments; see
   [REQ-DEPLOYMENT](REQ-DEPLOYMENT).

## Acceptance Criteria

- A redeployment does not reset active sessions.

---

Source: [`docs/requirements/requirements/REQ-SESSION-STATE.md`](https://github.com/Mkots/elx/blob/243fc8539790d791fd416ffd9335c557f22ab282/docs/requirements/requirements/REQ-SESSION-STATE.md)
