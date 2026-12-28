# Company IG sponsorships

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/ig-sponsorship` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/ig-sponsorship/page.tsx) · [company-sponsorship-client.tsx](../../src/features/company-jobs/components/sponsorship/company-sponsorship-client.tsx) (206 lines) |
| Purpose | Pick an interest group, view its engagement metrics (sponsored IGs only), and request to sponsor it. |
| Roles with access | Company actors (`CompanyAccessGate`). Sidebar "IG Sponsorships" under *Insights & partners* ([nav-config.ts:482-488](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile, plus the "Sponsor this Interest Group" confirmation dialog opened (not submitted). |
| Sections inspected | PageHeader + CTA, "Select Domain Interest Group" card, metrics/alert area, sponsor dialog. |

## 2. Current UI analysis

- **Overall:** One page tries to do two jobs: browse metrics for any IG, and request a sponsorship. It opens with the first IG in the list ("Civil") already selected (:46-50) and immediately fetches that IG's metrics. For this account the request fails and the page shows a red destructive alert, "Sponsorship Required — You must be the company owner or an accepted co-admin.", to the **owner**.
- **Layout & hierarchy:** h1 → a card holding only the IG `Select` → a metrics grid or an alert. The primary CTA sits in the header, far from the selector it depends on.
- **Typography & spacing:** `space-y-8`, consistent with siblings.
- **Navigation:** The nav says "IG Sponsorships" and the card says "Interest Group Sponsorships". There's no list of the company's existing sponsorships or pending requests.
- **Component consistency:** It uses `PageHeader`, the shadcn `Select` with `aria-label="Interest group"` (:131), `Alert` and `StatCard`.
- **Usability:** The confirmation dialog is clear ("Submit a sponsorship request for Civil? This will notify platform admins for review.").

## 3. UI/UX issues (Category A)

### CO-IGS-01 · A misleading, contradictory error tells the owner they aren't the owner
| Priority | Status | Viewport / role |
|---|---|---|
| High | Confirmed | 1440×900, 390×844 · Company (unverified owner) |

- **Current problem:** The metrics 400 shows as `Alert variant="destructive"` titled **"Sponsorship Required"**, with the backend message "You must be the company owner or an accepted co-admin." (:153-160). The title implies "you haven't sponsored this IG". The body implies "you lack permission". The real reason is pending verification.
- **Evidence:** [company-desktop.png](assets/company-ig-sponsorship/company-desktop.png) and [company-mobile.png](assets/company-ig-sponsorship/company-mobile.png).
- **User impact:** The owner is told something false about their own role, with no next step.
- **Why this priority:** Confusing primary workflow and incorrect information.
- **Suggested improvement:** Show the shared `VerificationBanner`. Map error causes in the client: pending → locked state; not sponsored → a neutral "You don't sponsor Civil yet" with the CTA inline; permission → the permission message. Don't use a generic title over raw backend text.

![IG sponsorship at 1440px: "Sponsorship Required — You must be the company owner…" shown to the owner](assets/company-ig-sponsorship/company-desktop.png)

### CO-IGS-02 · "Not sponsored" is treated as an error
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company |

- **Current problem:** Even for a verified company, any metrics error, including the expected "This Interest Group is not sponsored by your company" fallback, renders in destructive red (:153-160).
- **Evidence:** Source.
- **User impact:** Browsing IGs you haven't sponsored feels like hitting errors. Not-sponsored is the normal state for most IGs.
- **Why this priority:** A misleading tone across the page's main browse flow.
- **Suggested improvement:** Show a neutral `StateDisplay` with a preview of public IG stats (members, activity) and the sponsor CTA in context.

### CO-IGS-03 · A preselected IG drives both the metrics and the primary CTA
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900 · Company |

- **Current problem:** `selectedIgId` defaults to `igList[0]` (:46-50). The header CTA "Sponsor this Interest Group" acts on whatever is selected. It sits about 900 px from the selector at desktop, and above it on mobile.
- **Evidence:** [company-desktop-sponsor-dialog.png](assets/company-ig-sponsorship/company-desktop-sponsor-dialog.png): "Submit a sponsorship request for Civil?" without the user ever choosing Civil.
- **User impact:** Users may request sponsorship for an IG they never picked. The dialog mitigates this, but the flow starts from an arbitrary default.
- **Why this priority:** Workflow friction with a risk of wrong requests (there's a confirmation step).
- **Suggested improvement:** Start with no selection and a list or grid of IGs (name, members, sponsored-by badge). Put "Request sponsorship" on each IG row or on the IG detail card, not in the page header.

![Sponsor dialog naming the preselected IG "Civil"](assets/company-ig-sponsorship/company-desktop-sponsor-dialog.png)

### CO-IGS-04 · No view of the company's own sponsorships or requests
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Source-verified | all · Company |

- **Current problem:** After submitting, the only feedback is a toast ("Awaiting admin approval", :72). The page has no "Your sponsorships / Pending requests" list.
- **Evidence:** company-sponsorship-client.tsx (no such query or section).
- **User impact:** Companies can't track what they requested, and may re-submit.
- **Why this priority:** A missing information architecture for a core partnership task.
- **Suggested improvement:** Add a "Your sponsorships" section with status badges. Combine with IG requests in one Partnerships page ([company.md §7](page-company.md)).

### CO-IGS-05 · A whole card for one select
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900, 390×844 · Company |

- **Current problem:** "Select Domain Interest Group" plus a description wraps one `Select`. On mobile it takes about 190 px.
- **Evidence:** Screenshots.
- **User impact:** Low density.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** See CO-IGS-03 (list-first layout).

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 GET /api/v1/dashboard/company/ig-sponsorship/<ig-id>/metrics/` for an unverified company. The response message ("You must be the company owner or an accepted co-admin") is wrong for an owner.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | The CTA is far from the selector (CO-IGS-03). |
| Tablet 768×1024 | Fits ([company-tablet.png](assets/company-ig-sponsorship/company-tablet.png)). |
| Mobile 390×844 | The CTA is full-width above the selector, so it reads as "sponsor" before "choose" ([company-mobile.png](assets/company-ig-sponsorship/company-mobile.png)). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-IGS-A1 | The error alert is red text on a white/pink tint. Contrast not measured. | Screenshot | Low | Needs further verification. Use the neutral variant (CO-IGS-02). |
| CO-IGS-A2 | The IG `Select` is labelled (`aria-label="Interest group"`) as well as having the visible card title. OK. | :131 | — | — |
| CO-IGS-A3 | Primary CTA contrast (DS-18). | Screenshot | Medium | Use the darker brand token. |

