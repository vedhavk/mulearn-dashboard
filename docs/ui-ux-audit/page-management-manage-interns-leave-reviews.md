# Leave Reviews (Manage Interns)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-interns/leave-reviews` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/leave-reviews/page.tsx) · [leave-reviews-client.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/leave-reviews/leave-reviews-client.tsx) · [leave-evaluate-dialog.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/leave-reviews/components/leave-evaluate-dialog.tsx) |
| Purpose | List intern leave requests and approve/reject pending ones with a note. |
| Roles with access | Admins, Intern Lead (`INTERN_MANAGEMENT_ROLES`, inherited from the `/dashboard/management/manage-interns` prefix in [route-access.ts:136-137](../../src/lib/auth/route-access.ts); `requireRole` in `page.tsx:10`). Reached only via the "Leaves" button on Manage Interns; not listed in the Verification Portal. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, search, team filter, "Include former", status filter, leave table, Evaluate/View dialog, decorative footer. |

## 2. Current UI analysis

- **Overall:** A simple review queue, but the default view is "All Leaves" rather than the pending queue, search and status filter cancel each other out, and copy is themed ("Reason for Respite", "Council Review Note", "Evaluation Chamber").
- **Layout & hierarchy:** Header → filter row → table → dialog. No count of pending requests anywhere.
- **Typography & spacing:** `h2 text-2xl` with a 40 px Trophy icon; filter controls are `h-12` here vs `h-10` on Manage Interns and Tasks; dates/days in `text-xs font-bold`.
- **Navigation:** No back link to Manage Interns, no breadcrumb.
- **Component consistency:** Same copy-pasted sortable header and legacy `Table` as the other intern pages; Approve/Reject buttons are hand-styled outline buttons rather than `Button` variants; leave-type chip in the dialog is a `div` copy of Badge classes including focus-ring styles.
- **Usability:** Reviewing pending leaves requires first changing the status filter; rejecting needs no reason and no confirmation.

## 3. UI/UX issues (Category A)

### MGT-INT-LEAVE-01 · Queue opens on "All Leaves", not on pending requests
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** `statusFilter` defaults to `"ALL"` (`leave-reviews-client.tsx:41`), while the `SelectValue` placeholder says "Pending" (`:314`). No pending count is shown.
- **Evidence:** Code above.
- **User impact:** Reviewers must scan mixed history to find what needs action; the placeholder suggests the opposite of what is shown.
- **Why this priority:** Friction in the page's primary workflow.
- **Suggested improvement:** Default to `PENDING`, show the pending count in the header (`Leave Reviews · 4 pending`), and use status as underline tabs (`Pending (4) | Approved | Rejected | Cancelled | All`) like the Mentor and Company verification tabs.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-LEAVE-02 · Search and status filter silently reset each other
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Typing in search sets status back to ALL (`:268-269`); choosing a status clears the search (`:306-307`). This is a workaround because the backend has no status filter and status is sent through `search` (`:85-87`).
- **Evidence:** Code above.
- **User impact:** "Pending leaves for Anu" is impossible; the UI erases the user's previous input without saying so.
- **Why this priority:** Confusing filter behaviour in the main task.
- **Suggested improvement:** Until the API supports `status`, disable the other control with helper text ("Clear search to filter by status") instead of silently wiping it; long-term add a server `status` param.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-LEAVE-03 · Ad-hoc header: `h2`, Trophy icon, no back navigation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** `<h2 className="text-2xl …"><Trophy className="w-10 h-10 text-warning"/>Leave Reviews</h2>` (`:249-252`); no `h1`, no `PageHeader` (DS-03), no link back to Manage Interns. A trophy has no relation to leave.
- **Evidence:** Code above.
- **User impact:** Orientation and heading structure suffer; users rely on browser Back.
- **Why this priority:** Navigation/consistency friction.
- **Suggested improvement:** `PageHeader` with title "Leave reviews", description "Approve or reject leave requests from interns.", plus the shared intern sub-nav proposed in MGT-INT-02 (or at least a "← Manage Interns" link). Use `CalendarOff` if an icon is wanted.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-LEAVE-04 · Reject has no required reason and no confirmation; decision buttons hand-styled
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Reject and Approve fire immediately with an optional note (`leave-evaluate-dialog.tsx:270-297`). Both are `variant="outline"` with custom `border-destructive text-destructive hover:text-white …` / `border-success text-success …` classes (`:280`, `:294`); success-coloured text on white is low contrast (DS-05). No "Processing…" label while pending.
- **Evidence:** Code above. Mentor and Company verification require a rejection note via `FormMessage` (see Role Verification doc).
- **User impact:** Interns can receive an unexplained rejection; a misclick rejects with no undo.
- **Why this priority:** Inconsistent review pattern; risk of unexplained decisions.
- **Suggested improvement:** Require a note for Reject (inline `FormMessage` "Add a reason the intern will see"), use `Button variant="destructive"` / default, show spinner text while `isPending`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-LEAVE-05 · Review-note textarea has no programmatic label
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** `<Label>Review Notes / Feedback</Label>` has no `htmlFor` and the `Textarea` has no `id` (`leave-evaluate-dialog.tsx:221-230`); the label is visual only. Search input on the page is placeholder-only (`leave-reviews-client.tsx:264-273`, DS-15).
- **Evidence:** Code above.
- **User impact:** Screen-reader users hear an unlabeled text area.
- **Why this priority:** Missing label on the decision input.
- **Suggested improvement:** `<Label htmlFor="leave-review-note">` + `<Textarea id="leave-review-note">`; `aria-label="Search leaves by name or MUID"` on search.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-LEAVE-06 · Themed jargon in labels
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** "Reason for Respite" (`leave-evaluate-dialog.tsx:212`), "Council Review Note" (`:236`), "Duration Days" (`:152`), and a decorative footer "✦ Evaluation Chamber ✦" in 40 % opacity text (`leave-reviews-client.tsx:432-435`, DS-13).
- **Evidence:** Code above.
- **User impact:** Slower scanning; footer adds noise with no function.
- **Why this priority:** Cosmetic/copy.
- **Suggested improvement:** "Reason", "Reviewer's note", "Days"; delete the footer.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-LEAVE-07 · Inconsistent controls vs sibling pages (no rows-per-page, h-12 inputs, colour-coded options)
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** `perPage` is fixed at 10 with an unused setter (`:45`); inputs/selects are `h-12 … rounded-md` (`:272`, `:284`, `:312`) vs `h-10 rounded-xl` on Manage Interns; status options and trigger are colour-coded text (`:54-60`, `:323-339`, DS-05); the leave-type chip in the dialog duplicates Badge classes on a `div` incl. focus-ring styles (`leave-evaluate-dialog.tsx:121`).
- **Evidence:** Code above.
- **User impact:** The five intern pages feel like different products.
- **Why this priority:** Visual inconsistency only.
- **Suggested improvement:** One shared intern toolbar (search + filters + rows-per-page, `h-10`), neutral select text, real `Badge`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-INT-LEAVE-B1 · Search fires a request on every keystroke
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Type "anupama" into search.
- **Expected:** Debounced query (as on Manage Interns/Tasks/Timesheets).
- **Actual:** `searchText` is passed straight into `useManageLeaves` (`leave-reviews-client.tsx:87`) with no `useDebounce`; 7 requests, results flicker.

