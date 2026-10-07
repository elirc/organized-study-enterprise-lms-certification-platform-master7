# Authorization Policies Walkthrough

File: `apps/api/src/policies.ts` (38 lines). Tests: `apps/api/src/policies.test.ts` (4 cases).

## What the file is for

This file names the API authorization rules. Services load the relevant resource data, then call a policy with the actor and resource context.

Important exports:

- `ForbiddenError`
- `assertCanAuthorCourse`
- `assertCanLearnInOrganization`
- `assertCanManageOrganization`
- `assertCanAccessOwnLearnerRecord`
- `assertCanSubmitLearnerWork`
- `assertCanGradeLearnerWork`

(The original list left out `assertCanSubmitLearnerWork` (lines 28-32), which `submitQuiz` and `submitAssignment` both use.)

The senior-level idea is that policy functions should be boring and testable. They should not know about HTTP, React, or controller details. As the app grows, this layer prevents authorization checks from being scattered across unrelated workflows.

## Read it with me

There are two kinds of policy here:

1. **Wrappers around domain predicates** (lines 10-20). `assertCanAuthorCourse`, `assertCanLearnInOrganization` and `assertCanManageOrganization` call the boolean functions from `packages/domain` and throw `ForbiddenError` with a specific message. The rule itself lives in one place, the domain package.
2. **Rules defined only here** (lines 22-38).
   - `assertCanAccessOwnLearnerRecord`: you must be that learner or a platform admin. Org admins and instructors are **refused**, even for learners in their own organization.
   - `assertCanSubmitLearnerWork`: you must be a `LEARNER` and the enrolled learner. Even a platform admin cannot submit on someone's behalf.
   - `assertCanGradeLearnerWork`: platform admin, or an instructor or org admin whose organization matches the learner's.

## Where each policy is used

| Policy | Called from (`services.ts`) |
| --- | --- |
| `assertCanAuthorCourse` | `createCourse` (138), `publishCourse` (147) |
| `assertCanLearnInOrganization` | `enroll` (158) |
| `assertCanAccessOwnLearnerRecord` | `transcript` (83), `completeLesson` (167), `issueCertificate` (221) |
| `assertCanSubmitLearnerWork` | `submitQuiz` (183), `submitAssignment` (197) |
| `assertCanGradeLearnerWork` | `gradeAssignment` (211) |
| `assertCanManageOrganization` | **nowhere**. It is exported but unused. |

Two more authorization decisions happen *outside* this file, and that is exactly the scattering the file was meant to prevent:

- `services.auditLogs` throws a plain `new Error("Forbidden")` for learners (`services.ts:126`). It reaches 403 only because `errors.ts` matches the word "forbidden" in the message (walkthrough 07).
- Read-model scoping (`visibleScope`, `services.ts:9-21`) is a filter, not an assertion, and it is the source of finding F1. One collection in the dashboard skipped it (walkthrough 04).

## Things that are easy to miss

1. **Who may issue a certificate is surprising.** `issueCertificate` uses `assertCanAccessOwnLearnerRecord`, so only the learner or a platform admin can trigger issuance, and an org admin cannot. That may be intended, since certificates are self-service. But the web app's learner message says "Ask an instructor/admin to grade the assignment before certificate issuance" (`main.tsx:94`), and no button in the UI issues certificates at all.
2. **Lookup happens before authorization, which creates an existence oracle (F3).** `completeLesson`, `submitQuiz`, `submitAssignment`, `gradeAssignment` and `issueCertificate` all throw `"… not found"` (mapped to 404) **before** the policy runs. For a real ID in another tenant, the policy throws 403. So an authenticated user can tell "this enrollment exists in some other organization" (403) from "this ID is made up" (404). The test at `api.test.ts:84-93` pins the 403 for Lena using Nia's enrollment. A common fix is to return 404 for both cases.
3. **Messages double as control flow.** `ForbiddenError` is caught by class in `errors.ts:30`, which is good. But the same file falls back to regexes such as `/does not belong|cannot|only the/`. Those regexes, not the policy, are why "Lesson does not belong to this enrollment version" becomes 403 (`api.test.ts:73-82`).

## What the tests pin

`policies.test.ts` covers cross-organization authoring, same- and cross-organization grading, the learner-record check, and submission by a non-learner role. It does **not** cover platform-admin bypasses or `assertCanLearnInOrganization`. The unused `assertCanManageOrganization` is not covered either.

## Exercises

1. **Close the oracle.** In `enrollmentContext` callers, run the policy check, or a combined "visible to actor" lookup, before deciding between 404 and 403. Done when a foreign enrollment and a nonexistent one both return 404. Update `api.test.ts:92` deliberately, and write in the test name why you changed it.
2. **Replace the stringly 403.** Change `services.auditLogs` to call a new `assertCanViewAuditLogs(actor)` policy that throws `ForbiddenError`. Done when the learner audit test still passes, and removing the `forbidden` word from the `errors.ts` regex does not break it.
3. **Write the missing matrix test.** Build a `describe.each` over the four seeded actors from `packages/test-utils` (currently imported by no test) and every assert function. Done when each cell's expectation is written down explicitly, including the platform-admin rows.
