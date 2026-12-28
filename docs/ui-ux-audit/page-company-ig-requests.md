# Company IG requests

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/ig-requests` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/ig-requests/page.tsx) · [ig-requests-page.tsx](../../src/features/ig-requests/components/ig-requests-page.tsx) (208 lines) · [ig-request-form-dialog.tsx](../../src/features/ig-requests/components/ig-request-form-dialog.tsx) |
| Purpose | A company proposes new interest groups and tracks their status (Requested / Active / Rejected / Cancelled). |
| Roles with access | **Company role only**, enforced by the proxy ([route-access.ts:296-298](../../src/lib/auth/route-access.ts)). Learner, Mentor and Enabler are **redirected to `/dashboard`** (results JSON), while every sibling company page shows the lock screen instead: both DS-24 patterns inside one workspace. Co-admins and company mentors are excluded, unlike on sibling pages. Sidebar "IG Requests" under *Operations* ([nav-config.ts:444-453](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile. |
| Sections inspected | Header + "Request New IG", status pill filters, TableTop (search, rows per page), table, cancel modal (source). |

## 2. Current UI analysis

- **Overall:** A legacy table page (shared `Table`/`TableTop`, legacy `Modal`) dropped into a workspace that otherwise uses `PageHeader` and cards. The list request returns **403** for this account, and the page has no error branch, so it shows "No data to display" (DS-19).
- **Layout & hierarchy:** An ad-hoc h1 (`text-2xl`, :74) rather than `PageHeader` (DS-03), then outline pill buttons for status, then a bordered container holding a second bordered box with search and rows-per-page, then the table about 40 px lower.
- **Typography & spacing:** Table headers are bold and large compared with the rest of the workspace.
- **Navigation:** The nav label "IG Requests" vs the h1 "Interest Group Requests" vs the tab title "IG Requests | μLearn". It sits under *Operations* while "IG Sponsorships" sits under *Insights & partners*.
- **Component consistency:** The status filter uses `Button` pills (:94-105), whereas Collaborations and Analytics use `Tabs`. The cancel confirmation uses the legacy `table/Modal` (:191-205; see DS-NOTES).
- **Usability:** The rows-per-page control sits next to search *above* the table, far from pagination.

## 3. UI/UX issues (Category A)

### CO-IGR-01 · A 403 is rendered as an empty table
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024, 390×844 · Company (unverified) |

- **Current problem:** `useIGRequestsList` errors are not read anywhere in the page. The table shows "No data to display" (DS-19, DS-21 / Table.tsx).
- **Evidence:** [company-desktop.png](assets/company-ig-requests/company-desktop.png). Automated results: `403 /api/v1/dashboard/ig/request/?pageIndex=1&perPage=10`.
- **User impact:** The owner believes they have no requests and may submit duplicates. Nothing indicates that access or verification is the problem.
- **Why this priority:** A misleading state on the primary list.
- **Suggested improvement:** Handle `isError`. For 403 or pending, show the shared locked state ("IG requests open once your company is verified"). For other errors, show a retry.

![IG requests at 1440px: 403 rendered as "No data to display"](assets/company-ig-requests/company-desktop.png)

### CO-IGR-02 · Status filter pills: colour-only selection and a different pattern from sibling pages
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed (visual) · Source-verified (semantics) | 1440×900, 390×844 · Company |

- **Current problem:** The selected state is shown only by `variant="default"` vs `"outline"` (:96). There is no `aria-pressed` or `role="tab"`. The outline pills use blue text on white at 3.53:1 (DS-18). At 390 px the pill row is clipped at "C…" with a hidden scrollbar (`scrollbar-none`, :91).
- **Evidence:** [company-mobile.png](assets/company-ig-requests/company-mobile.png).
- **User impact:** Screen-reader users can't tell which filter is active. Mobile users may not discover "Cancelled".
- **Why this priority:** An a11y gap on a filter, plus inconsistency.
- **Suggested improvement:** Use the shared `Tabs` (as on Collaborations), or a `ToggleGroup type="single"` that exposes `aria-pressed`. Wrap the pills on mobile.

### CO-IGR-03 · Double-boxed toolbar, and the table is unusable on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 390×844, 768×1024 · Company |

- **Current problem:** `TableTop` renders a bordered box inside another bordered container (:107-118). Rows-per-page sits next to search. At 390 px the table shows SL.NO / Name / Code / Category and clips Status, Created and Requested By with no scroll affordance (DS-14, DS-01).
- **Evidence:** [company-mobile.png](assets/company-ig-requests/company-mobile.png).
- **User impact:** On mobile, users can't see the status of their requests, which is the point of the page.
- **Why this priority:** Readability and workflow friction (the table is empty today, but the layout is broken for real data).
- **Suggested improvement:** Below `md`, render requests as a list of cards (name, status badge, created date, cancel action). Move rows-per-page next to pagination. Drop the inner box.

### CO-IGR-04 · "Request New IG" stays enabled for an unverified company, and the page overlaps IG Sponsorship
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed (CTA visible) · NFV (submit outcome) | 1440×900 · Company (unverified) |

- **Current problem:** The CTA is enabled. Creating an IG and sponsoring an IG live on two pages in two different nav subgroups.
- **Evidence:** Screenshot. Dialog not submitted.
- **User impact:** Wasted effort, and an unclear mental model of "IG" actions.
- **Why this priority:** Friction.
- **Suggested improvement:** Disable the CTA while pending. Merge into a "Partnerships → Interest groups" page with tabs "Sponsorships · Requests" ([company.md §7](page-company.md)).

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `403 GET /api/v1/dashboard/ig/request/?pageIndex=1&perPage=10` for the Company role. Note this is **403** (not 400 like sibling endpoints), so the backend may not grant this endpoint to companies at all, independent of verification.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fits. The sparse table header is wide. |
| Tablet 768×1024 | Fits. The table is narrow beside the full sidebar (DS-16) ([company-tablet.png](assets/company-ig-requests/company-tablet.png)). |
| Mobile 390×844 | Pills are clipped, the toolbar is double-boxed, and table columns are clipped (CO-IGR-02/03). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-IGR-A1 | 3 icon-only sort buttons have no name or `aria-sort` (DS-21). | results `unnamed` ×3 | Medium | Apply the shared Thead fix. |
| CO-IGR-A2 | The search input has only a placeholder ("Search requests...") (DS-21). | results `unlabeled` | High | Add `aria-label` or a visible label in `SearchBar`. |
| CO-IGR-A3 | The filter pills have no `aria-pressed` (CO-IGR-02). | :94-105 | Medium | Use `ToggleGroup` or `Tabs`. |
| CO-IGR-A4 | The legacy `Modal` is used for cancel (no pending state, generic copy; DS-NOTES). | :191-205 | Low | Use `ConfirmDialog`. |

## 7. Redesign recommendations

Merge into the Partnerships area (see [company.md §7](page-company.md)), with a mobile card list instead of the table.

## 8. Final page assessment

- **Overall quality:** 2/5. A legacy table pattern that hides a 403 and breaks on mobile.
- **Most important problems:** CO-IGR-01, CO-IGR-03, CO-IGR-A2.
- **Redesign priority:** Medium.
- **Unverified areas:** The request dialog (not opened), rows with data, cancel.
