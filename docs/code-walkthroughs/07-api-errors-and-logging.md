# API Errors And Logging Walkthrough

Files:

- `apps/api/src/errors.ts` (46 lines)
- `apps/api/src/logger.ts` (20 lines)

## What the files are for

`errors.ts` maps known application failures into stable HTTP responses. This keeps routes thin and prevents service exceptions from becoming accidental unstructured 500s.

`logger.ts` writes structured JSON logs with a level, timestamp, message, and fields. Structured logs are easier to filter and correlate than free-form strings.

Important idea: production-style error handling and logging are not decoration. They are part of the API contract and part of how engineers debug real incidents.

## Read it with me: errors.ts

**The class hierarchy (lines 5-26).** `AppError` carries `statusCode` and a machine-readable `code`. `NotFoundError` (404, `NOT_FOUND`) and `ValidationError` (400, `VALIDATION_ERROR`) subclass it. Search the code: **neither subclass is ever thrown.** Services throw plain `Error` objects with English messages, and `index.ts` builds 400 responses by hand. The classes exist, but the codebase has not adopted them yet.

**`toAppError` (lines 28-34) is where the real mapping happens,** in this order:

1. Already an `AppError`: keep it.
2. `ForbiddenError` (by class, from `policies.ts`): 403.
3. Message matches `/not found/i`: 404.
4. Message matches `/forbidden|does not belong|cannot|only the/i`: 403.
5. Anything else: 500 `INTERNAL_ERROR`, with the generic message "Unexpected server error". The original message is logged but not returned, which is correct: internals do not leak to clients.

Steps 3 and 4 classify errors by **reading English text**. Here is what that does to real messages in this codebase (finding F2):

| Thrown message (source) | Matches | Status | Is that the right status? |
| --- | --- | --- | --- |
| "Enrollment not found" (`services.ts:166`) | `/not found/` | 404 | Yes |
| "Lesson does not belong to this enrollment version" (`services.ts:168`) | `does not belong` | 403 | Arguably 400 or 422. Pinned as 403 by `api.test.ts:81`. |
| "Cannot publish course draft from PUBLISHED" (`domain/index.ts:29`) | `cannot` | 403 | **No.** An authorized instructor publishing an already-published course gets "forbidden". That is a state conflict, so 409. |
| "Forbidden" (`services.ts:126`) | `forbidden` | 403 | Yes, but only by accident of wording |
| "Quiz score must be between 0 and 100" (`domain/index.ts:40`) | none | 500 | Latent. Seeded quiz points sum to exactly 100, and no endpoint creates quizzes, but a quiz worth more than 100 points would crash grading. |

The lesson is the classic one: when status codes depend on message wording, rewording an error message changes the API contract. A typed error, such as `class ConflictError extends AppError`, makes the contract visible to the compiler.

**`errorMiddleware` (lines 36-46)** logs every failure: `warn` for 4xx and `error` for 5xx, with method, path, status, code and the raw message. It responds `{ error: { code, message } }`. It does **not** include the request ID. To correlate a client error with a log line you need the `x-request-id` response header, which `requestLogger` sets (walkthrough 08), and the separate `api.request_completed` log entry.

## Read it with me: logger.ts

- Four levels with numeric priorities (line 3). The configured level comes from `LOG_LEVEL`, default `info` (line 4).
- `write` (lines 6-13) builds `{ level, message, timestamp, ...fields }`. Because the spread comes **last**, a caller field named `level` or `message` would overwrite the real one. No caller does that today.
- `error` uses `console.error` and `warn` uses `console.warn` (both write to stderr). Everything else goes to stdout through `console.log`.

**An easy-to-miss bug:** `LOG_LEVEL` is cast, not validated (`as LogLevel | undefined`). Set `LOG_LEVEL=verbose` and `priority["verbose"]` is `undefined`. Then `priority[level] < undefined` is always `false`, so **every** level, debug included, is logged. Failing open on a typo is the opposite of what you want for log volume. The fix is to parse it with Zod in `packages/config`, the way the other environment variables are parsed.

## Exercises

1. **Introduce `ConflictError` (409)** and throw it from `publishCourse` when the course is not publishable. Catch the domain error and rethrow, or have `publishDraft` return a result object. Done when publishing `course-security` as Iris returns 409, and a test asserts it.
2. **Delete the regex fallbacks.** Convert each `throw new Error(...)` in `services.ts` to `NotFoundError`, `ForbiddenError` or a new typed error, then remove steps 3-4 of `toAppError`. Done when all 18 tests still pass and `toAppError` has no regular expressions.
3. **Validate `LOG_LEVEL`.** Add it to the Zod schema in `packages/config/src/index.ts` as `z.enum(["debug","info","warn","error"]).default("info")`. Done when an invalid value fails at startup instead of logging everything.
4. **Put the request ID in error bodies.** Pass `req.requestId` (from `ObservedRequest`) into the error response. Done when a failing request's JSON body and its `api.request_failed` log line share an ID.
