# API Services Walkthrough

File: `apps/api/src/services.ts` (256 lines). This is the largest and most important file in the API.

## What the file is for

This file owns business workflows. Controllers call services; services call domain helpers and mutate durable records. The file protects a key backend rule: frontend UX is not security. Each mutating workflow runs a policy check before it writes. The reads are a different story, and the one gap is described below.

## Read it with me

### Helpers (lines 6-42)

- `visibleScope(actor)` (lines 9-21) is the tenant filter for read models. A platform admin sees every organization. Everyone else sees only their own. From the visible organizations it derives courses, then versions, then enrollments. Learners are narrowed further, to enrollments where `learnerId === actor.id`. Every dashboard collection is filtered through `scope.enrollmentIds`, except the one called out in F1 below.
- `safeUser` (lines 23-26) is an explicit projection that omits `password`.
- `enrollmentContext` (lines 28-33) resolves enrollment, then version, then course in one call, and returns `undefined` for missing links rather than throwing.
- `courseSnapshot` (lines 35-42) builds the frozen JSON stored in a new `CourseVersion`.

### Read workflows

| Function | Lines | Authorization | Notes |
| --- | --- | --- | --- |
| `login` | 45-48 | none | Compares plaintext passwords (F7). |
| `dashboard` | 49-63 | `visibleScope` | Includes `reports` from `reportingSnapshot` (lines 247-256). |
| `catalog` | 64-81 | `visibleScope` org filter | Search, status filter, clamped pagination. |
| `transcript` | 82-109 | `assertCanAccessOwnLearnerRecord` | Self or platform admin only. Org admins cannot read their own learners' transcripts. |
| `verifyCertificate` | 110-124 | none (public) | Returns learner name, course title and version. |
| `auditLogs` | 125-136 | role check plus an org filter | Learners get `Error("Forbidden")`, which `errors.ts` maps to 403. |

### Write workflows

- `createCourse` checks author permissions and writes an audit log (lines 137-143).
- `publishCourse` transitions a draft and creates a published version (lines 144-153).
- `enroll` creates an enrollment to a version (lines 154-163).
- `completeLesson` writes progress against an enrollment, then calls `maybeCompleteEnrollment` (lines 164-179, 236-245).
- `submitQuiz` grades the attempt synchronously from `correctAnswer` and `points` (lines 180-193).
- `submitAssignment` creates a `SUBMITTED` record (lines 194-205).
- `gradeAssignment` resolves the learner's organization and checks grading rights (lines 206-217).
- `issueCertificate` reads durable completion records and creates verification metadata (lines 218-233).

Every write follows the same shape: **look up, then authorize, then validate membership, then mutate, then `audit()`**. Learn that shape. The findings below are all places where one step is missing or out of order.

## Findings in this snapshot

**F1: the dashboard audit panel is not tenant-scoped.** Line 61 returns `store.auditLogs.slice(0, 25)` to any non-learner. The `auditLogs` service at lines 127-128 filters by `log.organizationId === actor.organizationId` correctly. So an Acme instructor calling `GET /me/dashboard` receives the newest 25 entries from **all** organizations. To see it, log in as Nia (`learner@nova.test`) and complete a lesson, which writes an `org-nova` audit entry. Then fetch the Acme admin's dashboard. The web UI hides the leak only by accident: it renders the audit panel from `/audit-logs`, not from the dashboard payload (`main.tsx:68-70`). The data is still in the HTTP response. No test covers it. The existing tenant test (`api.test.ts:25-33`) checks certificates and report counts, not `auditLogs`.

**F4: learners can list DRAFT courses.** `catalogQuerySchema` lets any caller send `status=ALL` (`contracts/index.ts:45`). `catalog` filters only by organization (line 70). The web app always sends `status: "ALL"` (`main.tsx:74`). An instructor's draft is therefore visible to every learner in the organization, in the UI.

**F5: API-created courses can never certify anyone.** `createCourse` sets `modules: []` (line 139), no endpoint adds modules, and `publishCourse` snapshots `lessonIds: []` (line 149). `completeLesson` then rejects every lesson ("does not belong", line 168), and `issueCertificateInput` requires `totalLessons > 0`.

**F6: certificate issuance is not idempotent.** `issueCertificate` always pushes a new row (lines 229-230), PENDING included, and gives each one a fresh public `verificationId`. Call it three times on an incomplete enrollment and you get three PENDING certificates, each publicly verifiable as PENDING with the learner's name attached.

**Smaller sharp edges, each traceable:**

- `completeLesson` audits with `actor.organizationId` (line 177). When a platform admin completes a lesson, the entry gets organization `null`, which the organization's own admins cannot see through `/audit-logs`. `gradeAssignment` (line 215) and `issueCertificate` (line 231) take the organization from the record instead, which is the more consistent choice.
- `catalog` pages `courses` but returns `versions` for **every** matching course (line 78), not just the current page.
- Quiz answers are lower-cased but not trimmed (line 187). `"MFA "` scores zero.
- `enroll` has no duplicate check and no role check (lines 154-163; see `canLearnInOrganization` in walkthrough 01).

## Exercises

1. **Fix F1 test-first.** Add an API test where Nia completes `lesson-inspection` on `enroll-forklift-nia`, then the Acme admin's dashboard is fetched. Assert that no entry has `organizationId: "org-nova"`. Watch it fail, then reuse the filter from line 128 in line 61. Done when the test passes and the learner case still returns `[]`.
2. **Make `issueCertificate` idempotent.** If an `ISSUED` certificate already exists for the enrollment, return it. Decide whether PENDING should be stored at all, or returned without being persisted. Done when calling it twice yields one row.
3. **Restrict `status=ALL`.** Only roles that pass `canAuthorCourse` for the organization may see non-`PUBLISHED` courses. Done when a learner request with `status=ALL` returns only published courses, and the web app still renders.
