# Create Task

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/management/tasks/create` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/management/tasks/create/page.tsx) · [task-create-view.tsx](../../src/features/tasks/components/task-create-view.tsx) · [task-form.tsx](../../src/features/tasks/components/task-form.tsx) · [tasks.schema.ts](../../src/features/tasks/schemas/tasks.schema.ts) |
| Purpose | Full-page form to create a task (hashtag, title, karma, usage, channel, type, level, IG, org, Discord link, event, skills, flags, bonus, description). |
| Roles with access | Admin only: `ADMIN_ROLES` ([route-access.ts:181](../../src/lib/auth/route-access.ts)), `requireRole(ADMIN_ROLES)` ([page.tsx:13](../../src/app/(dashboard)/dashboard/management/tasks/create/page.tsx)). Reached from the Task Hub card "Task Create" and the "Create Task" button on Tasks List. |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, form grid, selects, multi-select, switches, bonus section, markdown description, actions, validation, success/cancel navigation. |

## 2. Current UI analysis

- **Overall:** A reasonably complete form with visible labels, `*` required markers, inline Zod errors and double-submit protection. Weak spots are grouping, a few unlabeled controls, and where the user lands afterwards.
- **Layout & hierarchy:** `max-w-4xl` centred card, title "Create Task" ([task-create-view.tsx:47-55](../../src/features/tasks/components/task-create-view.tsx)), then a flat 2-column grid of 12 fields + switches ([task-form.tsx:112-431](../../src/features/tasks/components/task-form.tsx)), bonus panel, full-width description, actions. No section headings: identity (hashtag/title), rewards (karma/bonus), and targeting (IG/level/org/channel/event) are interleaved.
- **Typography & spacing:** Consistent `space-y-2` fields, `gap-6` grid. Title is a `CardTitle` `<div>` — **no `h1`** (DS-03).
- **Navigation:** No back link; only the footer "Cancel", which goes to the hub, not the list (MGT-TASKS-02).
- **Component consistency:** Uses raw `<p className="text-sm text-destructive">` instead of the project's `Form`/`FormMessage` (DS-15); otherwise shadcn inputs/selects.
- **Usability:** The required Description is the last field, below the fold; "Type *" is required but sits mid-grid among optional selects.

## 3. UI/UX issues (Category A)

### MGT-TASKS-NEW-01 · Flat 15-field grid with no grouping; required fields scattered
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Desktop · Admin |

- **Current problem:** All fields share one `md:grid-cols-2` grid ([task-form.tsx:112](../../src/features/tasks/components/task-form.tsx)); required fields are Hashtag, Title, Karma, Usage Count, Type and Description ([tasks.schema.ts:40-65](../../src/features/tasks/schemas/tasks.schema.ts)), but Type is the 6th field and Description is last after the bonus panel ([task-form.tsx:202,459](../../src/features/tasks/components/task-form.tsx)). The three switches are a grid cell that visually pairs with "Skills" ([task-form.tsx:391-430](../../src/features/tasks/components/task-form.tsx)).
- **Evidence:** cited lines.
- **User impact:** Admins miss required fields and only discover them on submit.
- **Why this priority:** Primary-workflow friction, not a blocker.
- **Suggested improvement:** Three titled sections: **Basics** (Hashtag, Title, Type, Description), **Rewards** (Karma, Usage count, Variable karma, Bonus), **Targeting** (Interest group, Level, Organization, Channel, Event, Skills, Discord link), plus **Status** (Active) next to the submit button. Mark optional fields "(optional)" instead of starring required ones.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-NEW-02 · Event/hashtag coupling error appears on the wrong field
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Selecting an Event forces the Hashtag to start with `#evn`; the error is attached to Hashtag ([tasks.schema.ts:80-86](../../src/features/tasks/schemas/tasks.schema.ts)) and re-triggered when Event changes ([task-form.tsx:87-90](../../src/features/tasks/components/task-form.tsx)). Hashtag is the first field; Event is the 10th. No helper text explains the rule beforehand.
- **Evidence:** cited lines.
- **User impact:** A red error pops up at the top of the form after changing a field near the bottom; the cause is not obvious.
- **Why this priority:** Confusing validation on the primary task.
- **Suggested improvement:** Put Event directly under Hashtag; add helper text under Hashtag: "Event tasks must start with #evn". Optionally auto-prefix when an event is picked.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-NEW-03 · Skills and Description labels are not associated; errors not linked
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** `<Label>Skills</Label>` and `<Label>Description *</Label>` have no `htmlFor`, and `MultiSelect`/`MarkdownEditor` get no `id`/`aria-labelledby` ([task-form.tsx:373-387,460-471](../../src/features/tasks/components/task-form.tsx)). All error `<p>`s lack `id` + `aria-describedby`, and inputs lack `aria-invalid` ([task-form.tsx:117-119](../../src/features/tasks/components/task-form.tsx) etc.).
- **Evidence:** cited lines (DS-15).
- **User impact:** Screen readers announce an unnamed combobox and editor; errors are not read when focusing the field.
- **Why this priority:** a11y on a required primary input (Description).
- **Suggested improvement:** Migrate to `Form`/`FormField`/`FormLabel`/`FormControl`/`FormMessage`, which wires `id`, `aria-describedby` and `aria-invalid`; pass `aria-labelledby` into `MultiSelect` and `MarkdownEditor`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-NEW-04 · Defaults and placeholders contradict validation
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Admin |

