# Documentation project instructions

## About this project

- Documentation site for **PayHub**, a payment orchestrator for West Africa (XOF).
- Built on [Mintlify](https://mintlify.com). Pages are MDX files with YAML frontmatter.
- Configuration lives in `docs.json`. The API reference is auto-generated from
  `api-reference/openapi.json` (exported from the PayHub backend via `composer docs:api`).
- The source of truth for content is the backend consumer docs in
  `../PayHub-develop/docs/*.md` — keep this site in sync when the API changes.

## Language

- **Write in French** (francophone West Africa audience), matching the backend docs.

## Terminology

- **Compte** (account / tenant) — resolved by subdomain `https://{compte}.payhub…`.
- **Application** (sub-tenant) — owns providers, API keys, routing rules and webhooks.
- **Environnement** — an API key is `test` (sandbox) or `live`; it drives routing and payment tagging.
- Amounts are always **unités mineures entières** (`amount_minor`) — never floats.
- Say **fournisseur** (provider/PSP), not "gateway", in prose.

## Style preferences

- Active voice, second person ("vous").
- Sentence case for headings; concise sentences (one idea each).
- Code formatting for file names, endpoints, headers, and code references.
- Prefer Mintlify components: `<Steps>`, `<CodeGroup>`, `<Card>`/`<CardGroup>`, `<Note>`,
  `<Warning>`, `<Tip>`, `<Info>`, `<Check>`.

## Content boundaries

- Document the **consumer-facing** API (auth, payments, webhooks, providers, errors).
- Do **not** document internal admin/dev topics (super-admin, deployment, DB migration,
  architecture internals) — those live in the backend repo.

## Keeping the API reference fresh

- After a backend API change, re-export the spec and copy it here:
  `cp ../PayHub-develop/docs/openapi/payhub-api.json api-reference/openapi.json`.
