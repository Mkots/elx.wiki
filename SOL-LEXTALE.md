# LexTALE Vocabulary Test

## Metadata

- ID: `SOL-LEXTALE`
- Type: `solution`
- Description: A web application that assesses English vocabulary using the LexTALE method: selecting known words among pseudoword traps, verification and scoring, plus optional synonym/antonym, spelling, and meaning challenges. The architecture uses Deno + Hono SSR/MPA, Deno KV session state, and an offline-generated PostgreSQL question bank.

## Goal

Provide a fast vocabulary test protected against client-side tampering, plus
optional stages for additional self-assessment.

## Scope

Each logical block is a separate `requirement` that refines this solution and
can be developed independently:

- Core LexTALE flow: [REQ-WORD-SELECTION](REQ-WORD-SELECTION)
  to [REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING).
- Optional challenges:
  [REQ-SYNONYMS-ANTONYMS](REQ-SYNONYMS-ANTONYMS),
  [REQ-SPELLING](REQ-SPELLING),
  [REQ-MEANING](REQ-MEANING), and deferred
  [REQ-SEMANTIC-USAGE](REQ-SEMANTIC-USAGE).
- Platform blocks: [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW),
  [REQ-SESSION-STATE](REQ-SESSION-STATE),
  [REQ-DATA-PERSISTENCE](REQ-DATA-PERSISTENCE),
  [REQ-QUESTION-BANK](REQ-QUESTION-BANK).
- Operations and quality: [REQ-DEPLOYMENT](REQ-DEPLOYMENT),
  [REQ-BACKUPS](REQ-BACKUPS),
  [REQ-OBSERVABILITY](REQ-OBSERVABILITY),
  [REQ-QUALITY-GATES](REQ-QUALITY-GATES).

Sources: `roadmap/` and `tech-details/`.

---

Source: [`docs/requirements/solutions/SOL-LEXTALE.md`](https://github.com/Mkots/elx/blob/08e11d20a4273d540c23def3a16444981b91cb34/docs/requirements/solutions/SOL-LEXTALE.md)
