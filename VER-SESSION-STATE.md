# Verification: Session State Unit Tests

## Metadata

- ID: `VER-SESSION-STATE`
- Type: `verification`
- Verifies: [REQ-SESSION-STATE](REQ-SESSION-STATE)

Covers sessionId extraction and cookie header assembly against
[REQ-SESSION-STATE](REQ-SESSION-STATE).

## Code under verification

- `session.ts` — contains helper functions `parseSessionId` and `sessionCookie`
  to manage HTTP cookie-based session identification.

## Tests

- `tests/session_test.ts` (`deno test`):
  - parseSessionId extracts sessionId from a simple cookie header;
  - parseSessionId finds sessionId among multiple cookies;
  - parseSessionId returns undefined when cookie header is null;
  - parseSessionId returns undefined when sessionId cookie is absent;
  - parseSessionId returns undefined for an empty sessionId value;
  - sessionCookie builds a correct Set-Cookie header.

## Requirement coverage

- _Session identification_ — `parseSessionId` and `sessionCookie` correctly
  extract and construct the `sessionId` cookies used to bind each test run to a
  session.

---

Source: [`docs/requirements/verifications/VER-SESSION-STATE.md`](https://github.com/Mkots/elx/blob/c8e54832cee8c870eff2786b7c0ea7bf18719745/docs/requirements/verifications/VER-SESSION-STATE.md)
