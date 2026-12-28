# Mentor › Mentees

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/mentor/mentees` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/mentor/mentees/page.tsx) · [mentees-page.tsx](../../src/features/mentor/mentees/components/mentees-page.tsx) · [use-mentees.ts](../../src/features/mentor/mentees/hooks/use-mentees.ts) · [mentees.api.ts](../../src/features/mentor/mentees/api/mentees.api.ts) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [TableTop.tsx](../../src/components/dashboard/table/TableTop.tsx) |
| Purpose | List the learners who have attended the mentor's sessions (derived from session participant history), with last attendance status, session count and a Feedback action. |
| Roles with access | `ROLES.MENTOR` (prefix rule `/dashboard/mentor`, [route-access.ts:281-283](../../src/lib/auth/route-access.ts)); nav item "Mentees" in the Mentoring group, **not** locked for unapproved mentors ([nav-config.ts:401-409](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Mentor (unverified) at desktop, tablet, mobile; Learner/Enabler/Company were redirected to `/dashboard`. |
| Sections inspected | Header + count, search/rows toolbar, table + empty state, Feedback button (source), participant history sheet (source), sidebar state. |

## 2. Current UI analysis

- **Overall:** A thin wrapper around the legacy shared table. For an unapproved mentor the participant-history request succeeds with zero rows, so the page shows a sterile empty table with no hint that mentees come from sessions, and sessions are locked.
- **Layout & hierarchy:** h1 "Mentees" + "0 mentees" → boxed toolbar (search + Rows per page) inside a second bordered box → table header → "No data to display" → a separate grey line "No mentees yet.".
- **Typography & spacing:** The table header uses bold display font (SL.NO, Mentee…). The empty message is large grey text. The toolbar sits in two nested rounded containers (DS-08).
- **Navigation:** The "Mentees" row is the last sidebar item, below the fold on desktop and clipped on tablet (see MENT-02).
- **Component consistency:** Uses the old `Table`/`TableTop`/`THead` stack, while sibling Sessions and Opportunities use `StateDisplay` illustrations for empty states. Mentees shows plain text, so three sibling pages have three empty-state styles (DS-11).
- **Usability:** Search and rows-per-page appear even when there is nothing to search. Search filters only the loaded array (client-side).

![Mentees at 1440px: empty table, duplicated empty messages](assets/mentor-mentees/mentor-desktop.png)

## 3. UI/UX issues (Category A)

### MENT-MEE-01 · Empty state says "nothing" three times and never says how mentees appear
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 768×1024, 390×844 · Mentor (unverified) |

- **Current problem:** The header says "0 mentees", the shared table prints "No data to display" (Table.tsx), and the page adds "No mentees yet." below the table ([mentees-page.tsx:200-204](../../src/features/mentor/mentees/components/mentees-page.tsx)). None of them explains that mentees are learners who joined your sessions, or that sessions unlock after approval.
- **Evidence:** [mentor-desktop.png](assets/mentor-mentees/mentor-desktop.png), [mentor-mobile.png](assets/mentor-mentees/mentor-mobile.png).
- **User impact:** An unapproved mentor (the page isn't locked) concludes the feature is broken or empty. An approved mentor with no sessions gets no prompt to create one.
- **Why this priority:** Poor empty state on a workspace page, with no next step.
- **Suggested improvement:** Hide the toolbar and table header when there are no rows. Show one `StateDisplay` with copy that matches the user's state: unapproved → shared locked panel ([page-mentor.md §7](page-mentor.md#7-redesign-recommendations)); approved with no sessions → "Learners who join your sessions appear here. [Create a session]".

### MENT-MEE-02 · Not locked, but depends on a locked feature
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** Sessions is locked for unapproved mentors, but Mentees, whose only data source is session participation, is a normal link ([nav-config.ts:241-244](../../src/lib/nav-config.ts) locks only `mentor-sessions` and `mentor-task-requests`).
- **Evidence:** [mentor-tablet.png](assets/mentor-mentees/mentor-tablet.png): Sessions and Task Requests show a lock, Mentees is active and unlocked.
- **User impact:** The lock rule looks arbitrary, and the user can't predict which pages work (see MENT-04).
- **Why this priority:** Inconsistent permission communication.
- **Suggested improvement:** Apply the same gate to every mentor page (`MentorAccessGate`, page-mentor §7).

### MENT-MEE-03 · Failed requests look like "no mentees"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Mentor |

- **Current problem:** `const { data, isLoading } = useMentees();` ([mentees-page.tsx:62](../../src/features/mentor/mentees/components/mentees-page.tsx)) never reads `isError`. The hook doesn't retry on a 403 ([use-mentees.ts:25-28](../../src/features/mentor/mentees/hooks/use-mentees.ts)), so a 403 or 500 renders the same "No data to display / No mentees yet." (DS-19).
- **Evidence:** Code above.
- **User impact:** A mentor whose access was revoked or who hits a server error thinks they have no mentees.
- **Why this priority:** Misleading state, though not a blocker.
- **Suggested improvement:** Render `QueryErrorState` (already used on Home, [mentor-home.tsx:98-105](../../src/features/home/components/mentor-home.tsx)) with Retry on `isError`, and the locked panel on a 403.

### MENT-MEE-04 · Table doesn't fit mobile; columns cut with no scroll cue
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844 · Mentor |

- **Current problem:** Five columns (SL.NO, Mentee, Last Status, Sessions, Feedback) in a horizontally scrolling table. At 390px the "Feedback" header is cut to "Fe" and there is no scrollbar (DS-14, DS-01). "SL.NO" spends a column on a row index.
- **Evidence:** [mentor-mobile.png](assets/mentor-mentees/mentor-mobile.png).
- **User impact:** On mobile the Feedback action (the only action on the page) sits off-screen.
- **Why this priority:** Mobile layout break that hides the primary action.
- **Suggested improvement:** Below `md`, render mentee cards (avatar, name + muID, "3 sessions · Attended", [Feedback]). Drop the SL.NO column.

### MENT-MEE-05 · "Feedback" button is ambiguous: same label on every row, last session only
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Mentor |

- **Current problem:** Every row has an identical "Feedback" button that opens feedback for `mentee.last_session_id` only ([mentees-page.tsx:168-184](../../src/features/mentor/mentees/components/mentees-page.tsx)). Nothing says which session it refers to, and screen readers hear "Feedback" N times.
- **Evidence:** Code above.
- **User impact:** Mentors can't give feedback for earlier sessions, and may think they are rating the mentee overall.
- **Why this priority:** Workflow ambiguity on the page's only action.
- **Suggested improvement:** Label it "Give feedback for last session" with `aria-label="Give feedback to {name} for {session title}"`, or open the participant history (MENT-MEE-B1) and let the mentor pick a session.

### MENT-MEE-06 · Toolbar and header don't match sibling pages
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Mentor |

- **Current problem:** There is no page description (Task Requests has one), the toolbar is boxed twice, and "Rows per page" sits next to search even though pagination is client-side over a list that is usually short. The header is a hand-rolled `h1` instead of `PageHeader` (DS-03).
- **Evidence:** [mentor-desktop.png](assets/mentor-mentees/mentor-desktop.png).
- **User impact:** Visual noise and a page that looks different from its siblings.
- **Why this priority:** Cosmetic and consistency issue.
- **Suggested improvement:** Use `PageHeader` with title "Mentees" and description "Learners who have joined your sessions". Put a single search on the right. Move rows-per-page into the pagination footer.

## 4. Functional bugs (Category B)

### MENT-MEE-B1 · Participant history sheet can never be opened
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. As an approved mentor with mentees, open Mentees. 2. Look for a way to see a mentee's session history.
- **Expected:** Clicking a mentee (or a "History" action) opens `ParticipantHistorySheet`.
- **Actual:** The sheet is mounted ([mentees-page.tsx:208-214](../../src/features/mentor/mentees/components/mentees-page.tsx)), but its opener `_openParticipants` (`:86-88`) is never called (the underscore prefix silences the unused warning). The table has no row click.

### MENT-MEE-B2 · "Last session" may not be the latest
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. A mentee attends sessions A then B. 2. Open Mentees.
- **Expected:** Last Status and Feedback refer to session B.
- **Actual:** `fetchMentees` overwrites `last_session_id` with whichever item comes last in the response order ([mentees.api.ts:37-45](../../src/features/mentor/mentees/api/mentees.api.ts)). It only works if the API sorts oldest-first, and it reads a single, unpaginated response.

_Backend observations_ (not investigated, not fixed): on load, `403 /mentor/tasks/ig-dropdown/`, `400 /mentor/status/`, `400 /company/profile/` (DS-23). The participant-history request itself returned 200 with no rows.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Table fills the width; the Mentoring sidebar group is invisible below the fold (MENT-02). |
| Tablet 768×1024 | Toolbar wraps (search above Rows per page) inside an oversized box; the active "Mentees" sidebar item is cut off by the footer. ![Mentees at 768px](assets/mentor-mentees/mentor-tablet.png) |
| Mobile 390×844 | Header row wraps ("Last Status" on two lines), Feedback column cut (MENT-MEE-04). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MENT-MEE-A1 | Search input has only a placeholder (DS-21) | Results JSON `unlabeled: Search mentees...` | Medium | Visible or `sr-only` label |
| MENT-MEE-05 | Identical "Feedback" buttons per row | mentees-page.tsx:170-183 | Medium | Row-specific `aria-label` |
| MENT-MEE-A2 | No live announcement of the result count when searching | mentees-page.tsx:100-105 | Low | `aria-live="polite"` on the count |
| MENT-MEE-04 | Horizontal scroll with no affordance (DS-01/DS-14) | mobile screenshot | Medium | Card layout on mobile |

## 7. Redesign recommendations

Not a stand-alone redesign. Apply the shared mentor locked panel and onboarding flow from [page-mentor.md §7](page-mentor.md#7-redesign-recommendations), plus a card list on mobile:

```text
Mobile (approved mentor)
┌──────────────────────────────┐
│ Mentees                  (h1)│
│ Learners who joined your     │
│ sessions · 12                │
│ [🔍 Search name or muID    ] │
│ ┌──────────────────────────┐ │
│ │ (AK) Anu K · anuk-123     │ │
│ │ 3 sessions · ✓ Attended   │ │
│ │ [History] [Feedback ▸]    │ │
│ └──────────────────────────┘ │
│ ┌──────────────────────────┐ │
│ │ (RS) …                    │ │
└──────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 2/5. Functional skeleton, but the empty and error states, the mobile table and the unreachable history sheet leave it with little value.
- **Most important problems:** MENT-MEE-01, MENT-MEE-02, MENT-MEE-04, MENT-MEE-B1.
- **Redesign priority:** Medium.
- **Unverified areas:** Populated table, Feedback dialog and history sheet (the test account has no sessions or mentees).
