# Domain Rules Walkthrough

File: `packages/domain/src/index.ts` (61 lines). Tests: `packages/domain/src/domain.test.ts` (4 cases).

## What the file is for

This file defines shared roles, lifecycle states, and reusable business helpers. It exists so important rules are not copied into controllers or frontend components.

Important exports include `Role`, `Actor`, `canManageOrganization`, `canAuthorCourse`, `canLearnInOrganization`, `publishDraft`, `completeLesson`, `gradeQuiz`, and `issueCertificateInput`.

The API service calls these helpers when creating courses, publishing versions, tracking progress, grading quizzes, and deciding whether a certificate can be issued.

## Read it with me

**Types first (lines 1-13).** Seven string-literal unions name every lifecycle: `Role`, `CourseDraftStatus`, `EnrollmentStatus`, `LessonProgressStatus`, `QuizAttemptStatus`, `AssignmentSubmissionStatus` and `CertificateStatus`. The same names appear as Prisma `enum`s in `packages/database/prisma/schema.prisma` (lines 10-53), so the TypeScript and database vocabularies match. `Actor` (lines 9-13) is the smallest identity the rules need: `id`, `role` and a nullable `organizationId`. Only `PLATFORM_ADMIN` is seeded with `null` (`apps/api/src/store.ts:46`).

**Permission predicates (lines 15-25).** These return booleans and never throw:

- `canManageOrganization`: platform admin, or an `ORG_ADMIN` whose `organizationId` matches.
- `canAuthorCourse`: platform admin, or an `INSTRUCTOR`/`ORG_ADMIN` in the same organization.
- `canLearnInOrganization`: platform admin, or **any role** in the same organization. It never checks for `LEARNER`, so an instructor or org admin can enroll in their own organization's courses. Read it as "may learn here", not "is a learner".

`apps/api/src/policies.ts` wraps these predicates in `assert…` functions that throw (walkthrough 05). That split is deliberate: the booleans stay pure, and the throwing wrappers belong to the API.

**State transitions (lines 27-42).**

- `publishDraft` accepts `DRAFT` or `READY_FOR_REVIEW` and returns `PUBLISHED`. Anything else throws `Cannot publish course draft from <status>`. This is the only real state machine in the file.
- `completeLesson` returns `COMPLETED` whatever its input. The early return on line 35 is redundant. The function exists to give the transition a name that services can call.
- `gradeQuiz` rejects scores outside 0-100 and sets `passed = score >= passingScore`. The comparison is inclusive, so exactly the passing score passes.

**Certificate eligibility (lines 44-61).** `issueCertificateInput` returns `ISSUED` only when all five conditions hold: the enrollment is `COMPLETED`, `totalLessons > 0`, every lesson is complete, the quiz passed and the assignment passed. Otherwise it returns `PENDING`. It never returns `REVOKED`, and no code path in the repository produces `REVOKED`.

## Invariants protected

- Instructors author only inside their organization.
- Published drafts cannot be republished through the normal state transition.
- Quiz scores stay between 0 and 100.
- Certificates require durable completion inputs.

## Things that are easy to miss

1. **The caller decides what "passed" means.** `issueCertificateInput` takes `requiredQuizPassed` and `requiredAssignmentPassed` as plain booleans. The policy behind them lives in `apps/api/src/services.ts:226-227`: *any* passed attempt counts, and an assignment passes at `grade >= 80`. That threshold of 80 is hard-coded in the service, not in the domain. If you are looking for "the certificate rule", it is split across two files.
2. **`totalLessons > 0` blocks certificates for courses created through the API** (finding F5 in the README). `POST /courses` creates a course with `modules: []` (`services.ts:139`). No endpoint adds modules, so `publishCourse` snapshots `lessonIds: []` (`services.ts:149`). An enrollment in that version can never reach `ISSUED`. The guard is right, since a course with no lessons should not certify anyone. But it means the authoring flow is incomplete, not merely unpolished.
3. **Republishing is impossible through this rule.** `publishCourse` passes the course's current status to `publishDraft`. Every seeded course is already `PUBLISHED`, and no code path moves a course back to `DRAFT`, so a second version of any course can never be created. The `version: …length + 1` arithmetic in `services.ts:149` therefore always yields 1 for new courses and is never exercised for existing ones.

## What the tests pin

`domain.test.ts` checks four behaviours: author scoping, publishing `DRAFT` and rejecting `PUBLISHED`, grading 85 against 80, and the all-conditions-met `ISSUED` case. Several rules are **untested**: the `totalLessons > 0` guard, each single failing condition of `issueCertificateInput`, `gradeQuiz` bounds, `canLearnInOrganization` and `canManageOrganization`.

## Exercises

1. **Table-test certificate eligibility.** Add a `describe.each` with six rows: the all-true row plus one row for each condition flipped to false (and `totalLessons: 0`). Done when every non-`ISSUED` row expects `"PENDING"`.
2. **Move the 80% threshold into the domain.** Add a `passingAssignmentGrade` parameter, or an exported constant, and use it in `services.ts:227`. Done when no number literal remains in the service's certificate logic.
3. **Decide what `canLearnInOrganization` should mean.** Write one sentence in a test name that states the intended rule (should instructors be able to enroll?). Then make the code match.

## Change carefully

A small rule change here can affect API authorization, reporting, and future UI behavior. The web app (`apps/web/src/main.tsx:6`) re-declares `Role` locally rather than importing it, so a new role here will not cause a compile error in the frontend.
