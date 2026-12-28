# Company impact & feedback

> Part of the [μLearn Dashboard UI/UX audit](README.md) · Audited 2026-12-28 against branch `fix/mentor-onboarding` (`f05ab17b`) and the `dev.mulearn.org` backend.
> Shared, cross-page problems live in [shared-design-system.md](shared-design-system.md) and are referenced here by ID (e.g. `DS-03`) instead of being repeated.

## 1. Page information

| | |
|---|---|
| Route | `/dashboard/company/feedback` |
| Source | [page.tsx](../../src/app/(dashboard)/dashboard/company/feedback/page.tsx) · [company-feedback-client.tsx](../../src/features/company-jobs/components/feedback/company-feedback-client.tsx) (365 lines) |
| Purpose | Shows the company's impact numbers, lets owners and co-admins publish them on the public company page, and lists learner ratings. |
| Roles with access | Company actors (`CompanyAccessGate`). Publishing requires `can.publishImpact`. Sidebar "Impact & Feedback" under *Insights & partners* ([nav-config.ts:468-474](../../src/lib/nav-config.ts)). |
| Roles tested in browser | Company (unverified owner): desktop, tablet, mobile. |
| Sections inspected | PageHeader, "Impact report" section, "Show on your public profile" toggle card, "Learner feedback" section. |

## 2. Current UI analysis

- **Overall:** Semantically careful: `section aria-labelledby` with h2s (:213-217, :279), a `Label htmlFor` on the switch and `aria-describedby` hint text (:242-270), and per-section retryable errors. For an unverified company both data sections say "We couldn't load …", and the toggle between them looks usable but is disabled with no explanation.
- **Layout & hierarchy:** h1 → the "Impact report" h2 sits *outside* any card, above a dashed error box. The publish toggle is a separate card. "Learner feedback" has its heading *inside* its card. So the two sections are framed differently.
- **Typography & spacing:** Fine.
- **Navigation:** "View public profile ↗" links to `/profile/<slug>` for a company that isn't public yet.
- **Component consistency:** It uses `PageHeader`, `Switch` and the same error block as Collaborations and Co-admins.
- **Usability:** At desktop the toggle sits about 1,000 px to the right of its label, which weakens the association.

## 3. UI/UX issues (Category A)

### CO-FB-01 · Two generic load errors and no word about verification
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed | 1440×900, 390×844 · Company (unverified) |

- **Current problem:** Both `impact-report/` and `feedback/list/` return 400. The page shows "We couldn't load your impact report. [Try again]" and "We couldn't load feedback. [Try again]" (:230-232, :297-299).
- **Evidence:** [company-desktop.png](assets/company-feedback/company-desktop.png).
- **User impact:** The page looks broken twice over. A new company has no impact yet anyway, so this should be a friendly "nothing yet" or a locked message.
- **Why this priority:** Friction and an inconsistent state, but no task is blocked.
- **Suggested improvement:** Show the shared `VerificationBanner`. For verified companies with no data, explain what will appear here ("After learners apply to your jobs or finish your tasks, they can rate you").

![Impact & Feedback at 1440px: two error blocks and a disabled-looking toggle](assets/company-feedback/company-desktop.png)

### CO-FB-02 · The publish toggle is disabled without saying why
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Confirmed (visual) · Source-verified (cause) | 1440×900, 390×844 · Company (unverified) |

- **Current problem:** `disabled` is true when `published === undefined`, which happens when the report fails (:266-270). The hint text still reads "Learners and partners will see a summary of these numbers on your company page." The "Only the company owner or a co-admin can change this" variant appears only for permission problems (:249-251).
- **Evidence:** The switch renders off and greyed in the screenshots.
- **User impact:** The owner tries to toggle, nothing happens, and nothing explains it.
- **Why this priority:** It confuses a secondary action.
- **Suggested improvement:** Hide the toggle card when there is no report, or change the hint to "Available once your impact report is ready."

### CO-FB-03 · "View public profile" for a company that isn't public yet
| Priority | Status | Viewport / role |
|---|---|---|
| Medium | Needs further verification | 1440×900 · Company (unverified) |

- **Current problem:** The link renders whenever `slug` exists (:253-260), including for a pending company whose public page is probably unavailable.
- **Evidence:** Screenshot. The target was not opened.
- **User impact:** A possible dead end or 404 from a prominent link.
- **Why this priority:** It may confuse users, but the outcome is unverified.
- **Suggested improvement:** Show the link only for verified companies, or label it "Preview public profile".

### CO-FB-04 · Inconsistent section framing, and the toggle is far from its label
| Priority | Status | Viewport / role |
|---|---|---|
| Low | Confirmed | 1440×900 · Company |

- **Current problem:** One section has its h2 above the card and the other has it inside. At 1440 px the switch is right-aligned about 1,000 px from its label (`sm:justify-between`, :240).
- **Evidence:** Screenshot.
- **User impact:** Visual inconsistency, and the toggle is harder to scan.
- **Why this priority:** Cosmetic.
- **Suggested improvement:** Use the same pattern for both sections (heading inside the card). Put the switch directly before the label, or cap the row width (`max-w-2xl`).

## 4. Functional bugs (Category B)

No functional bugs found.

_Backend observations_ (not investigated, not fixed): `400 GET /api/v1/dashboard/company/impact-report/` and `400 GET /api/v1/dashboard/company/feedback/list/?pageIndex=1&perPage=10` for an unverified company.

## 5. Responsiveness

| Viewport | Findings |
|---|---|
| Desktop 1440×900 | Fine apart from the toggle distance (CO-FB-04). |
| Tablet 768×1024 | Fits ([company-tablet.png](assets/company-feedback/company-tablet.png)). |
| Mobile 390×844 | The toggle drops below the "View public profile" link, so the label and control are visually separated ([company-mobile.png](assets/company-feedback/company-mobile.png)). |

## 6. Accessibility

| ID | Problem | Evidence | Priority | Fix |
|---|---|---|---|---|
| CO-FB-A1 | The switch is 36×20 px and "View public profile" is 141×20 px, both under 24 px tall. | results-company.json `small` | Medium | Make the whole row a `<label>` hit area, or use `min-h-11` on touch. |
| CO-FB-A2 | The automated check flagged the switch as unnamed. This is a **false positive**: the Radix `Switch` has `id="publish-impact"` with `Label htmlFor` and `aria-describedby` (:242, :263-265). | source | — | None needed. |
| CO-FB-A3 | The disabled state is communicated only by greying out (CO-FB-02). | :266-270 | Medium | Explain the state in the hint text. |

## 7. Redesign recommendations

No redesign is needed beyond the shared pending-state treatment ([company.md §7](page-company.md)).

## 8. Final page assessment

- **Overall quality:** 3.5/5. Accessible structure, weak empty and pending messaging.
- **Most important problems:** CO-FB-02, CO-FB-01.
- **Redesign priority:** Low.
- **Unverified areas:** The report with data, the feedback list and rating display, the public profile link target.
