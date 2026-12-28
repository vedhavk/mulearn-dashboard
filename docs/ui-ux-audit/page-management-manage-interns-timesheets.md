# Timesheets & Reviews (Manage Interns)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-interns/timesheets` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/timesheets/page.tsx) · [timesheets-client.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/timesheets/timesheets-client.tsx) · [review-detail-dialog.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/timesheets/components/review-detail-dialog.tsx) · [missing-reports.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/timesheets/components/missing-reports.tsx) |
| Purpose | Browse interns' daily timesheets (leave a note), evaluate monthly reviews (approve/reject), and list who has not submitted (with CSV export). |
| Roles with access | Admins, Intern Lead (`INTERN_MANAGEMENT_ROLES` via the manage-interns prefix, [route-access.ts:136-137](../../src/lib/auth/route-access.ts); `requireRole` in `page.tsx:10`). Team filter is admin-only ([team-filter-select.tsx](../../src/features/intern/components/team-filter-select.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, Daily/Monthly/Missing switcher, filter bar (search, exact MUID, team, include former, year/month/status), table, Review dialog (daily + monthly), Missing sub-view (Timesheets/Monthly switch, date/leave/year/month filters, table, range CSV export). |

## 2. Current UI analysis

- **Overall:** Three different tools (daily log browser, monthly review queue, missing-submissions report) share one page through a button switcher, and the Missing view adds a second switcher of its own. Filters are numerous and partly redundant.
- **Layout & hierarchy:** Header → switcher → filters → table. In Missing, the CSV export sits below the table.
- **Typography & spacing:** `h2 text-2xl` + 40 px Trophy icon; controls `h-12` with `font-bold` input text; table cells `text-xs font-bold`.
- **Navigation:** No back link to Manage Interns; active view not in the URL, so it resets on reload and can't be linked.
- **Component consistency:** Same copied sortable header/legacy `Table`; Missing uses `THead` instead; review dialog duplicates `ReviewStatusBadge` from the page; decision buttons hand-styled as on Leave Reviews.
- **Usability:** Monthly review queue is not default and does not default to Pending; a failed decision closes the dialog and discards the note (B1).

## 3. UI/UX issues (Category A)

### MGT-INT-TS-01 · Ad-hoc header (`h2`, Trophy icon) and no back navigation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** `<h2 className="text-2xl …"><Trophy className="w-10 h-10"/>Timesheets &amp; Reviews</h2>` (`timesheets-client.tsx:358-361`); no `h1`/`PageHeader` (DS-03); no link back to Manage Interns.
- **Evidence:** Code above.
- **User impact:** Heading structure and orientation.
- **Why this priority:** Navigation/consistency friction.
- **Suggested improvement:** `PageHeader title="Timesheets & reviews"` + the shared intern sub-nav (MGT-INT-02).

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TS-02 · View switchers are plain buttons, nested two levels deep, not in the URL
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** "Daily Logs / Monthly Reviews / Missing" are three `Button`s toggling `variant` (`:368-396`) with no `role="tablist"`/`aria-selected`/`aria-pressed`. Inside Missing, a second identical switch "Timesheets / Monthly Reviews" appears (`missing-reports.tsx:182-200`). State is local (`:113`), not `?view=`.
- **Evidence:** Code above.
- **User impact:** Screen readers can't tell which view is active; two adjacent "Monthly Reviews" buttons with different meanings; reload loses the view.
- **Why this priority:** IA confusion on a multi-tool page.
- **Suggested improvement:** Use shadcn `Tabs` (or the underline tablist from Role Verification) with URL state: `Daily logs | Monthly reviews | Missing timesheets | Missing monthly reviews` — flattening the nested switch into one level.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TS-03 · Two overlapping search inputs, both placeholder-only
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** "Search by Name or MUID..." (`:407-419`) and a separate "Exact MUID" input (`:424-432`) sit side by side; neither has a label (DS-15).
- **Evidence:** Code above.
- **User impact:** Users don't know which one to use, or that both apply at once (AND).
- **Why this priority:** Filter confusion in the main list.
- **Suggested improvement:** Drop "Exact MUID" from the UI (or move it under a "More filters" popover labelled "Exact MUID match"); add `aria-label`s.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TS-04 · Monthly review queue doesn't open on Pending
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Default view is DAILY (`:113`) and monthly `statusFilter` defaults to `ALL` (`:114`); no pending count anywhere.
- **Evidence:** Code above.
- **User impact:** The actionable queue (pending monthly reviews) takes two clicks to reach and has no badge to signal work.
- **Why this priority:** Friction in the primary review workflow.
- **Suggested improvement:** Show a count badge on the "Monthly reviews" tab and default its status filter to Pending.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TS-05 · Review dialog: note fields labelled by `span`, jargon, hand-styled decision buttons
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** "Review Note" / "Review Notes / Feedback" are `<span>`s, not `Label`s, and the `Textarea`s have no `id`/`aria-label` (`review-detail-dialog.tsx:215-228`, `:371-384`). The read-only note is titled "Council Review Note" (`:390`). Approve/Reject are outline buttons with custom `hover:text-white` classes (`:497-509`); reject needs no reason.
- **Evidence:** Code above.
- **User impact:** Unlabeled decision inputs; inconsistent decision UI vs Mentor/Company verification.
- **Why this priority:** Missing labels on the decision input.
- **Suggested improvement:** `Label htmlFor` + `id`; "Reviewer's note"; `Button` default/destructive variants; require a note on Reject.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TS-06 · Daily "Review Note" column shows a green "Noted" badge
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Any non-empty note renders `<Badge className="text-success …"><CheckCircle2/> Noted</Badge>` (`timesheets-client.tsx:249-264`).
- **Evidence:** Code above. The dialog says timesheets "count on submit" (`review-detail-dialog.tsx` description), so there is no approval.
- **User impact:** Green check reads as "approved".
- **Why this priority:** Minor semantic confusion.
- **Suggested improvement:** Neutral `MessageSquare` icon + "Has note" in muted text, or show the first 40 chars of the note.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TS-07 · Missing view: export controls below the table, raw error text, future year option
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Range export (From/To + Export CSV) is placed after the paginated table (`missing-reports.tsx:349-397`); errors render as bold raw `query.error.message` (`:304-308`) instead of `InlineErrorFallback` (DS-11); year options include next year (`:173-177`). Filter selects are unlabeled except the date (`:216`).
- **Evidence:** Code above.
- **User impact:** Export is easy to miss; technical error strings shown to users.
- **Why this priority:** Minor.
- **Suggested improvement:** Move export into the toolbar as "Export CSV ▾" opening a small range popover; use `InlineErrorFallback`; limit years to current and previous.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TS-08 · Colour-coded status filter text and `font-bold` inputs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Status trigger and options are tinted `text-warning/success/destructive` (`timesheets-client.tsx:58-63`, `:519-548`, DS-05); search/MUID inputs use `font-bold` (`:418`, `:431`).
- **Evidence:** Code above.
- **User impact:** Low-contrast text; heavy visual weight on empty inputs.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Neutral text, normal weight; colour belongs in the row badges only.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-INT-TS-B1 · A failed approve/reject closes the dialog and discards the typed note
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Open a pending monthly review, type feedback. 2. Click Reject while the API returns an error.
- **Expected:** Dialog stays open with the note so the reviewer can retry (the hook already toasts the error).
- **Actual:** `reviewMutation.mutate(…, { onSettled: onClose })` (`review-detail-dialog.tsx:438-442`) closes on error too; the note state is reset on reopen (`:425-431`).
- Fix: use `onSuccess: onClose`.

### MGT-INT-TS-B2 · Daily/monthly list API errors render as an empty table
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make `useManageTimesheets` or `useManageMonthlyReviews` fail.
- **Expected:** Error state.
- **Actual:** Only `data`/`isLoading` are read (`timesheets-client.tsx:158-188`); `Table` shows "No data to display" (DS-11). (The Missing view does show the error.)

### MGT-INT-TS-B3 · An existing daily review note cannot be cleared
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Open a timesheet with a note, delete all text.
- **Expected:** Save clears the note.
- **Actual:** `canSaveNote` requires `reviewNote.trim().length > 0` (`review-detail-dialog.tsx:433-436`), so Save stays disabled.

_Backend observations_ (not investigated, not fixed): daily list sorts only by `created_at`/`entry_date` although Intern Name and Hours are flagged `isSortable` in the column config (`timesheets-client.tsx:45`, `:198`, `:223`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Monthly view puts search + MUID + team + checkbox + year + month + status in one `lg:flex-row` — crowded but fits. |
| Tablet 768×1024 | Filters stack into three groups with fixed widths (`sm:w-44/28/36/40`); table scrolls horizontally with hidden scrollbar (DS-01, DS-14). |
| Mobile 390×844 | Up to eight full-width controls stacked before the table (~600 px of filters); switcher buttons wrap; description column `max-w-xs truncate` with `title` only. |

Recommended: collapse secondary filters (MUID, year/month, include former) into a "Filters" sheet on mobile; card rows under `md`.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-INT-TS-01 | No `h1` | `timesheets-client.tsx:358` | Medium | `PageHeader` |
| MGT-INT-TS-02 | Switchers lack tab/pressed semantics | `:368-396`; `missing-reports.tsx:182-200` | Medium | `Tabs` |
| MGT-INT-TS-03 | Unlabeled inputs | `:407-432` | Medium | `aria-label` |
| MGT-INT-TS-05 | Note textareas unlabeled | `review-detail-dialog.tsx:215-228`, `:371-384` | Medium | `Label`/`id` |
| — | Sort header not keyboard-operable | `timesheets-client.tsx:594-601` | Medium | See MGT-INT-04 |
| MGT-INT-TS-08 | Low-contrast coloured text | DS-05 | Low | Neutral text |

## 7. Redesign recommendations

Split by task rather than stacking tools:

```text
Timesheets & reviews
[ Directory | Timesheets | Leaves | Tasks | Teams ]          ← intern sub-nav
[ Monthly reviews (6) | Daily logs | Missing timesheets | Missing monthly ]
┌ Search name / MUID ┐ [Team ▾] [Filters ▾] ........ [Export CSV ▾]
│ Name / MUID │ Month │ Team │ Rating │ Submitted │ Status │ Review │
```

Components: shadcn `Tabs` with `?view=` URL state, `TableTop`, `Sheet` for review details, `InlineErrorFallback`. Fixes MGT-INT-TS-02/03/04/07.

## 8. Final page assessment

- **Overall quality:** 3/5 — rich functionality; IA (nested switchers, duplicate search) and the note-losing error path need work.
- **Most important problems:** MGT-INT-TS-02, MGT-INT-TS-B1, MGT-INT-TS-03, MGT-INT-TS-04.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals, real data volumes, behaviour of API errors, CSV export output and range limits — not browser-tested.
