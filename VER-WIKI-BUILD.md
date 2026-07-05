# Verification: Wiki Build Script Unit Tests

## Metadata

- ID: `VER-WIKI-BUILD`
- Type: `verification`
- Verifies: [REQ-QUALITY-GATES](REQ-QUALITY-GATES)

Covers the offline markdown wiki parsing and compilation scripts against
[REQ-QUALITY-GATES](REQ-QUALITY-GATES).

## Code under verification

- `scripts/build_wiki.ts` — contains the compiler logic to convert the
  repository's SARA requirements documents and roadmap docs into a flat wiki
  layout compatible with GitHub Wiki.

## Tests

- `tests/wiki_build_test.ts` (`deno test`):
  - derivePageName keeps stable wiki names for published docs;
  - renderWikiPage strips frontmatter and rewrites wiki links;
  - renderWikiPage adds a heading to prose pages without one;
  - renderWikiSidebar and renderWikiFooter use friendly wiki targets.

## Requirement coverage

- _SARA traceability_ and _CI gates_ — validates formatting and logic of SARA
  requirements documents conversion to standard wiki documentation, ensuring
  automatic quality gates are met in repository maintenance pipelines.

---

Source: [`docs/requirements/verifications/VER-WIKI-BUILD.md`](https://github.com/Mkots/elx/blob/08e11d20a4273d540c23def3a16444981b91cb34/docs/requirements/verifications/VER-WIKI-BUILD.md)
