# Verification: Admin Panel Routes and CRUD Integration Tests

## Metadata

- ID: `VER-ADMIN-ROUTE`
- Type: `verification`
- Verifies: [REQ-ADMIN-PANEL](REQ-ADMIN-PANEL), [REQ-DATA-PERSISTENCE](REQ-DATA-PERSISTENCE)

Covers admin panel access, authentication, words, challenges CRUD operations and
history exporting against [REQ-ADMIN-PANEL](REQ-ADMIN-PANEL)
and [REQ-DATA-PERSISTENCE](REQ-DATA-PERSISTENCE).

## Code under verification

- `routes/admin.tsx` — implements Hono route handlers for secure administrator
  interactions, dashboard rendering, content editing and data exporting.

## Tests

- `tests/admin_test.ts` (`deno test` + Hono app.request):
  - GET /admin redirects unauthenticated user to login;
  - GET /admin/login renders login page;
  - POST /admin/login handles authentication and session creation;
  - GET /admin/words lists words and filters them;
  - GET /admin/words/new renders edit form;
  - POST /admin/words/new validation and creation;
  - GET and POST /admin/words/:id/edit prefill and update;
  - POST /admin/words/:id/delete safe checks;
  - GET /admin/challenges lists synonyms, spelling, and definitions;
  - GET /admin/challenges/:type/new renders edit form;
  - POST /admin/challenges/:type/new validation and creation;
  - GET and POST /admin/challenges/:type/:id/edit prefill and update;
  - POST /admin/challenges/:type/:id/delete deletes challenges;
  - GET /admin/history lists and sorts/filters test sessions;
  - GET /admin/history/export exports CSV and JSON formats.

## Requirement coverage

- _Authentication_ — redirects unauthorized users attempting access to `/admin`
  paths to `/admin/login`.
- _Words and Challenges CRUD_ — handles data validation, creation, editing and
  deletion.
- _Test History & Export_ — lists test sessions, supports sorting/filtering, and
  provides CSV/JSON format export.

---

Source: [`docs/requirements/verifications/VER-ADMIN-ROUTE.md`](https://github.com/Mkots/elx/blob/d79d0076c76534450726f37d092df058e9a56d74/docs/requirements/verifications/VER-ADMIN-ROUTE.md)
