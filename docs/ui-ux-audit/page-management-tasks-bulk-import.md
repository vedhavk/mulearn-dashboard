# Tasks Bulk Import

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/tasks/bulk-import` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/tasks/bulk-import/page.tsx) · [task-bulk-import-view.tsx](../../src/features/tasks/components/task-bulk-import-view.tsx) · shared [file-upload.tsx](../../src/components/ui/file-upload.tsx) |
| Purpose | Download an `.xlsx` template, upload a filled file, and see which rows imported or failed. |
| Roles with access | Admin only: `ADMIN_ROLES` ([route-access.ts:178](../../src/lib/auth/route-access.ts)), `requireRole(ADMIN_ROLES)` ([page.tsx:13](../../src/app/(dashboard)/dashboard/management/tasks/bulk-import/page.tsx)). Reached from the Task Hub card and the "Bulk Import" button on Tasks List. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + template download, file drop zone, actions, results card (success banner, failures table). |

## 2. Current UI analysis

- **Overall:** Simple and mostly clear: template → upload → results. It gives no guidance about the template's columns or where to find reference IDs, and the results area is minimal.
- **Layout & hierarchy:** `max-w-4xl` column: title + "Download Template" button ([task-bulk-import-view.tsx:51-69](../../src/features/tasks/components/task-bulk-import-view.tsx)), drop zone, right-aligned "Back to Tasks" / "Upload & Process", then results card ([task-bulk-import-view.tsx:103-180](../../src/features/tasks/components/task-bulk-import-view.tsx)). The page is not framed as steps, so "Download Template" (step 1) reads like a secondary action.
- **Typography & spacing:** Title is a `CardTitle` `<div>` — no `h1` (DS-03). Results headings are `h4` directly under a card title `<div>` (heading levels skipped).
- **Navigation:** Footer "Back to Tasks" goes to the hub, not the list ([task-bulk-import-view.tsx:85-91](../../src/features/tasks/components/task-bulk-import-view.tsx)); no top back link (MGT-TASKS-02).
- **Component consistency:** Success banner uses raw `bg-green-50 text-green-700` ([task-bulk-import-view.tsx:111](../../src/features/tasks/components/task-bulk-import-view.tsx); DS-08) while failures use the `destructive` token.
- **Usability:** Upload button is correctly disabled until a file is chosen and while pending; the file is cleared from results when changed.

## 3. UI/UX issues (Category A)

### MGT-TASKS-BULK-01 · File format contradicts itself (CSV vs .xlsx)
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Page copy, `accept` and the template say `.xlsx` ([task-bulk-import-view.tsx:57,79](../../src/features/tasks/components/task-bulk-import-view.tsx), [use-tasks.ts:186-187](../../src/features/tasks/hooks/use-tasks.ts)), but the hub card, page metadata and hub subtitle say "via CSV" / "csv uploads" ([management-sections.ts:155](../../src/lib/management-sections.ts), [page.tsx:8](../../src/app/(dashboard)/dashboard/management/tasks/bulk-import/page.tsx), [tasks/page.tsx:32](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)). Tasks List's export is CSV, which an admin may try to re-import.
- **Evidence:** cited lines.
- **User impact:** Admins prepare a CSV and the file picker greys it out / rejects it.
- **Why this priority:** Workflow friction with a wasted round-trip.
- **Suggested improvement:** Say "Excel (.xlsx)" everywhere; title "Import tasks from Excel".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-BULK-02 · No instructions on template columns or reference values
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The only guidance is "Upload an Excel (.xlsx) file to create multiple tasks in bulk" ([task-bulk-import-view.tsx:56-58](../../src/features/tasks/components/task-bulk-import-view.tsx)); nothing says which columns are required, the `#evn` hashtag rule for event tasks ([tasks.schema.ts:80-86](../../src/features/tasks/schemas/tasks.schema.ts)), karma minimum 10, or how IG/level/type are referenced (name vs ID).
- **Evidence:** cited lines.
- **User impact:** Trial-and-error uploads; failures surface only after processing.
- **Why this priority:** Primary-workflow friction.
- **Suggested improvement:** Numbered steps: "1. Download template · 2. Fill one task per row · 3. Upload". Under step 2, a collapsible list of required columns and rules (hashtag, title, karma ≥ 10, usage count ≥ 1, type, description; `#evn…` for event tasks).

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-BULK-03 · Failure table truncates the data that would explain the error
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** "Data Snippet" shows `JSON.stringify(failure.data)` in a `max-w-xs truncate` mono cell ([task-bulk-import-view.tsx:168-170](../../src/features/tasks/components/task-bulk-import-view.tsx)); there is no tooltip, expand, or download of failed rows. The table has no horizontal scroll wrapper — only `overflow-hidden` + `overflow-y-auto` ([task-bulk-import-view.tsx:137](../../src/features/tasks/components/task-bulk-import-view.tsx)).
- **Evidence:** cited lines.
- **User impact:** Admins can't tell which hashtag/title failed without opening the spreadsheet and counting rows.
- **Why this priority:** Readability friction in the error-recovery step.
- **Suggested improvement:** Replace the JSON column with the row's Hashtag + Title; add "Download failed rows (.xlsx/.csv)" so admins fix and re-upload only those; wrap the table in `overflow-x-auto`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-BULK-04 · Results have no next step
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** After success, the card says "N tasks were imported successfully" ([task-bulk-import-view.tsx:110-121](../../src/features/tasks/components/task-bulk-import-view.tsx)) with no link to see them; the toast always says "Bulk import process completed" even if every row failed ([task-bulk-import-view.tsx:40](../../src/features/tasks/components/task-bulk-import-view.tsx)).
- **Evidence:** cited lines.
- **User impact:** A green "completed" toast while all rows failed is misleading; the user then has to navigate hub → list manually.
- **Why this priority:** Minor workflow polish.
- **Suggested improvement:** Toast "Imported 12 of 15 tasks" (warning variant if any failed); add a "View tasks" button linking to `/tasks/list` and "Import another file".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-BULK-05 · No `h1`, skipped heading levels, footer-only way back
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Page title is a `CardTitle` `<div>` ([task-bulk-import-view.tsx:53-55](../../src/features/tasks/components/task-bulk-import-view.tsx)); results use `h4` ([task-bulk-import-view.tsx:114,129](../../src/features/tasks/components/task-bulk-import-view.tsx)) with no `h1`–`h3` above. Way back is only the footer button to the hub (MGT-TASKS-02).
- **Evidence:** cited lines (DS-03).
- **User impact:** Broken heading outline for screen readers.
- **Why this priority:** a11y polish on a low-traffic page.
- **Suggested improvement:** `PageHeader` with `h1`; results as `h2` "Import results" and `h3`s; "← Tasks" link at the top.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-TASKS-BULK-B1 · Empty results card when the response has no Success and no Failed rows
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Upload a template with no data rows (or a response shape without `Success`/`Failed`).
- **Expected:** A message such as "No rows found in the file".
- **Actual:** `importResult` is set, so the "Import Results" card renders, but both inner blocks are conditional on non-empty arrays ([task-bulk-import-view.tsx:103,110,124](../../src/features/tasks/components/task-bulk-import-view.tsx)) — an empty card titled "Import Results".