- **Current problem:** Karma placeholder is "100" while the default value is 10 and minimum is 10 ([task-form.tsx:57,141](../../src/features/tasks/components/task-form.tsx), [tasks.schema.ts:55](../../src/features/tasks/schemas/tasks.schema.ts)); Hashtag defaults to a lone "#" which fails "Hashtag is required" ([task-form.tsx:55](../../src/features/tasks/components/task-form.tsx)). Usage count error copy "Mention the number of uses" ([tasks.schema.ts:60](../../src/features/tasks/schemas/tasks.schema.ts)) is unclear.
- **Evidence:** cited lines.
- **User impact:** Minor confusion.
- **Why this priority:** Copy.
- **Suggested improvement:** Helper texts: "Minimum 10", "How many times one learner can complete this task"; error "Enter at least 1".

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

### MGT-TASKS-NEW-05 · No `h1`, no back link
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Admin |

- **Current problem:** Title rendered as `CardTitle` (`<div>`) ([task-create-view.tsx:49-51](../../src/features/tasks/components/task-create-view.tsx), [card.tsx:31-37](../../src/components/ui/card.tsx)); no breadcrumb/back link — only Cancel at the very bottom of a long form.
- **Evidence:** cited lines (DS-03; MGT-TASKS-02).
- **User impact:** No heading landmark; leaving the page requires scrolling to the bottom or the browser back button.
- **Why this priority:** Navigation/a11y friction.
- **Suggested improvement:** "← Tasks" link (to `/tasks/list`) above a `PageHeader title="Create task"`.

_No screenshot: page requires the Admin role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### MGT-TASKS-NEW-B1 · After creating (or cancelling), the user lands on the hub, not the task list
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Tasks List → Create Task. 2. Submit a valid task (or press Cancel).
- **Expected:** Return to `/dashboard/management/tasks/list`, where the new task is visible.
- **Actual:** `router.push("/dashboard/management/tasks")` on success and on cancel ([task-create-view.tsx:41,61](../../src/features/tasks/components/task-create-view.tsx)) goes to the card hub; the user must click "Tasks List" again to see the result.

### MGT-TASKS-NEW-B2 · Disabling "Enable Bonus Karma" still submits the bonus
- **Status:** Source-verified · **Priority:** Medium
- **Steps to reproduce:** 1. Turn on "Enable Bonus Karma", enter 50 and a date. 2. Turn it off. 3. Create.
- **Expected:** Task has no bonus.
- **Actual:** The switch only hides the fields ([task-form.tsx:422-456](../../src/features/tasks/components/task-form.tsx)); `bonus_karma`/`bonus_time` are still sent ([task-create-view.tsx:31-34](../../src/features/tasks/components/task-create-view.tsx)).

_Backend observations_ (not investigated, not fixed): server-side validation errors (e.g. duplicate hashtag) arrive only as a toast via the mutation `onError` ([use-tasks.ts:93-98](../../src/features/tasks/hooks/use-tasks.ts)); they are not mapped onto fields.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | `max-w-4xl` centred; 2-column grid; fine apart from grouping. |
| Tablet 768×1024 | 2 columns from `md`; fine. |
| Mobile 390×844 | Single column; actions stack (`flex-col-reverse`, full width) ([task-form.tsx:480](../../src/features/tasks/components/task-form.tsx)) — good. Very long scroll with no section headings; `datetime-local` bonus input behaviour varies by browser (Needs further verification). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MGT-TASKS-NEW-03 | Skills/Description unlabeled; errors unlinked | [task-form.tsx:373,460](../../src/features/tasks/components/task-form.tsx) | Medium | `FormField` pattern |
| MGT-TASKS-NEW-05 | No `h1` | [task-create-view.tsx:49](../../src/features/tasks/components/task-create-view.tsx) | Medium | `PageHeader` |
| — | Required marked only by a visual `*` in label text | [task-form.tsx:115](../../src/features/tasks/components/task-form.tsx) | Low | `aria-required` on inputs, or "(optional)" convention |
| — | Switch touch targets small (DS-09) | [task-form.tsx:397](../../src/features/tasks/components/task-form.tsx) | Low | Make the whole row the label |

## 7. Redesign recommendations

Not a full redesign; regroup the form (NEW-01):

```text
← Tasks
Create task
┌ Basics ─────────────────────────────────────────┐
│ Hashtag*        Event (optional) [helper: #evn…] │
│ Title*          Type*                            │
│ Description* (markdown, full width)              │
├ Rewards ────────────────────────────────────────┤
│ Karma* (min 10)  Usage count*  [ ] Variable karma│
│ [ ] Bonus karma → Bonus amount  Expires at        │
├ Targeting ──────────────────────────────────────┤
│ Interest group  Level  Organization  Channel     │
│ Skills (multi)  Discord link                     │
└──────────────────────────────────────────────────┘
[ ] Active                     [Cancel] [Create task]
```

## 8. Final page assessment

- **Overall quality:** 3/5 — labelled, validated, double-submit-safe; ungrouped, two unlabeled controls, and two navigation/data bugs.
- **Most important problems:** MGT-TASKS-NEW-B2, MGT-TASKS-NEW-B1, MGT-TASKS-NEW-01, MGT-TASKS-NEW-02.
- **Redesign priority:** Low.
- **Unverified areas:** rendered visuals, real data volumes (length of IG/org/event select lists), behaviour of API errors (not browser-tested; page needs Admin role).
