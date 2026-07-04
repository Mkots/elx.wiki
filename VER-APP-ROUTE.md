# Verification: App Route Integration Tests

## Metadata

- ID: `VER-APP-ROUTE`
- Type: `verification`
- Verifies: [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), [REQ-OBSERVABILITY](REQ-OBSERVABILITY)

Covers the index and health check endpoints against
[REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW) and
[REQ-OBSERVABILITY](REQ-OBSERVABILITY).

## Code under verification

- `app.ts` — contains the Hono application definition, including routes for the
  homepage and health checks.

## Tests

- `tests/app_test.ts` (`deno test` + Hono app.request):
  - GET / returns server-rendered HTML;
  - GET /health returns service status.

## Requirement coverage

- _Server rendering_ — GET `/` returns server-rendered HTML with the homepage
  heading and description.
- _Healthcheck_ — GET `/health` returns service status metadata used by external
  monitors.

---

Source: [`docs/requirements/verifications/VER-APP-ROUTE.md`](https://github.com/Mkots/elx/blob/d51f548b26b200949da1b402c3e3c204e9162c40/docs/requirements/verifications/VER-APP-ROUTE.md)
