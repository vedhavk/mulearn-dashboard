# Intern Leave Management

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/intern/leave` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/intern/leave/page.tsx) · [intern-leave-client.tsx](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx) · hooks in [use-intern.ts](../../src/features/intern/hooks/use-intern.ts) |
| Purpose | Lets an intern see leave used per type, apply for leave, and track or cancel past requests. |
| Roles with access | Admin, Intern, Intern Lead (prefix rule `/dashboard/intern`, [route-access.ts:84-86](../../src/lib/auth/route-access.ts)). No sidebar entry. Reached from the "Leave Desk" tile on the intern home ([active-quests.tsx:43-52](../../src/features/intern/components/active-quests.tsx)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header, tabs (Leave Balance / Request History), balance cards, history table + pagination + cancel, inline "Apply for Leave" form. |

## 2. Current UI analysis

- **Overall:** The functionality is complete, but the information architecture is confused. The apply form hangs off one tab, "balance" shows only usage, and form labels are not wired to their inputs.
- **Layout & hierarchy:** `InternPageHeader` with eyebrow "Leave Desk" and `h1` "Leave Management" ([intern-leave-client.tsx:148-155](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)) → Tabs → (balance cards **or** history card) → "Apply for Leave" `h3` + form, shown only for the balance tab (398-524).
- **Typography & spacing:** Upper-case "USED: N" (213). `font-bold` on every input and select item (433-496). The form section heading is `h3` with no `h2` above it (408).
- **Navigation:** No back link. The sidebar shows nothing active (see INT-HOME-01). The tile says "Leave Desk", the tab title and `h1` say "Leave Management".
- **Component consistency:** shadcn `Tabs`, `Table`, `Select`, `Textarea`. Hand-rolled Prev/Next pagination (364-391) instead of the shared `Pagination`. Validation errors are toasts only. A second leave form exists as `LeaveFormDialog` (see INT-LEAVE-09).
- **Usability:** Cancel is one click, destructive and unconfirmed. Status and type are shown as raw enums.

## 3. UI/UX issues (Category A)

### INT-LEAVE-01 · Form labels are not associated with their controls
| Priority | Status | Viewport / role |
|---|---|---|
| High | Source-verified | All · Intern (screen reader / voice control) |

- **Current problem:** `<Label>` elements have no `htmlFor`, and the inputs have no `id`: Leave Type, Start Date, End Date, Reason ([intern-leave-client.tsx:423-425, 458-460, 472-474, 488-490](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)).
- **Evidence:** No `id=` on the `SelectTrigger`, `Input` or `Textarea` (433, 461, 475, 491).
- **User impact:** Screen readers announce "date, edit text" with no name. Clicking a label does not focus its field. Voice-control users cannot say "click Start Date".
- **Why this priority:** Every primary input on the page lacks a programmatic label.
- **Suggested improvement:** Move the form to `react-hook-form` + `Form`/`FormField`/`FormLabel`/`FormMessage`, as the Monthly Review form does. At minimum add `id="leave-start"` with `htmlFor="leave-start"`, and so on for each field.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LEAVE-02 · The apply form is tied to the "Leave Balance" tab
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The form is rendered **outside** `Tabs` but only when `activeTab === "balance"` ([intern-leave-client.tsx:398](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)). On "Request History" it vanishes. On "Leave Balance" it sits below the balance cards and a divider.
- **Evidence:** Lines 157-220 (tabs) and 397-524 (form).
- **User impact:** The page's primary action ("apply for leave") is hidden behind a tab that is named for something else. After submitting, a user who switches to History to check the request loses the form.
- **Why this priority:** A confusing structure for the primary workflow, though the default tab shows the form.
- **Suggested improvement:** Drop the tabs. Put a header action `Button` "Apply for leave" that opens a `Dialog` (reuse `LeaveFormDialog`), then show balance cards and history on one page. Or use two columns at `lg`: form on the left, balance + history on the right.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LEAVE-03 · "Leave Balance" shows only days used
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Each balance card shows only `USED: {used}` ([intern-leave-client.tsx:212-214](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)). There is no allowance and no remaining days. The API type comment says the endpoint returns "approved leave days used per type" ([api.types.ts:331](../../src/features/intern/types/api.types.ts)).
- **Evidence:** Lines cited. The tab is named "Leave Balance" (170).
- **User impact:** Interns cannot tell how much leave they have left. "Balance" promises information the page does not show.
- **Why this priority:** A misleading label on the default tab.
- **Suggested improvement:** If no allowance exists, rename the section "Leave used" and show "3 days used" in sentence case. If an allowance exists, show "3 of 6 days used" with a `Progress` bar.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LEAVE-04 · Cancel request is one click, with no confirmation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** "Cancel" calls `cancelLeaveMutation.mutate(id)` directly ([intern-leave-client.tsx:71-73, 331-343](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)), using the `destructive` variant (see DS-06: its text colour token is undefined).
- **Evidence:** No `ConfirmDialog`.
- **User impact:** A mis-tap on mobile withdraws a pending request irreversibly, and the intern must re-apply and wait for review again.
- **Why this priority:** An irreversible action without a safety net. Its impact is limited to pending requests.
- **Suggested improvement:** Wrap it in `ConfirmDialog` ("Withdraw this sick-leave request for 12–14 Jan?", confirm "Withdraw request"). Rename the button "Withdraw" so it is not confused with dismissing a dialog.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LEAVE-05 · Validation errors appear only as toasts
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Missing fields and end-before-start both call `toast.error` ([intern-leave-client.tsx:77-84](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)). No field is highlighted. Server errors are also toasts ([use-intern.ts:370-376](../../src/features/intern/hooks/use-intern.ts)).
- **Evidence:** See DS-15. Native `required` attributes may pre-empt some toasts, but the Radix `Select` `required` (427) has no native validation UI.
- **User impact:** The toast disappears and the user has to work out which field is wrong.
- **Why this priority:** Friction on the main form.
- **Suggested improvement:** Show inline `FormMessage` under each field. Set `aria-invalid` on errored fields and focus the first one.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LEAVE-06 · Seven-column history table on small screens; reviewer note hidden or styled as an error
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Mobile/Tablet · Intern |

- **Current problem:** Seven columns in `overflow-x-auto` ([intern-leave-client.tsx:238-252](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)) with the scrollbar hidden (see DS-01, DS-14). The Reason cell is `max-w-xs truncate` and the reviewer note is nested inside it (307-316), so a long reason pushes the note out of view. The note is always `text-destructive/80`, even on APPROVED requests (313).
- **Evidence:** Lines cited.
- **User impact:** On a phone, Status and Cancel are off-screen with no scroll cue. Reviewer feedback is cut off or reads as an error.
- **Why this priority:** Readability and mobile friction on the history list.
- **Suggested improvement:** Below `md`, render each request as a card: line 1 type + status chip, line 2 "12–14 Jan · 3 days", line 3 reason (2-line clamp), reviewer note in `text-muted-foreground` with a "Reviewer:" label, and a Withdraw button. On desktop, merge Start/End/Duration into one "Dates" column (5 columns).

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LEAVE-07 · Raw enum values shown as UI text
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** The type badge prints `req.leave_type` ("SICK", "CASUAL") and the status badge prints `req.status` ("PENDING") ([intern-leave-client.tsx:279, 326](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)). Status chips use tinted warning/success text (255-263, see DS-05).
- **Evidence:** The form already has human labels ("Sick Leave", 441-450).
- **User impact:** Shouting all-caps and inconsistent wording between form and table.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Map to "Sick", "Casual", "Emergency" and "Pending", "Approved", "Rejected", "Withdrawn".

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LEAVE-08 · Full-page spinner when paging history
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** `useLeaveRequests` has no `keepPreviousData` ([use-intern.ts:355-360](../../src/features/intern/hooks/use-intern.ts)), so each Next/Prev click sets `isHistoryLoading`, and the whole page becomes an 80vh spinner ([intern-leave-client.tsx:103-111](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)).
- **Evidence:** Lines cited.
- **User impact:** Header, tabs and table disappear on every page change, and the scroll position resets.
- **Why this priority:** Navigation friction in the history view.
- **Suggested improvement:** Add `placeholderData: keepPreviousData`. Show the full-page spinner only on first load and a row skeleton inside the table after that. Use the shared `Pagination` component.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-LEAVE-09 · Two separate leave forms; copy names the wrong reviewer
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Needs further verification | All · Intern |

- **Current problem:** The inline form here duplicates [leave-form-dialog.tsx](../../src/features/intern/components/leave-form-dialog.tsx), which has the same unlabeled-`Label` pattern (144, 175, 188, 215) and is mounted unopened on the home page (INT-HOME-B1). The helper copy says "your campus lead will review it" ([intern-leave-client.tsx:412](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)), but interns are managed by Intern Leads and Admins ([roles.ts:121-124](../../src/lib/auth/roles.ts)).
- **Evidence:** Lines cited. Who reviews leave is a backend rule.
- **User impact:** Fixes must be applied twice. Interns may expect a campus lead to approve.
- **Why this priority:** Maintenance and copy accuracy.
- **Suggested improvement:** Keep one `LeaveFormDialog`, open it from this page's header action, and change the copy to "Your intern lead will review it."

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

### INT-LEAVE-B1 · Leave dates can display one day early outside UTC+ time zones
- **Status:** Needs further verification · **Priority:** Low
- **Steps to reproduce:** 1. Set the browser time zone to UTC−5. 2. View a request with `start_date: "2026-01-12"`.
- **Expected:** "Jan 12, 2026".
- **Actual:** `new Date("2026-01-12")` parses as UTC midnight, and `toLocaleDateString` then shows "Jan 11, 2026" ([intern-leave-client.tsx:283-300](../../src/app/(dashboard)/dashboard/intern/leave/intern-leave-client.tsx)). Users in IST are unaffected. The timesheet page avoids this by appending `T00:00:00` ([intern-timesheet-client.tsx:71-72](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx)).

_Backend observations_ (not investigated, not fixed): The start date has no `min`, so past-dated leave can be requested. Whether the backend allows it is unknown. The balance endpoint returns only usage, with no allowance.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Balance cards in 3 columns with hover lift (decorative, not interactive, 193). Form fields in 3 columns. History table fits. |
| Tablet 768×1024 | `sm:grid-cols-3` cards are narrow, and the descriptions wrap to 3 lines. Form in 2 columns, with End Date wrapping alone to the next row (420). |
| Mobile 390×844 | Tabs `px-6` ×2 fit. The 7-column history table scrolls horizontally with no visible scrollbar (INT-LEAVE-06, DS-01). The form stacks and the submit button is not full-width (501-506). Cancel is `size="sm"` (32px, DS-09). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| INT-LEAVE-01 | Labels not associated with inputs | intern-leave-client.tsx:423-491 | High | `htmlFor`/`id` or `FormLabel` |
| INT-LEAVE-05 | Errors only in toasts, no `aria-invalid` | 77-84 | Medium | Inline `FormMessage` |
| A11Y-a | Required marked by a red `*` only | 424, 459, 473, 489 | Low | Add "Required" legend or sr-only text; `aria-required` |
| A11Y-b | Status chips: warning/success text on tints | 255-263 | Medium | See DS-05 |
| A11Y-c | Reviewer note always red: colour implies an error | 313 | Low | Neutral colour + "Reviewer note:" label |
| A11Y-d | Cancel spinner replaces the button text with no live text | 338-342 | Low | Keep the text "Withdrawing…" next to the spinner |

## 7. Redesign recommendations

The page would benefit from a light IA rework rather than a visual redesign:

```text
h1 Leave                                          [+ Apply for leave]
┌ Leave used this term ──────────────────────────────────────────┐
│ Casual 2 days │ Sick 1 day │ Emergency 0 days                   │
└────────────────────────────────────────────────────────────────┘
h2 Requests
┌ Type   ┬ Dates            ┬ Reason (clamped)   ┬ Status   ┬      ┐
│ Sick   │ 12–14 Jan · 3 d  │ Fever …            │ Pending  │ [Withdraw]
│ Casual │ 2 Dec · 1 d      │ Family event …     │ Approved │      │
│        │                  │ Reviewer: OK       │          │      │
└──────────────────────────────────────────────────────────────────┘
(mobile: each row becomes a card)
```

"Apply for leave" opens the single `LeaveFormDialog` (RHF + `FormMessage`) and "Withdraw" uses `ConfirmDialog`. This resolves INT-LEAVE-01/02/03/04/05/09.

## 8. Final page assessment

- **Overall quality:** 2.5/5. It works, but the primary form is inaccessible and the tab structure misleads.
- **Most important problems:** INT-LEAVE-01, INT-LEAVE-02, INT-LEAVE-03, INT-LEAVE-04.
- **Redesign priority:** Medium.
- **Unverified areas:** Rendered visuals; real data volumes (long reasons, many requests); behaviour on API errors (there is no error branch: a failed history query shows "No leave history found", 349-357); whether a leave allowance exists on the backend; who reviews leave. Not browser-tested.
