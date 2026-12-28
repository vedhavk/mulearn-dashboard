# Task Verification

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/tasks/task-verification` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/tasks/task-verification/page.tsx) · [task-verification-view.tsx](../../src/features/tasks/components/task-verification/task-verification-view.tsx) · [task-verification-table.tsx](../../src/features/tasks/components/task-verification/task-verification-table.tsx) · [task-review-dialog.tsx](../../src/features/tasks/components/task-verification/task-review-dialog.tsx) |
| Purpose | Review tasks submitted by mentors and companies: approve, request changes, or reject, by status tab. |
| Roles with access | Admin only: `ADMIN_ROLES` ([route-access.ts:187](../../src/lib/auth/route-access.ts)), `requireRole(ADMIN_ROLES)` ([page.tsx:13](../../src/app/(dashboard)/dashboard/management/tasks/task-verification/page.tsx)). Linked from two hubs: Task Hub and Verification Portal ([management-sections.ts:117-124,161-167](../../src/lib/management-sections.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + submitter filter, status tabs, toolbar, table, row actions with tooltips, pagination, review dialog (approve / request changes / reject). |

## 2. Current UI analysis

- **Overall:** The best-built page of the Task module: real `h1`, labelled icon actions with tooltips, `Form`/`FormMessage` in the review dialog, required reasons, token status colours. Its main problems are a client-side submitter filter that breaks pagination and an action column that is dead weight outside the Pending tab.
- **Layout & hierarchy:** `h1` "Task Verification" + subtitle, submitter `Select` on the right ([task-verification-view.tsx:23-53](../../src/features/tasks/components/task-verification/task-verification-view.tsx)); four status tabs; per-tab toolbar + table.
- **Typography & spacing:** Ad-hoc `h1 text-2xl font-bold tracking-tight` ([task-verification-view.tsx:25](../../src/features/tasks/components/task-verification/task-verification-view.tsx)) — same look as `PageHeader` but not using it (DS-03).
- **Navigation:** No back link/breadcrumb; reachable from two hubs, so "back" is ambiguous (MGT-TASKS-02).
- **Component consistency:** Filter sits in the page header while search/rows/export sit in the table toolbar — two filter areas for one table.
- **Usability:** Approve dialog shows the task summary before publishing (good). Description is rendered as raw text although tasks are written in markdown (VER-04).

## 3. UI/UX issues (Category A)

### MGT-TASKS-VER-01 · Action column is useless outside the Pending tab, and its tooltips never show
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** On Approved / Changes requested / Rejected tabs every row still renders three action buttons, all `disabled` ([task-verification-table.tsx:177,189,214,235](../../src/features/tasks/components/task-verification/task-verification-table.tsx)). The explanatory tooltip "Already reviewed: …" ([task-verification-table.tsx:196-198](../../src/features/tasks/components/task-verification/task-verification-table.tsx)) is attached to a disabled button; `TabsTrigger`/`Button` disabled styles use `disabled:pointer-events-none`, so hover never reaches the tooltip trigger.
- **Evidence:** cited lines; shadcn `Button` disabled classes.
- **User impact:** A column of greyed-out icons with no explanation; wasted width on mobile.
- **Why this priority:** Visible confusion on three of four tabs.
- **Suggested improvement:** Render the Action column only when `status === "pending"` (pass `action={status === "pending"}` to `THead` and omit `customActionRender`). On other tabs show "Reviewed by / on" and the reason instead.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-VER-02 · Status column duplicates the tab; Pending and Changes requested share one colour
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Each tab is one status, yet every row shows a Status badge ([task-verification-table.tsx:46,250-258](../../src/features/tasks/components/task-verification/task-verification-table.tsx)). `pending` and `changes_requested` both use `text-warning bg-warning/10` ([task-verification-table.tsx:27-30](../../src/features/tasks/components/task-verification/task-verification-table.tsx)) — warning text on a 10% tint is the low-contrast pattern in DS-05.
- **Evidence:** cited lines.
- **User impact:** Redundant column; low-contrast chips.
- **Why this priority:** Density/cosmetic.
- **Suggested improvement:** Drop the Status column (the tab says it); put the count in each tab label instead ("Pending (12)").

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-VER-03 · The queue shows too little to triage; reviewer must open each row
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Columns are Title, Hashtag, Karma, Submitter, Role, Status ([task-verification-table.tsx:40-47](../../src/features/tasks/components/task-verification/task-verification-table.tsx)) — no submitted date, no interest group, no type. The only way to see the description is to click Approve/Request changes/Reject; there is no neutral "View" action, and rows are not clickable.
- **Evidence:** cited lines; review dialog content [task-review-dialog.tsx:126-174](../../src/features/tasks/components/task-verification/task-review-dialog.tsx).
- **User impact:** Reviewers open an "Approve" dialog just to read a task, or can't prioritise oldest-first.
- **Why this priority:** Primary-workflow friction on a queue page.
- **Suggested improvement:** Columns: Title (+hashtag sub-line), Interest group, Karma, Submitter (+Mentor/Company chip), Submitted (relative, sortable, default oldest first). Make the title a button that opens a read-only review drawer with the three actions in its footer.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-VER-04 · Review dialog shows raw markdown and omits key config
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Description is printed with `whitespace-pre-wrap` ([task-review-dialog.tsx:137-139](../../src/features/tasks/components/task-verification/task-review-dialog.tsx)) though tasks are authored with `MarkdownEditor` ([task-form.tsx:465](../../src/features/tasks/components/task-form.tsx)), so reviewers see `**`, `#`, links as text. Only Karma, Type, IG and Requested By are shown ([task-review-dialog.tsx:142-173](../../src/features/tasks/components/task-verification/task-review-dialog.tsx)) — not level, usage count, bonus or event.
- **Evidence:** cited lines.
- **User impact:** Approving "and publishing" a task the reviewer cannot see as learners will.
- **Why this priority:** Primary decision is made on incomplete/raw info.
- **Suggested improvement:** Render the description with the project's markdown renderer (the one used on the public task page); add a compact definition list for level, usage count, bonus and event if the API returns them.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-VER-05 · Submitter filter lives apart from the table toolbar
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** The submitter `Select` is in the page header ([task-verification-view.tsx:33-52](../../src/features/tasks/components/task-verification/task-verification-view.tsx)), above the tabs, while search/rows/export are inside each tab's `TableTop` ([task-verification-table.tsx:148-165](../../src/features/tasks/components/task-verification/task-verification-table.tsx)). The Select has no label; its placeholder "Filter by Submitter..." never shows because the value defaults to "all".
- **Evidence:** cited lines.
- **User impact:** Filters are split across two places; the control's purpose is only inferable from "All Submitters".
- **Why this priority:** Cosmetic/organisation.
- **Suggested improvement:** Move the Select into the toolbar next to search with `aria-label="Submitter"`; or replace it with a segmented control "All · Mentors · Companies".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-TASKS-VER-B1 · "Mentors only"/"Companies only" filter runs on the current page only, and can hide pagination
- **Status:** Source-verified · **Priority:** High
- **Steps to reproduce:** 1. Open Pending with "Companies Only". 2. Suppose the first server page (10 rows) contains only mentor tasks while page 2 has company tasks.
- **Expected:** The server returns company tasks, with correct counts and pages.
- **Actual:** The filter is applied client-side to the already-paginated rows ([task-verification-table.tsx:91-95](../../src/features/tasks/components/task-verification/task-verification-table.tsx)); `source` is not sent to `usePendingTasks` ([task-verification-table.tsx:68-74](../../src/features/tasks/components/task-verification/task-verification-table.tsx)). Page 1 shows "No data to display", and because Table hides its pagination child when there are no rows ([Table.tsx:305-311](../../src/components/dashboard/table/Table.tsx)), there is no way to reach page 2. Counts and "Sl.no" also refer to the unfiltered set; Export CSV exports only the filtered current page.

