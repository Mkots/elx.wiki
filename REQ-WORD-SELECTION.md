# Core LexTALE Word Selection

## Metadata

- ID: `REQ-WORD-SELECTION`
- Type: `requirement`
- Status: `accepted`
- Specification: The system SHALL present a grid of 60 words (real words of varying difficulty plus non-existent pseudowords) and SHALL let the user mark the words they know and proceed to the next stage, persisting the selection in session state.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-QUESTION-BANK](REQ-QUESTION-BANK), [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), [REQ-SESSION-STATE](REQ-SESSION-STATE)

Stage 1. Source:
[`roadmap/01-lextale-core.md`](Stage-1-Core-LexTALE).

## Requirements

1. **Word bank:** show 60 words per page, mixing real English words of varying
   difficulty with English-looking pseudowords. Each has a reality flag and
   difficulty level prepared by [REQ-QUESTION-BANK](REQ-QUESTION-BANK) and
   `seed:words`.
2. **Selection interface:** server-render a grid or list of 60 words. Let the
   user mark known words with HTML form checkboxes without requiring client-side
   JavaScript.
3. **Navigation:** "Next" or "Finish selection" submits the form and stores the
   selected words in session state for verification and scoring.

## Acceptance Criteria

- The application works without client-side JavaScript.
- Selected words are available from session state in the next stage.

---

Source: [`docs/requirements/requirements/REQ-WORD-SELECTION.md`](https://github.com/Mkots/elx/blob/6d2d5e48e70565987a8155c4f9d5716ced705122/docs/requirements/requirements/REQ-WORD-SELECTION.md)
