# Meaning Challenge (Definitions)

## Metadata

- ID: `REQ-MEANING`
- Type: `requirement`
- Status: `accepted`
- Specification: The optional challenge SHALL show a short English definition and SHALL ask the user to pick the best-matching word from 4 options (exactly one correct), with definitions chosen to match the vocabulary level detected in the core test.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-QUESTION-BANK](REQ-QUESTION-BANK), [REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING)

Optional Stage 5. Source:
[`roadmap/05-meaning.md`](Stage-5-Meaning).

## Requirements

1. **Definition prompt:** show a short English definition. Retrieve definitions
   from a dictionary API during `seed:meanings` in
   [REQ-QUESTION-BANK](REQ-QUESTION-BANK) and only read them at runtime.
2. **Word selection:** provide four words with exactly one correct match.
3. **Difficulty adaptation:** select definitions for the level detected in the
   core Stages 1-2.

## Acceptance Criteria

- Definition difficulty is consistent with the core test result.

---

Source: [`docs/requirements/requirements/REQ-MEANING.md`](https://github.com/Mkots/elx/blob/7913c19b61f596acef9c8040df9bf7ba726dcdf3/docs/requirements/requirements/REQ-MEANING.md)
