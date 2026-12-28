# Tasks List

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/tasks/list` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/tasks/list/page.tsx) · [tasks-view.tsx](../../src/features/tasks/components/tasks-view.tsx) · [task-form-dialog.tsx](../../src/features/tasks/components/task-form-dialog.tsx) · [task-form.tsx](../../src/features/tasks/components/task-form.tsx) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [Thead.tsx](../../src/components/dashboard/table/Thead.tsx), [TableTop.tsx](../../src/components/dashboard/table/TableTop.tsx) |
| Purpose | Browse active/inactive tasks, search, sort, export, edit (dialog) and delete; launch Create / Bulk import. |
| Roles with access | Admin only. No own entry in `route-access.ts`; `getRouteAccess` uses longest-prefix matching ([route-access.ts:316-319](../../src/lib/auth/route-access.ts)), so `/tasks/list` inherits `/dashboard/management/tasks` → `ADMIN_ROLES` ([route-access.ts:175](../../src/lib/auth/route-access.ts)). The page also calls `requireRole(ADMIN_ROLES)` ([page.tsx:13](../../src/app/(dashboard)/dashboard/management/tasks/list/page.tsx)). Reached via the "Tasks List" card on the Task Hub. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + actions, Active/Inactive tabs, toolbar (search, rows per page, CSV), table, row actions, pagination, delete confirm, edit dialog/form, empty/loading/error states. |

## 2. Current UI analysis

- **Overall:** Functional but dense: a 17-data-column table (19 with Sl.no and Action) is the whole page. Good use of `StateDisplay` for empty/no-results and `ConfirmDialog` for delete.
- **Layout & hierarchy:** Title "Tasks" + subtitle and two header buttons ([tasks-view.tsx:202-232](../../src/features/tasks/components/tasks-view.tsx)), then tabs, toolbar card, table. The title is a `CardTitle` (a `<div>`), so the page has **no `h1`**.
- **Typography & spacing:** Tab triggers forced to `text-xs` ([tasks-view.tsx:246,252](../../src/features/tasks/components/tasks-view.tsx)); table header uses Thead's `text-sm font-bold` and an uppercase "SL.NO".
- **Navigation:** No back link/breadcrumb to the Task Hub (see MGT-TASKS-02). Create/Bulk import buttons duplicate the hub cards.
- **Component consistency:** Not `PageHeader` (DS-03). Status column uses raw `text-green-600` instead of the project's status chip ([tasks-view.tsx:317](../../src/features/tasks/components/tasks-view.tsx); DS-08).
- **Usability:** Edit opens a large dialog with the full form; delete is confirmed. Errors loading the list are shown as an *empty* state (MGT-TASKS-LIST-03).

## 3. UI/UX issues (Category A)

### MGT-TASKS-LIST-01 · 17-column table is unreadable on desktop and mobile
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | 1440×900 and 390×844 · Admin |

- **Current problem:** `columns` defines 17 data columns ([tasks-view.tsx:62-125](../../src/features/tasks/components/tasks-view.tsx)); Table adds Sl.no (`w-16`) and Action (`w-32`). The percentage widths sum to 123% before those two fixed columns, and cells use `break-words` ([Table.tsx:184](../../src/components/dashboard/table/Table.tsx)), so at 1440px titles wrap letter-by-letter-ish in a 12% column and headers like "Variable Karma"/"Usage Count" stack. On mobile the table only scrolls horizontally (DS-14), with the app-wide hidden scrollbar (DS-01) partly offset by Table's own thumb indicator ([Table.tsx:291-303](../../src/components/dashboard/table/Table.tsx)).
- **Evidence:** cited lines.
- **User impact:** Admins can't scan tasks; the key fields (title, hashtag, IG, karma, status) are lost among audit metadata.
- **Why this priority:** Broken layout of the primary content on all viewports.
- **Suggested improvement:** Show 6 columns by default: Title (with hashtag as muted second line), Interest group, Level, Karma (+bonus as "+20 until 3 Jan" sub-line), Status chip, Updated (relative date + "by X" tooltip). Move Organization, Channel, Event, Usage count, Variable karma, Created by/on into the edit dialog or a row-expand. Under 768px render each row as a card: line 1 title + status chip, line 2 `#hashtag · IG · 50 karma`, actions in a `⋯` `DropdownMenu`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-LIST-02 · Icon-only Edit/Delete buttons have no label, and Delete's icon is grey on red
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** Row actions are `Button`s containing only `Pencil` / `Trash2` with no `aria-label` or tooltip ([tasks-view.tsx:176-195](../../src/features/tasks/components/tasks-view.tsx)). The delete button is `variant="destructive"` (red background) but its icon is forced to `text-muted-foreground` ([tasks-view.tsx:187,194](../../src/features/tasks/components/tasks-view.tsx)) — grey on red, worsened by DS-06.
- **Evidence:** cited lines; compare the shared Table defaults which do set `aria-label="Edit"`/`"Delete"` ([Table.tsx:247,275](../../src/components/dashboard/table/Table.tsx)).
- **User impact:** Screen-reader users hear "button, button" per row; sighted users get a low-contrast, unlabeled destructive control.
- **Why this priority:** Critical a11y: unlabeled primary row controls.
- **Suggested improvement:** `aria-label={\`Edit ${row.title}\`}` / `aria-label={\`Delete ${row.title}\`}`; delete as `variant="ghost"` with `text-destructive` icon (as Task Verification does), or collapse both into a `⋯` menu labelled "Actions for {title}".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-LIST-03 · A failed load is shown as "No active tasks configured"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The view reads only `{ data, isLoading }` ([tasks-view.tsx:51-52](../../src/features/tasks/components/tasks-view.tsx)). On error, `rows` is empty, so it renders the "No active tasks configured … Use the 'Create Task' button" empty state ([tasks-view.tsx:284-307](../../src/features/tasks/components/tasks-view.tsx)); the only error signal is a transient toast ([task-error.ts:7-11](../../src/features/tasks/hooks/task-error.ts)).
- **Evidence:** cited lines (DS-11).
- **User impact:** An admin may conclude tasks were wiped and start recreating them.
- **Why this priority:** Misleading state on the primary view, recoverable.
- **Suggested improvement:** Read `isError`/`refetch` and render `InlineErrorFallback` (or `StateDisplay variant="error"` with a "Try again" button) instead of the empty state.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-LIST-04 · No `h1`, ad-hoc header, no way back
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The title is `CardTitle` ([tasks-view.tsx:204-206](../../src/features/tasks/components/tasks-view.tsx)), which renders a `<div>` ([card.tsx:31-37](../../src/components/ui/card.tsx)), so the page has no heading at all. Title "Tasks" differs from the hub card "Tasks List" and metadata "Tasks List | Management". No back link (MGT-TASKS-02).
- **Evidence:** cited lines (DS-03).
- **User impact:** Screen-reader heading navigation finds nothing; wayfinding is weak.
- **Why this priority:** Navigation/a11y friction.
- **Suggested improvement:** `PageHeader title="Tasks" description="Create, edit and retire tasks." action={…buttons}` preceded by a "← Task Hub" link.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-LIST-05 · Sort buttons are unlabeled and show no direction
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** 16 sortable columns each get an icon-only `ArrowUpDown` `Button` with no `aria-label`, no `aria-sort` on the `<th>`, and the same icon regardless of state ([Thead.tsx:43-51](../../src/components/dashboard/table/Thead.tsx)). Each is a full `h-9` ghost button, widening already cramped headers.
- **Evidence:** cited lines; `sort` state in [tasks-view.tsx:154-157](../../src/features/tasks/components/tasks-view.tsx) is never reflected in the UI.
- **User impact:** Users can't tell what the list is sorted by; screen readers announce 16 unnamed buttons.
- **Why this priority:** Readability/a11y friction on every column.
- **Suggested improvement:** Make the header label itself the button: `<button aria-label="Sort by Karma">Karma <ArrowUp|ArrowDown|ArrowUpDown/></button>`, and set `aria-sort="ascending|descending|none"` on the `th`. Limit sorting to the 6 visible columns (LIST-01).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-LIST-06 · Status shown as coloured text only, and redundant with the tabs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** The Status column renders "Active" in `text-green-600` or "Inactive" in muted text ([tasks-view.tsx:316-320](../../src/features/tasks/components/tasks-view.tsx)), but the Active/Inactive tabs already filter by status, so every row in a tab shows the same value.
- **Evidence:** cited lines (DS-08).
- **User impact:** A wasted column in an over-full table.
- **Why this priority:** Cosmetic/density.
- **Suggested improvement:** Drop the Status column; if kept, use the shared `Badge` with a token colour.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-LIST-07 · Edit form: unlabeled Skills/Description, bonus toggle hides but keeps values, event/hashtag rule is surprising
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** In the edit dialog's form, `Skills` and `Description *` labels have no `htmlFor` ([task-form.tsx:373,460](../../src/features/tasks/components/task-form.tsx)); inline errors are plain `<p>`s not tied to inputs via `aria-describedby`/`aria-invalid` ([task-form.tsx:117-119](../../src/features/tasks/components/task-form.tsx) and siblings). Selecting an Event makes the Hashtag field (top of the form) fail with "must start with '#evn'" ([tasks.schema.ts:80-86](../../src/features/tasks/schemas/tasks.schema.ts)) — the error appears far from the control that caused it. The three switches sit inside the 2-column grid as if they were one field ([task-form.tsx:391-430](../../src/features/tasks/components/task-form.tsx)).
- **Evidence:** cited lines (DS-15).
- **User impact:** Confusing validation; inaccessible fields.
- **Why this priority:** Form friction on the main edit path.
- **Suggested improvement:** Use the project `Form`/`FormField`/`FormMessage` pattern; place Event directly under Hashtag with helper text "Event tasks need a hashtag starting with #evn"; move switches into a full-width "Options" row (`md:col-span-2`).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-TASKS-LIST-B1 · Deleting the last row on the last page strands the user on an empty page
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Go to a page > 1 whose only row is one task. 2. Delete it.
- **Expected:** Page steps back to the previous page (or the list refetches page `totalPages`).
- **Actual:** `handleDeleteConfirm` only closes the dialog ([tasks-view.tsx:159-167](../../src/features/tasks/components/tasks-view.tsx)); `currentPage` stays past `totalPages`, rows are empty, so the "No active tasks configured" empty state renders with no pagination ([tasks-view.tsx:284-308](../../src/features/tasks/components/tasks-view.tsx)) and the user believes there are no tasks.