### MGT-INT-LEAVE-B2 · List API errors render as an empty table
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make `useManageLeaves` fail.
- **Expected:** Error state with retry.
- **Actual:** Only `data`/`isLoading` are read (`:82`); no error boundary on this page and no global query error handler, so `Table` shows "No data to display" (DS-11; same pattern as MGT-INT-B4).

### MGT-INT-LEAVE-B3 · Date-only values parsed as UTC can show the previous day west of UTC
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. View a leave with `start_date: "2026-12-01"` in a browser set to a negative UTC offset.
- **Expected:** Dec 1.
- **Actual:** `new Date(data)` on a `YYYY-MM-DD` string is UTC midnight, then `toLocaleDateString` shows Nov 30 (`leave-reviews-client.tsx:147`, `:161`; `leave-evaluate-dialog.tsx:133`, `:144`). Timesheets already uses `new Date(\`${data}T00:00:00\`)` (`timesheets-client.tsx:212`). Unlikely for IST users, hence Low.

_Backend observations_ (not investigated, not fixed): the leave list has no `status` query param, forcing status through `search` (`leave-reviews-client.tsx:85-87`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Search (max-w-xl) + team (w-48) + checkbox + status (w-48) in one row. 7 columns + actions fit. |
| Tablet 768×1024 | Filter row stacks (`lg:flex-row`); team/status keep fixed `w-48`, fine. Table scrolls horizontally with hidden scrollbar (DS-01, DS-14). |
| Mobile 390×844 | Fixed `w-48` selects + checkbox wrap unevenly; table horizontal scroll only, no card layout; "Evaluate" button `h-7.5` (~30 px, DS-09). Dialog content has `max-h-[60vh]` scroll, OK. |

Recommended: below `md`, card per request (name + status chip; dates · days · type) with full-width "Review" button.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-INT-LEAVE-03 | No `h1` | `leave-reviews-client.tsx:249` | Medium | `PageHeader` |
| MGT-INT-LEAVE-05 | Note textarea unlabeled; search placeholder-only | `leave-evaluate-dialog.tsx:221-230`; `leave-reviews-client.tsx:264` | Medium | `htmlFor`/`id`, `aria-label` |
| — | Sort header not keyboard-operable | `leave-reviews-client.tsx:376-383` | Medium | See MGT-INT-04 |
| MGT-INT-LEAVE-04 | Success/warning text on light tints | `leave-evaluate-dialog.tsx:294`; DS-05 | Low | Solid variants |
| MGT-INT-LEAVE-06 | 40 % opacity decorative text | `leave-reviews-client.tsx:432` | Low | Remove |

## 7. Redesign recommendations

Not required. Align with the verification pattern used on Role Verification: status tabs with counts, row "Review" action opening a sheet with details, Approve (primary) / Reject (requires reason).

## 8. Final page assessment

- **Overall quality:** 3/5 — works, but the default view and filter interplay fight the reviewer's main task.
- **Most important problems:** MGT-INT-LEAVE-01, MGT-INT-LEAVE-02, MGT-INT-LEAVE-04, MGT-INT-LEAVE-B2.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes, behaviour of API errors, whether `useReviewLeave` invalidates the list correctly — not browser-tested.
