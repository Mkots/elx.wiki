# Verification: Result Page Route Integration Tests

## Metadata

- ID: `VER-RESULT-ROUTE`
- Type: `verification`
- Verifies: [REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING), [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), [REQ-SESSION-STATE](REQ-SESSION-STATE)

Covers the HTTP endpoint and logic of the final test results page against
[REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING),
[REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), and
[REQ-SESSION-STATE](REQ-SESSION-STATE).

## Code under verification

- `routes/result.tsx` — implements Hono routes for GET `/result`, rendering the
  final results page with the computed score and truthfulness.

## Tests

- `tests/result_route_test.ts` (`deno test` + Hono app.request):
  - GET /result redirects to /stage/1 when no session cookie;
  - GET /result redirects to /stage/2 when no result in session;
  - GET /result renders score and truthfulness;
  - GET /result renders a link to restart.

## Requirement coverage

- _Result display_ — GET request returns server-rendered HTML showing the
  calculated final score and truthfulness metrics.
- _GET/POST/302 flow_ — GETs without valid session states or completed results
  redirect to the appropriate initial stages (`/stage/1` or `/stage/2`).

---

Source: [`docs/requirements/verifications/VER-RESULT-ROUTE.md`](https://github.com/Mkots/elx/blob/c8e54832cee8c870eff2786b7c0ea7bf18719745/docs/requirements/verifications/VER-RESULT-ROUTE.md)
