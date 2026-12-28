# Task Types

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/tasks/task-type` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/tasks/task-type/page.tsx) · [task-type-view.tsx](../../src/features/tasks/components/task-type/task-type-view.tsx) · [task-type-dialog.tsx](../../src/features/tasks/components/task-type/task-type-dialog.tsx) · shared [Table.tsx](../../src/components/dashboard/table/Table.tsx), [Thead.tsx](../../src/components/dashboard/table/Thead.tsx), [TableTop.tsx](../../src/components/dashboard/table/TableTop.tsx) |
| Purpose | List, create, rename and delete task types (a single "title" field). |
| Roles with access | Admin only: `ADMIN_ROLES` ([route-access.ts:184](../../src/lib/auth/route-access.ts)), `requireRole(ADMIN_ROLES)` ([page.tsx:13](../../src/app/(dashboard)/dashboard/management/tasks/task-type/page.tsx)). Reached from the Task Hub "Task Type" card only. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, toolbar (search, rows per page, CSV), table, row actions, pagination, create/edit dialog, delete dialog, empty/error states. |

## 2. Current UI analysis

- **Overall:** A small CRUD table for one field. Heavier than it needs to be (5 columns, CSV export, custom dialogs) and inconsistent with Tasks List next door (different confirm dialog, different empty state).
- **Layout & hierarchy:** Title "Task Type" + subtitle "Manage Task Types" + "Create Task Type" button ([task-type-view.tsx:213-232](../../src/features/tasks/components/task-type/task-type-view.tsx)), toolbar, table.
- **Typography & spacing:** `CardTitle` `<div>` → no `h1` (DS-03). Subtitle repeats the title.
- **Navigation:** No back link to the Task Hub (MGT-TASKS-02).
- **Component consistency:** Delete uses a home-made `TaskTypeDialog type="confirm"` ([task-type-view.tsx:312-322](../../src/features/tasks/components/task-type/task-type-view.tsx)) instead of the `ConfirmDialog` Tasks List uses. Empty state is Table's plain "No data to display" ([Table.tsx:305-309](../../src/components/dashboard/table/Table.tsx)) instead of `StateDisplay` (DS-11). Double `overflow-x-auto` wrapper ([task-type-view.tsx:257](../../src/features/tasks/components/task-type/task-type-view.tsx) + Table's own).
- **Usability:** Title validation is toast-only (DS-15).

## 3. UI/UX issues (Category A)

### MGT-TASKS-TYPE-01 · Icon-only Edit/Delete without labels; grey icon on red Delete
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Admin |

- **Current problem:** Same pattern as Tasks List: `Pencil`/`Trash2` buttons with no `aria-label`/tooltip; Delete is `variant="destructive"` with a `text-muted-foreground` icon ([task-type-view.tsx:184-206](../../src/features/tasks/components/task-type/task-type-view.tsx); DS-06).
- **Evidence:** cited lines.
- **User impact:** Unnamed controls for screen readers; low-contrast destructive icon.
- **Why this priority:** Critical a11y on the only row actions.
- **Suggested improvement:** `aria-label={\`Edit ${row.title}\`}` / `\`Delete ${row.title}\``; ghost button with `text-destructive` icon.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-TYPE-02 · Validation errors only as toasts
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Empty title → `toast.error("Title is required")` ([task-type-view.tsx:93-96,108-111](../../src/features/tasks/components/task-type/task-type-view.tsx)); the input has native `required` ([task-type-dialog.tsx:61-68](../../src/features/tasks/components/task-type/task-type-dialog.tsx)) so a whitespace-only title passes the browser check and fails via toast. Server errors (e.g. duplicate) are also toast-only ([use-task-types.ts:37-42](../../src/features/tasks/hooks/use-task-types.ts)).
- **Evidence:** cited lines (DS-15).
- **User impact:** Error appears in a corner, away from the field, and disappears.
- **Why this priority:** Form friction contrary to the project's own form baseline.
- **Suggested improvement:** `react-hook-form` + `FormMessage` under the input (`z.string().trim().min(1, "Enter a type name")`); map server errors to the field.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-TYPE-03 · Inconsistent dialogs and pending labels
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Custom confirm dialog instead of `ConfirmDialog`; pending labels are built as `` `${actionText}...` `` → "Delete...", "Create...", "Save..." ([task-type-dialog.tsx:76,91](../../src/features/tasks/components/task-type/task-type-dialog.tsx)); Cancel stays enabled during a pending mutation ([task-type-dialog.tsx:72,82](../../src/features/tasks/components/task-type/task-type-dialog.tsx)).
- **Evidence:** cited lines.
- **User impact:** Odd copy; visual mismatch with Tasks List's delete dialog.
- **Why this priority:** Cosmetic/consistency.
- **Suggested improvement:** Use `ConfirmDialog` (as [tasks-view.tsx:357-368](../../src/features/tasks/components/tasks-view.tsx)); pending labels "Deleting…", "Creating…", "Saving…".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-TYPE-04 · Plain "No data to display" and no error state
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The view reads only `{ data, isLoading }` ([task-type-view.tsx:30-35](../../src/features/tasks/components/task-type/task-type-view.tsx)); empty, no-search-results and load-failure all show Table's "No data to display" ([Table.tsx:305-309](../../src/components/dashboard/table/Table.tsx)).
- **Evidence:** cited lines (DS-11).
- **User impact:** Can't distinguish "none yet" from "search found nothing" from "failed".
- **Why this priority:** Visible inconsistency with Tasks List, which uses `StateDisplay`.
- **Suggested improvement:** Mirror Tasks List: `StateDisplay variant="no-results"` when searching, an empty state with a "Create task type" CTA otherwise, and `InlineErrorFallback` on `isError`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-TYPE-05 · Over-built for one field: audit columns, CSV export, toolbar spacer
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Desktop · Admin |

- **Current problem:** Four of five columns are audit metadata ([task-type-view.tsx:63-69](../../src/features/tasks/components/task-type/task-type-view.tsx)); a CSV export of up to 1000 types is offered ([task-type-view.tsx:136-179](../../src/features/tasks/components/task-type/task-type-view.tsx)); `searchPosition="right"` renders an empty 240px `aria-hidden` spacer on desktop ([TableTop.tsx:71-76](../../src/components/dashboard/table/TableTop.tsx)). Title/subtitle "Task Type" / "Manage Task Types" say the same thing; metadata promises "types and categories" that don't exist ([page.tsx:8](../../src/app/(dashboard)/dashboard/management/tasks/task-type/page.tsx)).
- **Evidence:** cited lines.
- **User impact:** Visual noise for a simple list.
- **Why this priority:** Cosmetic/density.
- **Suggested improvement:** Columns: Title, Tasks using it (if available), Updated (relative + by-tooltip). Drop CSV or move it into a `⋯` menu. Title "Task types", subtitle "Types group tasks in the task form."

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-TASKS-TYPE-B1 · CSV export is cut off at the first "#" in any value
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Have a task type whose title contains `#` (e.g. "#evn Event"). 2. Click Export CSV.
- **Expected:** All rows exported.
- **Actual:** The CSV is built as a `data:` URI and passed through `encodeURI` ([task-type-view.tsx:166-169](../../src/features/tasks/components/task-type/task-type-view.tsx)); `encodeURI` does not escape `#`, so the browser treats everything after it as a URL fragment and the file is truncated. (Other characters like `%` sequences can also corrupt it.) Use a `Blob` + `URL.createObjectURL` as the verification table does.

### MGT-TASKS-TYPE-B2 · Deleting the last row on the last page leaves an empty page with no pagination
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Go to the last page with one row. 2. Delete it.
- **Expected:** Move to the previous page.
- **Actual:** `currentPage` is not adjusted ([task-type-view.tsx:126-134](../../src/features/tasks/components/task-type/task-type-view.tsx)); Table renders "No data to display" and hides pagination when there are no rows ([Table.tsx:305-311](../../src/components/dashboard/table/Table.tsx)), so the user has no control to go back except changing search/rows-per-page.

_Backend observations_ (not investigated, not fixed): CSV export silently caps at 1000 rows (`perPage: 1000`, [task-type-view.tsx:37-45](../../src/features/tasks/components/task-type/task-type-view.tsx)).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 7 columns incl. Sl.no and Action; fine. Empty 240px spacer left of search (TYPE-05). |
| Tablet 768×1024 | Fine; may scroll horizontally with long names. |
| Mobile 390×844 | Header button full width (good). Table scrolls horizontally (DS-14); Action column off-screen. Dialog `sm:max-w-[425px]` OK. Row buttons 32px (DS-09). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-TASKS-TYPE-01 | Unlabeled icon-only row actions | [task-type-view.tsx:184-206](../../src/features/tasks/components/task-type/task-type-view.tsx) | High | `aria-label` |
| MGT-TASKS-TYPE-02 | Errors only as toasts | [task-type-view.tsx:93-96](../../src/features/tasks/components/task-type/task-type-view.tsx) | Medium | `FormMessage` |
| — | No `h1` | [task-type-view.tsx:215-217](../../src/features/tasks/components/task-type/task-type-view.tsx) | Medium | `PageHeader` |
| — | Sort buttons unnamed / no `aria-sort` | [Thead.tsx:43-51](../../src/components/dashboard/table/Thead.tsx) | Medium | See MGT-TASKS-LIST-05 |

## 7. Redesign recommendations

None required; best fixed by folding into the tabbed Task module (see [page-management-tasks.md](page-management-tasks.md) § 7) and simplifying columns.

## 8. Final page assessment

- **Overall quality:** 3/5 — works, but inaccessible row actions, toast-only errors and an over-built table for a single field.
- **Most important problems:** MGT-TASKS-TYPE-01, MGT-TASKS-TYPE-02, MGT-TASKS-TYPE-04.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals, real data volumes, behaviour of API errors (not browser-tested; page needs Admin role).
