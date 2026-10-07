# Observability Walkthrough

File: `apps/api/src/observability.ts` (49 lines).

## What the file is for

This file owns the first operational hooks: request IDs, structured request logs, and health snapshot data.

`requestLogger` attaches or preserves an `x-request-id`, measures duration, writes a JSON log entry, and returns the ID to the caller. This is useful when debugging a user report because the frontend, API logs, and future worker jobs can share one correlation value.

`healthSnapshot` reports process readiness and dependency configuration. It intentionally says database and Redis are not connected in feature 02. A senior engineer avoids health checks that look green while skipping real dependency checks.

## Read it with me: requestLogger (lines 10-29)

1. **Choose the ID (line 11).** Reuse the incoming `x-request-id` header if present. Otherwise generate `req-<epoch ms>-<6 random base-36 chars>`. Reusing the caller's ID is what makes correlation across services work.
2. **Attach it (lines 12-14)** to the request object (`ObservedRequest.requestId`) and to the response header **before** the handler runs. The header is therefore present even on error responses.
3. **Log on `finish` (lines 16-26).** When the response has been handed to the OS, it logs `api.request_completed` with request ID, method, path, status code and `durationMs`.
4. `next()`.

Things to notice:

- **`req.path`, not `req.originalUrl`.** Query strings are not logged. That is a privacy-friendly default: `/catalog?q=...` search terms stay out of the logs.
- **The request ID is trusted blindly.** Any client can send any `x-request-id`, of any length. Because logs are written with `JSON.stringify`, a malicious value cannot break the log line format. But it can collide with or impersonate another request's ID. A common hardening step is to accept only IDs matching a pattern, such as a UUID, and generate a fresh one otherwise.
- **`finish` does not fire for aborted connections.** If the client disconnects before the response is written, `close` fires but `finish` does not, so those requests leave no completion log. Listening to `close` as well is the usual fix.
- **Two log lines per failed request.** `errorMiddleware` writes `api.request_failed` (walkthrough 07), then `requestLogger` writes `api.request_completed` with the 4xx/5xx status. Only the second carries the `requestId`.

## Read it with me: healthSnapshot (lines 31-49)

It returns `ok: true`, the service name, a timestamp, `uptimeSeconds`, and a `dependencies` block for the database and Redis. Each block has `configured` and a hard-coded `status: "not_connected_in_feature_02"`.

**F8: `database.configured` cannot be false.** `configured` is `Boolean(config.DATABASE_URL)`. But `packages/config/src/index.ts:7` gives `DATABASE_URL` a default (`postgresql://lms:lms@localhost:5432/...`), so the value is always truthy. The test at `api.test.ts:41` asserts `configured === true`, which pins a tautology. Redis is different. `REDIS_URL` is read from `process.env` directly, has no default and is not in the config schema, so it really is `false` unless set.

The honest part of this design is the explicit `"not_connected_in_feature_02"` status: the endpoint does not pretend to have checked anything. The weak part is `ok: true` regardless of dependencies, which matters once a load balancer starts routing on it.

## Liveness versus readiness

When a real database exists, split this endpoint in two:

- **Liveness** (`/health/live`): "the process is up". Cheap, no dependency calls, used to decide whether to restart.
- **Readiness** (`/health/ready`): "this instance can serve traffic". Runs a `SELECT 1` and a Redis `PING` with a short timeout, and returns 503 on failure. Used to decide whether to route traffic.

## Change carefully

Never log bearer tokens, passwords, full request bodies, or sensitive assignment content. Today that holds by construction: `requestLogger` logs no headers or bodies, and `errorMiddleware` logs only `error.message`. The risk comes from future error messages. If a service ever builds an error message that includes the submitted `content`, the assignment text lands in the logs.

## Exercises

1. **Make F8 honest.** Remove the default from `DATABASE_URL` in the config schema, or report `configured: Boolean(process.env.DATABASE_URL)`. Update `api.test.ts:41` to set the variable explicitly. Done when an unset URL reports `false`.
2. **Validate incoming request IDs.** Accept `x-request-id` only if it matches `/^[A-Za-z0-9-]{8,64}$/`, and generate a new one otherwise. Done when a test that sends a 500-character ID gets back a generated one.
3. **Add a readiness stub.** Add `/health/ready`, returning 503 with `{ ready: false, reason: "database not connected" }` until Prisma is wired. Done when `/health` stays 200 and `/health/ready` is 503, both public (above `requireAuth`).
