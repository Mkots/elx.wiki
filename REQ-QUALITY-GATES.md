# Automated Quality Gates and Requirement Traceability

## Metadata

- ID: `REQ-QUALITY-GATES`
- Type: `requirement`
- Status: `accepted`
- Specification: The project SHALL block merges when automated checks (format, lint, tests, E2E) fail or when requirement traceability is broken (uncovered requirements, dangling or broken links).
- Refines: [SOL-LEXTALE](SOL-LEXTALE)

Source:
[`tech-details/test-tech-stack.md`](Test-Stack). Tool
selection is justified by
[ADR-TEST-TRACEABILITY](ADR-TEST-TRACEABILITY).

## Requirements

1. **CI gates:** failures in `deno fmt --check`, `deno lint`, `deno test`,
   `deno coverage`, or Playwright E2E block merges.
2. **SARA traceability:** keep the requirement-to-ADR/design-to-test graph
   current. `sara check` validates duplicate IDs, dangling links, and cycles;
   `sara report coverage` reports coverage. A failed check blocks merges.
3. **Coverage:** every non-deferred requirement eventually receives a
   `verification` test related through `verifies`.

## Acceptance Criteria

- `sara check` and all tests pass on the branch before merging.
- Requirements with `status: deferred` are excluded from mandatory coverage.

---

Source: [`docs/requirements/requirements/REQ-QUALITY-GATES.md`](https://github.com/Mkots/elx/blob/889e980415893329b2f8f7591e4e2530fab92778/docs/requirements/requirements/REQ-QUALITY-GATES.md)
