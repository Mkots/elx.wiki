# Synonyms and Antonyms Challenge

## Metadata

- ID: `REQ-SYNONYMS-ANTONYMS`
- Type: `requirement`
- Status: `accepted`
- Specification: The optional challenge SHALL show a word marked as known and SHALL ask the user to pick its synonym or antonym from 4 options with exactly one correct answer, drawing source words from the user's "known" set.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-QUESTION-BANK](REQ-QUESTION-BANK), [REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING), [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW)

Optional Stage 3. Source:
[`roadmap/03-synonyms-antonyms.md`](Stage-3-Synonyms-and-Antonyms).

## Requirements

1. **Word selection:** use only words marked as known in session state.
2. **Question format:** show a word and ask the user to select its synonym or
   antonym.
3. **Answer options:** provide four options with exactly one correct answer.
   Prepare the bank and distractors offline through
   [REQ-QUESTION-BANK](REQ-QUESTION-BANK) and `seed:synonyms`.
4. **Optional launch:** offer the stage after the core LexTALE test.

## Acceptance Criteria

- Runtime performs only `SELECT` queries, and questions are deterministic.

---

Source: [`docs/requirements/requirements/REQ-SYNONYMS-ANTONYMS.md`](https://github.com/Mkots/elx/blob/889e980415893329b2f8f7591e4e2530fab92778/docs/requirements/requirements/REQ-SYNONYMS-ANTONYMS.md)
