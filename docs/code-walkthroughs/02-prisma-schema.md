# Prisma Schema Walkthrough

File: `packages/database/prisma/schema.prisma` (233 lines). Client: `packages/database/src/index.ts` (3 lines). Seed: `packages/database/src/seed.ts`.

## What the file is for

This file is the durable data model target. Feature 01 does not yet persist through Prisma, but the schema teaches the shape the system is growing toward.

Be precise about "does not yet persist". Nothing under `apps/` imports `@lms/database`. The API reads and writes only the in-memory `store` (walkthrough 03). `seed.ts` prints two messages and disconnects. The repository's use of Prisma today is `npm run db:validate` (root `package.json`), which checks that the schema parses. `docker-compose.yml` starts Postgres 16 and Redis 7, but no running code connects to either.

## The modeling idea: separate source records

- `Course` is the authoring draft.
- `CourseVersion` is the published version a learner can take.
- `Enrollment` points to a `CourseVersion`.
- `LessonProgress` points to an `Enrollment`.
- `Quiz`, `QuizQuestion`, and `QuizAttempt` are separate.
- `Assignment` and `AssignmentSubmission` are separate.
- `Certificate` stores generated artifact metadata.
- `AuditLog` stores compliance-sensitive actions.

Senior-level caution: do not collapse these models for convenience. Collapsing them makes reporting and historical accuracy fragile.

Here is why the separation matters, using this repository's own data. A learner enrolls in `version-security-v1`, not in `course-security` (`store.ts:127`). If the author later edits the course, the learner's transcript should still describe what they actually took. `CourseVersion.contentSnapshot` (`Json`, schema line 123) is where that frozen copy lives. The in-memory `publishCourse` fills it from `courseSnapshot()` (`services.ts:35-42`).

## Read it with me

- **Enums (lines 10-53)** repeat the unions from `packages/domain`. Both lists must change together, and nothing enforces that.
- **Tenancy.** `Organization` owns `users`, `courses` and `auditLogs` (lines 55-63). `User.organizationId` is optional (line 67) so a platform admin can exist with no organization. Enrollments, attempts and submissions carry **no** `organizationId`. To scope them by tenant you must join through `Enrollment → CourseVersion → Course`, which is exactly what `visibleScope()` does in memory (`services.ts:9-21`).
- **Uniqueness.** Only three fields are unique: `Organization.slug`, `User.email` and `Certificate.verificationId` (lines 58, 68, 216). There are no `@@unique` or `@@index` declarations anywhere in the file.
- **Optional results.** `QuizAttempt.score` and `passed` are nullable (lines 179-180). An attempt can exist before it is graded, which matches `QuizAttemptStatus.IN_PROGRESS`.

## Where the schema and the in-memory store disagree

A migration from `store.ts` to Prisma has to resolve every row of this table. It is a good exercise in "read the schema and the code side by side".

| Concept | `store.ts` | `schema.prisma` | Consequence |
| --- | --- | --- | --- |
| Password | `password: string`, plaintext (line 4) | `passwordHash String` (line 70) | Login must switch to a hash compare. `bcryptjs` is already a dependency in `package.json`, but nothing imports it. |
| Lessons in a version | `lessonIds: string[]` (line 8) | No column. Only `contentSnapshot Json` | `issueCertificate` and `completeLesson` read `version.lessonIds` (`services.ts:168`, `228`). These must read from the snapshot, or a column must be added. |
| Modules | Nested arrays inside `Course` | Separate `CourseModule` and `Lesson` tables with `moduleId` | Lesson lookups become joins. |
| Quiz score | `score: number` | `Int?` | Code that sums scores (`reportingSnapshot`, `services.ts:254`) must handle `null`. |

## Constraints a real database would need

The in-memory code avoids duplicates with find-then-insert. In memory that holds, because each Node request handler runs to completion on one thread. On Postgres with concurrent requests it does not hold unless a constraint backs it:

- `LessonProgress`: `completeLesson` finds an existing row for `(enrollmentId, lessonId)` before inserting (`services.ts:169-173`). Add `@@unique([enrollmentId, lessonId])`.
- `CourseVersion`: the version number is `count + 1` (`services.ts:149`). Two concurrent publishes would both compute the same number. Add `@@unique([courseId, version])`.
- `Enrollment`: nothing stops a learner enrolling twice in the same version, in memory or in this schema. Decide whether that is allowed. If it is not, add `@@unique([learnerId, courseVersionId])`.
- `AuditLog`: the audit viewer filters by organization and orders by time. `@@index([organizationId, createdAt])` matches that access pattern.

## Exercises

1. **Write the migration plan.** For each row of the disagreement table, choose "schema changes" or "code changes" and justify it in one sentence. Done when `npm run db:validate` would still pass. Check the syntax against the Prisma docs, since this review did not run it.
2. **Add the three uniqueness constraints** above, and write down which service function each one protects.
3. **Trace a tenant query.** Write the Prisma `findMany` that returns every `AssignmentSubmission` an `ORG_ADMIN` of `org-acme` may see. Done when it filters through `enrollment.courseVersion.course.organizationId` and has no in-memory filtering.
