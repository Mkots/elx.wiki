# Verification: Verification and Scoring Unit Tests

## Metadata

- ID: `VER-VERIFICATION-SCORING`
- Type: `verification`
- Verifies: [REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING)

Covers the server-side scoring and pseudoword penalty logic against
[REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING).

## Code under verification

- `scoring/lextale.ts` — contains the `computeScore` function, which implements
  the LexTALE scoring algorithm including accuracy/truthfulness and pseudoword
  penalty calculations.

## Tests

- `tests/lextale_scoring_test.ts` (`deno test`):
  - computeScore: all real words known → score equals count, truthfulness 100;
  - computeScore: mix of real and pseudo → score = real - pseudo;
  - computeScore: all pseudowords known → score negative, truthfulness 0;
  - computeScore: no words known → score 0, truthfulness 100;
  - computeScore: empty answers → score 0, truthfulness 100;
  - computeScore: only don't-know answers ignored in score.

## Requirement coverage

- _Truthfulness score_ and _Scoring algorithm_ — verified that claiming to know
  pseudowords decreases the truthfulness/reliability score and subtracts from
  the overall score. Empty/don't-know choices are safely ignored in scoring.

---

Source: [`docs/requirements/verifications/VER-VERIFICATION-SCORING.md`](https://github.com/Mkots/elx/blob/4903a120be362d8d03bee0bad7fbe98323806987/docs/requirements/verifications/VER-VERIFICATION-SCORING.md)
