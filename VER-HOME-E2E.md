# Verification: Homepage and Healthcheck End-to-End Tests

## Metadata

- ID: `VER-HOME-E2E`
- Type: `verification`
- Verifies: [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), [REQ-OBSERVABILITY](REQ-OBSERVABILITY)

Covers home page rendering and start button navigation in a real browser against
[REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW) and
[REQ-OBSERVABILITY](REQ-OBSERVABILITY).

## Code under verification

- `app.ts` — handles home page SSR and health check endpoints.

## Tests

- `tests/e2e/home.spec.ts` (Playwright E2E):
  - home page renders heading and start button;
  - start test button navigates to stage 1;
  - health endpoint returns ok.

## Requirement coverage

- _Server rendering_ — browser successfully renders homepage titles and CTA
  button with correct CSS.
- _GET/POST/302 flow_ — clicking the start button performs a redirection to
  `/stage/1`.
- _Healthcheck_ — automated API clients can verify backend health status via
  `/health`.

---

Source: [`docs/requirements/verifications/VER-HOME-E2E.md`](https://github.com/Mkots/elx/blob/889e980415893329b2f8f7591e4e2530fab92778/docs/requirements/verifications/VER-HOME-E2E.md)