### MGT-TASKS-VER-B2 · Changing sort keeps the current page
- **Status:** Source-verified · **Priority:** Low
- **Steps to reproduce:** 1. Go to page 3. 2. Click a column's sort button.
- **Expected:** Jump to page 1 of the new order (as Tasks List does, [tasks-view.tsx:154-157](../../src/features/tasks/components/tasks-view.tsx)).
- **Actual:** `handleSort` only updates `sort` ([task-verification-table.tsx:81-89](../../src/features/tasks/components/task-verification/task-verification-table.tsx)); the user lands mid-list in the new ordering.

_Backend observations_ (not investigated, not fixed): Mentor vs Company is inferred client-side from whether `company_name` is non-empty ([task-verification-table.tsx:49-50](../../src/features/tasks/components/task-verification/task-verification-table.tsx)); a server-side `source` filter would be needed to fix B1.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 8 columns incl. Sl.no and Action; fine. |
| Tablet 768×1024 | Header stacks filter beside title (`sm:flex-row`); fine. |
| Mobile 390×844 | Four non-wrapping tab triggers ("Changes requested" is `whitespace-nowrap`) in a `w-fit` `TabsList` ([tabs.tsx:29](../../src/components/ui/tabs.tsx), [task-verification-view.tsx:60-85](../../src/features/tasks/components/task-verification/task-verification-view.tsx)) likely exceed ~358px of content width — Needs further verification. Table scrolls horizontally (DS-14). Review dialog has `max-h-[90vh]` with an inner scroll ([task-review-dialog.tsx:114,127](../../src/features/tasks/components/task-verification/task-review-dialog.tsx)) — good; its `grid-cols-2` meta grid is fine for short values. |

