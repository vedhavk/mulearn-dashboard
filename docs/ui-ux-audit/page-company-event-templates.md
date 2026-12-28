# Company event templates

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/event-templates` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/event-templates/page.tsx) · [company-templates-client.tsx](../../src/features/company-jobs/components/templates/company-templates-client.tsx) (300 lines) |
| Purpose | Save reusable event blueprints (workshops, hackathon schedules, AMAs) for the company. |
| Roles with access | Company actors (`CompanyAccessGate`). Sidebar "Event Templates" under *Insights & partners* ([nav-config.ts:489-495](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile. |
| Sections inspected | PageHeader + CTA, list/empty state. The create dialog was read in source only. |

## 2. Current UI analysis

- **Overall:** A simple page: `PageHeader`, a create dialog, a card grid and a `StateDisplay` empty state. For an unverified company the list request returns 400, but the page reads only `data` and `isLoading` (:45), so the failure shows as a friendly "No Event Templates Yet" empty state that invites the user to create one.
- **Layout & hierarchy:** h1 → an empty-state panel with an illustration (a learner with a magnifying glass), heading and CTA. There are two identical "Create Event Template" buttons on screen.
- **Typography & spacing:** Consistent.
- **Navigation:** Filed under "Insights & partners", although it's an operational tool. The page isn't linked from, or to, "Manage Events" (which the sidebar keeps in the *Management* group), so it's unclear where templates get used.
- **Component consistency:** It uses `StateDisplay` (good). Form validation and failures use toasts only (:64, :81, :92; DS-15).
- **Usability:** The purpose copy varies: the header says "Standardize your organization's recurrent technical event workshops", while the overview card says "coding challenges, micro-task assignments, and event schedules".

## 3. UI/UX issues (Category A)

### CO-TPL-01 · A failed request is shown as "No Event Templates Yet" with a Create CTA
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Company (unverified) |

- **Current problem:** `useQuery` returns `data = []` on error. The page has no `isError` branch (:45, :213-221), so the 400 renders as the normal empty state (DS-19). The CTA then leads to a create request that will fail with the toast "Failed to create event template." (:81).
- **Evidence:** [company-desktop.png](assets/company-event-templates/company-desktop.png). Automated results: `400 /api/v1/dashboard/company/events/templates/`.
- **User impact:** The user is told everything is fine and invited to do work that will be rejected. A verified company with templates would see "none" during an outage and might recreate them.
- **Why this priority:** A misleading state on the page's primary workflow.
- **Suggested improvement:** Read `isError` and render `StateDisplay variant="error"` with retry. For the pending state, show the shared `VerificationBanner` and a locked state, and disable the CTA.

![Event templates at 1440px: a 400 rendered as a friendly empty state with two create buttons](assets/company-event-templates/company-desktop.png)

### CO-TPL-02 · Purpose and relationship to events are unclear
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** Templates live in the Company group. Events ("Manage Events") live under the *Management* group. Nothing on this page explains where a template is used, or links to events. The copy differs between the overview card and the page (see §2).
- **Evidence:** Screenshots. [nav-config.ts:592-599](../../src/lib/nav-config.ts).
- **User impact:** Users don't know why they would create a template.
- **Why this priority:** Poor information organisation.
- **Suggested improvement:** Make templates a tab of the company Events page ("Events · Templates"), with "Use template" on each card that pre-fills the event form ([company.md §7](page-company.md)).

### CO-TPL-03 · Duplicate CTAs and a learner-themed illustration
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Company |

- **Current problem:** The header CTA and the empty-state CTA are identical. The illustration shows a student searching, which is off-tone for a company workspace.
- **Evidence:** Screenshot.
- **User impact:** Visual noise.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Hide the header CTA while the list is empty, or keep only the header CTA. Use a neutral icon empty state.

### CO-TPL-04 · Validation and errors via toast only
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company |

- **Current problem:** A missing title or description triggers `toast.error("Please provide an event title and description.")` (:64) instead of inline field errors (DS-15).
- **Evidence:** company-templates-client.tsx:60-92.
- **User impact:** Screen-reader and low-vision users may miss the toast, and it doesn't say which field is wrong.
- **Why this priority:** Form friction and an a11y baseline violation.
- **Suggested improvement:** Use `react-hook-form` + zod with `FormMessage` per field, as the job stepper does.

## 4. Functional bugs (Category B)

No functional bugs found (the error-as-empty behaviour is covered by CO-TPL-01 / DS-19).

_Backend observations_ (not investigated, not fixed): `400 GET /api/v1/dashboard/company/events/templates/` for an unverified company.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine. |
| Tablet 768×1024 | Fits ([company-tablet.png](assets/company-event-templates/company-tablet.png)). |
| Mobile 390×844 | Fits. The empty state is centred ([company-mobile.png](assets/company-event-templates/company-mobile.png)). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-TPL-A1 | Toast-only validation (CO-TPL-04). | :64 | Medium | Inline errors. |
| CO-TPL-A2 | The outline CTA uses blue text on white at 3.53:1 (DS-18). | Screenshot | Medium | Use the darker brand token. |
| CO-TPL-A3 | No automated issues. | results-company.json | — | — |

## 7. Redesign recommendations

Fold into the company Events area as a "Templates" tab ([company.md §7](page-company.md)). No standalone redesign is needed.

## 8. Final page assessment

- **Overall quality:** 2.5/5. Clean UI, but it hides failures and has an unclear purpose.
- **Most important problems:** CO-TPL-01, CO-TPL-02.
- **Redesign priority:** Medium (merge into Events).
- **Unverified areas:** The create dialog in the browser (source only), the template cards with data, and delete.
