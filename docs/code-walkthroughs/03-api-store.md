# API Store Walkthrough

File: `apps/api/src/store.ts` (160 lines).

## What the file is for

This file holds feature-01 seed data and in-memory record collections. It acts like a temporary repository layer: every service in `services.ts`, and `requireAuth` in `auth.ts`, reads and mutates the single exported `store` object directly.

## What is actually seeded

The original summary undercounted the seed data. The file seeds:

| Collection | Count | IDs worth remembering |
| --- | --- | --- |
| `organizations` | 2 | `org-acme` (Acme Health Systems), `org-nova` (Nova Manufacturing) |
| `users` | 5 | `user-learner` (Lena), `user-instructor` (Iris), `user-admin` (Owen, ORG_ADMIN), all in Acme; `user-nova-learner` (Nia) in Nova; `user-platform` (no organization) |
| `courses` | 3 | `course-security` and `course-compliance` (Acme), `course-forklift` (Nova). All `PUBLISHED`. |
| `versions` | 3 | `version-security-v1` (3 lessons), `version-compliance-v1` (1), `version-forklift-v1` (1) |
| `enrollments` | 2 | `enroll-security-lena`, `enroll-forklift-nia`. Both `COMPLETED`. |
| `progress` | 4 | every lesson of both enrollments, `COMPLETED` |
| `quizzes` | 1 | `quiz-security`: two questions at 50 points, pass mark 80 |
| `quizAttempts` | 1 | Lena, score 100 |
| `assignments` | 1 | `assignment-security` |
| `assignmentSubmissions` | 1 | Lena, `GRADED` 95 |
| `certificates` | 2 | `verify-security-lena`, `verify-forklift-nia`, both `ISSUED` |
| `auditLogs` | 0 | starts empty |

The two organizations are deliberate. Most tenant-isolation tests compare what Acme can see against Nova's records, for example `api.test.ts:31`, which asserts the Acme admin cannot see `verify-forklift-nia`. The web login screen offers four of the five users (`main.tsx:23-28`). Nia is reachable only through the API.

## Read it with me

- **Interfaces (lines 3-17)** are the repository's real data model while it runs. They are close to the Prisma models, but not identical (see walkthrough 02).
- **`now()` at module load.** Every seeded timestamp is computed once, when the module is first imported. Restart the API and all "completed" and "issued" dates move to the restart time.
- **Type assertions on empty or seeded arrays** (`as QuizAttempt[]`, `as AssignmentSubmission[]`, `as Certificate[]` and `as AuditLog[]` on lines 144, 150, 154 and 155) widen the inferred literal types. That lets services push records with optional fields later.
- **`audit()` (lines 158-160)** prepends (`unshift`) a log entry, so index 0 is always the newest. The ID is `audit-${length + 1}`. That is unique only because entries are never deleted and Node runs one handler at a time.

The `audit` helper is called by services whenever an important action occurs. A production version would move this behind a repository and write to Postgres in the same transaction as the business change.

## Things that are easy to miss

1. **The store is a module singleton shared by every test.** `api.test.ts` calls `createApp()` for each request, but every app imports the same `store`. The test at lines 95-112 permanently adds a quiz attempt and a submission for Lena. Later tests in the same file run against that mutated state. Today no assertion depends on the order, but a new test that counts Lena's attempts would pass or fail depending on where it sits in the file.
2. **Passwords are plaintext** (`password: "password123"` for all five users, lines 42-46). `services.login` compares strings directly (`services.ts:46`). `CODEBASE_STRUCTURE_AND_SYSTEM_DESIGN.md` admits this ("must be replaced with hashing before real use"). Treat it as a known gap, not a pattern to copy.
3. **No secrets leave through this file, by convention only.** The `User` interface includes `password`. `services.ts` has a `safeUser()` projection (lines 23-26) that drops it, and the login route builds its own explicit object (`index.ts:43`). Any new endpoint that returns a raw `store.users` element would leak the password. The transcript test (`api.test.ts:68`) asserts `learner.password` is undefined for one endpoint only.

## Exercises

1. **Make tests independent.** Export a `resetStore()` that restores a deep copy of the seed, and call it in a `beforeEach` in `api.test.ts`. Done when you can reverse the order of the tests and they still pass.
2. **Hash the seed passwords.** Use the already-declared `bcryptjs` dependency to store `passwordHash` instead of `password`, and update `services.login`. Done when no plaintext `password123` remains in `store.ts`, and the eight login-based tests in `api.test.ts` still pass.
3. **Put a repository seam between services and the store.** Wrap three collections (courses, enrollments, auditLogs) behind small functions such as `findEnrollment(id)` and `appendAudit(entry)`. Done when `services.ts` no longer references `store.enrollments` directly. That seam is where a Prisma implementation would plug in later.

## Change carefully

Service tests and the frontend assume these demo IDs exist. The web app hard-codes `quiz-security`, `assignment-security`, `org-acme` and `verify-security-lena` (`main.tsx:39`, `92-93`, `106`).
