# Intern Activity Log (quest-log)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/intern/quest-log` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/intern/quest-log/page.tsx) · [activity-log-history.tsx](../../src/features/intern/components/activity-log-history.tsx) (`QuestLogHistory`) · [karma-history.tsx](../../src/features/intern/components/karma-history.tsx) · [activity-detail-dialog.tsx](../../src/features/intern/components/activity-detail-dialog.tsx) |
| Purpose | Full history of an intern's timesheets, monthly reviews and completed tasks, with filters, a detail/edit dialog and a karma history table. |
| Roles with access | Admin, Intern, Intern Lead (prefix rule `/dashboard/intern`, [route-access.ts:84-86](../../src/lib/auth/route-access.ts)). No sidebar entry and no home tile. Reached only via "View History" in the home Activity Log widget ([activity-log.tsx:212-220](../../src/features/intern/components/activity-log.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, search + type/status filters, activity table + pagination, Karma History table + pagination, detail dialog entry point. |

## 2. Current UI analysis

- **Overall:** A useful combined history, but it is the odd one out among intern pages: no `h1`, its own header style, two different table systems, and "quest" wording behind an "Activity Log" title.
- **Layout & hierarchy:** Badge "Activity Log" + `h2` "Activity Log" + italic subtitle ([activity-log-history.tsx:216-235](../../src/features/intern/components/activity-log-history.tsx)) → filter bar → hint line → activity table → Prev/Next → `h3` "Karma History" + second table ([karma-history.tsx:56-88](../../src/features/intern/components/karma-history.tsx)).
- **Typography & spacing:** The subtitle is `italic font-medium` (230). Description placeholders are `text-muted-foreground/40` (386).
- **Navigation:** No back link. The sidebar shows nothing active (see INT-HOME-01). The route is `quest-log`, the tab title is "Activity Log" ([page.tsx:5](../../src/app/(dashboard)/dashboard/intern/quest-log/page.tsx)), and the home button says "View History".
- **Component consistency:** It does not use `InternPageHeader`, which every other intern sub-page uses. The activity table is shadcn `Table` with custom pill Prev/Next. Karma History uses the legacy `components/dashboard/table` `Table` + `Pagination`. Error handling exists only in Karma History (`QueryErrorState`, 58-64).
- **Usability:** The "All" view works from the latest 100 timesheets and is explained by a hint (318-323). The Timesheets view pages on the server. The page and filter reset is debounced while the filtering itself is not (see B1).

## 3. UI/UX issues (Category A)

### INT-QUEST-01 · No `h1`; duplicated ad-hoc header
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The page title is an `h2` (229), preceded by a `Badge` that repeats "Activity Log" (222-227). It does not use `InternPageHeader`, unlike Leaderboard, Leave, Tasks, Team, Timesheet and Monthly Review.
- **Evidence:** [activity-log-history.tsx:216-235](../../src/features/intern/components/activity-log-history.tsx). See DS-03.
- **User impact:** Screen-reader users find no page heading. The page looks different from its siblings.
- **Why this priority:** A visible inconsistency and a structural a11y gap.
- **Suggested improvement:** Replace lines 216-235 with `<InternPageHeader icon={History} title="Activity log" description="Your timesheets, monthly reviews and completed tasks. Open an entry to see remarks or edit a rejected one." />` and drop the badge.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-QUEST-02 · "Quest" vs "Activity" vs "History" naming
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Route `/quest-log`, component `QuestLogHistory`, empty states "No quests logged yet." / "No matching quests found." ([activity-log-history.tsx:410-412](../../src/features/intern/components/activity-log-history.tsx)), and the placeholder "Search by quest or description…" (247). The title is "Activity Log" and the entry button is "View History".
- **Evidence:** Lines cited. Nothing on the page is called a quest.
- **User impact:** Interns meet a term ("quest") that never appears in a heading or menu.
- **Why this priority:** Inconsistent naming between nav entry, title and copy.
- **Suggested improvement:** Use "activity" throughout ("No activity yet", "Search activity…"). Label the home button "View full activity log". Consider renaming the route to `/dashboard/intern/activity`, with a redirect from `quest-log` for notification links and tour steps ([tour/steps/pages/intern.ts:215](../../src/features/tour/steps/pages/intern.ts)).

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-QUEST-03 · Two table and pagination systems on one page
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The activity table uses shadcn `Table` inside a `Card` with rounded-full Prev/Next buttons and centred "Page x of y" ([activity-log-history.tsx:326-447](../../src/features/intern/components/activity-log-history.tsx)). Karma History uses `components/dashboard/table/Table` + `THead` + `Pagination` with "Showing x to y" text ([karma-history.tsx:66-87](../../src/features/intern/components/karma-history.tsx)).
- **Evidence:** Lines cited. See DS-14.
- **User impact:** Two lists on one screen look and paginate differently, so the page feels stitched together.
- **Why this priority:** A visible inconsistency.
- **Suggested improvement:** Use one table component and the shared `Pagination` for both. Or move Karma History into a `Tabs` pair ("Submissions" | "Karma earned") so only one table shows at a time.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-QUEST-04 · "Completed" filter returns rows badged "Pending"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The status filter matches `activity.status === "COMPLETED"` ([activity-log-history.tsx:194-195](../../src/features/intern/components/activity-log-history.tsx)), but `getActivityStatusBadge` renders unverified completed tasks as **"Pending"** ([activity-detail-dialog.tsx:140-152](../../src/features/intern/components/activity-detail-dialog.tsx)).
- **Evidence:** Lines cited.
- **User impact:** Filtering by "Completed" shows rows labelled "Pending", and filtering by "Pending" hides them.
- **Why this priority:** Confusing filter results.
- **Suggested improvement:** Label unverified tasks "Awaiting verification" and add that as a filter option. Or make the filter use the displayed status.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-QUEST-05 · Switching to "Timesheets" blanks the whole page
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Choosing the Timesheets type enables a new query. `isLoading = isPagedLoading` then returns an 80vh spinner for the entire page, filters included ([activity-log-history.tsx:131-141](../../src/features/intern/components/activity-log-history.tsx)).
- **Evidence:** Lines cited.
- **User impact:** The filter the user just used disappears, then reappears. The layout jumps.
- **Why this priority:** Friction in the main filtering interaction.
- **Suggested improvement:** Keep the header and filters mounted and show `Skeleton` rows inside the table while loading.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-QUEST-06 · Errors in the main table are shown as "no quests"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The three activity queries read only `isLoading` (100-123). On failure the table says "No quests logged yet." (410-412). The Karma History section on the same page does handle errors (`QueryErrorState`, [karma-history.tsx:58-64](../../src/features/intern/components/karma-history.tsx)).
- **Evidence:** See DS-11.
- **User impact:** An intern may believe their submissions are gone.
- **Why this priority:** Misleading state on a records page.
- **Suggested improvement:** Show `QueryErrorState` with retry when any of the three queries `isError`, matching Karma History.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-QUEST-07 · Timesheet search requires a typed ISO date
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** In Timesheets mode the placeholder says "Search by date (YYYY-MM-DD) or status…" ([activity-log-history.tsx:244-248](../../src/features/intern/components/activity-log-history.tsx)).
- **Evidence:** Line 246.
- **User impact:** Users have to know and type an ISO date format.
- **Why this priority:** Minor friction.
- **Suggested improvement:** Add a month `Select` or a date-range picker in Timesheets mode, plus a status `Select` (Submitted/Missing), in place of free-text date search.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-QUEST-08 · Same icon for every activity type; faint placeholder text
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Every row shows a `Calendar` icon ([activity-log-history.tsx:364](../../src/features/intern/components/activity-log-history.tsx)), so the type is only implied by the title text. "No description provided." is `italic text-muted-foreground/40` (386-388), well below 4.5:1.
- **Evidence:** Lines cited.
- **User impact:** The mixed list is hard to scan by type, and the placeholder is nearly invisible.
- **Why this priority:** Cosmetic and readability.
- **Suggested improvement:** Use `Clock` for timesheets, `LineChart` for reviews and `CheckCircle2` for tasks (matching the home tiles), with an sr-only type label. Use plain `text-muted-foreground` for the placeholder, or "—".

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### INT-QUEST-B1 · Page reset lags behind search filtering
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. In "All Types", go to page 3. 2. Type a search term.
- **Expected:** Results restart at page 1 immediately.
- **Actual:** Filtering uses the raw `searchQuery` ([activity-log-history.tsx:184-187](../../src/features/intern/components/activity-log-history.tsx)), but the page reset runs on `debouncedSearch` (92, 127-129). For ~400ms the table slices page 3 of a now-shorter list and shows "No matching quests found." with "Page 3 of 1", then corrects itself.

_Backend observations_ (not investigated, not fixed): The "All" view loads 100 timesheets, 100 reviews and 100 tasks and merges them on the client (100-123), so items older than the newest 100 are unreachable except in Timesheets mode. A unified, paginated activity endpoint would remove the hint line and the mode split.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 4-column table. Description truncated at `max-w-xs`. Fine. |
| Tablet 768×1024 | Filters in one row from `sm`. Search `max-w-md` plus two 176px selects fit. |
| Mobile 390×844 | Description column hidden (`hidden md:table-cell`, 339). The Submitted column keeps a long `weekday, month day, year, hh:mm` string with `whitespace-nowrap` (41-48, 381), which forces horizontal scroll with no visible scrollbar (DS-01). Karma History (legacy Table, 4 columns + hidden serial) also scrolls. |

Recommended: on mobile, show the date under the title (like the home widget, [activity-log.tsx:168-170](../../src/features/intern/components/activity-log.tsx)) and drop the Submitted column.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| INT-QUEST-01 | No `h1` | activity-log-history.tsx:229 | Medium | Use `InternPageHeader` |
| A11Y-a | `<tr role="button" tabIndex=0>` overrides row semantics | 349-361 | Medium | Plain `tr`; make the title a `<button>` that opens the dialog |
| A11Y-b | Search input and both Selects have no labels (placeholder only) | 243-252, 263, 292 | Medium | `aria-label="Search activity"`, `aria-label="Activity type"`, `aria-label="Status"` (DS-15) |
| A11Y-c | Status chips: success/warning text on tint | activity-detail-dialog.tsx:124-161 | Medium | See DS-05 |
| INT-QUEST-08 | Placeholder text at 40% opacity | 386-388 | Low | Full `text-muted-foreground` |
| A11Y-d | Pagination result change not announced | 420-447 | Low | `aria-live="polite"` on "Page x of y" |

## 7. Redesign recommendations

No full redesign. Bring the page in line with its siblings: `InternPageHeader` + one table system + tabs:

```text
h1 Activity log
[Submissions] [Karma earned]                       ← Tabs
[Search activity___]  [Type ▾]  [Status ▾]
┌ ⏱ Timesheet · Mon 12 Jan   …description…   [Submitted] ┐
│ ✓ Task: Fix navbar · +20 karma              [Awaiting]  │
│ 📈 Review: Dec 2025                          [Approved]  │
└─────────────────────────────────────────────────────────┘
Showing 1–10 of 84                 [Prev] Page 1 of 9 [Next]
```

(The icons in the sketch stand for lucide icons, not emoji.)

## 8. Final page assessment

- **Overall quality:** 2.5/5. Useful content, but structurally inconsistent with the rest of the intern area and misleading on errors and filters.
- **Most important problems:** INT-QUEST-01, INT-QUEST-04, INT-QUEST-06, INT-QUEST-03, INT-QUEST-02.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals; real data volumes (more than 100 entries per type); behaviour on API errors; the edit flow inside `ActivityDetailDialog` (856 lines, only skimmed: its `Label`s also lack `htmlFor`, e.g. lines 411, 422, 433). Not browser-tested.
