# Stage 4: Contextual Spelling Challenge

## Description

Test spelling skills and the ability to distinguish similar words in context.

## Requirements

1. **Context sentence:** provide a sentence with a gap that requires a specific
   word.
   - Example: "I have a fluffy ___ with white fur and long tail."
2. **Spelling options:**
   - Provide four spellings that are often phonetically or visually similar.
   - Example: `Cut`, `Caught`, `Cat`, `Kit`.
3. **Feedback:** check the answer immediately or accumulate the result.

## Technical Details

- Store sentence templates with metadata for the correct word and similar
  distractors.
- **Generate the question bank offline** (see [Stage 0](Stage-0-Question-Bank),
  script `seed:spelling`). Runtime only performs `SELECT` queries.

---

Source: [`docs/roadmap/04-spelling.md`](https://github.com/Mkots/elx/blob/6d2d5e48e70565987a8155c4f9d5716ced705122/docs/roadmap/04-spelling.md)