### MGT-TASKS-LIST-B2 · Turning off "Enable Bonus Karma" does not remove the bonus
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Edit a task that has bonus karma (the switch opens automatically). 2. Turn "Enable Bonus Karma" off. 3. Save.
- **Expected:** Bonus karma and expiry are cleared.
- **Actual:** The switch only toggles visibility (`showBonus`) ([task-form.tsx:422-456](../../src/features/tasks/components/task-form.tsx)); the hidden `bonus_karma`/`bonus_time` values are still submitted ([task-form-dialog.tsx:67-70](../../src/features/tasks/components/task-form-dialog.tsx)).

_Backend observations_ (not investigated, not fixed): "Export CSV" calls `useCsvDownload(endpoints.admin.tasks.csv, "tasks.csv")` with no tab/search params ([use-tasks.ts:183-184](../../src/features/tasks/hooks/use-tasks.ts)); whether the export respects the Active/Inactive tab and search depends on the backend — Needs further verification.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 19 columns squeezed (LIST-01); headers wrap; sort buttons widen columns. |
| Tablet 768×1024 | Horizontal scroll of the whole table; Action column off-screen to the right, so Edit/Delete are hidden until scrolled. |
| Mobile 390×844 | Header buttons stack full-width (good, [tasks-view.tsx:211-230](../../src/features/tasks/components/tasks-view.tsx)); table is horizontal-scroll only (DS-14); row action buttons 32px (DS-09). Edit dialog caps at `max-h-[calc(100vh-3rem)]` with an inner scroll ([dialog.tsx:63](../../src/components/ui/dialog.tsx), [task-form-dialog.tsx:96](../../src/features/tasks/components/task-form-dialog.tsx)) — OK. |

