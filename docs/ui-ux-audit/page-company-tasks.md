# Company tasks

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/tasks` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/tasks/page.tsx) · [tasks-page.tsx](../../src/features/company-tasks/components/tasks-page.tsx) (422 lines) · [create-task-modal.tsx](../../src/features/company-tasks/components/create-task-modal.tsx) · [task-templates-list.tsx](../../src/features/company-tasks/components/task-templates-list.tsx) |
| Purpose | The company creates community tasks and tracks their admin approval (All / Pending / Changes requested / Approved / Rejected). It also has task templates. |
| Roles with access | Company actors (`CompanyAccessGate`). Sidebar "Task Management" under *Operations* ([nav-config.ts:417-423](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile. |
| Sections inspected | The error state (the only state reachable). Header, status tabs with counts, task cards and modals by source. |

## 2. Current UI analysis

- **Overall:** The same failure as [Mentors](page-company-mentors.md). The whole page becomes a red box, "Failed to load tasks." (:106-112), with **no h1 or headings** (automated: `h1: 0`). To build its tab counts it fires **six** requests on load: five `per_page=1` count queries (:43-66) plus the list (:69-84). All six fail with 400.
- **Layout & hierarchy:** The error early-returns before the header (:106 vs :167-171).
- **Typography & spacing:** The same red `h-48` box as Mentors.
- **Navigation:** The sidebar says "Task Management", the overview card "Task Management" and the tab title "Company Tasks | μLearn | μLearn" (DS-22).
- **Component consistency:** It duplicates the Mentors loading and error code almost verbatim (the skeleton at :87-104 is the same as mentors-page.tsx:53-70).
- **Usability:** Dead end. And by source, switching a status tab or page changes the query key, so `isLoading` becomes true again and the **entire page, header and tabs included, is replaced by the skeleton** (:87-104). The tabs flicker away on every click.

## 3. UI/UX issues (Category A)

### CO-TASKS-01 · The error replaces the entire page: no title, no reason, no action
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Company (unverified) |

- **Current problem:** `if (error) return <div>Failed to load tasks.</div>` (:106-112).
- **Evidence:** [company-desktop.png](assets/company-tasks/company-desktop.png) and [company-mobile.png](assets/company-tasks/company-mobile.png). results-company.json: `h1: 0`, 6 × `400 /api/v1/dashboard/company/tasks/…`.
- **User impact:** As CO-MENT-01: the page's purpose, reason and next step are all missing.
- **Why this priority:** Blocks the page, with a critical a11y loss.
- **Suggested improvement:** Always render the header and tabs. Show a locked `StateDisplay` for pending and a retryable error otherwise, inside the content area.

![Company tasks at 1440px: whole page replaced by "Failed to load tasks."](assets/company-tasks/company-desktop.png)

### CO-TASKS-02 · The whole page is swapped for a skeleton on every tab or page change
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company (verified) |

- **Current problem:** The list query key includes `statusFilter` and `page`. On change, `isLoading` is true (no cached data for the new key), and the component returns the full-page skeleton, header and tabs included (:69-104). This is the same family as the DS-NOTES "whole page swapped for spinner on refetch" pattern.
- **Evidence:** Source.
- **User impact:** The tabs the user just clicked disappear. That's disorienting and it loses focus for keyboard users.
- **Why this priority:** Workflow friction on the page's main control.
- **Suggested improvement:** Use `placeholderData: keepPreviousData` and render the skeleton only inside the list area.

### CO-TASKS-03 · Six requests to draw five tab counts
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed (network) · Source-verified | all · Company |

- **Current problem:** Five `per_page=1` queries exist only to read the pagination totals (:43-66).
- **Evidence:** The automated `fails` list (6 entries).
- **User impact:** Slower page and more load, plus 6 console errors when access is blocked.
- **Why this priority:** Performance hygiene.
- **Suggested improvement:** Ask the backend for a `counts` block in the list response, or fetch the counts only after the list succeeds.

### CO-TASKS-04 · Destructive styling and no retry
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company (unverified) |

- **Current problem:** Red box, red text, no `refetch` (:107-111). The same as CO-MENT-02/03.
- **Evidence:** Screenshot.
- **User impact:** An alarming tone and a dead end.
- **Why this priority:** A visible inconsistency.
- **Suggested improvement:** A neutral `StateDisplay` with retry.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): six `400 GET /api/v1/dashboard/company/tasks/?…` calls (approval_status = all, pending, changes_requested, approved, rejected, plus the list) for an unverified company.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Only the red box. |
| Tablet 768×1024 | Same ([company-tablet.png](assets/company-tasks/company-tablet.png)). |
| Mobile 390×844 | Same ([company-mobile.png](assets/company-tasks/company-mobile.png)). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-TASKS-A1 | No h1 and no headings in the error state. | results `h1: 0` | High | Always render the header. |
| CO-TASKS-A2 | The error isn't announced. | :107-111 | Medium | Live region or `StateDisplay`. |
| CO-TASKS-A3 | Focus is lost when the tabs unmount on change (CO-TASKS-02). | :87-104 | Medium | Keep the tabs mounted. |

## 7. Redesign recommendations

Not needed. Apply the shared company page shell ([company.md §7](page-company.md)) and keep previous data during tab changes. Merge the Mentors/Tasks duplicate state code into one shell.

## 8. Final page assessment

- **Overall quality:** 1/5 in the reachable state.
- **Most important problems:** CO-TASKS-01, CO-TASKS-02, CO-TASKS-A1.
- **Redesign priority:** Low (state handling).
- **Unverified areas:** The task list, create-task modal, templates and detail modal (they need a verified company).
