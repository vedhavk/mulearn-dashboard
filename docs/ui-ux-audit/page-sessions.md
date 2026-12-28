# Sessions (learner "My Sessions")

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/sessions` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/sessions/page.tsx) · [student-sessions-page.tsx](../../src/features/mentor/sessions/components/student-sessions-page.tsx) · [available-sessions-list.tsx](../../src/features/mentor/sessions/components/available-sessions-list.tsx) · [my-requests-list.tsx](../../src/features/mentor/sessions/components/my-requests-list.tsx) · [my-invited-sessions-list.tsx](../../src/features/mentor/sessions/components/my-invited-sessions-list.tsx) · [request-session-dialog.tsx](../../src/features/mentor/sessions/components/request-session-dialog.tsx) |
| Purpose | Learners join scheduled mentor sessions from their IGs, request a session, and see history/invites. |
| Roles with access | No route-access entry → every signed-in user, including Mentor and Company (both confirmed). The sidebar item is **commented out** ([nav-config.ts:303-313](../../src/lib/nav-config.ts)); its comment says it was meant for everyone except Mentors (who use `/dashboard/mentor/sessions`) and Companies. Only other entry: Learner page tour ([student.ts:329](../../src/features/tour/steps/pages/student.ts)). |
| Roles tested in browser | Learner (desktop, tablet, mobile; Request dialog opened), Mentor, Enabler (desktop), Company (desktop; Request dialog and Mode select opened). Nothing submitted. |
| Sections inspected | Header + Request Session, tabs (Available, My Requests, History & Invites), empty states, Request a Session dialog. |

## 2. Current UI analysis

- **Overall:** Compact and clean, but every tested account sees an empty "Available" tab and a prominent "Request Session" button that leads to a form many of them can't use.
- **Layout & hierarchy:** One `h1` "My Sessions" with the CTA on the right; shared `Tabs`; dashed empty-state box.
- **Typography & spacing:** Empty-state secondary line is `text-xs` (12px); list metadata `text-[11px]` chips (available-sessions-list.tsx:69).
- **Navigation:** Orphaned; also a naming clash with the Mentor "Sessions" page.
- **Component consistency:** Header is ad hoc (no description, no `PageHeader`); My Requests uses the shared table (DS-21).
- **Usability:** The Request dialog doesn't stop users who have no Interest Group, and defaults start and end time to the same "now".

## 3. UI/UX issues (Category A)

### SESS-01 · Request dialog lets users without an Interest Group fill the whole form
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900 · Company |

- **Current problem:** When the user has no IGs, the dialog shows "You're not part of any Interest Group yet. Join an Interest Group to request a mentorship session." in place of the IG select, but still renders Title, Description, times, Mode, Max participants, Meeting link and an enabled **Submit Request** button.
- **Evidence:** `company-desktop-request-dialog.png`.
- **User impact:** Users type a full request before discovering (on submit, or never) that it can't be sent; the dead end has no link to Interest Groups.
- **Why this priority:** Dead-end primary workflow.
- **Suggested improvement:** If the user has no IGs, replace the form with an empty state ("Join an Interest Group to request sessions" + [Browse Interest Groups]) and disable the page CTA with that explanation.

![Request a Session dialog for an account with no Interest Groups](assets/sessions/company-desktop-request-dialog.png)

### SESS-02 · Start and end default to the same moment; date fields look focused at rest
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** Both "Proposed Start Time" and "Proposed End Time" show "December 28th, 2026 · 12:53 PM" (now), and both pickers have a blue 2px border without focus.
- **Evidence:** Dialog screenshot.
- **User impact:** Users must change both fields; a zero-length session is the default; the blue borders read as "active" or "error".
- **Why this priority:** Form friction and misleading state styling.
- **Suggested improvement:** Default start to the next full hour + 1 day, end = start + 1h; auto-shift end when start changes; use the standard input border.

### SESS-03 · Mentor and Company accounts see the learner page and its CTA
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor, Company |

- **Current problem:** No route rule, so Mentors (who have `/dashboard/mentor/sessions`) and Companies get "My Sessions" with "Request Session".
- **Evidence:** `company-desktop.png`, `mentor-desktop.png` (identical to Learner).
- **User impact:** Mentors may request sessions from themselves; companies see a learner tool. Confusing mental model.
- **Why this priority:** Role-appropriateness issue.
- **Suggested improvement:** Add a route-access rule mirroring the commented nav `dynamicCheck`, and redirect Mentors to `/dashboard/mentor/sessions` with a note.

![My Sessions as a Company account](assets/sessions/company-desktop.png)

### SESS-04 · Orphaned from navigation
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | Learner |

- **Current problem:** Nav item commented out; no links from home, IG pages or notifications (grep).
- **Evidence:** nav-config.ts:303-313.
- **User impact:** Learners can't find scheduled mentor sessions or the status of their requests.
- **Why this priority:** Navigation gap for an otherwise working feature.
- **Suggested improvement:** Either restore the item (rename "Mentor sessions" to avoid the Mentor clash) or surface sessions inside each Interest Group page and link "My requests" from there.

### SESS-05 · Failed loads look like "no sessions"
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** `AvailableSessionsList` reads only `isLoading` (available-sessions-list.tsx:145-177); errors fall through to "No sessions available to join right now." (DS-19).
- **Evidence:** Source.
- **User impact:** Outages are indistinguishable from an empty schedule.
- **Why this priority:** Misleading state.
- **Suggested improvement:** Handle `isError` with `StateDisplay variant="error"` + Retry.

### SESS-06 · Empty state doesn't help the user act
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 / 390×844 · Learner |

- **Current problem:** "Scheduled sessions from your Interest Groups will appear here." (12px) with no link to IGs or to "Request Session".
- **Evidence:** Screenshots.
- **User impact:** A dead-end screen for new learners.
- **Why this priority:** Minor.
- **Suggested improvement:** Add "Browse Interest Groups" and "Request a session" actions to the empty state; 14px secondary text.

### SESS-07 · Ad-hoc header; crowded on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 · Learner |

- **Current problem:** `h1` + Button in a `justify-between` row (student-sessions-page.tsx:17-26), no description.
- **Evidence:** Mobile screenshot: title and a large gradient CTA share one 358px row.
- **User impact:** Tight, unbalanced header; no explanation of what "sessions" are.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** `PageHeader` with description ("Mentor-led sessions in your Interest Groups") and the action wrapping under the title on mobile.

## 4. Functional bugs (Category B)

No functional bugs confirmed (forms not submitted).

- _Needs further verification:_ whether the request schema rejects end ≤ start (SESS-02) and whether submitting with no IG gives a useful error (SESS-01).

_Backend observations_ (not investigated, not fixed): `400 company/profile/` for Learner/Mentor/Enabler (DS-23); Mentor `400 mentor/status/`, `403 mentor/tasks/ig-dropdown/`.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine; content occupies the top 370px. |
| Tablet 768×1024 | Same layout; no clipping found. |
| Mobile 390×844 | Header row crowded (SESS-07); tab list fits; dialog not checked on mobile. |

![My Sessions at 390px](assets/sessions/student-mobile.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| SESS-A1 | Error state missing (no announcement of failure) | available-sessions-list.tsx:145 | Medium | Error `StateDisplay` |
| SESS-A2 | My Requests table: shared Thead/Table issues | DS-21 | Medium | DS-21 |
| SESS-A3 | 11px status chips | available-sessions-list.tsx:69 | Low | DS-04 |
| SESS-A4 | CTA white on brand blue | DS-18 | Medium | DS-18 |

## 7. Redesign recommendations

Not needed beyond the fixes above. Main structural decision: put session discovery where learners already are (each Interest Group page) and keep this page as "My sessions & requests".

## 8. Final page assessment

- **Overall quality:** 3/5 — simple and consistent, but role leakage, a dead-end request flow and no navigation entry.
- **Most important problems:** SESS-01, SESS-04, SESS-03.
- **Redesign priority:** Low.
- **Unverified areas:** Lists with real data (no sessions or requests exist for test accounts), mobile dialog, submission/validation, the History & Invites tab contents (the automated tab switch timed out after the dialog).
