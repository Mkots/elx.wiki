# ELX Wiki

This wiki is synchronized from the repository `docs/` directory.

## Overview

ELX is a LexTALE-style English vocabulary assessment application. Users select
known words from a mix of real English words and pseudowords, then undergo
verification and scoring. Optional challenge stages test synonyms, antonyms,
spelling, and word meaning.

**Key architectural decisions:** Server-side rendering (Deno + Hono SSR/MPA),
offline-generated question bank (PostgreSQL), minimal client JavaScript.

## Quick Start

- [Project Idea](Project-Idea) — what ELX does and how it works
- [Business Process Flow](ELX-End-to-End-Business-Process-Flow) — end-to-end ticket-driven
  workflow
- [Technology Stack](Technology-Stack) — Deno + Hono + PostgreSQL
  architecture
- [Word Import Configuration](Word-Import-Mapping-Configuration) — mapping configuration guide
  for importing words
- [Requirements Index](Requirements-SARA) — SARA-managed requirements with
  traceability

## Offline Tooling

- [Word List Scripts](https://github.com/Mkots/elx/blob/main/scripts/README.md)
  — `clean.ts` -> `enrich.ts` pipeline for preparing the LexTALE word bank from
  CSV word lists

## Documentation

### [Roadmap](Roadmap)

Development milestones organized as sequential stages:

| Stage | Name                        | Status      |
| ----- | --------------------------- | ----------- |
| 0     | Offline Database Seeding    | Implemented |
| 1     | Core LexTALE Word Selection | Implemented |
| 2     | Verification and Scoring    | Implemented |
| 3     | Synonyms and Antonyms       | Implemented |
| 4     | Contextual Spelling         | Implemented |
| 5     | Meaning (Definitions)       | Implemented |
| 6     | Semantic Usage              | Deferred    |

### [Requirements](Requirements)

System requirements managed by SARA, organized by category:

- **Core Test Flow** — word selection, verification, scoring, session state
- **Optional Challenges** — synonyms, spelling, meaning, semantic usage
  (deferred)
- **Data & Infrastructure** — question bank, persistence, deployment, backups,
  observability

### [Architecture Decisions](Decisions)

Key decisions including database (PostgreSQL + Drizzle), hosting (DO Droplet +
Docker Compose), session store (Deno KV), and architecture (SSR/MPA instead of
SPA).

### [Solutions](Solutions)

Top-level product definitions —
[SOL-LEXTALE](SOL-LEXTALE) covers the full vocabulary
test scope.

### [Verifications](Verifications)

Test coverage mapping seeder scripts to requirements via the `verifies`
relation.

### [Technical Details](Technical-Details)

Architecture, infrastructure, and tooling:

- [Technology Stack](Technology-Stack) — runtime, framework, database,
  ORM
- [Operations Stack](Operations-Stack) — deployment, CI/CD,
  hosting, observability
- [Test Stack](Test-Stack) — testing pyramid and SARA
  traceability

## Requirements Model

Managed by [SARA](https://github.com/cledouarec/sara) with a custom lightweight
model (`requirements/model.yaml`):

| Type           | Prefix | Purpose                      |
| -------------- | ------ | ---------------------------- |
| `solution`     | SOL    | Entire product               |
| `requirement`  | REQ    | Independently developed unit |
| `decision`     | ADR    | Architecture decision record |
| `verification` | VER    | Test or coverage item        |

## Commands

```bash
cd requirements/
sara check                    # validate graph (CI gate)
sara report coverage          # requirement coverage
sara report matrix            # traceability matrix
sara query REQ-WORD-SELECTION # item relations
```

---

Source: [`docs/Home.md`](https://github.com/Mkots/elx/blob/3910fc63017984eaaa46dacfd37629802c5d9977/docs/Home.md)
