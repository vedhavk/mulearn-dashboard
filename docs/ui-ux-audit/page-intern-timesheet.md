# Intern Daily Timesheet

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/intern/timesheet` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/intern/timesheet/page.tsx) · [intern-timesheet-client.tsx](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx) · [activity-detail-dialog.tsx](../../src/features/intern/components/activity-detail-dialog.tsx) · hooks in [use-intern.ts](../../src/features/intern/hooks/use-intern.ts) |
| Purpose | Interns log today's (or yesterday's) hours, a work description, task updates, blockers and an end-of-day note, and review past days on a month calendar. |
| Roles with access | Admin, Intern, Intern Lead (prefix rule `/dashboard/intern`, [route-access.ts:84-86](../../src/lib/auth/route-access.ts)). No sidebar entry. Reached from the "Daily Timesheet" home tile ([active-quests.tsx:13-22](../../src/features/intern/components/active-quests.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, submit form (date picker, hours, task rows, description with counter, blockers, note, submit), on-leave and all-submitted states, Daily History calendar + legend, entry detail dialog. |

## 2. Current UI analysis

- **Overall:** The intern's most-used daily form. The logic is thoughtful: today/yesterday choice, a 409 duplicate handler, on-leave lock via `<fieldset disabled>` (410), and a description counter (565-574). But the labels are not connected to their inputs, the copy is gamified, and the calendar is colour-only.
- **Layout & hierarchy:** `InternPageHeader` (`h1` "Daily Timesheet") → `md:grid-cols-3`: form card (2/3) and calendar card (1/3) ([intern-timesheet-client.tsx:312-319](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx)).
- **Typography & spacing:** `font-bold` inside every input and textarea (422, 582, 596, 608). The calendar uses `text-xs` day numbers in ~24–36px cells.
- **Navigation:** No back link. The sidebar shows nothing active (see INT-HOME-01). The tab title is "Timesheet" ([page.tsx:5](../../src/app/(dashboard)/dashboard/intern/timesheet/page.tsx)) and the `h1` is "Daily Timesheet".
- **Component consistency:** Hand-managed `useState` form with toast validation (263-268), while the sibling Monthly Review uses RHF + `FormMessage`. Decorative `Zap` watermark (349-351) and raw `rgba` glows (618, 744).
- **Usability:** The calendar doubles as the edit entry point, but no-entry days are still enabled buttons that do nothing, and the legend covers only 3 of 5 states.

## 3. UI/UX issues (Category A)

### INT-TS-01 · Form labels are not associated with inputs; task rows rely on placeholders
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Intern (screen reader / voice control) |

- **Current problem:** `<Label>` without `htmlFor` and inputs without `id` for Hours (412-426), Task Updates (431), Description (560-583), Blockers (588-597) and End of Day Note (600-609). In each task row, the task Select, status Select and Remark input have no label at all (461-553). The entry-date Select has none either (363-383).
- **Evidence:** [intern-timesheet-client.tsx](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx) lines cited.
- **User impact:** Screen readers announce "spin button" or "edit text" with no name on the form interns fill daily. The description counter inside the `Label` is not linked either.
- **Why this priority:** The primary, daily form's inputs have no programmatic labels.
- **Suggested improvement:** Move to RHF + `Form`/`FormField`/`FormLabel`/`FormMessage`. For task rows use a `fieldset` with `legend="Task update {n}"` and `aria-label`s "Task", "Status", "Remark". Link the counter with `aria-describedby`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TS-02 · Gamified copy on a work-logging form
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** "Time Channelled" (414), "Detail your heroic deeds" (359), "Daily Achievement Log" (563), "Any shadows holding you back?" (592), "Channeling Progress..." (623), "Commit Daily Timesheet" (626), "Daily timesheet committed" (332) in [intern-timesheet-client.tsx](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx).
- **Evidence:** Lines cited.
- **User impact:** "Time Channelled" does not say "hours worked". The playful phrasing slows comprehension for non-native English speakers and reads as unprofessional in a reporting tool.
- **Why this priority:** Readability of the primary form.
- **Suggested improvement:** Use "Hours worked", "What did you work on?", "Blockers (optional)", "Submitting…", "Submit timesheet", "Timesheet submitted". Card title "Log your day".

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TS-03 · Validation only on submit, via toast
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** `validationError` is computed on every render (244-252) but only shown as `toast.error` on submit (265-267). The description counter turns red below 30 characters (566-571), but nothing explains why. The hours input's `min="0.25"` conflicts with the message "greater than 0" (247, 423).
- **Evidence:** See DS-15.
- **User impact:** Users press Submit, read a toast, then hunt for the field.
- **Why this priority:** Friction on a daily task.
- **Suggested improvement:** Show inline messages under Hours ("Enter 0.25–24 hours") and Description ("12 more characters needed"). Keep the submit button enabled, but focus the first invalid field on submit.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TS-04 · Calendar status is colour-only, the legend is incomplete, and empty days are fake buttons
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Day cells are `<button>`s whose accessible name is just the day number (761-773). Status is conveyed by green/red/blue fills (740-756) and a hover tooltip that prints raw internal status strings ("missing", "exempt", "disabled", 777). Current-month days without an entry are enabled buttons whose click does nothing (`openEntry(undefined)`, 214-216, 763). The legend lists Submitted / Missed / Today only (787-800), not weekend/exempt or before-onboarding.
- **Evidence:** [intern-timesheet-client.tsx](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx) lines cited.
- **User impact:** Colour-blind and screen-reader users cannot tell missed from submitted days. Keyboard users tab through ~30 buttons, most of which do nothing.
- **Why this priority:** The calendar is secondary, but its status information is inaccessible.
- **Suggested improvement:** Give each cell `aria-label="Mon 12 Jan, submitted, open entry"`. Set `disabled` when there is no entry. Add a small icon (check / ×) per state. Use human tooltip text ("Missed", "Weekend", "Before you joined"). Extend the legend to every state. Use a `role="grid"` with arrow-key navigation, or the shadcn `Calendar` with `modifiers`.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TS-05 · Calendar column too narrow at tablet width
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | 768–1023 · Intern |

- **Current problem:** `md:grid-cols-3` with the calendar at `md:col-span-1` (319, 638) gives the 7-column day grid roughly 200px at 768px with the sidebar open, so cells are ~22–24px with `text-xs` (696, 764).
- **Evidence:** Lines cited. See DS-09.
- **User impact:** Tiny tap targets and cramped numbers. The form column also feels squeezed.
- **Why this priority:** A real usability squeeze on tablets.
- **Suggested improvement:** Switch the split to `lg:grid-cols-3`. Below `lg`, place the calendar above the form as a collapsible "This month" card.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TS-06 · Pulsing "today" cell
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Today's cell has `animate-pulse` plus a ring ([intern-timesheet-client.tsx:750](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx)), even after today's timesheet is submitted (the status branch order falls to `isToday`).
- **Evidence:** See DS-02.
- **User impact:** Constant motion in the sidebar card.
- **Why this priority:** Cosmetic, but motion-a11y relevant.
- **Suggested improvement:** Use a static ring for today, with no pulse.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TS-07 · "All submitted" message misstates what was submitted
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Shown when **both** today and yesterday have entries, the alert says "You have already submitted your timesheet for today. You can still edit it from the calendar until the end of tomorrow." under the title "Daily timesheet committed" ([intern-timesheet-client.tsx:322-342](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx)).
- **Evidence:** `isAllSubmitted = availableDates.length === 0` (308).
- **User impact:** Slightly misleading. It does not say which days are done or how to edit (click the green day).
- **Why this priority:** Copy only.
- **Suggested improvement:** "Today and yesterday are logged. To make a change, click a green day in the calendar." Add a button that opens today's entry.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-TS-08 · Decorative watermark and glow shadows; heavy first load
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** A 128px `Zap` watermark that animates on hover (349-351). Raw `rgba(46,133,254,0.25)` and `rgba(76,175,80,0.1)` shadows (618, 744). The page fetches 366 timesheet entries before rendering and shows an 80vh spinner until both queries resolve (82-86, 300-306).
- **Evidence:** See DS-13, DS-08.
- **User impact:** Visual noise, and a slower first paint of a page used every day.
- **Why this priority:** Cosmetic and performance polish.
- **Suggested improvement:** Remove the watermark and glows. Render the form as soon as the prefill arrives, and load the calendar month on demand (e.g. `entry_date__month`) with its own skeleton.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### INT-TS-B1 · Calendar mixes browser-local dates with IST dates
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Use a browser in a time zone far from IST (e.g. UTC−8). 2. Open the page late in the local day near a month boundary.
- **Expected:** The calendar month and "today" match the IST date used for submission.
- **Actual:** `todayStr`/`yesterdayStr` are IST ([intern-timesheet-client.tsx:91-92](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx)), but the visible month starts from `new Date()` in local time (117-120), and cells are built with local `new Date(year, month, d)` (156-159). The calendar can open on the wrong month, and the Next-month button check (676) can disagree with "today".

_Backend observations_ (not investigated, not fixed): `perPage: 366` on timesheet history on every visit (86). A month-scoped endpoint would be lighter.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Form 2/3, calendar 1/3. Fine. The calendar cells are about 40px. |
| Tablet 768×1024 | The calendar column becomes ~200px wide (INT-TS-05). The task-row selects stack (`sm:flex-row` applies, but the column is narrow). |
| Mobile 390×844 | Single column. The long form (hours, task rows, 180px description, two 100px textareas) comes first and the calendar sits below it, ~1,000px down. Task rows stack task/status/remove vertically. The remove button is `size="icon"` (36px, DS-09). Tooltips need hover, so mobile users cannot see day status except by colour. |

Recommended: on mobile show a one-line status strip above the form ("This month: 14 submitted · 2 missed") linking to the calendar.

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| INT-TS-01 | Labels not associated; task-row controls unlabeled | 412-609; 461-553 | High | `FormLabel`/`htmlFor`; `aria-label`s |
| INT-TS-04 | Calendar: colour-only status, name = number, no-op buttons | 740-780 | Medium | `aria-label` with status, `disabled`, icons |
| INT-TS-03 | Errors via toast only | 263-268 | Medium | Inline messages, `aria-invalid` |
| A11Y-a | Status info on hover tooltip only (unreachable by touch) | 715-781 | Medium | Visible state + accessible name |
| A11Y-b | On-leave warning uses warning text on tint | 399-407 | Medium | See DS-05 |
| INT-TS-06 | `animate-pulse` | 750 | Low | Remove (DS-02) |

## 7. Redesign recommendations

The structure is right. The fixes are copy, labelling and the calendar's semantics:

```text
h1 Daily timesheet          (Log today's work. Missed yesterday? You can still log it.)
┌ Log your day ───────────── [Today · Mon 12 Jan ▾] ┐ ┌ January 2026  ‹ › ┐
│ Hours worked*   [ 6.5 ]   (0.25–24)               │ │ Su Mo Tu We Th Fr Sa│
│ What did you work on?*                12/2000     │ │  ✓  ✓  ×  ✓  ●  ·  ·│
│ [______________________________________]          │ │ ...                 │
│   ↳ 18 more characters needed                     │ │ ✓ Submitted × Missed│
│ Task updates (optional)            [+ Add task]   │ │ · Weekend ● Today   │
│ Blockers (optional)   End-of-day note (optional)  │ └─────────────────────┘
│ [Submit timesheet]                                │
└───────────────────────────────────────────────────┘
```

## 8. Final page assessment

- **Overall quality:** 2.5/5. Solid logic, but an unlabeled daily form, jargon copy and an inaccessible calendar.
- **Most important problems:** INT-TS-01, INT-TS-02, INT-TS-04, INT-TS-03, INT-TS-05.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals; real data volumes (many open tasks, a year of entries); behaviour on API errors (there is no error branch: a failed history query shows every past weekday as "missing"); the edit flow inside `ActivityDetailDialog`; IST vs local-date behaviour (B1). Not browser-tested.
