# Company co-administrators

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/admin` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/admin/page.tsx) · [company-admins-client.tsx](../../src/features/company-jobs/components/admin/company-admins-client.tsx) (506 lines) · [company-invitations-panel.tsx](../../src/features/company-jobs/components/admin/company-invitations-panel.tsx) |
| Purpose | The owner invites up to 5 co-admins by muLearn ID, manages pending invites, and can deactivate the company (danger zone). |
| Roles with access | Company actors via `CompanyAccessGate` (`canOpenCompanyPage`, [company-access.ts](../../src/lib/auth/company-access.ts)). Sidebar "Co-Administrators" under *Insights & partners* ([nav-config.ts:461-467](../../src/lib/nav-config.ts)). Others get the DS-24 lock screen. |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile, plus the "Invite co-admin" dialog opened (not submitted). |
| Sections inspected | PageHeader + Invite CTA, 3 KPI tiles, "Team and invitations" list (error state), Danger zone, Invite dialog. |

## 2. Current UI analysis

- **Overall:** A well-structured page with `PageHeader`, one h1, a clear seat-limit explanation and a properly separated danger zone. For an unverified company, though, the list fails with a generic error while the KPI tiles still claim "0 / 0 / 5 of 5", and the invite and deactivate actions stay available.
- **Layout & hierarchy:** h1 "Co-Administrators" → three KPI cards → "Team and invitations" card → "Danger zone" card with a red border. The order is good.
- **Typography & spacing:** The KPI cards are about 170 px tall for a single digit each. The uppercase tracking labels ("CO-ADMINS") are fine.
- **Navigation:** Three names for the page: the sidebar says "Co-Administrators", the overview card "Co-Admin Management" and the tab title "Company Administrators | μLearn | μLearn" (DS-22). It's filed under "Insights & partners" (see [CO-04](page-company.md)).
- **Component consistency:** It uses the shared `PageHeader`, `ConfirmDialog` and a retryable error block. That's better than most siblings (DS-11).
- **Usability:** The invite dialog explains where to find a muLearn ID ("Ask your colleague for the muLearn ID shown on their profile"). Good.

## 3. UI/UX issues (Category A)

### CO-ADM-01 · Pending verification is shown as a generic "couldn't load" error, while the invite CTA stays live
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 390×844 · Company (unverified) |

- **Current problem:** `GET company/admin-link/list/` returns 400 for an unverified company. The page shows "We couldn't load your co-admins. [Try again]" (:238). "Try again" can never succeed. "Invite co-admin" is enabled and opens a working dialog ("5 of 5 seats left").
- **Evidence:** [company-desktop.png](assets/company-admin/company-desktop.png) and [company-desktop-invite-dialog.png](assets/company-admin/company-desktop-invite-dialog.png).
- **User impact:** The owner can't tell whether the system is broken or whether they're waiting for approval. If they send an invite, it fails with a toast after they've already asked a colleague for their ID.
- **Why this priority:** It confuses the page's primary workflow (inviting co-admins).
- **Suggested improvement:** Render the shared `VerificationBanner` ([company.md §7](page-company.md)) and replace the list error with a `StateDisplay variant="locked"`: "Co-admins can be invited once your company is verified." Disable "Invite co-admin" with a tooltip. Or, if the backend allows invites while pending, fix the list endpoint. Keep "Try again" only for retryable errors (5xx and network).

![Co-admins at 1440px: KPI tiles show 0/0/5 of 5 while the list says it couldn't load](assets/company-admin/company-desktop.png)

### CO-ADM-02 · KPI tiles present computed zeros as facts when the data failed to load
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company (unverified) |

- **Current problem:** `adminLinks` defaults to `[]` (:106) and the counts and seats are derived from it (:122-127) whether or not `isError` is set. The tiles show "0 · Can act for the company", "0 · Waiting for a response" and "5 of 5". The invite dialog repeats "5 of 5 seats left".
- **Evidence:** The same screenshot shows the tiles directly above the error.
- **User impact:** Contradictory information on one screen. If the request failed for a company that has co-admins, the tiles would be wrong.
- **Why this priority:** A visible inconsistency. The data is misleading but not destructive.
- **Suggested improvement:** When `isError`, render the tiles as "—" with a muted "Unavailable" caption, or hide them. Apply the same rule to every `StatCard` fed by a failed query.

### CO-ADM-03 · The danger zone is as prominent as the primary action, and it's offered while the company is pending
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed (visual) · effect Needs further verification | 1440×900, 390×844 · Company |

- **Current problem:** "Deactivate company" is a solid red button. On mobile it's full-width and is the last, most prominent element ([company-mobile.png](assets/company-admin/company-mobile.png)). It's shown even though nothing else on the page works for a pending company. Deactivating cannot be undone by the owner ("Only a muLearn admin can reactivate it").
- **Evidence:** Screenshots. It opens `ConfirmDialog` (:379-388). Not clicked.
- **User impact:** A new, confused owner is one tap and one confirmation away from an action they can't reverse.
- **Why this priority:** It's protected by a confirmation, but placed where it doesn't belong.
- **Suggested improvement:** Move the danger zone to a "Company settings" page (see [company.md §7](page-company.md)). Use an outline-destructive button. Require typing the company name in the confirmation.

### CO-ADM-04 · Oversized KPI cards push the list below the fold on mobile
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 390×844 · Company |

- **Current problem:** Three stacked cards of about 170 px each, holding three small numbers, take about 560 px before the list starts.
- **Evidence:** [company-mobile.png](assets/company-admin/company-mobile.png).
- **User impact:** Extra scrolling to reach the team list.
- **Why this priority:** Cosmetic and density.
- **Suggested improvement:** Show a single inline summary line ("2 co-admins · 1 pending · 2 seats left") or a 3-column compact strip on mobile.

### CO-ADM-05 · Brand spelling "muLearn" in copy
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | all · Company |

- **Current problem:** The header copy says "run your company on muLearn" and the dialog says "muLearn ID", while the brand is "μLearn" (the same spelling issue noted in DS-24).
- **Evidence:** Screenshots.
- **User impact:** Inconsistent branding.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use "μLearn" in prose and keep "muLearn ID" only if that is the official field name.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 GET /api/v1/dashboard/company/admin-link/list/` for an unverified company.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Clean. 3 KPI tiles in a row. |
| Tablet 768×1024 | It fits. Full sidebar (DS-16), but no clipping on this page. |
| Mobile 390×844 | The CTA wraps under the copy and the tiles stack (CO-ADM-04). The full-width red Deactivate button is the last element (CO-ADM-03). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-ADM-A1 | The primary "Invite co-admin" is white on brand blue, 3.88:1 (DS-18). | Screenshot | Medium | Use the darker brand token. |
| CO-ADM-A2 | The KPI tile icons sit in purple/blue/green tiles whose colours carry no meaning (DS-13). | Screenshot | Low | Use neutral icon tiles. Keep the icons `aria-hidden`. |
| CO-ADM-A3 | No automated issues (`unnamed` / `unlabeled` empty). The dialog field has a visible label. | results-company.json | — | — |

## 7. Redesign recommendations

No standalone redesign is needed. Fold this page into "Company settings → Co-admins" as proposed in [company.md §7](page-company.md), with the danger zone in its own settings section.

## 8. Final page assessment

- **Overall quality:** 3/5. Good structure and copy, undermined by the generic error and stale tiles in the pending state.
- **Most important problems:** CO-ADM-01, CO-ADM-02, CO-ADM-03.
- **Redesign priority:** Low.
- **Unverified areas:** The list with real co-admins, remove and leave flows, and the deactivate confirmation (not clicked). The verified-company state.
