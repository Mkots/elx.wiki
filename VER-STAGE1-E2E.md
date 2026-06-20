# Verification: Stage 1 End-to-End Tests

## Metadata

- ID: `VER-STAGE1-E2E`
- Type: `verification`
- Verifies: [REQ-WORD-SELECTION](REQ-WORD-SELECTION), [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), [REQ-SESSION-STATE](REQ-SESSION-STATE)

Covers real browser interaction with Stage 1 against
[REQ-WORD-SELECTION](REQ-WORD-SELECTION),
[REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), and
[REQ-SESSION-STATE](REQ-SESSION-STATE).

## Code under verification

- `routes/stage1.tsx` — implements Hono server-side JSX for Stage 1 word grid
  rendering.

## Tests

- `tests/e2e/stage1.spec.ts` (Playwright E2E):
  - stage 1 renders word grid with checkboxes;
  - stage 1 form submits and redirects to stage 2;
  - stage 1 sets sessionId cookie on submit;
  - stage 1 is accessible without JavaScript.

## Requirement coverage

- _Word bank_ and _Selection interface_ — browser renders 60 words in a
  responsive grid, with checkbox selectors.
- _Navigation_ and _GET/POST/302 flow_ — form submission triggers a POST which
  sets a `sessionId` cookie and returns a `302` redirect to `/stage/2`.
- _JavaScript-free accessibility_ — verified that Deno SSR/MPA architecture
  allows complete form flow operations without any client-side JavaScript
  enabled in the browser.

---

Source: [`docs/requirements/verifications/VER-STAGE1-E2E.md`](https://github.com/Mkots/elx/blob/243fc8539790d791fd416ffd9335c557f22ab282/docs/requirements/verifications/VER-STAGE1-E2E.md)
