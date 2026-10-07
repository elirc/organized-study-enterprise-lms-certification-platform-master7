# Worker Boundary Walkthrough

File: `apps/worker/src/index.ts` (30 lines).

## What the file is for

This file demonstrates where retryable side effects belong. Certificate generation, notification delivery, and report exports should eventually run outside request/response handlers.

Feature 01 uses a demo job array to keep the boundary visible. A production version should use Redis and BullMQ, idempotency keys, retry policies, dead-letter handling, and operational dashboards.

## Read it with me

- **`JobName` (line 1)** names three job types: `certificate.generate`, `notification.deliver` and `report.export`. Using a union rather than `string` means a typo in a job name fails to compile.
- **`WorkerJob` (lines 3-8)** has `id`, `name`, a free-form `payload` and an `attempts` counter. The counter is the seed of retry logic, but nothing reads it.
- **`demoJobs` (lines 10-13)** holds two jobs. One generates a certificate for `enroll-security-lena`, the seeded enrollment. The other sends a `lesson-reminder` to `user-learner`. No `report.export` job is seeded.
- **`processJob` (lines 15-24)** increments `attempts` and returns `status: "completed"` unconditionally. There is no failure path, no handler per job name, and no I/O.
- **The bootstrap (lines 26-30)** runs every demo job once at import time, unless `NODE_ENV === "test"`, and prints each result as JSON. Then the process has nothing left to do and exits. It is a script, not a long-running consumer.

## What is *not* connected

Be precise about the boundary, because it is easy to over-read this file:

- **The API never enqueues anything.** `issueCertificate` in `services.ts:229` builds `artifactUrl: /certificates/<enrollmentId>.pdf` synchronously, inside the request. No job is created, and no PDF exists at that path. The API has no route that serves it.
- **Redis is not used.** `docker-compose.yml` starts `redis:7`, and `healthSnapshot` reports `REDIS_URL` if it is set, but no code connects. BullMQ is not a dependency in any `package.json`.
- **The worker does not read the API store.** The two processes share no memory, and there is no database yet, so even a real worker could not look up the enrollment it was given.

## Designing the real boundary

When certificate generation moves here, these are the decisions this file leaves open. Each one is grounded in a behaviour of the current API:

1. **Enqueue in the same transaction as the record.** `issueCertificate` writes the certificate row and an audit entry (`services.ts:230-231`). Once there is a database, the job must be enqueued only if that write commits. That calls for a transactional outbox, or for enqueueing after commit while accepting at-least-once delivery.
2. **Idempotency key = certificate ID, not enrollment ID.** Today one enrollment can have many certificate rows (finding F6, walkthrough 04). A job keyed on enrollment would merge them, and a job keyed on certificate would render each one. Fix F6 first, or the worker will faithfully generate duplicate PDFs.
3. **What does a retry need?** Rendering a PDF is safe to retry if the output path is deterministic. `/certificates/<enrollmentId>.pdf` is deterministic, but it is per enrollment, so two certificates for one enrollment would overwrite each other's file.
4. **Dead letters.** After N failed `attempts`, the certificate stays `PENDING` or moves to a failed state. `CertificateStatus` has no failed state today (`PENDING | ISSUED | REVOKED`).

## Exercises

1. **Add a failure path.** Give `processJob` a per-name handler map, and have `notification.deliver` throw when `payload.userId` is missing. Wrap calls so failures return `status: "failed"` with the error and the incremented `attempts`. Done when a unit test (with `NODE_ENV=test`, so the bootstrap does not run) covers both outcomes.
2. **Write the retry rule as a pure function.** `nextAttempt(job, error): { retryAt: Date } | { deadLetter: true }`, with exponential backoff and a maximum of 5 attempts. Done when it is tested with a fixed clock, and the worker needs no Redis to test it.
3. **Write the outbox design as a short note.** Explain how `issueCertificate` would write `{ certificateId, jobName }` to an `Outbox` table, and how the worker would claim rows. Done when the note names the uniqueness constraint that prevents double-processing.
