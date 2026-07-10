# Stage 5: Meaning Challenge (Definitions)

## Description

Test the user's understanding of word definitions (currently authoring-only,
user-facing is planned).

## Requirements

1. **Description:** provide a short English definition or description of a word.
2. **Word selection:**
   - Provide four word options.
   - Ask the user to choose the word that best matches the description.
3. **Difficulty levels:** select definitions based on the user's vocabulary
   level determined in Stage 1.

## Technical Details

- Store a static definition bank in PostgreSQL.
- **Generate the question bank offline** (see [Stage 0](Stage-0-Question-Bank),
  script `seed:meanings`): retrieve definitions from a dictionary API during
  seeding, not at runtime. Runtime only performs `SELECT` queries.
- Note: The user-facing meaning challenge stage is planned for a future phase
  and not yet implemented.

---

Source: [`docs/roadmap/05-meaning.md`](https://github.com/Mkots/elx/blob/b5ead6a66c1d5ea67d07f03046c29520ce9da851/docs/roadmap/05-meaning.md)