_Backend observations_ (not investigated, not fixed): the response is cast with `res as ImportResult` ([task-bulk-import-view.tsx:39](../../src/features/tasks/components/task-bulk-import-view.tsx)) with capitalised keys `Success`/`Failed`; if the backend shape differs, results silently show nothing.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Narrow `max-w-4xl` column; fine. |
| Tablet 768×1024 | Fine. |
| Mobile 390×844 | Header button goes full width (good). Footer buttons stay side by side and are not full width ([task-bulk-import-view.tsx:84](../../src/features/tasks/components/task-bulk-import-view.tsx)), unlike the Create page. Failures table (3 columns) can overflow with long error strings; no `overflow-x-auto` (BULK-03). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| — | FileUpload "remove file" button is icon-only with no `aria-label` | [file-upload.tsx:69-76](../../src/components/ui/file-upload.tsx) | Medium | `aria-label={\`Remove ${value.name}\`}` (shared component) |
| — | Drop zone has no associated visible label; hidden `<input type=file>` has no label | [file-upload.tsx:49-57](../../src/components/ui/file-upload.tsx), [task-bulk-import-view.tsx:72-81](../../src/features/tasks/components/task-bulk-import-view.tsx) | Low | Add `<Label>Task file (.xlsx)</Label>` and `aria-label` on the input |
| MGT-TASKS-BULK-05 | No `h1`; `h4` without parents | [task-bulk-import-view.tsx:53,114](../../src/features/tasks/components/task-bulk-import-view.tsx) | Low | Fix outline |
| — | Results appear below the fold with no live-region announcement | [task-bulk-import-view.tsx:103](../../src/features/tasks/components/task-bulk-import-view.tsx) | Low | `role="status"` on the summary, or scroll/focus to it |

## 7. Redesign recommendations

Not needed beyond framing as steps (BULK-02):

```text
← Tasks
Import tasks from Excel
1  Download the template             [Download template (.xlsx)]
2  Fill one task per row             ▸ Required columns and rules
3  Upload the file                   [ drop zone ]        [Upload & import]
───────────────────────────────────────────────────────────
Imported 12 of 15 tasks              [View tasks] [Download 3 failed rows]
Row  Hashtag      Error
7    #web-api     Karma must be at least 10
```

## 8. Final page assessment

- **Overall quality:** 3/5 — correct basic flow with good disabled states; poor guidance and weak error recovery.
- **Most important problems:** MGT-TASKS-BULK-01, MGT-TASKS-BULK-02, MGT-TASKS-BULK-03.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals, real data volumes (large failure lists), behaviour of API errors and the real import response shape (not browser-tested; page needs Admin role).
