# Code Walkthroughs

Read these files in order:

1. `01-domain-rules.md`
2. `02-prisma-schema.md`
3. `03-api-store.md`
4. `04-api-services.md`
5. `05-authorization-policies.md`
6. `06-api-routes.md`
7. `07-api-errors-and-logging.md`
8. `08-observability.md`
9. `09-web-dashboard.md`
10. `10-worker-boundary.md`

This order starts with the business rules, then the data model, then the API workflows, then the product surface, then background work.

## What these walkthroughs are (and are not)

Each walkthrough explains one source file, or a pair of files, that exist in this repository today. They were rewritten on 2026-10-06 from a static reading of the code: every file was opened and read, but nothing was installed, built or run. So:

- Line references (`services.ts:61`) point at the snapshot in this repository. If you edit the code, they will drift.
- Statements about runtime behaviour ("this returns 403") are traced through the code by hand. They are not observed output. Where a test in the repo pins the behaviour, the walkthrough names that test.
- The root `README.md` says `npm run verify` passes. This review did not re-run it. A static count finds **18** Vitest cases: 4 in `packages/domain/src/domain.test.ts`, 4 in `apps/api/src/policies.test.ts` and 10 in `apps/api/src/api.test.ts`.

## The system in one paragraph

This is an npm-workspaces TypeScript monorepo (`package.json` → `"workspaces": ["apps/*", "packages/*"]`). `apps/api` is an Express 4 API. `apps/web` is a single-file React dashboard served by Vite, which proxies `/api` to the API (`apps/web/vite.config.ts`). `apps/worker` is a placeholder job runner. Shared code lives in `packages/domain` (rules), `packages/contracts` (Zod request schemas), `packages/config` (env parsing) and `packages/database` (a Prisma schema and client). **The running API does not use the database.** All state lives in the in-memory object in `apps/api/src/store.ts` and resets on every restart. The Prisma schema describes where the data model is meant to go, and walkthrough 02 compares the two.

## How to use each walkthrough

Each file has the same shape:

1. **What the file is for.** The original one-paragraph summary, kept.
2. **Read it with me.** The important lines, cited.
3. **Things the code does that are easy to miss.** Behaviour you can only see by tracing, including real defects in this snapshot. These are labelled as findings, not as style opinions.
4. **Exercises.** Small changes or traces to try. Each one says how you will know you are done.

## Findings index

These are the defects and sharp edges the walkthroughs document. Each one is traceable to specific lines.

| # | Finding | Where | Walkthrough |
| --- | --- | --- | --- |
| F1 | The dashboard returns the newest 25 audit logs from **every** organization to any non-learner. The dedicated `/audit-logs` endpoint scopes correctly. | `services.ts:61` vs `services.ts:127-128` | 04, 05 |
| F2 | Errors are mapped to HTTP status by regex over the message text, so "Cannot publish…" (a state conflict) becomes 403, and an out-of-range quiz total becomes 500. | `errors.ts:31-33` | 07 |
| F3 | Missing records are looked up before authorization, so a foreign enrollment ID returns 403 and a made-up one returns 404. That difference lets a caller discover which IDs exist (an existence oracle). | `services.ts:165-167`, `181-183` | 05, 06 |
| F4 | The catalog lets any role ask for `status=ALL`, and the web app always sends it, so learners see DRAFT courses of their organization. | `contracts/index.ts:45`, `services.ts:70`, `main.tsx:74` | 04, 09 |
| F5 | Courses created through the API have no modules, and nothing in the API adds any, so their published versions have zero lessons and can never produce an issued certificate. | `services.ts:139`, `149`; `domain/index.ts:53` | 01, 04 |
| F6 | Every `POST …/certificates` call creates a new certificate row, including PENDING ones. Each new row gets its own public verification ID. | `services.ts:229-230` | 04 |
| F7 | Passwords are compared in plaintext, and the JWT secret silently defaults to `local-learning-secret`. | `services.ts:46`, `config/index.ts:6` | 03, 06 |
| F8 | `dependencies.database.configured` is always `true`, because `DATABASE_URL` has a default value. | `config/index.ts:7`, `observability.ts:40` | 08 |

F1, F3 and F7 match findings recorded independently for the sibling `elirc/master7` copy of this application. In that copy, F1 was later fixed with a dedicated regression test. In this study copy it is still present.
