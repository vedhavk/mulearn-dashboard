# Company collaborations

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/collaborations` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/collaborations/page.tsx) · [company-collaborations-client.tsx](../../src/features/company-jobs/components/collaborations/company-collaborations-client.tsx) · [create-collaboration-dialog.tsx](../../src/features/company-jobs/components/collaborations/create-collaboration-dialog.tsx) |
| Purpose | A company posts collaboration offers (event co-host, IG sponsorship, campus partnership, mentorship exchange), either open to all or as direct invites. It can also browse other open posts. |
| Roles with access | Company actors (`CompanyAccessGate`). Sidebar "Collaborations" under *Insights & partners* ([nav-config.ts:475-481](../../src/lib/nav-config.ts)). The campus/IG-lead counterpart is [Collaboration invites](page-collaborations-incoming.md). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile, plus the "New collaboration" dialog opened (not submitted). |
| Sections inspected | PageHeader + CTA, tabs "Your posts / Open posts", list card (error state), New collaboration dialog. |

## 2. Current UI analysis

- **Overall:** A tidy page: `PageHeader`, Radix `Tabs`, and a list card with a retryable error block (:108-120). The create dialog is one of the best forms in the workspace: radio cards with descriptions, a clear limit ("up to 5 open or pending posts") and an optional invite toggle. The problem is the unverified state. The list fails with a generic error while "New collaboration" opens a fully working form.
- **Layout & hierarchy:** h1 → tabs → card whose `CardTitle` repeats the tab label ("Your posts"). The error block is a dashed box inside the card, which makes a card within a card.
- **Typography & spacing:** Consistent.
- **Navigation:** Filed under "Insights & partners". The overview card describes a different product ("Partner with other industry organizations on hackathons, joint hiring drives, and cross-company task sponsorships"), while the page says "Partner with campuses and interest groups".
- **Component consistency:** Good use of shared components.
- **Usability:** The "IG Sponsorship" collaboration type duplicates the separate [IG Sponsorships](page-company-ig-sponsorship.md) page. That gives two ways to sponsor an IG with different flows.

## 3. UI/UX issues (Category A)

### CO-COL-01 · Generic "couldn't load" error while the create flow stays fully open for an unverified company
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 768×1024 · Company (unverified) |

- **Current problem:** `GET company/collaborations/` returns 400. The page shows "We couldn't load these collaborations. [Try again]" (:108-120). "New collaboration" opens the full form ([company-desktop-new-dialog.png](assets/company-collaborations/company-desktop-new-dialog.png)), which the backend will presumably reject only after the user has written a title and description.
- **Evidence:** [company-desktop.png](assets/company-collaborations/company-desktop.png).
- **User impact:** Wasted effort and a failure toast, without any explanation that verification is the blocker.
- **Why this priority:** It confuses the page's primary workflow.
- **Suggested improvement:** Show the shared `VerificationBanner`, a locked `StateDisplay` in the list ("You can post collaborations once your company is verified") and a disabled CTA with a tooltip.

![Collaborations at 1440px: generic error, live "New collaboration" button](assets/company-collaborations/company-desktop.png)

### CO-COL-02 · The overview and the page promise different things
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** The overview card ([page.tsx:84-90](../../src/app/(dashboard)/dashboard/company/page.tsx)) talks about "other industry organizations … cross-company task sponsorships". The page and dialog are about campuses and interest groups only.
- **Evidence:** Compare [company/company-desktop.png](assets/company/company-desktop.png) with this page.
- **User impact:** Users arrive expecting company-to-company partnering and find something else.
- **Why this priority:** A visible inconsistency in product messaging.
- **Suggested improvement:** Fix the card copy ("Co-host events, sponsor IGs and partner with campuses"), ideally by generating it from the same source as the page description.

### CO-COL-03 · Two ways to sponsor an interest group
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** The dialog has an "IG Sponsorship — Back an interest group's learning activities" type. The workspace also has a dedicated IG Sponsorships page with its own "Sponsor this Interest Group" request flow, and an IG Requests page.
- **Evidence:** [company-desktop-new-dialog.png](assets/company-collaborations/company-desktop-new-dialog.png) and [ig-sponsorship](page-company-ig-sponsorship.md).
- **User impact:** It isn't clear which path is "real", and requests may end up in two different admin queues.
- **Why this priority:** Workflow friction and poor information organisation.
- **Suggested improvement:** Merge the two under a "Partnerships" section ([company.md §7](page-company.md)). Either make IG sponsorship a collaboration type only, or have the type link to the sponsorship flow.

![New collaboration dialog: four radio cards including "IG Sponsorship"](assets/company-collaborations/company-desktop-new-dialog.png)

### CO-COL-04 · Card heading repeats the tab, and the box is nested twice
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Company |

- **Current problem:** The selected tab "Your posts" is followed by a card titled "Your posts", whose content is a dashed box: three nested frames.
- **Evidence:** Screenshot. Source :184-200.
- **User impact:** Visual noise.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Drop the card chrome inside `TabsContent`. Keep the explanatory sentence as muted text under the tabs.

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 GET /api/v1/dashboard/company/collaborations/?pageIndex=1&perPage=10` for an unverified company.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine. |
| Tablet 768×1024 | Fits. The header description wraps beside the CTA ([company-tablet.png](assets/company-collaborations/company-tablet.png)). Full sidebar (DS-16). |
| Mobile 390×844 | Fits. The CTA stacks below the header. Dialog on mobile not captured. |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-COL-A1 | Primary CTA and selected-tab colours (DS-18). | Screenshot | Medium | Use the darker brand token. |
| CO-COL-A2 | The dialog radio cards look like proper radios (visible circle and label). The "Invite a specific campus" toggle is a switch row. Its labelling was not inspected in the DOM. | Screenshot | — | Needs further verification. |
| CO-COL-A3 | No automated issues on the page. | results-company.json | — | — |

## 7. Redesign recommendations

No standalone redesign is needed. Merge with IG sponsorship and IG requests into one "Partnerships" area ([company.md §7](page-company.md)).

## 8. Final page assessment

- **Overall quality:** 3.5/5. Well built. It fails only on pending-state messaging and on overlap with sibling pages.
- **Most important problems:** CO-COL-01, CO-COL-03.
- **Redesign priority:** Low.
- **Unverified areas:** The Open posts tab, the list with data, submitting (not allowed), and the dialog at 390 px.
