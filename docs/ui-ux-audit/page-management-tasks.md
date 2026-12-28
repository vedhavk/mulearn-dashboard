# Task Hub

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/tasks` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx) · cards from `TASK_ITEMS` in [management-sections.ts](../../src/lib/management-sections.ts) |
| Purpose | Landing grid that links to the five task-admin pages (list, create, types, bulk import, verification). |
| Roles with access | Admin only: `ADMIN_ROLES` in [route-access.ts:175](../../src/lib/auth/route-access.ts) and `requireRole(ADMIN_ROLES)` in [page.tsx:16](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx). Reached from the "Task Hub" card on `/dashboard/management` ([management-items.ts:73-80](../../src/lib/management-items.ts)); no sidebar entry. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Back link, header, card grid; hub-vs-tabs structure of the whole Task module; way back from each sub-page. |

## 2. Current UI analysis

- **Overall:** A tidy, simple card grid, but it is a pure "click-through" page: it shows no data (no task counts, no pending-verification count), so every visit costs an extra click before any real work.
- **Layout & hierarchy:** "Back to Management" link, `h1` "Task Hub" plus subtitle, then a 1/2/3-column grid of five cards ([page.tsx:19-81](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)). Five cards in a 3-column grid leave a ragged last row of two.
- **Typography & spacing:** Ad-hoc `text-3xl` `h1` ([page.tsx:30](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)) instead of `PageHeader` (`text-2xl`); the sub-pages use `text-2xl`, so the title shrinks as you go one level deeper (see DS-03).
- **Navigation:** Has a back link (good). Its sub-pages mostly have none (see MGT-TASKS-02). Two of its five cards duplicate buttons already on the Tasks List page.
- **Component consistency:** Same card markup is copy-pasted in `system/page.tsx`, `community/page.tsx`, `organizations/page.tsx`, etc. rather than a shared component. The sibling Achievements module has the same hub-plus-orphan-pages structure (its code comment at [management-sections.ts:171-172](../../src/lib/management-sections.ts) claims a tabbed hub, but it ships a card grid, see [MGT-ACH-01](page-management-manage-achievements.md)); both modules would benefit from the same tab shell.
- **Usability:** Card copy is inaccurate in places (MGT-TASKS-03).

## 3. UI/UX issues (Category A)

### MGT-TASKS-01 · Hub adds a needless click; a tabbed Task module would be faster
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `/dashboard/management/tasks` renders only five link cards ([page.tsx:41-79](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)). Getting to the task list takes Management → Task Hub → Tasks List (3 clicks). Two of the five cards ("Task Create", "Tasks Bulk Import") are already header buttons on the Tasks List page ([tasks-view.tsx:212-230](../../src/features/tasks/components/tasks-view.tsx)). "Task Verification" is also a card in the Verification Portal ([management-sections.ts:117-124](../../src/lib/management-sections.ts)).
- **Evidence:** `TASK_ITEMS` ([management-sections.ts:127-168](../../src/lib/management-sections.ts)); the Achievements module has the same problem (MGT-ACH-01).
- **User impact:** Admins pay an extra page load and click on every visit to a page that holds no information; the module also behaves differently from Achievements next to it.
- **Why this priority:** Workflow friction on a frequently used admin path, not a blocker.
- **Suggested improvement:** Make `/dashboard/management/tasks` render the task list directly with a shared sub-nav of route-backed tabs: `Tasks | Task types | Verification`. Keep "Create task" and "Bulk import" as header buttons on the Tasks tab (they already exist). Redirect `/tasks/list` to `/tasks`. See section 7.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-02 · Sub-pages have no way back to the hub
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** The hub has "Back to Management" ([page.tsx:22-29](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)), but `list`, `task-type` and `task-verification` render no back link or breadcrumb at all ([tasks-view.tsx:201-232](../../src/features/tasks/components/tasks-view.tsx), [task-type-view.tsx:212-232](../../src/features/tasks/components/task-type/task-type-view.tsx), [task-verification-view.tsx:22-53](../../src/features/tasks/components/task-verification/task-verification-view.tsx)). `create` has only a form-footer "Cancel", and `bulk-import` a footer "Back to Tasks" button, both going to the hub, not the list. The hub is not in the sidebar, so the only routes back are the browser back button or Management → Task Hub again.
- **Evidence:** No `Breadcrumb` usage anywhere in `src/features/tasks`; the dashboard layout has no global breadcrumb.
- **User impact:** Admins lose their place in a 3-level hierarchy, especially on mobile where the sidebar is collapsed.
- **Why this priority:** Navigation friction across five pages.
- **Suggested improvement:** If the hub stays, add the same `ChevronLeft` "Back to Task Hub" link (or a `Management / Task Hub / <page>` breadcrumb) above every sub-page `h1`. If MGT-TASKS-01 is done, the shared tab bar replaces it.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-03 · Card and header copy is wrong or tautological
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** "Task Create — Verify and create tasks based on interest groups" (nothing is verified there) ([management-sections.ts:137-139](../../src/lib/management-sections.ts)); "Task Type — Manage Task Types." ([management-sections.ts:145-146](../../src/lib/management-sections.ts)); "Tasks Bulk Import — Bulk-import tasks via CSV" but the page only accepts `.xlsx` ([task-bulk-import-view.tsx:57,79](../../src/features/tasks/components/task-bulk-import-view.tsx)); the subtitle promises "templates" and "csv uploads" ([page.tsx:32](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)). Card titles ("Tasks List", "Task Create") don't match the page titles ("Tasks", "Create Task").
- **Evidence:** cited lines.
- **User impact:** Wrong expectations (wrong file type prepared, looking for a templates page).
- **Why this priority:** Copy only.
- **Suggested improvement:** Titles = page titles ("Tasks", "Create task", "Task types", "Bulk import", "Task verification"); descriptions: "Create a task for an interest group", "Rename and add task types", "Import many tasks from an Excel (.xlsx) template". Subtitle: "Create, import, type and verify tasks."

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-04 · Cards carry no status information
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Cards are static icon + text ([page.tsx:47-75](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)); the one card that needs attention (Task Verification, with pending items) looks the same as "Task Type".
- **Evidence:** No query on the page.
- **User impact:** An admin cannot see from the hub whether anything is waiting for review.
- **Why this priority:** Missed opportunity, not a defect.
- **Suggested improvement:** If the hub is kept, show a count badge (e.g. "12 pending") on Task Verification using the existing `usePendingTasks({ approval_status: "pending", perPage: 1 })` total.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-05 · Ad-hoc header and hover motion
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Desktop · Admin |

- **Current problem:** `h1` is `text-3xl font-bold tracking-tight` ([page.tsx:30](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx)) instead of `PageHeader`, larger than every sub-page title (DS-03). Cards lift and scale on hover (`hover:-translate-y-0.5`, icon `group-hover:scale-105`, arrow `translate-x`) with no reduced-motion guard ([page.tsx:44,50,69](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx); DS-02).
- **Evidence:** cited lines.
- **User impact:** Inconsistent hierarchy; gratuitous motion.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use `PageHeader title="Task Hub" description=…`; add `motion-safe:` to the hover transforms.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): none; the page makes no API calls.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 3-column grid; 5 cards leave a 2-card last row. Fine. |
| Tablet 768×1024 | 2 columns (`sm:grid-cols-2`); fine. |
| Mobile 390×844 | 1 column; five tall cards push "Task Verification" below the fold. Back link is a 20px-tall text link (DS-09). |

Recommended: replace the grid with the tabbed module (MGT-TASKS-01), which removes the problem.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-TASKS-05 | Hover motion with no `prefers-reduced-motion` handling | [page.tsx:44](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx), DS-02 | Low | `motion-safe:` prefixes |
| — | Card titles are `<p>` inside links, so the five destinations are not reachable by heading navigation | [page.tsx:57](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx) | Low | Use `<h2 className="text-sm font-semibold">` |
| — | Back link touch target ~20px tall | [page.tsx:22-29](../../src/app/(dashboard)/dashboard/management/tasks/page.tsx), DS-09 | Low | `py-2` / `min-h-11` on mobile |

## 7. Redesign recommendations

The hub is not broken, but the module structure is the main problem. Proposed IA:

- `/dashboard/management/tasks` → Tasks list (default tab)
- `/dashboard/management/tasks/task-type` → Task types tab
- `/dashboard/management/tasks/task-verification` → Verification tab
- `/create`, `/bulk-import` stay as full pages, launched from the Tasks tab header, each with "← Tasks" back link.

```text
Management / Tasks
┌──────────────────────────────────────────────────────────────┐
│ Tasks                                   [Bulk import] [+ Create task] │
│ Create, import, type and verify tasks.                        │
│ ─────────────────────────────────────────────────────────── │
│ [ Tasks ]  Task types   Verification (12)                     │
├──────────────────────────────────────────────────────────────┤
│ (tab content: list / types / verification queue)              │
└──────────────────────────────────────────────────────────────┘
```

Components: a `layout.tsx` under `tasks/` rendering `PageHeader` + a `<nav aria-label="Task sections">` of `Link`s styled like `TabsList` (route-backed, so deep links and the back button work). Fixes MGT-TASKS-01, -02, -04.

## 8. Final page assessment

- **Overall quality:** 3/5 — clean and consistent with sibling hubs, but it is an empty extra step and its sub-pages can't get back to it.
- **Most important problems:** MGT-TASKS-01, MGT-TASKS-02.
- **Redesign priority:** Medium (merge into a tabbed module).
- **Unverified areas:** rendered visuals, real data volumes, behaviour of API errors (not browser-tested; page needs Admin role).
