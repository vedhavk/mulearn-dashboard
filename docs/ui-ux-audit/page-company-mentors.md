# Company mentors

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/mentors` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/mentors/page.tsx) · [mentors-page.tsx](../../src/features/company-mentors/components/mentors-page.tsx) (283 lines) · [nominate-mentor-modal.tsx](../../src/features/company-mentors/components/nominate-mentor-modal.tsx) |
| Purpose | The company nominates people from its organisation as company mentors, and verifies or rejects nominations. |
| Roles with access | Company actors (`CompanyAccessGate`). Sidebar "Mentor Management" under *Operations* ([nav-config.ts:437-443](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile. |
| Sections inspected | The error state (the only state reachable). Header, Nominate CTA, empty state and mentor cards by source. |

## 2. Current UI analysis

- **Overall:** For an unverified company the whole page is replaced by a red-bordered pink box reading "Failed to load mentor nominations." (:72-78). There's no heading, no description, no explanation, no retry and no nominate action. The automated audit records **h1 = 0 and no headings at all**.
- **Layout & hierarchy:** The error early-returns before the header (:72 vs :87-105), so the page loses its title, CTA and context.
- **Typography & spacing:** An 18 px centred red sentence in a 192 px (`h-48`) red box. Destructive styling for what is an expected state.
- **Navigation:** The sidebar says "Mentor Management", the overview card "Mentor Management", the h1 (when it renders) "Company Mentors" and the tab title "Company Mentors | μLearn | μLearn" (DS-22).
- **Component consistency:** It differs from the siblings' "We couldn't load … [Try again]" block and from `StateDisplay` (DS-11). The success-state header is ad-hoc `text-2xl` rather than `PageHeader` (DS-03).
- **Usability:** Dead end.

## 3. UI/UX issues (Category A)

### CO-MENT-01 · The error replaces the entire page: no title, no reason, no action
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Company (unverified) |

- **Current problem:** `if (error) return <div …>Failed to load mentor nominations.</div>` (:72-78) runs before the header renders.
- **Evidence:** [company-desktop.png](assets/company-mentors/company-desktop.png). results-company.json: `h1: 0, headings: []`, `400 /api/v1/dashboard/company/mentor/list/`.
- **User impact:** The owner lands on a red box with no idea what the page is for, why it failed, or what to do. Screen-reader users get no page heading at all.
- **Why this priority:** It blocks the page completely, with a critical a11y loss (no h1).
- **Suggested improvement:** Always render the `PageHeader` ("Company mentors" + description + Nominate CTA). Render errors *inside* the content area with `StateDisplay`: locked for pending ("Nominate mentors after your company is verified", CTA disabled), and error with "Try again" for 5xx.

![Company mentors at 1440px: the whole page is a red error box](assets/company-mentors/company-desktop.png)

### CO-MENT-02 · Destructive styling for an expected state
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Company (unverified) |

- **Current problem:** A red border, a red tint and red text (`border-destructive bg-destructive/10 text-destructive`, :74) for "not available yet".
- **Evidence:** Screenshots.
- **User impact:** It signals that something is broken or the user did something wrong, which raises anxiety for new partners.
- **Why this priority:** A visible inconsistency and a misleading tone.
- **Suggested improvement:** Use a neutral `StateDisplay`. Reserve red for failed user actions.

### CO-MENT-03 · No retry
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company |

- **Current problem:** Unlike Collaborations and Co-admins, there's no `refetch` button (:72-78).
- **Evidence:** Source.
- **User impact:** After a transient failure the user must reload the whole app.
- **Why this priority:** Friction.
- **Suggested improvement:** Add "Try again" for retryable errors.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 GET /api/v1/dashboard/company/mentor/list/` for an unverified company.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Only the red box. |
| Tablet 768×1024 | Same ([company-tablet.png](assets/company-mentors/company-tablet.png)). |
| Mobile 390×844 | Same, full-width ([company-mobile.png](assets/company-mentors/company-mobile.png)). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-MENT-A1 | No h1 and no headings in the error state. | results `h1: 0` | High | Always render the header. |
| CO-MENT-A2 | The error isn't announced (no `role="alert"` or `role="status"`). | :73-77 | Medium | Use `StateDisplay` with a live region. |
| CO-MENT-A3 | The red text on a red tint wasn't measured. The Tailwind destructive on a 10% tint is likely just under 4.5:1. | :74 | Low | Needs further verification. Use the neutral style. |

## 7. Redesign recommendations

Not needed beyond CO-MENT-01. Follow the shared company page shell: header always visible, plus a locked or error state in the content area ([company.md §7](page-company.md)).

## 8. Final page assessment

- **Overall quality:** 1/5 in the reachable state. The success state was not seen.
- **Most important problems:** CO-MENT-01, CO-MENT-A1.
- **Redesign priority:** Low (it's a state-handling fix, not a redesign).
- **Unverified areas:** The nominate modal, mentor cards, and verify/reject flows (they need a verified company).
