# Observability

## Metadata

- ID: `REQ-OBSERVABILITY`
- Type: `requirement`
- Status: `accepted`
- Specification: The system SHALL expose a GET /health endpoint for an external uptime monitor, SHALL emit structured JSON logs to stdout, SHALL report runtime exceptions to Sentry, and SHALL rely on DigitalOcean Monitoring for droplet metrics and alerts.
- Refines: [SOL-LEXTALE](SOL-LEXTALE)
- Depends on: [REQ-DEPLOYMENT](REQ-DEPLOYMENT)

Source:
[`tech-details/ops-tech-stack.md`](Operations-Stack). The
minimum sufficient MVP stack is justified by
[ADR-HOSTING](ADR-HOSTING).

## Requirements

1. **Healthcheck:** expose `GET /health` to an external uptime monitor.
2. **Logs:** emit structured JSON to stdout through Hono logger middleware. On
   the Droplet, use Docker's json-file driver with `max-size` and `max-file`
   rotation.
3. **Errors:** report runtime exceptions to Sentry through its Deno SDK.
4. **Metrics and alerts:** use built-in DigitalOcean Monitoring for CPU, RAM,
   and disk. Defer APM and Prometheus.

## Acceptance Criteria

- The external monitor detects service failure through `/health`.

---

Source: [`docs/requirements/requirements/REQ-OBSERVABILITY.md`](https://github.com/Mkots/elx/blob/b5ead6a66c1d5ea67d07f03046c29520ce9da851/docs/requirements/requirements/REQ-OBSERVABILITY.md)
