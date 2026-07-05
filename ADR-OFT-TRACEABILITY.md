# Traceability with OpenFastTrace

## Metadata

- ID: `ADR-OFT-TRACEABILITY`
- Type: `decision`
- Status: `superseded`
- Justifies: [REQ-QUALITY-GATES](REQ-QUALITY-GATES)

## Context

A requirements-to-design-to-code-to-tests traceability matrix is needed. Source:
[`tech-details/test-tech-stack.md`](Test-Stack).

## Original Decision

Use **OpenFastTrace (OFT)** with `req~name~rev` tags in Markdown and
`[impl->req~...]` tags in code.

## Why It Was Superseded

OFT is a Java CLI and **requires a JRE**, which is too heavy for this project.
SARA replaces it; see [ADR-TEST-TRACEABILITY](ADR-TEST-TRACEABILITY).

---

Source: [`docs/requirements/decisions/ADR-OFT-TRACEABILITY.md`](https://github.com/Mkots/elx/blob/08e11d20a4273d540c23def3a16444981b91cb34/docs/requirements/decisions/ADR-OFT-TRACEABILITY.md)
