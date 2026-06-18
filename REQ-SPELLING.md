# Contextual Spelling Challenge

## Metadata

- ID: `REQ-SPELLING`
- Type: `requirement`
- Status: `accepted`
- Specification: The optional challenge SHALL present a context sentence with a gap requiring a specific word and SHALL offer 4 spellings that are often phonetically or graphically similar, with exactly one correct for the context, and SHALL give feedback on the answer.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-QUESTION-BANK](REQ-QUESTION-BANK), [REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING)

Optional Stage 4. Source:
[`roadmap/04-spelling.md`](Stage-4-Contextual-Spelling).

## Requirements

1. **Context sentence:** provide a gap requiring a specific word, such as "I
   have a fluffy ___ with white fur and long tail."
2. **Spelling options:** provide four often phonetically or visually similar
   options, such as `Cut`, `Caught`, `Cat`, and `Kit`, with exactly one correct
   answer for the context.
3. **Feedback:** check immediately or accumulate the result until the stage
   ends.

Prepare sentence templates and distractors offline through
[REQ-QUESTION-BANK](REQ-QUESTION-BANK) and `seed:spelling`.

## Acceptance Criteria

- Every sentence has one unambiguous correct option.

---

Source: [`docs/requirements/requirements/REQ-SPELLING.md`](https://github.com/Mkots/elx/blob/37b4d939fe0e8853c7fb6b5082ceadcaf11ee146/docs/requirements/requirements/REQ-SPELLING.md)
