# Manage Events

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/manage-events` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/manage-events/page.tsx) · [manage-events-dashboard.tsx](../../src/features/events/components/manage-events-dashboard.tsx) · `EventsGrid`, `EventsPagination`, `EventCreateWizard`, `CollaboratorInvitesSheet` (features/events) |
| Purpose | Event organisers see their events by status, create new events and open an event to manage it. |
| Roles with access | `route-access.ts:241-254`: Admin, Campus Lead, Lead Enabler, Company, Enabler, Mentor, Zonal/District Campus Lead, or any "{code} IGLead"/IG campus lead. Sidebar "Manage Events" under Management for users with `events:manage` ([nav-config.ts:591-598](../../src/lib/nav-config.ts)). Server page also calls `requireAuth()`. Learner redirected to `/dashboard`. |
| Roles tested in browser | Mentor (unverified; desktop, tablet, mobile; Create Event wizard opened; Pending Approval stat clicked), Enabler (desktop), Company (unverified; desktop, tablet; wizard opened). No events exist for any test account. Nothing submitted. |
| Sections inspected | Header + Create Event, four stat cards, status/sort selects, search, empty state, pagination text, Create Event wizard step 1. |

## 2. Current UI analysis

- **Overall:** Clean and consistent with Events. With no events, though, the page shows the same "nothing" five times (four zero stats, an illustration, "Showing 0 out of 0") and two Create buttons. Unverified Mentor and Company can start creating events with no hint about approval.
- **Layout & hierarchy:** One `h1` "Manage Events" (line 182); stat cards; toolbar; grid; pagination.
- **Typography & spacing:** Stat labels 12px uppercase; numbers `text-3xl`. Good spacing.
- **Navigation:** Sidebar item exists; at 1440×900 the active item is cut off by the sidebar's bottom divider for the Mentor (scroll area with hidden scrollbar, DS-01).
- **Component consistency:** Shared `Select`, `SearchBar`, `Skeleton`; stat cards are `<button>`s (good) with no selected state.
- **Usability:** Stat cards act as filters but don't show which one is active; status `Select` duplicates them.

## 3. UI/UX issues (Category A)

### MEVT-01 · Unverified Mentor and Company can start creating events without any approval context
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor (pending), Company (unverified) |

- **Current problem:** "Create Event" opens the 6-step wizard for both accounts. The same Company account has Job/Task Management locked in the sidebar until verification, and the Mentor's mentoring items are locked until approval; Manage Events says nothing.
- **Evidence:** `mentor-desktop-create-wizard.png`, `company-desktop-create-wizard.png`; sidebar lock icons in `company-tablet.png`.
- **User impact:** Users may invest in a 6-step form and only learn at submit (or later, as "Pending approval") that their account isn't verified — or the backend accepts events from unverified accounts, which is a policy question.
- **Why this priority:** Unclear permission state in a long workflow.
- **Suggested improvement:** Show an inline `Alert` on the page and at wizard step 1 for unverified accounts ("Events you create will need campus/admin approval because your account is pending verification") or gate creation like company jobs. Confirm backend behaviour.

![Create Event wizard opened by a pending Mentor](assets/manage-events/mentor-desktop-create-wizard.png)

### MEVT-02 · Stat cards filter the list but never show which filter is active
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Mentor |

- **Current problem:** Each stat card is a `<button>` that sets `statusFilter` (lines 221-283) with the same styling whether selected or not; no `aria-pressed`.
- **Evidence:** After clicking "Pending Approval": `aria-pressed` null; card looks identical (`mentor-desktop-stat-filter.png`); only the Select text changes.
- **User impact:** Users don't realise the stat cards are filters, or forget a filter is applied ("why is my list empty?").
- **Why this priority:** Visible inconsistency / filter confusion.
- **Suggested improvement:** Treat the four cards as a segmented filter: selected style (border-primary + tint), `aria-pressed`, and drop the duplicate status `Select` (or keep it only on mobile).

### MEVT-03 · Status filter and search are unlabeled
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | All viewports · Mentor, Enabler, Company |

- **Current problem:** Status `SelectTrigger` shows only "All" (placeholder "Filter by status" appears only when empty, line 297); `SearchBar` input placeholder-only (DS-21). The sort trigger is correctly `aria-label="Sort events"` (line 317).
- **Evidence:** Automated `unlabeled: input[text] ph="Search events"`; screenshot "All ▾".
- **User impact:** "All" what? Screen readers announce "All, combobox" and an unnamed text field.
- **Why this priority:** Unlabeled primary filter/search inputs.
- **Suggested improvement:** `aria-label="Filter by status"` on the trigger and a visible prefix ("Status: All"); fix `SearchBar` once (DS-21).

### MEVT-04 · Empty state repeated five times, two identical CTAs
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 / 390×844 · Mentor |

- **Current problem:** Four "0" stat cards, a toolbar for filtering nothing, an illustration "No events yet", a second "Create Event" button and "Showing 0 out of 0".
- **Evidence:** `mentor-desktop.png`, `mentor-mobile.png`.
- **User impact:** Visual noise; on mobile the first useful element (the empty-state CTA) is below 540px of zeros and filters.
- **Why this priority:** Density issue, cosmetic.
- **Suggested improvement:** When `totalCount === 0` and no filter is active, hide stats, toolbar and pagination; show one onboarding empty state with a short "what organisers can do" list and one CTA.

![Manage Events at 390px](assets/manage-events/mentor-mobile.png)

### MEVT-05 · Error state is a single line of red text
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | All |

- **Current problem:** `isError` renders `<p className="text-sm text-destructive">` with "You don't have permission to manage events" (403) or "Failed to load events" (lines 354-361); in development it prints raw `error.message`.
- **Evidence:** Source.
- **User impact:** No retry, no next step; a permission error should explain who can grant access.
- **Why this priority:** Weak error/permission communication (DS-11).
- **Suggested improvement:** `StateDisplay variant="error"` with Retry; for 403 a lock state with the reason and a link back.

### MEVT-06 · Active nav item hidden behind the sidebar footer at 1440×900
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Mentor |

- **Current problem:** The sidebar's scrollable section ends at y≈675; "Manage Events" (active, blue) is half hidden under the divider, with no scrollbar to show more (DS-01).
- **Evidence:** `mentor-desktop.png` left column.
- **User impact:** Users can't see where they are in the nav.
- **Why this priority:** Cosmetic/orientation; shared shell issue.
- **Suggested improvement:** Scroll the active item into view on mount; show a scroll shadow; consider DS-10 to shorten the nav.

### MEVT-07 · Wizard step 1: preselected values look focused; Cancel styled as a link
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Mentor |

- **Current problem:** "Event Cluster / Category = Maker" and "Event Type = Others" render as blue-bordered fields with blue text, like focused inputs; "Cancel" is a purple text link while "Next" is a pill. Escape closes the wizard immediately (confirmed with an empty form).
- **Evidence:** Wizard screenshot; probe: dialog count 0 after Esc.
- **User impact:** Users may not notice they're accepting defaults; inconsistent buttons; risk of losing input with Esc (not verified with a filled form).
- **Why this priority:** Cosmetic / minor risk.
- **Suggested improvement:** Neutral field styling, `variant="outline"` Cancel, confirm-on-close when the form is dirty.

## 4. Functional bugs (Category B)

No functional bugs found (no events available to exercise list, delete or pagination).

- _Needs further verification:_ whether Escape/overlay click discards a partly filled wizard without warning (MEVT-07).

_Backend observations_ (not investigated, not fixed): Mentor `400 mentor/status/`, `403 mentor/tasks/ig-dropdown/`; Mentor/Enabler `400 company/profile/` (DS-23). Company: no failures.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | 4 stats in a row; toolbar on one line; fine. |
| Tablet 768×1024 | Stats 2×2; toolbar fits (status, sort, search); sidebar shows locked company items for Company. No clipping. |
| Mobile 390×844 | Stats 2×2, filters stacked full width (3 rows); the empty state starts ~540px down (MEVT-04). |

![Manage Events at 768px, Company](assets/manage-events/company-tablet.png)

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| MEVT-A1 | Status select trigger reads only "All"; search unlabeled | Automated | High | `aria-label`s |
| MEVT-A2 | Stat filter buttons have no pressed state | Probe | Medium | `aria-pressed` + style |
| MEVT-A3 | Error text not announced / no role | lines 354-361 | Low | `role="alert"` via `StateDisplay` |
| MEVT-A4 | Create Event white on brand blue | DS-18 | Medium | DS-18 |

## 7. Redesign recommendations

Not needed. Apply MEVT-02 (stats as segmented filter), MEVT-04 (single onboarding empty state) and MEVT-01 (verification notice).

## 8. Final page assessment

- **Overall quality:** 3.5/5 — consistent and well structured; weak on empty/permission states and filter feedback.
- **Most important problems:** MEVT-01, MEVT-03, MEVT-02.
- **Redesign priority:** Low.
- **Unverified areas:** Event grid with data, co-owner invites sheet, delete flow, wizard steps 2–6 and submission; Admin/IG Lead views.
