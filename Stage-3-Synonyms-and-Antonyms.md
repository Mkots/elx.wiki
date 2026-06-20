# Stage 3: Synonyms and Antonyms Challenge

## Description

An optional stage that verifies a deeper understanding of words.

## Requirements

1. **Word selection:** use only words the user marked as known in earlier
   stages.
2. **Question format:**
   - Show a word.
   - Ask the user to select its synonym or antonym.
3. **Answer options:**
   - Provide four options with exactly one correct answer.
4. **Integration:** let the user start this stage optionally after completing
   the core LexTALE test.

## Technical Details

- Maintain a database of synonyms and antonyms.
- Generate distractors.
- **Generate the question bank offline** (see [Stage 0](Stage-0-Question-Bank),
  script `seed:synonyms`). Runtime only performs `SELECT` queries.

---

Source: [`docs/roadmap/03-synonyms-antonyms.md`](https://github.com/Mkots/elx/blob/7913c19b61f596acef9c8040df9bf7ba726dcdf3/docs/roadmap/03-synonyms-antonyms.md)
