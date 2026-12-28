# Intern Tasks (Manage Interns)

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/manage-interns/tasks` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/tasks/page.tsx) · [admin-tasks-client.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/tasks/admin-tasks-client.tsx) · [assign-task-dialog.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/tasks/components/assign-task-dialog.tsx) · [edit-task-dialog.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/tasks/components/edit-task-dialog.tsx) · [review-task-dialog.tsx](../../src/app/(dashboard)/dashboard/management/manage-interns/tasks/components/review-task-dialog.tsx) |
| Purpose | Assign tasks to interns, edit/delete them, review status and verify completed tasks with a karma award. |
| Roles with access | Admins, Intern Lead (`INTERN_MANAGEMENT_ROLES` via the manage-interns prefix, [route-access.ts:136-137](../../src/lib/auth/route-access.ts); `requireRole` in `page.tsx:10`). Reached via the "Tasks" button on Manage Interns. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + "Assign New Task", search/team/"Include former" bar, task table + row actions, pagination, Assign / Edit / Review / Delete / Revoke-karma dialogs. |

## 2. Current UI analysis

- **Overall:** Functional CRUD + review flow with a careful revoke-karma confirmation, but naming is inconsistent, the review dialog offers two competing primary actions, and the delete confirmation is a hand-rolled dialog hidden inside the review component.
- **Layout & hierarchy:** Header + primary button → filter bar → table. Clear.
- **Typography & spacing:** `h2 text-2xl` title, italic tagline; table cells in `text-xs font-bold`; chips are `div`s copying Badge classes.
- **Navigation:** No back link or breadcrumb; title "Task Management" collides with the separate Management › "Task Hub" (`/dashboard/management/tasks`).
- **Component consistency:** Imports `ConfirmDialog` (used for revoke) but builds its own delete `Dialog`; icon buttons use `title` only and mixed sizes.
- **Usability:** Search box width animates on focus; pagination and result count disappear when there is one page.

## 3. UI/UX issues (Category A)

### MGT-INT-TASKS-01 · Page name differs everywhere and collides with the main Task Hub
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Button on Manage Interns says "Tasks", tab title is "Intern Tasks | Management" (`page.tsx:6`), on-page heading is "Task Management" (`admin-tasks-client.tsx:560-562`) — while Management also has a "Task Hub" for platform karma tasks.
- **Evidence:** Code above; [management-sections.ts](../../src/lib/management-sections.ts) `TASK_ITEMS`.
- **User impact:** Admins can confuse intern work tasks with community karma tasks.
- **Why this priority:** Naming/IA inconsistency in navigation.
- **Suggested improvement:** Use "Intern tasks" in all three places, via `PageHeader title="Intern tasks"` (also fixes the missing `h1`, DS-03).

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TASKS-02 · Review dialog shows two competing primary buttons; disabled Save has no explanation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** When status is COMPLETED and unverified, the footer shows a solid green "Verify & Award Karma" and a solid blue "Save Review" side by side (`review-task-dialog.tsx:250-293`). "Save Review" is silently disabled when status is IN_PROGRESS/ON_HOLD and the remark is empty (`:274-281`). Both use raw `text-white` on `bg-success`/`bg-brand-blue` (`:259`, `:284`).
- **Evidence:** Code above.
- **User impact:** Reviewers don't know whether "Save Review" on a completed task also awards karma (it doesn't); a disabled button with no hint stalls the flow.
- **Why this priority:** Confusing primary workflow step.
- **Suggested improvement:** When COMPLETED + unverified, make "Verify & award karma" the only primary and demote "Save without verifying" to `variant="ghost"`. Mark Remark as required (`*`) for IN_PROGRESS/ON_HOLD and show inline `FormMessage` "A remark is required when sending a task back".

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TASKS-03 · Delete confirmation is a hand-rolled dialog that doesn't name the task
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** The delete dialog lives inside `ReviewTaskDialog` (`review-task-dialog.tsx:300-340`, fed by `deleteTarget` from the page, `admin-tasks-client.tsx:757-764`) and says "Are you sure you want to delete this task?" without the title or assignee. The page already uses `ConfirmDialog` for revoke-karma (`:767-780`).
- **Evidence:** Code above.
- **User impact:** Admins can't double-check what they are deleting; two confirmation styles on one page.
- **Why this priority:** Destructive-action clarity and consistency.
- **Suggested improvement:** Use `ConfirmDialog variant="destructive" title="Delete task?" description={\`"${task.title}" assigned to ${task.assigned_to_name} will be deleted permanently.\`}` in the page, and remove the delete props from `ReviewTaskDialog`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TASKS-04 · Row action icons: `title` only, unclear review icon, mixed sizes
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Review / Edit / Delete are icon buttons with `title` and no `aria-label` (`admin-tasks-client.tsx:368-402`); Review uses `MessageSquareDot` (reads as "comment"), is `size="icon" … size-8` while the others are `size="icon-sm"`.
- **Evidence:** Code above.
- **User impact:** No accessible names on touch/keyboard; review action is not discoverable.
- **Why this priority:** Inconsistent controls on every row.
- **Suggested improvement:** `RowActionButton` with labels "Review task", "Edit task", "Delete task"; use `ClipboardCheck` for review.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TASKS-05 · Form labels not associated; validation only via toasts
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Most `Label`s in the Assign/Edit/Review dialogs have no `htmlFor` (e.g. `assign-task-dialog.tsx:245`, `:323`, `:370`, `:396`, `:433`; `edit-task-dialog.tsx:65`, `:81`, `:122-173`; `review-task-dialog.tsx:153`, `:200`, `:221`). Create validation is a single toast "Please fill in all required fields." (`admin-tasks-client.tsx:412-421`) and hashtag errors are toasts (`:427-429`) (DS-15). The assignee picker is the same mouse-only custom list as Onboard (`assign-task-dialog.tsx:278-300`, see MGT-INT-07).
- **Evidence:** Code above.
- **User impact:** Users aren't told which field is missing; screen readers announce unlabeled fields; keyboard users struggle to pick an assignee.
- **Why this priority:** Form friction on the page's main create flow.
- **Suggested improvement:** Move the dialogs to `react-hook-form` + `FormField`/`FormMessage` (as Mentor verify does), add `htmlFor`/`id`, swap the assignee list for the shared `Combobox`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TASKS-06 · Search box resizes on focus and truncates its placeholder
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Desktop/Tablet · Admin / Intern Lead |

- **Current problem:** `md:w-48 focus-within:md:w-80 transition-all` (`admin-tasks-client.tsx:583`) with placeholder "Search title, status, category, intern..." (`:586`), which doesn't fit 192 px. Input has no label (DS-15).
- **Evidence:** Code above.
- **User impact:** Layout shift pushes the team filter on focus; hint text is cut off before focusing.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Fixed `md:w-80`, `aria-label="Search tasks"`, placeholder "Search tasks".

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TASKS-07 · Result count disappears with one page; double loading spinner
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Pagination (incl. "Showing x to y out of N") renders only when `totalPages > 1` (`:679`); while loading, the page shows its own 40vh `Spinner` (`:624-627`) instead of the `Table`'s loader, unlike sibling pages (DS-11).
- **Evidence:** Code above.
- **User impact:** No task count for small cohorts; loading looks different from the other intern pages.
- **Why this priority:** Minor inconsistency.
- **Suggested improvement:** Always render the count; let `Table` handle `isLoading`.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

### MGT-INT-TASKS-08 · Status/complexity chips: Badge copies on `div`, low-contrast tints
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin / Intern Lead |

- **Current problem:** Chips are `div`s with copied Badge classes incl. `focus:ring-2` (`:296-300`, `:311-323`); colours `text-warning`/`text-success`/`text-brand-blue` on 5–10 % tints (`getComplexityColor`, [intern-helpers.ts:248-261](../../src/features/intern/utils/intern-helpers.ts)) (DS-05). Category suggestions come only from tasks on the current page (`:188-194`).
- **Evidence:** Code above.
- **User impact:** Hard-to-read chips; category autocomplete misses most existing values.
- **Why this priority:** Cosmetic / minor.
- **Suggested improvement:** `Badge` with `warning`/`success` variants that meet 4.5:1; fetch categories from the API or a distinct list.

_No screenshot: page requires the Admin or Intern Lead role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-INT-TASKS-B1 · Task list API errors render as an empty table
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Make `useManageTasks` fail.
- **Expected:** Error state with retry.
- **Actual:** Only `data`/`isLoading` are read (`admin-tasks-client.tsx:176`); no error boundary, so `Table` shows "No data to display" (DS-11).

### MGT-INT-TASKS-B2 · Assignee picker capped at 1,000 interns and excludes Intern Leads
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Open "Assign New Task" in a cohort with >1,000 enrolled interns, or try to assign to an Intern Lead.
- **Expected:** Any assignable intern can be found.
- **Actual:** Assignees come from `useManageInternsList({ page: 1, perPage: 1000 })` and `!item.is_lead` (`:147-154`), filtered client-side. Interns beyond the first page, and all leads, cannot be selected. Excluding leads may be intentional; the cap is silent either way.

_Backend observations_ (not investigated, not fixed): search covers title/status/category/assignee but sort only `created_at`/`status` (`:180`, `:204`).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 7 columns with `min-w-[150px]`/`min-w-[200px]`/`w-28…` widths (`:205-241`) fit. |
| Tablet 768×1024 | Table total min width ≈ 1,000 px → horizontal scroll with hidden scrollbar (DS-01, DS-14). Title/assignee truncated at 150/200 px with `title` tooltip only. |
| Mobile 390×844 | Search full width; table scroll only; icon actions `size-8` (32 px, DS-09). Dialogs use `max-h-[60vh]` inner scroll — OK. |

Recommended: card layout under `md` (title + status chip; assignee · deadline · complexity) with a ⋯ menu.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-INT-TASKS-01 | No `h1` | `admin-tasks-client.tsx:560` | Medium | `PageHeader` |
| MGT-INT-TASKS-04 | Icon buttons named only by `title` | `:368-402` | Medium | `RowActionButton` |
| MGT-INT-TASKS-05 | Unassociated labels; toast-only errors; mouse-only assignee list | dialogs listed above | Medium | RHF + `FormMessage`, `Combobox` |
| — | Sort header not keyboard-operable | `:646-653` | Medium | See MGT-INT-04 |
| MGT-INT-TASKS-08 | Low-contrast chips | DS-05 | Low | Accessible variants |

## 7. Redesign recommendations

Not required. Fold into the shared intern-area layout (sub-nav, `PageHeader`, `TableTop`, `RowActionButton`, `ConfirmDialog`) proposed in MGT-INT-02.

## 8. Final page assessment

- **Overall quality:** 3/5 — solid logic (revoke-karma guard, verify ordering), weaker form a11y and decision clarity.
- **Most important problems:** MGT-INT-TASKS-02, MGT-INT-TASKS-05, MGT-INT-TASKS-03, MGT-INT-TASKS-01.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals, real data volumes (cohort size vs 1,000 cap), behaviour of API errors, hashtag validation messages in practice — not browser-tested.