## 7. Redesign recommendations

**Why:** The page mixes browse, metrics and request around an arbitrary preselection, and has no record of what the company sponsors.

```text
Partnerships › Interest groups
┌───────────────────────────────────────────────────────────────┐
│ Interest groups                                [Request new IG]│
│ [Sponsorships] [Requests (IG requests)]                        │
├───────────────────────────────────────────────────────────────┤
│ Your sponsorships                                             │
│  Web Dev     ● Active    1,240 members   [View metrics]       │
│  AI          ○ Pending   submitted 20 Dec                     │
├───────────────────────────────────────────────────────────────┤
│ Discover  [Search IGs…]                                       │
│  Civil       820 members · no sponsor        [Request sponsorship]│
│  Cyber Sec   1,010 members · sponsored by 2  [Request sponsorship]│
└───────────────────────────────────────────────────────────────┘
(mobile: same sections as stacked cards; metrics open in a Sheet)
```

**Components:** shared `Tabs`, a list of `Card` rows with `Badge` status, metrics in a `Sheet`, and a `VerificationBanner`/locked state for pending companies.
**Fixes:** CO-IGS-01…05 and CO-COL-03 / CO-IGR-04 (one home for IG partnerships).

## 8. Final page assessment

- **Overall quality:** 2/5. Misleading error copy and an IA built around a preselected item.
- **Most important problems:** CO-IGS-01, CO-IGS-03, CO-IGS-04.
- **Redesign priority:** Medium.
- **Unverified areas:** The metrics grid with data (verified, sponsored IG) and the submit outcome (not submitted).
