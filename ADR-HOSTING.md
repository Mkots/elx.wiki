# One DigitalOcean Droplet + Docker Compose

## Metadata

- ID: `ADR-HOSTING`
- Type: `decision`
- Status: `accepted`
- Justifies: [REQ-DEPLOYMENT](REQ-DEPLOYMENT), [REQ-BACKUPS](REQ-BACKUPS), [REQ-OBSERVABILITY](REQ-OBSERVABILITY)

## Context

The MVP needs minimal cost and as few moving parts as possible. Source:
[`tech-details/ops-tech-stack.md`](Operations-Stack).

## Decision

Host everything on **one DigitalOcean Droplet** in one **Docker Compose**
project: `app` (Deno/Hono), `caddy` (reverse proxy with automatic Let's Encrypt
HTTPS), and `postgres`. Provision with `cloud-init`. Manage backups with
`pg_dump` to DO Spaces. Use structured logs, Sentry, DO Monitoring, and an
external uptime monitor for observability.

## Deliberately Excluded

- **k3s/Kubernetes/DO App Platform:** excessive for one node; retain it as a
  future upgrade path.
- **DO Managed Database:** too expensive for the MVP; a Postgres container and
  `pg_dump` to Spaces are sufficient.
- **Terraform/Pulumi:** premature; `cloud-init` and Compose are sufficient.

## Consequences

- **+** Inexpensive, simple, and quick to deploy over SSH.
- **-** One node is a single point of failure; horizontal scaling will require
  revisiting this decision.

---

Source: [`docs/requirements/decisions/ADR-HOSTING.md`](https://github.com/Mkots/elx/blob/2f638ae93d6b7b1212cb15bf001c65030b6a8005/docs/requirements/decisions/ADR-HOSTING.md)
