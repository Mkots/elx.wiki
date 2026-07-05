# Verification and Scoring

## Metadata

- ID: `REQ-VERIFICATION-SCORING`
- Type: `requirement`
- Status: `accepted`
- Specification: The system SHALL verify selected words via similar-word cards, SHALL reduce the result's truthfulness when the user claims to know a pseudoword, and SHALL compute the final score server-side as (known real words) minus (pseudoword penalty) and display it.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-WORD-SELECTION](REQ-WORD-SELECTION), [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW)

Stage 2. Source:
[`roadmap/02-scoring-verification.md`](Stage-2-Verification-and-Scoring).
Server-side scoring is justified by
[ADR-SSR-ARCHITECTURE](ADR-SSR-ARCHITECTURE).

## Requirements

1. **Verification cards:** for words marked as known, show cards with similar
   words and "Know"/"Don't know" choices. Process answers on the server.
2. **Truthfulness score:** choosing "Know" for a pseudoword lowers result
   reliability and detects overstatement or guessing.
3. **Scoring algorithm:** calculate known real words minus the pseudoword
   penalty entirely on the server.
4. **Result display:** show the final score and truthfulness indicator.

## Acceptance Criteria

- No scoring runs on the client.
- The final result reflects the pseudoword penalty.

---

Source: [`docs/requirements/requirements/REQ-VERIFICATION-SCORING.md`](https://github.com/Mkots/elx/blob/d79d0076c76534450726f37d092df058e9a56d74/docs/requirements/requirements/REQ-VERIFICATION-SCORING.md)
