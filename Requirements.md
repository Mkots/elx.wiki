# Requirements

All system requirements for the ELX vocabulary test. Each requirement is a
Markdown file with YAML frontmatter, managed by [SARA](Requirements-SARA).

## By Category

### Core Test Flow

| ID                                                      | Name                         | Status   |
| ------------------------------------------------------- | ---------------------------- | -------- |
| [REQ-WORD-SELECTION](REQ-WORD-SELECTION)             | Core LexTALE word selection  | accepted |
| [REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING) | Verification and scoring     | accepted |
| [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW)             | SSR rendering and stage flow | accepted |
| [REQ-SESSION-STATE](REQ-SESSION-STATE)               | Session state (Deno KV)      | accepted |

### Optional Challenges

| ID                                                | Name                            | Status       |
| ------------------------------------------------- | ------------------------------- | ------------ |
| [REQ-SYNONYMS-ANTONYMS](REQ-SYNONYMS-ANTONYMS) | Synonyms and antonyms challenge | accepted     |
| [REQ-SPELLING](REQ-SPELLING)                   | Contextual spelling challenge   | accepted     |
| [REQ-MEANING](REQ-MEANING)                     | Meaning challenge (definitions) | accepted     |
| [REQ-SEMANTIC-USAGE](REQ-SEMANTIC-USAGE)       | Semantic usage challenge        | **deferred** |

### Data and Infrastructure

| ID                                              | Name                                           | Status   |
| ----------------------------------------------- | ---------------------------------------------- | -------- |
| [REQ-QUESTION-BANK](REQ-QUESTION-BANK)       | Offline question bank generation               | accepted |
| [REQ-DATA-PERSISTENCE](REQ-DATA-PERSISTENCE) | Persistent data storage (PostgreSQL + Drizzle) | accepted |
| [REQ-DEPLOYMENT](REQ-DEPLOYMENT)             | Deployment, containerization, and CI/CD        | accepted |
| [REQ-BACKUPS](REQ-BACKUPS)                   | Database backups                               | accepted |
| [REQ-OBSERVABILITY](REQ-OBSERVABILITY)       | Observability                                  | accepted |
| [REQ-QUALITY-GATES](REQ-QUALITY-GATES)       | Automated quality gates and traceability       | accepted |

---

Source: [`docs/requirements/requirements/index.md`](https://github.com/Mkots/elx/blob/37b4d939fe0e8853c7fb6b5082ceadcaf11ee146/docs/requirements/requirements/index.md)