Recommended: make the TabsList `w-full overflow-x-auto` or shorten to "Changes".

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-TASKS-VER-01 | Tooltip explanation on disabled buttons is unreachable | [task-verification-table.tsx:180-200](../../src/features/tasks/components/task-verification/task-verification-table.tsx) | Medium | Hide actions off-Pending |
| MGT-TASKS-VER-05 | Submitter Select unlabeled | [task-verification-view.tsx:40](../../src/features/tasks/components/task-verification/task-verification-view.tsx) | Low | `aria-label="Submitter"` |
| MGT-TASKS-VER-02 | Warning-on-tint status chips (DS-05) | [task-verification-table.tsx:27-30](../../src/features/tasks/components/task-verification/task-verification-table.tsx) | Low | Drop column / AA tokens |
| — | Sort buttons unnamed / no `aria-sort` | [Thead.tsx:43-51](../../src/components/dashboard/table/Thead.tsx) | Medium | See MGT-TASKS-LIST-05 |
| — | Good: icon actions have `aria-label`s and the reason field uses `FormMessage` | [task-verification-table.tsx:190,215,235](../../src/features/tasks/components/task-verification/task-verification-table.tsx), [task-review-dialog.tsx:183-201](../../src/features/tasks/components/task-verification/task-review-dialog.tsx) | — | Keep |

## 7. Redesign recommendations

Not a full redesign; turn the table into a review queue (VER-01, -03, -04):

```text
Task verification
[ Pending (12) ] Approved  Changes  Rejected     Search… [All|Mentors|Companies]
┌──────────────────────────────┬──────────┬───────┬───────────────┬──────────┐
│ Build a REST API  (View)     │ Web Dev  │ 50    │ Ann · Mentor  │ 3d ago   │ ✓ ✎ ✕
│ #api-task                    │          │       │               │          │
└──────────────────────────────┴──────────┴───────┴───────────────┴──────────┘
(View) → side Sheet: rendered markdown description, full config,
         footer [Reject] [Request changes] [Approve & publish]
```

## 8. Final page assessment

- **Overall quality:** 3.5/5 — accessible actions and good dialog forms; the submitter filter is broken across pages and the queue lacks triage info.
- **Most important problems:** MGT-TASKS-VER-B1, MGT-TASKS-VER-03, MGT-TASKS-VER-04, MGT-TASKS-VER-01.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals (tab overflow at 390px), real data volumes, behaviour of API errors (list errors are toast-only via `useTaskQueryErrorToast` and fall back to "No data to display"), whether the API supports a source filter (not browser-tested; page needs Admin role).
