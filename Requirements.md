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
| [REQ-SESSION-STATE](REQ-SESSION-STATE)               | Session state (PostgreSQL)   | accepted |

### Optional Challenges

| ID                                                            | Name                                      | Status       |
| ------------------------------------------------------------- | ----------------------------------------- | ------------ |
| [REQ-SYNONYMS-ANTONYMS-SEEDS](REQ-SYNONYMS-ANTONYMS-SEEDS) | Synonyms and antonyms challenge (seeding) | accepted     |
| [REQ-SYNONYMS-ANTONYMS](REQ-SYNONYMS-ANTONYMS)             | Synonyms and antonyms challenge (user)    | **deferred** |
| [REQ-SPELLING-SEEDS](REQ-SPELLING-SEEDS)                   | Contextual spelling challenge (seeding)   | accepted     |
| [REQ-SPELLING](REQ-SPELLING)                               | Contextual spelling challenge (user)      | **deferred** |
| [REQ-MEANING-SEEDS](REQ-MEANING-SEEDS)                     | Meaning challenge (seeding)               | accepted     |
| [REQ-MEANING](REQ-MEANING)                                 | Meaning challenge (user)                  | **deferred** |
| [REQ-SEMANTIC-USAGE](REQ-SEMANTIC-USAGE)                   | Semantic usage challenge                  | **deferred** |

### Data and Infrastructure

| ID                                              | Name                                           | Status   |
| ----------------------------------------------- | ---------------------------------------------- | -------- |
| [REQ-QUESTION-BANK](REQ-QUESTION-BANK)       | Offline question bank generation               | accepted |
| [REQ-DATA-PERSISTENCE](REQ-DATA-PERSISTENCE) | Persistent data storage (PostgreSQL + Drizzle) | accepted |
| [REQ-DEPLOYMENT](REQ-DEPLOYMENT)             | Deployment, containerization, and CI/CD        | accepted |
| [REQ-BACKUPS](REQ-BACKUPS)                   | Database backups                               | accepted |
| [REQ-OBSERVABILITY](REQ-OBSERVABILITY)       | Observability                                  | accepted |
| [REQ-QUALITY-GATES](REQ-QUALITY-GATES)       | Automated quality gates and traceability       | accepted |
| [REQ-ADMIN-PANEL](REQ-ADMIN-PANEL)           | Admin panel and content management             | accepted |

---

Source: [`docs/requirements/requirements/index.md`](https://github.com/Mkots/elx/blob/c8e54832cee8c870eff2786b7c0ea7bf18719745/docs/requirements/requirements/index.md)
