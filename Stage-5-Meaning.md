# Stage 5: Meaning Challenge (Definitions)

## Description

Test the user's understanding of word definitions.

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

---

Source: [`docs/roadmap/05-meaning.md`](https://github.com/Mkots/elx/blob/7913c19b61f596acef9c8040df9bf7ba726dcdf3/docs/roadmap/05-meaning.md)
