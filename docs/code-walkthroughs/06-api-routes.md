# API Routes Walkthrough

Files: `apps/api/src/index.ts` (104 lines) and `apps/api/src/auth.ts` (29 lines).

## What the file is for

`index.ts` creates the Express app, parses JSON, validates request bodies, authenticates requests, and delegates to services. `auth.ts` signs and verifies the JWT that turns a request into an `Actor`.

Routes should stay thin. If a route starts making business decisions, move that logic to `services.ts` or a future module service. Thin routes make authorization and workflow tests easier to reason about.

The route layer imports schemas from `packages/contracts`. That keeps request validation explicit and creates a path toward generated API clients later.

## Read it with me

**Middleware order (lines 26-30, 46, 96).** The order of the `app.use` calls *is* the security model:

1. `cors()` with no options, which allows any origin (line 28).
2. `express.json()` (line 29).
3. `requestLogger` (line 30, walkthrough 08).
4. Three **public** routes: `GET /health`, `GET /certificates/verify/:verificationId`, `POST /auth/login` (lines 32-44).
5. `app.use(requireAuth)` (line 46). Every route registered after this line requires a bearer token.
6. Twelve authenticated routes (lines 47-94).
7. `errorMiddleware` last (line 96), so it sees errors from everything above it.

If you register a new route above line 46, it becomes public. Nothing warns you.

**The `route()` adapter (lines 21-24)** wraps each handler in `Promise.resolve(...).catch(next)`. Express 4 does not forward rejected promises to error middleware by itself. Without this adapter, a thrown service error in an async handler would never reach `errorMiddleware`. The public routes above line 46 are not wrapped. That is fine while they stay synchronous, because Express 4 catches a synchronous throw and forwards it to the error middleware. Make one of them `async` without the adapter, though, and its errors become unhandled rejections.

**The validation pattern** repeats on every route: `schema.safeParse(req.body or req.query)`, then on failure `400 { error: parsed.error.flatten() }`, then the service call. Notice the two different error shapes the API emits. Validation failures return `{ error: <flattened zod object> }`. Service failures return `{ error: { code, message } }` (from `errors.ts:45`). The web client copes by reading `body.error?.message ?? body.error` (`main.tsx:58`), which for a validation error is an object, not a string.

**Routes that skip validation.** `GET /me/dashboard` (47), `GET /learners/:learnerId/transcript` (53) and `POST /enrollments/:enrollmentId/certificates` (94) take only path parameters or nothing at all. Path parameters are passed straight to services as strings, which is safe here because services only use them for equality lookups.

## auth.ts

- `signUser` signs `{ sub: userId }` with `config.JWT_SECRET`, expiring in `"8h"` (line 10).
- `requireAuth` requires the `Bearer ` prefix (401 "Missing bearer token"), verifies the token, then **looks the user up in the store** (lines 21-23). A deleted user's valid token is therefore rejected ("Unknown user"). That is a good habit, and it also means role changes take effect immediately, because the role is read from the store, not from the token.
- `loadConfig()` runs at module import (line 7), so the secret is fixed for the life of the process.

**F7: the JWT secret has a silent default.** `packages/config/src/index.ts:6` defaults `JWT_SECRET` to `"local-learning-secret"`. A deployment that forgets to set it starts normally, and anyone who has read this repository can forge a token for any `sub`, including `user-platform`. Startup should refuse the default when `NODE_ENV === "production"`.

## Route table

| Method and path | Auth | Status on success | Service |
| --- | --- | --- | --- |
| GET `/health` | public | 200 | `healthSnapshot` |
| GET `/certificates/verify/:id` | public | 200 / 404 | `verifyCertificate` |
| POST `/auth/login` | public | 200 / 401 | `login` |
| GET `/me/dashboard` | bearer | 200 | `dashboard` |
| GET `/catalog` | bearer | 200 | `catalog` |
| GET `/learners/:learnerId/transcript` | bearer | 200 | `transcript` |
| GET `/audit-logs` | bearer | 200 | `auditLogs` |
| POST `/courses` | bearer | 201 | `createCourse` |
| POST `/courses/publish` | bearer | 201 | `publishCourse` |
| POST `/enrollments` | bearer | 201 | `enroll` |
| POST `/enrollments/:id/progress` | bearer | 200 | `completeLesson` |
| POST `/quiz-attempts` | bearer | 201 | `submitQuiz` |
| POST `/assignment-submissions` | bearer | 201 | `submitAssignment` |
| POST `/assignment-submissions/:id/grade` | bearer | 200 | `gradeAssignment` |
| POST `/enrollments/:id/certificates` | bearer | 201 | `issueCertificate` |

There is no route that adds modules, lessons, quizzes or assignments, which is the root of finding F5. There is no route for user management either.

## Exercises

1. **Fail closed on the secret.** Make `loadConfig` throw when `NODE_ENV` is `production` and `JWT_SECRET` is missing or equals the default. Done when `NODE_ENV=production` without a secret refuses to start, and `npm test` (where Vitest sets `NODE_ENV=test`) is unaffected.
2. **Unify the error shape.** Make validation failures return `{ error: { code: "VALIDATION_ERROR", message, details } }`, using the existing `ValidationError` class in `errors.ts:22-26`, which no route uses today. Done when `main.tsx:58` can read `body.error.message` unconditionally.
3. **Add a route-registration test.** Assert that every non-public path returns 401 without a token. Done when moving any route above `app.use(requireAuth)` makes the test fail.
