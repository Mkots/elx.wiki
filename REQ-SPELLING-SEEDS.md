# Contextual Spelling Challenge (Seeding)

## Metadata

- ID: `REQ-SPELLING-SEEDS`
- Type: `requirement`
- Status: `accepted`
- Specification: The database seeder SHALL prepare sentence templates with exactly one gap and a set of wrong options for contextual spelling challenge questions offline.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-QUESTION-BANK](REQ-QUESTION-BANK)

Offline authoring of Stage 4 questions. Source:
[`roadmap/04-spelling.md`](Stage-4-Contextual-Spelling).

## Requirements

1. **Context sentence:** provide a gap requiring a specific word, such as "I
   have a fluffy ___ with white fur and long tail."
2. **Spelling options:** prepare four often phonetically or visually similar
   options, such as `Cut`, `Caught`, `Cat`, and `Kit`, with exactly one correct
   answer for the context.

Prepare sentence templates and distractors offline through
[REQ-QUESTION-BANK](REQ-QUESTION-BANK) and `seed:spelling`.

## Acceptance Criteria

- Every sentence has one unambiguous correct option.

---

Source: [`docs/requirements/requirements/REQ-SPELLING-SEEDS.md`](https://github.com/Mkots/elx/blob/3910fc63017984eaaa46dacfd37629802c5d9977/docs/requirements/requirements/REQ-SPELLING-SEEDS.md)
