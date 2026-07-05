# Verification: Stage 1 Route Integration Tests

## Metadata

- ID: `VER-STAGE1-ROUTE`
- Type: `verification`
- Verifies: [REQ-WORD-SELECTION](REQ-WORD-SELECTION), [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), [REQ-SESSION-STATE](REQ-SESSION-STATE)

Covers the HTTP endpoint and flow of the first stage of word selection against
[REQ-WORD-SELECTION](REQ-WORD-SELECTION),
[REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), and
[REQ-SESSION-STATE](REQ-SESSION-STATE).

## Code under verification

- `routes/stage1.tsx` — implements Hono routes for GET and POST `/stage/1`,
  displaying the word grid and handling submissions.

## Tests

- `tests/stage1_route_test.ts` (`deno test` + Hono app.request):
  - GET /stage/1 returns HTML with word grid;
  - GET /stage/1 renders a form that POSTs to /stage/1;
  - POST /stage/1 saves selection and redirects to /stage/2;
  - POST /stage/1 creates a new session cookie when none present;
  - POST /stage/1 handles empty selection (no words checked).

## Requirement coverage

- _Word bank_ and _Selection interface_ — GET request returns server-rendered
  HTML containing a grid of words with checkbox forms.
- _Navigation_ and _GET/POST/302 flow_ — POSTing selections responds with a
  `302` redirect to `/stage/2`, persisting selections in session state and
  creating new session cookies if none exist.

---

Source: [`docs/requirements/verifications/VER-STAGE1-ROUTE.md`](https://github.com/Mkots/elx/blob/03cda429f25f138d162b6d005a44d7d782aa22dd/docs/requirements/verifications/VER-STAGE1-ROUTE.md)
