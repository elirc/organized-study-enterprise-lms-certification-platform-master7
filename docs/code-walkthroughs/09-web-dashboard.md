# Web Dashboard Walkthrough

Files: `apps/web/src/main.tsx` (220 lines), `apps/web/vite.config.ts`, `apps/web/src/styles.css`.

## What the file is for

This file is the feature-01 product surface. It lets a developer log in as a learner, instructor, organization admin, or platform admin and see how the same API data appears through different roles.

The frontend hides or shows actions by role, but it does not own security. The API repeats authorization checks for every sensitive action. The UI says so itself (`main.tsx:184`: "API services enforce the real boundary; these controls only shape the role-specific experience").

## How it reaches the API

`vite.config.ts` proxies `/api/*` to `VITE_API_TARGET` (default `http://localhost:4000`) and strips the `/api` prefix. So `fetch("/api/me/dashboard")` in the browser becomes `GET /me/dashboard` on the API. There is no API client module: `login` (lines 43-52) uses `fetch` directly, and everything else goes through the small `api()` helper (lines 54-61), which adds the bearer header and throws on any non-2xx response.

## Read it with me

**State (lines 31-41).** There are eleven `useState` hooks: token (initialized from `localStorage["lms-token"]`), user, dashboard, busy, message, catalog search, catalog result, transcript, the verification input and result, and audit logs. There is no router, no context and no data library. That is fine for one screen, and it is the reason the original note says the file should be split.

**Login (lines 43-52).** Each demo button posts the email with the hard-coded password `password123`. On success it stores the token in `localStorage` and sets `user`.

**`refresh()` (lines 63-76)** is the whole data-loading story. It makes **four sequential requests**:

1. `/me/dashboard`
2. `/learners/<actor.id>/transcript`, for **every** role. For non-learners this returns their own (empty) transcript, because `assertCanAccessOwnLearnerRecord` passes when `actor.id === learnerId`.
3. `/audit-logs?pageSize=10`, for non-learners only.
4. `/catalog?q=…&status=ALL&pageSize=5`.

**The effect (line 78)** runs `refresh` whenever `token` or `catalogSearch` changes. Two consequences:

- **Every keystroke in the search box re-fetches all four endpoints**, not just the catalog. There is no debounce.
- **`.catch(() => setToken(""))` signs the user out on any failure** in any of the four calls. A transient 500 from the catalog logs you out, and the error message is discarded.

**Role-specific actions (line 183).** Learners get "Complete learner workflow" (`runLearnerFlow`, lines 87-101). It completes the first incomplete lesson of the *first course in the dashboard*, then submits `quiz-security` and `assignment-security` against the *first enrollment*. Those are two independent "first" picks. They line up for Lena only because her single enrollment is in the first seeded course. Everyone else gets "Create draft course" (lines 103-114), which always targets `org-acme`. For the platform admin that works. For any Nova staff member it would 403, but no Nova staff user is seeded.

**Panels (lines 165-210).** The metric tiles read `dashboard.reports`. The catalog panel reads `catalog.courses`, falling back to `dashboard.courses`. Progress and Certificates read the dashboard. Learner Transcript reads `transcript`. Audit Trail reads the `/audit-logs` result, **not** `dashboard.auditLogs`.

## Things that are easy to miss

1. **The UI accidentally hides finding F1.** The dashboard response contains unscoped audit logs (walkthrough 04), but this file never renders `dashboard.auditLogs`. It uses the correctly scoped endpoint instead. Anyone opening the browser's network tab still sees the leaked entries.
2. **The UI causes finding F4 to show.** Because the catalog request always sends `status: "ALL"` (line 74), learners see DRAFT courses in the catalog panel. The status badge on each card (line 177) even labels them as `DRAFT`.
3. **Learners see every certificate verification ID they hold** (line 192), and the verify panel shows the learner's name for any ID (line 198). The verify endpoint is public by design. Decide whether a public lookup should reveal the full name.
4. **`localStorage` token storage.** It survives reloads and is readable by any script on the origin. That is a standard trade-off for a demo. The API's `cors()` allows any origin (walkthrough 06), but the token is not sent automatically by the browser (it is a header, not a cookie), so this is not a CSRF vector.

## Future work

Split this file into route, API client, dashboard, catalog, authoring, grading, and audit components. A concrete first cut that the current code supports:

- `api/client.ts`: `login`, `api()`, and typed wrappers for the ten endpoints this file calls.
- `hooks/useDashboard.ts`: `refresh` and its error handling (show the error, do not sign out).
- `components/Catalog.tsx` with its own debounced search state, so typing does not reload the other three resources.

## Exercises

1. **Stop logging out on errors.** Sign out only on a 401, and show `message` for other failures. Done when a stopped API shows an error banner instead of the login screen. Test it by stopping the API process; you have to run this one yourself.
2. **Debounce and isolate catalog search.** Done when typing "sec" makes one catalog request after a pause and no dashboard, transcript or audit requests.
3. **Import shared types.** Replace the local `Role` (line 6) with `import type { Role } from "@lms/domain"`. Done when `npm run typecheck` passes and adding a role in the domain package shows up in the web types.
