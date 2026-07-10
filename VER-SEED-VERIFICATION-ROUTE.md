# Verification: Database Seed Verification Route Integration Tests

## Metadata

- ID: `VER-SEED-VERIFICATION-ROUTE`
- Type: `verification`
- Verifies: [REQ-QUESTION-BANK](REQ-QUESTION-BANK), [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW)

Covers seed-verification routes against
[REQ-QUESTION-BANK](REQ-QUESTION-BANK) and
[REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW).

## Code under verification

- `routes/seed_verification.ts` — contains route handlers for `/health/seeds/*`
  allowing monitoring and checking of database seed state.

## Tests

- `tests/seed_verification_route_test.ts` (`deno test` + Hono app.request):
  - GET /health/seeds/words returns seeded words;
  - GET /health/seeds/synonyms returns synonym challenges;
  - GET /health/seeds/spelling returns spelling challenges;
  - GET /health/seeds/meanings returns meaning challenges;
  - seed verification routes propagate errors through app handler.

## Requirement coverage

- _Seeder scripts_ and _Offline question bank generation_ — ensures seeded words
  and optional stage challenges are correctly exposed for system diagnostic
  verification.

---

Source: [`docs/requirements/verifications/VER-SEED-VERIFICATION-ROUTE.md`](https://github.com/Mkots/elx/blob/c8e54832cee8c870eff2786b7c0ea7bf18719745/docs/requirements/verifications/VER-SEED-VERIFICATION-ROUTE.md)
