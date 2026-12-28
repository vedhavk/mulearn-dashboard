# Intern Task Tracker

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/intern/tasks` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/intern/tasks/page.tsx) · [intern-task-client.tsx](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx) · [task-detail-dialog.tsx](../../src/app/(dashboard)/dashboard/intern/tasks/components/task-detail-dialog.tsx) · [submit-deliverable-dialog.tsx](../../src/app/(dashboard)/dashboard/intern/tasks/components/submit-deliverable-dialog.tsx) · `useInternTasks`/`useUpdateTaskStatus` in [use-intern.ts](../../src/features/intern/hooks/use-intern.ts) |
| Purpose | Lists the intern's assigned tasks as cards. The intern changes status, views details and submits a deliverable link to complete a task. |
| Roles with access | Admin, Intern, Intern Lead (prefix rule `/dashboard/intern`, [route-access.ts:84-86](../../src/lib/auth/route-access.ts)). No sidebar entry. Reached from the "Task Tracker" home tile ([active-quests.tsx:23-32](../../src/features/intern/components/active-quests.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, search + status filter, task card grid, per-card status Select, empty states, Task detail dialog, Submit deliverable dialog. |

## 2. Current UI analysis

- **Overall:** A clean card grid that uses `StateDisplay` for empty states (248-257), but it has a blocking data bug (no pagination), a keyboard-inaccessible card, and a status model that is only an editable dropdown.
- **Layout & hierarchy:** `InternPageHeader` (`h1` "Task Tracker", [intern-task-client.tsx:101-107](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)) → filter bar → `sm:grid-cols-2 lg:grid-cols-3` cards, each with deadline, title, hashtag and status Select.
- **Typography & spacing:** Card title `line-clamp-1` (182). The deadline is `font-mono text-xs` (173). Dialog titles and descriptions use `break-all` ([task-detail-dialog.tsx:43, 92](../../src/app/(dashboard)/dashboard/intern/tasks/components/task-detail-dialog.tsx)), which splits ordinary words mid-word.
- **Navigation:** No back link. The sidebar shows nothing active (see INT-HOME-01). The tab title is "Intern Tasks" ([page.tsx:5](../../src/app/(dashboard)/dashboard/intern/tasks/page.tsx)) and the `h1` is "Task Tracker".
- **Component consistency:** shadcn `Card`, `Select`, `Dialog`, `StateDisplay`. Choosing "Completed" inside the detail dialog opens a second dialog on top of it.
- **Usability:** There is no status chip, only a dropdown per card. Status changes apply instantly. The deadline has no year and no overdue cue.

## 3. UI/UX issues (Category A)

### INT-TASKS-01 · Task cards cannot be opened with the keyboard
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Intern (keyboard / screen reader) |

- **Current problem:** The whole `Card` (a `div`) has `onClick={() => setSelectedTask(task)}`, with no `role`, `tabIndex` or key handler ([intern-task-client.tsx:164-169](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)).
- **Evidence:** Lines cited. The only focusable element in a card is the status Select.
- **User impact:** Keyboard and screen-reader users cannot open a task's description, deadline, creator or submission link.
- **Why this priority:** A primary control that keyboard users cannot operate.
- **Suggested improvement:** Make the card title a `<button>` (or `Link` to `?task=id`) that opens the dialog, using the CSS "stretched link" pattern (`after:absolute after:inset-0`) so the whole card stays clickable. Keep the Select above it with `relative z-10`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TASKS-02 · Status is only an editable dropdown, with a confusing option set
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Each card's only status display is a `Select` offering In Review / In Progress / Completed / On Hold, with "In Review" first ([intern-task-client.tsx:199-241](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)). Any other backend status (e.g. TODO) renders the placeholder "TODO" (200-209, 219) and cannot be selected back. The same Select is repeated in the dialog ([task-detail-dialog.tsx:158-200](../../src/app/(dashboard)/dashboard/intern/tasks/components/task-detail-dialog.tsx)).
- **Evidence:** Lines cited.
- **User impact:** Interns cannot scan their board by status. They can set "In Review" themselves without knowing what it triggers, and once a task leaves TODO it cannot go back.
- **Why this priority:** An unclear workflow on the page's main interaction.
- **Suggested improvement:** Show a read-only status `Badge` on each card. Put status changes in the dialog as explicit next-step buttons: "Start" (→ In Progress), "Put on hold", "Submit for review" (opens the deliverable step). Order options in workflow order: To do → In progress → On hold → In review → Completed.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TASKS-03 · Status changes commit instantly; all cards freeze during any update
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Selecting any status other than Completed calls the mutation straight away ([intern-task-client.tsx:51-61](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)). While it runs, **every** card's Select is disabled (`disabled={updateStatusMutation.isPending}`, 216) with no per-card spinner.
- **Evidence:** Lines cited.
- **User impact:** A mis-pick (easy on mobile) changes the status immediately, with no undo. Other cards go grey for no visible reason.
- **Why this priority:** Workflow friction and an unexplained disabled state.
- **Suggested improvement:** Disable only the card being updated (`variables.id === task.id`) and show a `Spinner` in its trigger. Offer an "Undo" action in the success toast.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TASKS-04 · Deadline lacks year and overdue state
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The card deadline shows only "Jan 12" in muted mono text ([intern-task-client.tsx:172-179](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)). There is no overdue or due-soon styling, although the timesheet page receives `is_overdue` for the same tasks ([intern-timesheet-client.tsx:491-495](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx)). Cards are not sorted by deadline.
- **Evidence:** Lines cited.
- **User impact:** Interns cannot see which tasks are late or urgent.
- **Why this priority:** Missing information that affects prioritisation.
- **Suggested improvement:** Show "Due 12 Jan" with the year when it differs from the current year. Add a destructive-outline "Overdue" badge (with text, not colour alone) and a "Due in 2 days" warning. Sort by deadline ascending by default.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TASKS-05 · Deliverable URL errors appear only as toasts; Enter does not submit
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Empty or invalid URLs trigger `toast.error` ([intern-task-client.tsx:64-79](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)). The dialog has a proper `<label htmlFor>` but no `<form>`, so pressing Enter does nothing, and the input's `required`/`pattern` never validate ([submit-deliverable-dialog.tsx:46-90](../../src/app/(dashboard)/dashboard/intern/tasks/components/submit-deliverable-dialog.tsx)).
- **Evidence:** See DS-15.
- **User impact:** The error is not shown next to the field, and keyboard users must tab to the button.
- **Why this priority:** Friction in the task-completion step.
- **Suggested improvement:** Wrap the dialog body in `<form onSubmit>`. Show the error under the input with `aria-invalid` + `aria-describedby`. Keep the button disabled until the URL parses.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TASKS-06 · API errors look like "no tasks"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Only `isLoading` is read ([intern-task-client.tsx:34-38, 154](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)). On failure `tasks = []`, which renders `StateDisplay variant="no-tasks"` (256).
- **Evidence:** See DS-11.
- **User impact:** Interns think they have no assignments.
- **Why this priority:** A misleading state on a work-tracking page.
- **Suggested improvement:** On `isError`, render `StateDisplay variant="error"` (or `InlineErrorFallback`) with `onRetry={refetch}`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TASKS-07 · Jargon and naming drift
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** The description reads "View your assigned guild duties and update your progress." ([intern-task-client.tsx:106](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)). There are no guilds in the product. The `h1` is "Task Tracker", the tab title "Intern Tasks", and the KPI "Completed Tasks".
- **Evidence:** Lines cited; [page.tsx:5](../../src/app/(dashboard)/dashboard/intern/tasks/page.tsx).
- **User impact:** Mild confusion, and the tone is inconsistent with the rest of the dashboard.
- **Why this priority:** Copy only.
- **Suggested improvement:** Title "Tasks"; description "Tasks assigned to you. Update progress and submit your work."

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TASKS-08 · Detail dialog: duplicated karma, raw enums, words broken mid-word
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Karma appears both as a header badge and as a grid tile ([task-detail-dialog.tsx:61-66, 123-128](../../src/app/(dashboard)/dashboard/intern/tasks/components/task-detail-dialog.tsx)). Complexity and category print raw values (51, 71). The title and description use `break-all` (43, 92). `DialogDescription` is `hidden` (80-82).
- **Evidence:** Lines cited.
- **User impact:** Long text breaks mid-word ("deve/lopment"). The header is crowded with four badges.
- **Why this priority:** Cosmetic and readability.
- **Suggested improvement:** Use `break-words` (`overflow-wrap:anywhere`) instead of `break-all`. Remove the karma badge. Map enums to labels. Use `sr-only` instead of `hidden` for the description so it is still read.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### INT-TASKS-B1 · Only the first 20 tasks are ever shown (no pagination)
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Have more than 20 tasks assigned. 2. Open the page.
- **Expected:** Pagination or infinite scroll reaches every task.
- **Actual:** The query uses `page` + `perPage: 20` ([intern-task-client.tsx:31-38](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)), but `setPage` is only ever called with `1` (120), and no pagination control is rendered. Tasks 21+ cannot be reached.

### INT-TASKS-B2 · Status filter only filters the current 20 rows
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Select "Completed" in the status filter.
- **Expected:** All completed tasks.
- **Actual:** The filter runs on the client over the fetched page only (`tasks.filter`, [intern-task-client.tsx:46-49](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)). Completed tasks outside the first 20 never appear, and the empty state can show although matches exist.

### INT-TASKS-B3 · Detail dialog shows the new status before the server confirms it
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Open a task. 2. Change the status to "On Hold" while the API will reject it.
- **Expected:** The dialog keeps the old status and shows the error.
- **Actual:** `onTaskUpdate({...task, status: val})` runs right after `onStatusChange`, before the mutation resolves ([task-detail-dialog.tsx:169-177](../../src/app/(dashboard)/dashboard/intern/tasks/components/task-detail-dialog.tsx)). On error a toast appears but the dialog keeps showing "On Hold" until it is reopened.

### INT-TASKS-B4 · Submission link validated trimmed but sent untrimmed
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Paste " https://github.com/x/pr/1 " (with spaces). 2. Complete Task.
- **Expected:** The trimmed URL is saved.
- **Actual:** Validation uses `outputLink.trim()` ([intern-task-client.tsx:66-71](../../src/app/(dashboard)/dashboard/intern/tasks/intern-task-client.tsx)), but `outputLink` is sent raw (81) and stored in local state (90).

_Backend observations_ (not investigated, not fixed): Whether the backend accepts a status filter on `tasks/mine/`, which would fix B2, is unknown. Whether interns may set "In Review"/"Completed" themselves is a backend rule.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3-column grid. Cards are tall relative to content (title + hashtag + one Select). |
| Tablet 768×1024 | 2 columns. The filter bar is one row from `sm`. |
| Mobile 390×844 | 1 column. Status Select `h-8` (32px, DS-09) next to the card's tap area makes mis-taps likely (INT-TASKS-03). Dialogs have `max-w-[calc(100%-2rem)]`. The detail body scrolls (`max-h-[calc(80vh-10rem)]`, task-detail-dialog.tsx:85) with no scrollbar (DS-01), and the description has a nested scroll box (91). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| INT-TASKS-01 | Clickable `div` card, not focusable | intern-task-client.tsx:164-169 | High | Button/stretched link |
| A11Y-a | Status Selects have no accessible name | intern-task-client.tsx:218; task-detail-dialog.tsx:180 | Medium | `aria-label="Status for {title}"` / `aria-labelledby` the "Task Status" `h4` |
| A11Y-b | Search input and filter Select placeholder-only | intern-task-client.tsx:115-128 | Medium | `aria-label="Search tasks"`, `aria-label="Filter by status"` (DS-15) |
| INT-TASKS-05 | URL error only in toast | intern-task-client.tsx:66-78 | Medium | Inline error + `aria-invalid` |
| A11Y-c | Nested scroll regions in dialog | task-detail-dialog.tsx:85, 91 | Low | Single scroll container |
| A11Y-d | `DialogDescription` with `hidden` (removed from AT) | task-detail-dialog.tsx:80 | Low | `sr-only` |

## 7. Redesign recommendations

The card board is a fine pattern. Fix the interaction model rather than the visuals:

```text
h1 Tasks                       [Search tasks___]  [Status: All ▾]
┌──────────────────────┐ ┌──────────────────────┐
│ [In progress]  Due 12 Jan  ⚠ Overdue          │
│ Fix navbar overflow  (button → dialog)        │
│ #web-intern · 20 karma                        │
└──────────────────────┘ └──────────────────────┘
                     [Prev] Page 1 of 3 [Next]

Dialog: title · status badge · due · creator · description
        [Start] [Put on hold] [Submit for review →]
```

"Submit for review" replaces the stacked deliverable dialog with an inline URL field and a `<form>`. This covers INT-TASKS-01/02/03/05 and B1/B2/B3.

## 8. Final page assessment

- **Overall quality:** 2/5. It looks tidy, but tasks beyond 20 are unreachable, cards are keyboard-inaccessible, and status handling is error-prone.
- **Most important problems:** INT-TASKS-B1, INT-TASKS-01, INT-TASKS-02, INT-TASKS-B2, INT-TASKS-B3.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals; real data volumes (more than 20 tasks); behaviour on API errors; which status transitions the backend allows for interns. Not browser-tested.