Recommended: card rows under `md` and a 6-column desktop table (LIST-01).

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-TASKS-LIST-02 | Unlabeled icon-only Edit/Delete | [tasks-view.tsx:176-195](../../src/features/tasks/components/tasks-view.tsx) | High | `aria-label` with task title |
| MGT-TASKS-LIST-04 | No `h1` | [tasks-view.tsx:204](../../src/features/tasks/components/tasks-view.tsx) | Medium | `PageHeader` |
| MGT-TASKS-LIST-05 | Sort buttons unnamed, no `aria-sort` | [Thead.tsx:43-51](../../src/components/dashboard/table/Thead.tsx) | Medium | Label + `aria-sort` |
| MGT-TASKS-LIST-07 | Skills/Description labels not associated; errors not linked | [task-form.tsx:373,460](../../src/features/tasks/components/task-form.tsx) | Medium | `FormField` pattern |
| — | "Rows per page" text is not the Select's label | [TableTop.tsx:110-118](../../src/components/dashboard/table/TableTop.tsx) | Low | `aria-label="Rows per page"` on `SelectTrigger` |
| — | Status by colour (green text) | [tasks-view.tsx:317](../../src/features/tasks/components/tasks-view.tsx) | Low | Text is present; drop colour reliance / use Badge |

## 7. Redesign recommendations

The table needs a column diet rather than a full redesign (see LIST-01). Proposed desktop row:

```text
┌───┬──────────────────────────────┬──────────┬───────┬────────────┬──────────┬────┐
│ # │ Title                        │ IG       │ Level │ Karma      │ Updated  │ ⋯  │
│   │ #hashtag-muted               │          │       │ +20 bonus  │ 2d · Ann │    │
└───┴──────────────────────────────┴──────────┴───────┴────────────┴──────────┴────┘
```

Mobile card:

```text
┌──────────────────────────────────────┐
│ Build a REST API             Active  │
│ #api-task · Web Dev · L3 · 50 karma  │
│                                   ⋯  │
└──────────────────────────────────────┘
```

Components: shared `Table` with `customCellRender` for the two-line cells, `Badge`, `DropdownMenu` for actions.

## 8. Final page assessment

- **Overall quality:** 2.5/5 — works, with proper confirm and empty states, but the table is unscannable and row actions are inaccessible.
- **Most important problems:** MGT-TASKS-LIST-01, MGT-TASKS-LIST-02, MGT-TASKS-LIST-03, MGT-TASKS-LIST-B2.
- **Redesign priority:** Medium (table restructure).
- **Unverified areas:** rendered visuals, real data volumes (how long titles wrap), behaviour of API errors, CSV export scope (not browser-tested; page needs Admin role).
