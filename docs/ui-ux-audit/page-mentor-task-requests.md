# Mentor › Task Requests ("My Tasks")

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/mentor/task-requests` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/mentor/task-requests/page.tsx) · [task-requests-page.tsx](../../src/features/mentor/task-requests/components/task-requests-page.tsx) (list, submit/edit dialog, delete dialog) · [use-mentor-tasks.ts](../../src/features/mentor/tasks/hooks/use-mentor-tasks.ts) · [Table.tsx](../../src/components/dashboard/table/Table.tsx) |
| Purpose | Mentors propose new tasks (title, hashtag, IG, karma, type, level, usage count, description) for admin approval, then track them as Pending / Approved / Rejected. |
| Roles with access | `ROLES.MENTOR` (prefix rule). Sidebar row "Task Requests" is **locked** until the application is approved ([nav-config.ts:393-400](../../src/lib/nav-config.ts)); the page itself has no gate. |
| Roles tested in browser | Mentor (unverified) at desktop, tablet, mobile; other roles redirected. |
| Sections inspected | Header, Submit Task dialog (opened, IG select opened, not submitted), status tabs, empty state, row actions / rejection reason / row click (source). |

## 2. Current UI analysis

- **Overall:** The clearest of the four mentor pages (it has a subtitle and a dashed-border empty card), but it has the same ungated-page problem as Sessions, and a naming problem: the page is called three different things.
- **Layout & hierarchy:** h1 "My Tasks" + "Submit and track tasks you've requested for admin approval." with "Submit Task" on the right → tabs (All Tasks · Pending · Approved · Rejected) → table or empty card.
- **Typography & spacing:** Consistent. On mobile the subtitle wraps under the CTA.
- **Navigation:** Sidebar "Task Requests" (locked), tab title "Task Requests | μLearn", page h1 "My Tasks".
- **Component consistency:** Uses `StateDisplay variant="no-tasks"` with custom copy (good) and the legacy shared `Table`. Four parallel queries, one per tab, like Opportunities.
- **Usability:** Row click opens a detail dialog, but the rows are mouse-only. The rejection reason is truncated and only readable on hover.

![Task Requests at 1440px](assets/mentor-task-requests/mentor-desktop.png)

## 3. UI/UX issues (Category A)

### MENT-TR-01 · Ungated page with an active "Submit Task"; the blocker is only inside the dialog and points to the wrong fix
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** The nav row is locked, but the page renders fully and "Submit Task" opens the form. The dialog then shows a yellow banner, "You must be assigned to an Interest Group before submitting tasks. Contact your admin to get assigned." ([task-requests-page.tsx:242](../../src/features/mentor/task-requests/components/task-requests-page.tsx)), above an otherwise editable form. The IG select shows "No results found", Type and Level are empty, and Submit is disabled. For a mentor whose application is still pending, the real next step is the application, not contacting an admin.
- **Evidence:** [mentor-desktop-submit-dialog.png](assets/mentor-task-requests/mentor-desktop-submit-dialog.png) (browser probe: IG options = 0).
- **User impact:** The mentor fills a form they can't submit and is sent to admins for something that is already in review.
- **Why this priority:** Confusing permission state on the primary action.
- **Suggested improvement:** Gate the page ([page-mentor.md §7](page-mentor.md#7-redesign-recommendations)). In the dialog, show state-aware copy from `MentorAccessNotice` and don't render the form when no IG is available.

### MENT-TR-02 · One page, three names
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor |

- **Current problem:** Sidebar "Task Requests", document title "Task Requests | μLearn", h1 "My Tasks" ([task-requests-page.tsx:746](../../src/features/mentor/task-requests/components/task-requests-page.tsx)), tab "All Tasks", button "Submit Task", dialog "Submit New Task", empty state "No task requests found".
- **Evidence:** Results JSON `title: "Task Requests | μLearn"`, `headings: ["H1:My Tasks", …]`. Screenshot above.
- **User impact:** "Task Requests" sounds like requests *from* learners to review, while "My Tasks" sounds like tasks to *do*. The page is actually "tasks I proposed".
- **Why this priority:** Navigation and wayfinding inconsistency.
- **Suggested improvement:** Name it "Proposed tasks" everywhere (nav, title, h1), with the button "Propose a task" and the empty state "You haven't proposed any tasks yet."

### MENT-TR-03 · Failed requests render as "No task requests found"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor (unverified) |

- **Current problem:** All four `useMentorTasks` queries are read for `data`/`isLoading` only ([task-requests-page.tsx:727-736](../../src/features/mentor/task-requests/components/task-requests-page.tsx)). All return 403, and the page says "There are currently no task requests in this status category." (DS-19).
- **Evidence:** Results JSON `fails: 403 /mentor/tasks/?…`, screenshot above.
- **User impact:** Errors look like an empty history.
- **Why this priority:** Misleading state.
- **Suggested improvement:** Gate on 403, use `QueryErrorState` on other errors, and fetch with one query driven by the active tab.

### MENT-TR-04 · Edit/Delete icon buttons have no accessible name
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Mentor |

- **Current problem:** `Edit2` and `Trash2` `size="icon"` buttons carry only a tooltip ([task-requests-page.tsx:673-707](../../src/features/mentor/task-requests/components/task-requests-page.tsx)).
- **Evidence:** Code above.
- **User impact:** Screen-reader users hear "button, button" on every pending row.
- **Why this priority:** Unnamed controls (critical a11y).
- **Suggested improvement:** `aria-label="Edit {task title}"` / `"Delete {task title}"`, or `RowActionButton`.

### MENT-TR-05 · Clickable rows aren't keyboard-operable
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Mentor |

- **Current problem:** `onRowClick` opens the task detail dialog ([task-requests-page.tsx:597-600](../../src/features/mentor/task-requests/components/task-requests-page.tsx)). The shared table attaches it as `<tr onClick>` with only `cursor-pointer` ([Table.tsx:170-175](../../src/components/dashboard/table/Table.tsx)): no `tabIndex`, no role, no key handler. This is the row-level version of DS-17.
- **Evidence:** Code above.
- **User impact:** Keyboard users can't open task details.
- **Why this priority:** Unreachable function for keyboard users, with a mouse workaround available.
- **Suggested improvement:** Make the title cell a `<button>` or link that opens the dialog, and keep row click as a mouse shortcut. Fix this once in `Table.tsx` for every `onRowClick` user.

### MENT-TR-06 · Rejection reason truncated to 140px; full text only on hover
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Mentor |

- **Current problem:** The reason renders as `<p class="max-w-[140px] truncate …">` inside a tooltip trigger ([task-requests-page.tsx:637-648](../../src/features/mentor/task-requests/components/task-requests-page.tsx)). A `<p>` isn't focusable, so keyboard and touch users can't open the tooltip.
- **Evidence:** Code above.
- **User impact:** Mentors can't read why their task was rejected, which is the one thing they need in order to fix and resubmit.
- **Why this priority:** Readability friction on a key piece of information.
- **Suggested improvement:** Show the full reason in the detail dialog and as a line under the title in the Rejected tab, with an "Edit & resubmit" button.

### MENT-TR-07 · Form fields use internal jargon (Karma Points, Usage Count, Level "None")
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Mentor |

- **Current problem:** "Karma Points" defaults to 100 and "Usage Count" to 1, with no help text explaining what either controls.
- **Evidence:** [mentor-desktop-submit-dialog.png](assets/mentor-task-requests/mentor-desktop-submit-dialog.png).
- **User impact:** Mentors guess values that admins will then correct.
- **Why this priority:** Copy and clarity.
- **Suggested improvement:** Add `FormDescription` lines: "Karma learners earn on completion (admin may adjust)" and "How many times one learner can complete this task".

## 4. Functional bugs (Category B)

### MENT-TR-B1 · Only the first server page of tasks is ever shown
- **Status:** Needs further verification · **Priority:** Medium
- **Steps to reproduce:** 1. As a mentor with more tasks than the API's default page size, open Task Requests.
- **Expected:** Pagination or infinite scroll.
- **Actual:** `useMentorTasks({})` passes no page params ([task-requests-page.tsx:727](../../src/features/mentor/task-requests/components/task-requests-page.tsx)), and the table is rendered with `page={1}` / `perPage={tasks.length}` and no pagination child (`:591-595`, `:710-711`). If the endpoint paginates, later tasks are unreachable. The Pending badge count is `pendingResult.data.length` (`:738`), so it is per page as well.

_Backend observations_ (not investigated, not fixed): `403 /mentor/tasks/?` (and `?approval_status=pending|approved|rejected`), `403 /task/list-task-type/`, `403 /task/level/`, `403 /mentor/tasks/ig-dropdown/`, `400 /mentor/status/`, `400 /company/profile/` (DS-23).

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine. |
| Tablet 768×1024 | Fine; full sidebar (DS-16). ![Task Requests at 768px](assets/mentor-task-requests/mentor-tablet.png) |
| Mobile 390×844 | Subtitle wraps beside the CTA into three short lines; tabs fit. A populated 5-column table + actions will need cards (DS-14). ![Task Requests at 390px](assets/mentor-task-requests/mentor-mobile.png) |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MENT-TR-04 | Unnamed Edit/Delete icon buttons | :673-707 | High | `aria-label` |
| MENT-TR-05 | `<tr onClick>` not keyboard-operable | Table.tsx:170-175 | Medium | Focusable title button |
| MENT-TR-06 | Tooltip on non-focusable `<p>` hides rejection reason | :637-648 | Medium | Show inline |
| MENT-TR-A1 | Dialog banner text is amber on pale yellow (DS-05 family); measured visually only | submit-dialog screenshot | Low | Use warning tokens with ≥4.5:1 |

## 7. Redesign recommendations

Gate with the shared locked panel ([page-mentor.md §7](page-mentor.md#7-redesign-recommendations)). For approved mentors, make the rejected → resubmit loop explicit:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Proposed tasks                                             [+ Propose a task] │
│ Tasks you suggest for your IGs. An admin approves them before learners see    │
│ them.                                                                         │
│ All 9 | Pending 2 | Approved 6 | Rejected 1                                   │
│ ┌──────────────────────────────────────────────────────────────────────────┐ │
│ │ ✕ Build a CLI todo app · Web Dev · 50 karma · Rejected 2 Jan              │ │
│ │   Reason: "Too similar to existing task #webdev-cli. Add a twist…"        │ │
│ │   [Edit & resubmit]                                                       │ │
│ └──────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 2.5/5. The best-structured mentor page, let down by the missing gate, three-way naming and unnamed or keyboard-unreachable actions.
- **Most important problems:** MENT-TR-01, MENT-TR-04, MENT-TR-02.
- **Redesign priority:** Low–Medium (fix in place, plus the shared gate).
- **Unverified areas:** Populated table, detail dialog, edit/delete flows, pagination behaviour of `/mentor/tasks/`.
