# Roadmap

Development milestones for the ELX vocabulary test, organized as sequential
stages. Each stage builds on the previous one.

## Overview

| Stage                           | Name                        | Status                                        |
| ------------------------------- | --------------------------- | --------------------------------------------- |
| [0](Stage-0-Question-Bank)         | Offline Database Seeding    | Implemented                                   |
| [1](Stage-1-Core-LexTALE)         | Core LexTALE Word Selection | Implemented                                   |
| [2](Stage-2-Verification-and-Scoring) | Verification and Scoring    | Implemented                                   |
| [3](Stage-3-Synonyms-and-Antonyms)    | Synonyms and Antonyms       | authoring: implemented / user-facing: planned |
| [4](Stage-4-Contextual-Spelling)             | Contextual Spelling         | authoring: implemented / user-facing: planned |
| [5](Stage-5-Meaning)              | Meaning (Definitions)       | authoring: implemented / user-facing: planned |
| [6](Stage-6-Semantic-Usage)       | Semantic Usage              | Deferred                                      |

## Stage Dependencies

```
Stage 0 (Data Seeding)
  └── Stage 1 (LexTALE Core)
        └── Stage 2 (Scoring)
              ├── Stage 3 (Synonyms & Antonyms)
              ├── Stage 4 (Spelling)
              └── Stage 5 (Meaning)
                    └── Stage 6 (Semantic Usage) [deferred]
```

## Core vs Optional

- **Stages 1-2** form the core LexTALE test — all users complete these.
- **Stages 3-5** are planned optional challenge stages users can attempt after
  the core test.
- **Stage 6** is frozen pending research into automatic semantic distractor
  generation.

---

Source: [`docs/roadmap/index.md`](https://github.com/Mkots/elx/blob/c8e54832cee8c870eff2786b7c0ea7bf18719745/docs/roadmap/index.md)
