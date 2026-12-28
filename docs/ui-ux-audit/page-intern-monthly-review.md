# Intern Monthly Review

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/intern/monthly-review` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/intern/monthly-review/page.tsx) · [monthly-review-client.tsx](../../src/app/(dashboard)/dashboard/intern/monthly-review/monthly-review-client.tsx) · [monthly-review-form.tsx](../../src/features/intern/components/monthly-review-form.tsx) · [intern-form-schema.ts](../../src/features/intern/schemas/intern-form-schema.ts) |
| Purpose | Interns submit, update or resubmit their monthly self-review during the review window, or see last month's review when the window is closed. |
| Roles with access | Admin, Intern, Intern Lead (prefix rule `/dashboard/intern`, [route-access.ts:84-86](../../src/lib/auth/route-access.ts)). No sidebar entry. Reached from the home tile ([active-quests.tsx:33-42](../../src/features/intern/components/active-quests.tsx)) and from notifications ([notification-href.ts:75](../../src/features/notification/lib/notification-href.ts)). |
| Roles tested in browser | None (source review only) |
| Sections inspected | Header + status tile; form states: loading, load error, window closed (+ last review), approved, rejected, pending edit, new submission. |

## 2. Current UI analysis

- **Overall:** The best-built intern form. It uses `react-hook-form` + zod with `FormLabel`/`FormMessage` and maps server field errors back to fields ([monthly-review-form.tsx:211-218](../../src/features/intern/components/monthly-review-form.tsx)), and each review state has its own screen. Weaknesses are repetition, unclear required rules and decoration.
- **Layout & hierarchy:** `InternPageHeader` (`h1` "Monthly Review") with a status tile on the right ([monthly-review-client.tsx:26-77](../../src/app/(dashboard)/dashboard/intern/monthly-review/monthly-review-client.tsx)) → `max-w-4xl` centred card containing the form.
- **Typography & spacing:** `font-bold` on every textarea and select value and most descriptions (350, 461, 267, 291, 315, 367) makes long reflective text heavy to read. Field labels are `text-xs text-muted-foreground`.
- **Navigation:** No back link. The sidebar shows nothing active (see INT-HOME-01).
- **Component consistency:** Uses `Form`, `Alert`, `Card`, `Select`. The load error uses an ad-hoc `Alert` rather than `InlineErrorFallback` (244-253).
- **Usability:** The month and window dates appear three times. The "at least one text field" rule only shows up after a failed submit.

## 3. UI/UX issues (Category A)

### INT-MR-01 · Month, window and status repeated three times; "Monthly Review" names three different things
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** The header description shows month + window dates ([monthly-review-client.tsx:31-44](../../src/app/(dashboard)/dashboard/intern/monthly-review/monthly-review-client.tsx)). The status tile shows month + status + window (46-76). The form card description shows month + "open until" again ([monthly-review-form.tsx:383-386](../../src/features/intern/components/monthly-review-form.tsx)). "Monthly Review" is the `h1`, the card title (381) and a field label (519).
- **Evidence:** Lines cited.
- **User impact:** Visual noise, and "Monthly Review" the field is easy to confuse with the whole form.
- **Why this priority:** Duplicated information and confusing labelling on the primary form.
- **Suggested improvement:** Keep one status strip under the `h1`: "January 2026 review · Window open until 2 Feb (IST) · Status: Not submitted". Remove the card title and description. Rename the field "Summary of the month".

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-MR-02 · The completion rule is hidden
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** Every field is optional in the schema, but `superRefine` requires at least one of summary / learnings / challenges / plan ([intern-form-schema.ts:23-60](../../src/features/intern/schemas/intern-form-schema.ts)). The only hint is a `FormDescription` under the fifth field (530-533). "Optional" appears only inside the placeholders of Blockers and Suggestions (543, 549), and disappears once the user types. Rating has no optional/required marker.
- **Evidence:** Lines cited.
- **User impact:** Interns cannot tell what they must fill in before they press Submit.
- **Why this priority:** Workflow friction on the main form.
- **Suggested improvement:** Add a one-line intro above the fields: "Fill in at least one of Learnings, Challenges, Next month's plan or Summary. Everything else is optional." Add "(optional)" to the visible labels of Rating, Blockers and Suggestions.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-MR-03 · Summary field placed after the detail fields
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Order is Rating → Learnings/Challenges → Next month → **Monthly Review (summary)** → Blockers/Suggestions ([monthly-review-form.tsx:448-552](../../src/features/intern/components/monthly-review-form.tsx)).
- **Evidence:** Lines cited.
- **User impact:** The free-form summary, described as "optional if you filled in the others", interrupts the flow between planning and blockers.
- **Why this priority:** Minor flow issue.
- **Suggested improvement:** Order: Rating → Learnings → Challenges → Blockers → Next month's plan → Summary (optional) → Suggestions.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-MR-04 · Hard length limits without counters
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** Textareas set `maxLength` of 2000/5000 ([monthly-review-form.tsx:348, 525](../../src/features/intern/components/monthly-review-form.tsx)) but show no counter. The Timesheet page shows `n/2000` ([intern-timesheet-client.tsx:565-574](../../src/app/(dashboard)/dashboard/intern/timesheet/intern-timesheet-client.tsx)).
- **Evidence:** Lines cited.
- **User impact:** Pasted text is silently cut off at the limit.
- **Why this priority:** An edge case.
- **Suggested improvement:** Show `{value.length}/{max}` in the `FormDescription` once a field passes 80% of its limit.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-MR-05 · Load error offers no retry
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All · Intern |

- **Current problem:** If the prefill fails, the form shows "Couldn't load the monthly review. Please refresh the page and try again." with no button ([monthly-review-form.tsx:244-253](../../src/features/intern/components/monthly-review-form.tsx)). The header silently falls back to generic copy ([monthly-review-client.tsx:41-43](../../src/app/(dashboard)/dashboard/intern/monthly-review/monthly-review-client.tsx)).
- **Evidence:** See DS-11.
- **User impact:** During a short review window, a transient error forces a full reload with no explanation.
- **Why this priority:** The error path for a time-boxed task.
- **Suggested improvement:** Use `InlineErrorFallback` with `onRetry={refetch}` and the API error message (`getApiResponseError`).

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-MR-06 · Decorative watermarks, glow shadows and the wrong icon
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | Desktop · Intern |

- **Current problem:** A 256px `Target` watermark that animates on hover ([monthly-review-form.tsx:376-378](../../src/features/intern/components/monthly-review-form.tsx)), a `Zap` watermark in the identity strip (396-398), `shadow-2xl` + `backdrop-blur-xl` cards, and a raw `rgba(46,133,254,0.25)` button shadow (557). The status tile uses a `Trophy` icon for a review status ([monthly-review-client.tsx:51-53](../../src/app/(dashboard)/dashboard/intern/monthly-review/monthly-review-client.tsx)).
- **Evidence:** See DS-13, DS-08.
- **User impact:** Visual noise on a reflective writing task. The trophy suggests an award.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Remove the watermarks and the glow. Use `CalendarCheck` for the status. Use the standard `Card` shadow.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

### INT-MR-07 · Bold body text everywhere
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Source-verified | All · Intern |

- **Current problem:** `font-bold` on textarea content (350, 527), select values (461), card descriptions (267), empty-state copy (291, 423) and alert descriptions (315, 367) in [monthly-review-form.tsx](../../src/features/intern/components/monthly-review-form.tsx).
- **Evidence:** Lines cited.
- **User impact:** Long paragraphs in bold are tiring to read and remove emphasis contrast.
- **Why this priority:** A readability nuisance.
- **Suggested improvement:** Use `font-normal` for user input and descriptions, and keep `font-semibold` for labels and titles.

_No screenshot: page requires the Intern role, which could not be tested (see README › Limitations)._

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): None. Window dates are presented as IST by the client. The backend is assumed to enforce the window.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | The form is centred at `max-w-4xl` while the header spans full width, so the status tile sits far right of the form column. |
| Tablet 768×1024 | 2-column textarea pairs (`md:grid-cols-2`, 491, 539) give ~330px-wide textareas. Acceptable. |
| Mobile 390×844 | Identity strip `grid-cols-2` with truncated values (395, 409). Long names are cut with no tooltip. The status tile stacks under the title (`sm:flex-row` in InternPageHeader). Full-width submit. Good. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| A11Y-a | Status shown by colour (warning/success text) on card | monthly-review-client.tsx:13-16, 60-66 | Medium | Text label exists; fix contrast per DS-05 |
| INT-MR-02 | "Optional" only in placeholders | monthly-review-form.tsx:543, 549 | Medium | Put it in labels |
| A11Y-b | Rejected/approved alerts not announced after submit | 361-373, 304-323 | Low | `role="status"` on the state change, or move focus to the alert |
| A11Y-c | Decorative icons lack `aria-hidden` (Trophy, Target, Zap) | client 52; form 377, 397 | Low | Add `aria-hidden="true"` |

## 7. Redesign recommendations

None needed. Apply INT-MR-01 to INT-MR-03 within the current layout.

## 8. Final page assessment

- **Overall quality:** 3.5/5. A solid form foundation with good state handling, held back by repetition and an unexplained completion rule.
- **Most important problems:** INT-MR-02, INT-MR-01, INT-MR-05.
- **Redesign priority:** Low.
- **Unverified areas:** Rendered visuals; real data (long task lists, long reviewer notes); behaviour on API errors and on server field errors; how each window state actually looks. Not browser-tested.
