# Deno + Hono, SSR/MPA Instead of SPA

## Metadata

- ID: `ADR-SSR-ARCHITECTURE`
- Type: `decision`
- Status: `accepted`
- Justifies: [REQ-SSR-STAGE-FLOW](REQ-SSR-STAGE-FLOW), [REQ-VERIFICATION-SCORING](REQ-VERIFICATION-SCORING)

## Context

The scored vocabulary test needs simplicity and protection against client-side
tampering. Source:
[`tech-details/tech-stack.md`](Technology-Stack).

## Decision

Use SSR/MPA on **Deno + Hono** instead of an SPA. Server-side JSX produces
complete HTML, while HTML forms and `302` redirects drive stage transitions.
Logic, scoring, and state remain entirely on the server, with minimal
client-side JavaScript.

## Consequences

- **+** Prevents client-side score tampering, avoids shipping scoring logic to
  the browser, and makes rendering easy to test as an HTML string.
- **-** Every action requires a server round trip, which limits rich
  interactivity.

---

Source: [`docs/requirements/decisions/ADR-SSR-ARCHITECTURE.md`](https://github.com/Mkots/elx/blob/6d2d5e48e70565987a8155c4f9d5716ced705122/docs/requirements/decisions/ADR-SSR-ARCHITECTURE.md)
