# Database Backups

## Metadata

- ID: `REQ-BACKUPS`
- Type: `requirement`
- Status: `accepted`
- Specification: The system SHALL back up PostgreSQL via scheduled pg_dump uploaded to DO Spaces with retention rotation, and restores from those dumps SHALL be verified periodically.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-DEPLOYMENT](REQ-DEPLOYMENT), [REQ-DATA-PERSISTENCE](REQ-DATA-PERSISTENCE)

Source:
[`tech-details/ops-tech-stack.md`](Operations-Stack). The
decision not to use a managed database is justified by
[ADR-HOSTING](ADR-HOSTING).

## Requirements

1. **Postgres backup:** run `pg_dump` on a schedule in a container or on the
   host, upload dumps to S3-compatible DO Spaces, and rotate them by retention
   period.
2. **Restore verification:** periodically test restoration from a dump.

## Acceptance Criteria

- A tested restore procedure exists; an untested backup is not considered a
  valid backup.

---

Source: [`docs/requirements/requirements/REQ-BACKUPS.md`](https://github.com/Mkots/elx/blob/fbd18434ab1170da8833c5872415f32e149562e4/docs/requirements/requirements/REQ-BACKUPS.md)
